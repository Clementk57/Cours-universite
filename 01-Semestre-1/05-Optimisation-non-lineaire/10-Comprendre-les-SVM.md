# Comprendre les SVM pas à pas

> [!abstract] Avant de commencer
> Cette fiche complète la [[CH5-SVM-et-dualite-lagrangienne|retranscription du cours]]. Elle reprend les quatre points du tableau, puis ajoute des calculs et des exercices corrigés pour pouvoir refaire le raisonnement seul.

## 1. Comprendre la marge avant les formules

Imagine que tu dois tracer une ligne entre deux groupes sur une carte. Tu veux garder un couloir libre de chaque côté de la ligne. Dès que le couloir touche un point d’un groupe, ce point limite sa largeur. Le SVM choisit la ligne qui permet le couloir le plus large. Dans la convention du cours, la **marge** est la distance entre la ligne du milieu et un bord de ce couloir.

| Grandeur | Comment la lire |
| --- | --- |
| $y(x)=w^\top x+b$ | Score du point. Son signe donne le côté de la frontière. |
| $t_i y(x^i)$ | Score signé par la classe. Positif si le point est du bon côté. |
| $\lvert y(x)\rvert/\lVert w\rVert$ | Distance euclidienne entre le point et la frontière. |
| $t_i y(x^i)/\lVert w\rVert$ | Distance signée par la classe. |
| $\min_i t_i y(x^i)/\lVert w\rVert$ | Marge du séparateur sur les données. |

## 2. Refaire le calcul des quatre points du tableau

Choisissons $w=(1,0)^\top$ et $b=0$. Alors $y(x)=x_1$ et $\|w\|=1$.

| Point | Étiquette $t_i$ | Score $y(x^i)$ | Score signé $t_i y(x^i)$ |
| --- | ---: | ---: | ---: |
| $(-2,2)$ | $-1$ | $-2$ | $2$ |
| $(-1,1)$ | $-1$ | $-1$ | $1$ |
| $(1,1)$ | $+1$ | $1$ | $1$ |
| $(2,2)$ | $+1$ | $2$ | $2$ |

Les contraintes du primal sont satisfaites et les distances se lisent directement dans la dernière colonne car $\|w\|=1$. Les points $x^2$ et $x^3$ sont à distance $1$. Les deux autres sont à distance $2$. La marge vaut $1$ et la largeur totale vaut $2$.

### Comment prouver que même une droite oblique ne fait pas mieux

Prends les contraintes des deux points $x^2=(-1,1)$ et $x^3=(1,1)$. Elles sont indispensables à tout séparateur qui satisfait le primal.

- Pour $x^2$ de classe $-1$, la contrainte est $w_1-w_2-b\ge1$.
- Pour $x^3$ de classe $+1$, elle devient $w_1+w_2+b\ge1$.

Additionner les deux fait disparaître $w_2$ et $b$. On obtient $2w_1\ge2$, donc $w_1\ge1$. Ainsi

$$
\frac12(w_1^2+w_2^2)\ge\frac12.
$$

Notre choix $w=(1,0)^\top$, $b=0$ atteint cette borne et respecte aussi les contraintes de $x^1$ et $x^4$. C’est donc un optimum global. Pour atteindre la borne, il faut $w_1=1$ et $w_2=0$. Les deux contraintes centrales imposent ensuite $b=0$.

### Vérification avec KKT

Prends $\lambda=(0,\tfrac12,\tfrac12,0)^\top$. Vérifie les quatre points suivants.

1. **Contraintes primales.** Les scores signés valent $(2,1,1,2)$.
2. **Multiplicateurs.** Tous les $\lambda_i$ sont positifs ou nuls et $\sum_i\lambda_i t_i=-\tfrac12+\tfrac12=0$.
3. **Stationnarité en $w$.** On obtient $\sum_i\lambda_i t_i x^i=-\tfrac12(-1,1)+\tfrac12(1,1)=(1,0)$.
4. **Complémentarité.** Pour $i=2,3$ la contrainte est à l’égalité. Pour $i=1,4$ le multiplicateur vaut zéro. Dans les deux cas, $\lambda_i[1-t_i y(x^i)]=0$.

La valeur duale est $\sum_i\lambda_i-\frac12\|w\|^2=1-\frac12=\frac12$, égale à la valeur primale.

## 3. Trouver la Hessienne sans sauter d’étapes

En dimension deux, écris la fonction complète $f(w_1,w_2,b)=\tfrac12 w_1^2+\tfrac12 w_2^2$. Son gradient, dans cet ordre de variables, est $(w_1,w_2,0)^\top$. Chaque ligne de la Hessienne vient des dérivées d’une composante du gradient.

| Ligne | Dérivée par rapport à $w_1$ | Dérivée par rapport à $w_2$ | Dérivée par rapport à $b$ |
| --- | ---: | ---: | ---: |
| Gradient de $w_1$ | $1$ | $0$ | $0$ |
| Gradient de $w_2$ | $0$ | $1$ | $0$ |
| Gradient de $0$ | $0$ | $0$ | $0$ |

Donc $\nabla^2 f=\operatorname{diag}(1,1,0)$. Pour vérifier son signe, prends une direction $v=(a,c,d)^\top$. Le produit $v^\top\nabla^2 f\,v=a^2+c^2$ est toujours positif ou nul. Il vaut zéro pour une direction uniquement en $b$.

> [!tip] Lien avec le tableau
> En ne gardant que les variables $w_1,w_2$, on retrouve exactement la matrice identité $I_2$. La Hessienne complète tient compte du biais $b$. Voir [[08-Comprendre-la-hessienne-pas-a-pas|le rappel sur les dérivées secondes]].

## 4. Comprendre le changement de caractéristiques

Voici un exemple ajouté pour comprendre la dernière diapositive. Quatre points occupent les coins d’un carré. La classe $+1$ est sur la diagonale où $x_1x_2=1$. La classe $-1$ est sur l’autre diagonale où $x_1x_2=-1$.

![[01-Semestre-1/05-Optimisation-non-lineaire/assets/SVM/xor-et-transformation.png|700]]

Les segments reliant les deux points de chaque classe se croisent. Une droite qui laisse les deux points positifs d’un côté doit aussi laisser tout leur segment de ce côté. Il en va de même pour la classe négative de l’autre côté. Le croisement rend cette séparation impossible.

Ajoute la caractéristique $z=x_1x_2$ en posant $\phi(x)=(x_1,x_2,x_1x_2)^\top$. Dans l’espace transformé, prends $w=(0,0,1)^\top$ et $b=0$. Le score vaut $x_1x_2$. Le plan $z=0$ sépare les quatre points transformés. Dans le plan initial, la frontière $x_1x_2=0$ est formée des deux axes.

## 5. Exercices à faire

### Exercice 1 — Calculer un score et une distance

Soit $w=(3,4)^\top$ et $b=-5$. Calcule le score, la prédiction et la distance à la frontière pour $x=(2,1)^\top$. Si l’étiquette réelle vaut $-1$, calcule aussi la distance signée par rapport à cette classe.

> [!success]- Correction
> $y(x)=3\times2+4\times1-5=5$ et $\|w\|=\sqrt{3^2+4^2}=5$. La prédiction vaut $+1$ et la distance euclidienne vaut $5/5=1$. L’étiquette $-1$ donne une distance signée de $-1$. Le point est du mauvais côté.

### Exercice 2 — Normaliser sans déplacer la frontière

Reprends les quatre points du tableau. Pour $w=(4,0)^\top$ et $b=0$, calcule les quatre scores signés, puis $\alpha$, $w'$ et $b'$. Compare la marge avant et après normalisation.

> [!success]- Correction
> Les scores signés valent $8,4,4,8$. Leur minimum est $\alpha=4$. On divise les paramètres par $4$, donc $w'=(1,0)^\top$ et $b'=0$. Les nouveaux scores signés valent $2,1,1,2$. La marge initiale vaut $4/4=1$. Après normalisation, elle vaut $1/1=1$.

### Exercice 3 — Écrire une Hessienne complète

Pour $f=\frac12(w_1^2+w_2^2+w_3^2)$ avec variables $(w_1,w_2,w_3,b)$, calcule le gradient et la Hessienne. Donne une direction non nulle où le produit quadratique de la Hessienne vaut zéro.

> [!success]- Correction
> Le gradient vaut $(w_1,w_2,w_3,0)^\top$. La Hessienne est $\operatorname{diag}(1,1,1,0)$. Le vecteur $(0,0,0,1)^\top$ convient. Déplacer uniquement $b$ ne change pas la fonction objectif, même si cela peut changer les contraintes.

### Exercice 4 — Trouver le séparateur et le dual à la main

En dimension un, prends un point $x^1=-2$ de classe $-1$ et un point $x^2=4$ de classe $+1$. Écris les deux contraintes, trouve $w$ et $b$ à l’optimum, puis déduis la marge et les multiplicateurs.

> [!success]- Correction
> Les contraintes sont $2w-b\ge1$ et $4w+b\ge1$. On additionne et on obtient $6w\ge2$, donc $w\ge\tfrac13$. Minimiser $\tfrac12w^2$ donne $w=\tfrac13$, réalisable avec $b=-\tfrac13$. Les deux contraintes valent alors $1$.
>
> La frontière est à $x=1$ et la marge vaut $3$. La stationnarité en $b$ donne $\lambda_1=\lambda_2$. Celle en $w$ donne $w=2\lambda_1+4\lambda_2$. On obtient $\lambda_1=\lambda_2=\tfrac1{18}$. Les deux points sont sur les bords.

### Exercice 5 — Calculer un noyau

Avec $\phi(x)=(x_1,x_2,x_1x_2)^\top$, calcule $K((1,1),(1,-1))$. Puis donne le signe du score du modèle de la section 4 pour $(2,-3)$.

> [!success]- Correction
> Les vecteurs transformés sont $(1,1,1)^\top$ et $(1,-1,-1)^\top$. Leur produit scalaire vaut $1-1-1=-1$. Le modèle $y(x)=x_1x_2$ donne $-6$, donc la classe prédite est $-1$.

**Revenir au cours** → [[CH5-SVM-et-dualite-lagrangienne]] · [[Archives photographiques - SVM]]
