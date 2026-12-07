# Chapitre 5 — Machines à vecteurs de support (SVM)

> [!abstract] En une minute
> Un SVM apprend à classer des points. Quand les deux classes sont séparables, il cherche l’hyperplan qui laisse le plus de place autour de lui. La marge est la distance au point d’apprentissage le plus proche. Ce chapitre transforme cette idée géométrique en un problème quadratique avec contraintes, puis applique la dualité lagrangienne.

> [!info] Séance du 7 décembre 2026
> Le plan projeté situe les SVM au **chapitre 5**, après l’optimisation avec contraintes et la dualité lagrangienne. Les formules du tableau et des diapositives sont retranscrites ci-dessous. Les démonstrations et calculs ajoutés pour comprendre sont signalés au fil du cours.
>
> [[Nouvelle note qui suit le cours sur les avec contraintes|Cours précédent — Dualité et KKT]] · [[10-Comprendre-les-SVM|Explications et exercices corrigés]] · [[Archives photographiques - SVM|Les 34 photos]]

## Sommaire

- [[#1. Problème]]
- [[#2. Exemple]]
- [[#3. Notion d’hyperplan]]
- [[#4. Distance euclidienne à un hyperplan]]
- [[#5. Notion de marge]]
- [[#6. Problème d’optimisation non linéaire]]
- [[#7. Hessienne et convexité du primal]]
- [[#8. Modèle non linéaire en x]]
- [[#À retenir]]

## 1. Problème

On dispose d’un nuage de points appartenant à deux classes. Sur le support, le **rouge** représente la classe $+1$ et le **bleu** la classe $-1$. L’objectif est de classer automatiquement tout nouveau point.

Un point représente les caractéristiques numériques d’une entité, par exemple une image, un texte ou une mesure. Une classe représente la catégorie de cette entité. Les **données d’apprentissage** sont les couples $(x^i,t_i)$, pour $i=1,\ldots,N$, où $x^i\in\mathbb R^n$ est le $i$-ième vecteur et $t_i\in\{-1,+1\}$ son étiquette. Le tableau écrit parfois $t^i$ pour la même étiquette.

Le modèle renvoie un score $y(x)$. On prédit $+1$ si $y(x)>0$ et $-1$ si $y(x)<0$. Quand $y(x)=0$, le point est sur la frontière. Il faut une convention supplémentaire pour lui donner une étiquette.

Voir [[Archives photographiques - SVM#Plan et classification|les photos 1 à 4]].

## 2. Exemple

| Point du tableau | Coordonnées | Classe |
| --- | --- | ---: |
| $x^1$ | $(-2,2)$ | $-1$ |
| $x^2$ | $(-1,1)$ | $-1$ |
| $x^3$ | $(1,1)$ | $+1$ |
| $x^4$ | $(2,2)$ | $+1$ |

Sur le support, les droites $x_1=-\tfrac12$, $x_1=0$ et $x_1=\tfrac12$ séparent toutes les deux classes pour ces quatre points. Entre ces trois choix, $x_1=0$ laisse la plus grande distance au point le plus proche.

![[01-Semestre-1/05-Optimisation-non-lineaire/assets/SVM/separateurs-et-marges.png|720]]

[[01-Semestre-1/05-Optimisation-non-lineaire/assets/SVM/sources/20261207_103836079_iOS.jpg|Voir le graphique du support photographié]]. À gauche, les pointillés représentent les **séparateurs candidats** de la diapositive. À droite, ils représentent les **bords de la marge** du séparateur optimal.

> [!example] Nouveau point et choix de frontière
> Pour un nouveau point de première coordonnée $-0{,}3$, la droite $x_1=0$ prédit $-1$, alors que la droite $x_1=-\tfrac12$ prédit $+1$ si le côté droit correspond à $+1$. Les quatre exemples d’apprentissage seuls permettent plusieurs séparations. La marge donne un critère pour choisir entre elles.

## 3. Notion d’hyperplan

Pour une droite non verticale dans le plan, le tableau passe de $x_2=ax_1+b$ à $ax_1-x_2+b=0$. En posant $w_1=a$ et $w_2=-1$, on obtient la forme générale

$$
y(x)=w_1x_1+w_2x_2+b=w^\top x+b.
$$

Cette forme inclut aussi les droites verticales, comme $x_1=0$ avec $w=(1,0)^\top$ et $b=0$. En dimension $n$, pour $w\ne0$, la frontière est l’**hyperplan**

$$
H=\{x\in\mathbb R^n\mid w^\top x+b=0\}.
$$

En dimension 1, c’est un point. En dimension 2, c’est une droite. En dimension 3, c’est un plan. En dimension $n$, il est de dimension $n-1$. Si $u,v\in H$, alors $w^\top(u-v)=0$. Ainsi $w$ est **normal** à $H$. Modifier $b$ translate $H$ parallèlement à lui-même pour $w$ fixé.

Voir [[Archives photographiques - SVM#Droite de séparation et hyperplan|les photos 5 à 10]].

## 4. Distance euclidienne à un hyperplan

Pour $w\ne0$, la diapositive donne la distance de $x$ à $H$

$$
\boxed{d(x,H)=\frac{|y(x)|}{\|w\|}=\frac{|w^\top x+b|}{\|w\|}}.
$$

![[01-Semestre-1/05-Optimisation-non-lineaire/assets/SVM/projection-sur-hyperplan.png|580]]

### Démonstration du tableau

Soit $x'$ la projection orthogonale de $x$ sur $H$. Le vecteur $x-x'$ est parallèle à $w$. Il existe donc un réel $r$ tel que

$$
x-x'=r\,\frac{w}{\|w\|}.
$$

En multipliant par $w^\top$ et en utilisant $y(x')=0$, on obtient

$$
\begin{aligned}
w^\top(x-x')&=r\,\frac{w^\top w}{\|w\|}=r\|w\|,\\
w^\top(x-x')&=(w^\top x+b)-(w^\top x'+b)=y(x).
\end{aligned}
$$

Ainsi $r=y(x)/\|w\|$ mesure le déplacement **signé** le long de la normale unitaire. La distance est $\|x-x'\|=|r|$. La projection peut s’écrire $x'=x-\dfrac{w^\top x+b}{\|w\|^2}w$.

Voir [[Archives photographiques - SVM#Distance et projection orthogonale|les photos 11 à 15]].

## 5. Notion de marge

Pour une séparation correcte et stricte, le signe de $y(x^i)$ est celui de $t_i$. Le tableau traite les deux cas.

- Si $t_i=+1$, alors $y(x^i)>0$ et $t_i y(x^i)=y(x^i)=|y(x^i)|$.
- Si $t_i=-1$, alors $y(x^i)<0$ et $t_i y(x^i)=-y(x^i)=|y(x^i)|$.

Pour un point correctement classé, on peut donc écrire sa distance à l’hyperplan sous la forme $d_i=t_i(w^\top x^i+b)/\|w\|$. Plus généralement, ce quotient est une **distance signée par rapport à la classe**. Une valeur négative indique un point mal classé.

La marge $m(w,b)$ de la diapositive est la plus petite distance signée parmi les exemples d’apprentissage

$$
m(w,b)=\min_{1\le i\le N}\frac{t_i(w^\top x^i+b)}{\|w\|}.
$$

> [!tip] Comment lire le maximum du minimum
> Pour un séparateur donné, on repère d’abord le point le plus proche. On cherche ensuite le séparateur qui éloigne le plus ce point critique. Pour les quatre points du cours, une verticale $x_1=c$ avec $-1<c<1$ donne $m=1-|c|$. Les marges pour $c=-\tfrac12,0,\tfrac12$ valent donc respectivement $\tfrac12,1,\tfrac12$.

Voir [[Archives photographiques - SVM#Marge et choix du séparateur|les photos 16 à 21]].

## 6. Problème d’optimisation non linéaire

Dans le cas où les deux classes sont strictement séparables, on cherche

$$
\max_{w\ne0,b}\min_{1\le i\le N}\frac{t_i(w^\top x^i+b)}{\|w\|}.
$$

### Étape 1 — Introduire la variable auxiliaire

Au tableau, $\alpha$ désigne une borne commune aux scores signés. Les inégalités $\alpha\le t_i(w^\top x^i+b)$ pour tout $i$ sont équivalentes à $\alpha\le\min_i t_i(w^\top x^i+b)$. Pour $w,b$ fixés, maximiser $\alpha/\|w\|$ revient à prendre la plus grande valeur autorisée, soit ce minimum.

### Étape 2 — Normaliser

On considère un séparateur strict, donc on peut choisir $\alpha=\min_i t_i(w^\top x^i+b)>0$. En divisant par $\alpha$ et en posant $w'=w/\alpha$ et $b'=b/\alpha$, on obtient

$$
t_i(w'^\top x^i+b')\ge1\quad\text{pour tout }i,
\qquad \frac{\alpha}{\|w\|}=\frac1{\|w'\|}.
$$

Multiplier ou diviser **ensemble** $w$ et $b$ par un réel strictement positif conserve l’hyperplan, les prédictions et la marge géométrique. La normalisation fixe le plus petit score signé à $1$.

### Étape 3 — Écrire le problème primal

Maximiser $1/\|w'\|$ revient à minimiser $\frac12\|w'\|^2$. En retirant les primes pour alléger la notation, la proposition du support devient

$$
\boxed{\begin{aligned}
\min_{w,b}\quad &\frac12\|w\|^2\\
\text{sous contraintes}\quad
&t_i(w^\top x^i+b)\ge1\qquad i=1,\ldots,N.
\end{aligned}}
$$

L’objectif veut un $\|w\|$ petit. Les contraintes imposent à tous les points de rester du bon côté avec un score signé d’au moins $1$. Au tableau, un exemple de contrainte pour un point positif de coordonnées $(2,1{,}5)$ donne $1\le 2w_1+1{,}5w_2+b$. Il illustre la forme affine d’une contrainte.

À l’optimum, au moins une contrainte atteint $1$. Sinon, on peut réduire $w$ et $b$ ensemble et améliorer l’objectif. La distance de la frontière $y=0$ à l’un des bords $y=\pm1$ vaut $1/\|w\|$. La largeur totale de la bande entre les deux bords est $2/\|w\|$.

Voir [[Archives photographiques - SVM#Reformulation et problème primal|les photos 22 à 29]].

## 7. Hessienne et convexité du primal

Le tableau développe la fonction objectif $\frac12\|w\|^2=\frac12(w_1^2+\cdots+w_n^2)$. En dérivant par rapport à $w_i$, on obtient $w_i$. Une seconde dérivée par rapport au même poids vaut $1$. Une dérivée croisée vaut $0$, car $w_i$ ne dépend d’aucun autre poids.

$$
\nabla_w f=w,\qquad \nabla^2_{ww}f=I_n.
$$

> [!important] Où placer le zéro si on ajoute $b$ à la matrice
> L’identité écrite au tableau est la Hessienne **par rapport aux poids $w$**. Si les variables sont $(w_1,\ldots,w_n,b)$, on ajoute une ligne et une colonne nulles car l’objectif ne dépend pas de $b$.
>
> Pour deux poids, $\nabla^2_{(w,b)}f=\operatorname{diag}(1,1,0)$. Elle est semi-définie positive, donc l’objectif est convexe en $(w,b)$. Il est strictement convexe en $w$.

Les contraintes $g_i(w,b)=1-t_i(w^\top x^i+b)\le0$ sont affines. Leur intersection est convexe. Le primal est donc un programme quadratique convexe. Cette forme fait le lien avec [[09-Comprendre-les-contraintes-et-KKT|les contraintes actives et KKT]].

Voir [[Archives photographiques - SVM#Convexité et limite du modèle linéaire|les photos 30 à 32]].

## 8. Modèle non linéaire en x

Le tableau compare des nuages séparables par un hyperplan à d’autres pour lesquels aucune droite ne sépare les classes dans le plan initial. On cherche alors une transformation $\phi:\mathbb R^n\to\mathbb R^m$, avec $m\ge n$ dans le support. Les vecteurs d’apprentissage deviennent $\phi(x^i)$ et le modèle s’écrit

$$
y(x)=w^\top\phi(x)+b.
$$

La frontière est un hyperplan dans l’espace des caractéristiques transformées. Elle peut être courbe dans l’espace initial. En cas de chevauchement persistant des classes, le primal à marge dure reste irréalisable.

### Forme duale donnée sur la dernière diapositive

$$
\boxed{\begin{aligned}
\max_{\lambda\in\mathbb R^N}\quad
 &\sum_{i=1}^N\lambda_i
 -\frac12\sum_{i=1}^N\sum_{j=1}^N
 \lambda_i\lambda_jt_it_j\,\phi(x^j)^\top\phi(x^i)\\
\text{sous contraintes}\quad
 &\sum_{i=1}^N\lambda_i t_i=0,\qquad \lambda_i\ge0\quad\text{pour tout }i.
\end{aligned}}
$$

Ici $\lambda_i$ est le multiplicateur de Lagrange de la $i$-ième contrainte. Il y a **un multiplicateur par point**. Le cas linéaire s’obtient avec $\phi(x)=x$. Voir [[Archives photographiques - SVM#Changement de représentation et dual|les photos 33 et 34]].

### Complément de calcul — D’où vient le dual

Pour raccourcir les formules, pose $z_i=\phi(x^i)$. Le lagrangien s’écrit

$$
L(w,b,\lambda)=\frac12\|w\|^2+\sum_i\lambda_i\bigl(1-t_i(w^\top z_i+b)\bigr).
$$

1. **Dériver par rapport à $b$.** On trouve $\partial L/\partial b=-\sum_i\lambda_i t_i$. Si cette somme est non nulle, l’infimum en $b$ vaut $-\infty$. La condition du dual est donc $\sum_i\lambda_i t_i=0$.
2. **Dériver par rapport à $w$.** On trouve $\nabla_w L=w-\sum_i\lambda_i t_i z_i$. Le minimum en $w$ est atteint pour $w=\sum_i\lambda_i t_i z_i$.
3. **Remplacer $w$.** Les termes en $b$ disparaissent. Les termes en $w$ donnent $\frac12\|w\|^2-w^\top w=-\frac12\|w\|^2$. En développant le carré de la norme, on retrouve la double somme du support.

Pour des données strictement séparables dans l’espace transformé, on peut augmenter l’échelle de $(w,b)$ jusqu’à satisfaire strictement toutes les inégalités du primal. La condition de Slater s’applique à ce problème convexe. Primal et dual ont alors la même valeur optimale.

### Complément de lecture — Vecteurs de support et noyau

La complémentarité de KKT impose

$$
\lambda_i\bigl[1-t_i y(x^i)\bigr]=0.
$$

Si $\lambda_i>0$, le point est sur un bord de marge et contribue à $w$. Un point strictement au-delà de son bord de marge a $\lambda_i=0$. En cas de contraintes redondantes, un point situé sur le bord peut aussi avoir un multiplicateur nul.

Avec un noyau $K(u,v)=\phi(u)^\top\phi(v)$, on peut calculer le score par

$$
y(x)=\sum_{i=1}^N\lambda_i t_i K(x^i,x)+b.
$$

Pour retrouver $b$, on peut prendre un indice $i$ avec $\lambda_i>0$ et utiliser $b=t_i-w^\top\phi(x^i)$. Seuls les points à multiplicateur non nul contribuent à la somme du score. [Référence complémentaire sur la marge, la dualité et les noyaux](https://cs229.stanford.edu/notes2022fall/main_notes.pdf#page=61).

## À retenir

| Question | Réponse |
| --- | --- |
| Que cherche-t-on ? | Une frontière où le point le plus proche est aussi loin que possible. |
| Pourquoi le seuil $1$ ? | On normalise un score strictement positif en changeant ensemble l’échelle de $w$ et $b$. |
| Que minimise le primal ? | $\frac12\|w\|^2$ sous $t_i y(x^i)\ge1$ pour chaque point. |
| Que représente $\lambda_i$ ? | Le multiplicateur de la contrainte du point $i$. Si $\lambda_i>0$, ce point est sur la marge. |
| Quand utiliser $\phi$ ? | Quand une autre représentation des caractéristiques peut faciliter la séparation. |

**Pour t’entraîner** → [[10-Comprendre-les-SVM|Refaire l’exemple avec les calculs, la Hessienne et les exercices]].
