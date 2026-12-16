---
tags:
  - Maths
  - Cours
  - BTS
Date: 08/12/2026 12:57
Source: Lycée Diderot - Paul Léo
---
# 1) Un calcul préalable
## Exemple 1.1
Combien y a t il d'entier en 1999 et 2026 (1999 et 2026)
$$
\begin{align}
\text{1, 2... 1988, 1999 ...2025, 2026} \\
2026 - 1998 = 28
\end{align}
$$
## Exemple 1.2
$p$ et $n$ sont deux entiers tels que $p \leq n$
Combien y a t il d'entiers entre $p$ et $n$ ? ($p$ et $n$ inclus)

$$
n-(p-1) = n-p+1
$$
## Exemple 1.3
a) Combien y a t il d'entiers entre 2016 et 2026 ? (2016 et 2026 inclus)
$2016-2026+1=11$
b) Quelle est la distance entre 2016 et 2026 ?
$2026-2016=10$ 
## Exemple 1.4
$p$ et $n$ sont deux entiers tels que $p \leq n$ 
a) Combien y a t il d'entiers entre $p$ et $n$ ? ($p\text{ et }n$ inclus)


A COMPLETER


# 2) Définition d'une suite 
## Exemple 2.1
On réalise une expérience de chimie : une réaction qui dégage de la chaleur.

On relève toutes les minutes, la température en degré Celsius, dans l'éprouvette où elle se déroule.

$25,5$ $27$ $30,2$ $35,6$ $40,8\dots$ 

a) Comment nomme t on en mathématiques, la liste de nombre ci dessus ?
Une suite numérique
b) Comment nomme t on en mathématiques, les nombres de cette suite ?
Les termes 
c) Quel est le 1er terme de la suite ?
Combien de terme sont donnés ?
$25,5$. Il y a 5 termes
d) Lister les termes :
Terme 1 : $25,5$
Terme 2 : $27$ 
Terme 3 : $30.2$
Terme 4 : $35,6$
Terme 5 : $40,8$
e) Compléter :

$$
\begin{align}
t_{1}=25,5 \\
t_{2} = 27 \\
t_{3} = 30,2 \\
t_{4} = 35,6 \\
t_{5} = 40,8
\end{align}
$$
d) Donner le rang du terme $35,6$.
Le rang du terme $35,6$ est $4$
g)
```tikz
\begin{document}
\begin{tikzpicture}[x=0.75cm]
\draw[->, thick] (24,0) -- (43,0);
\foreach \x in {25,...,42}
  \draw (\x,0.08) -- (\x,-0.08);
\foreach \x in {25,30,35,40}
  \draw[thick] (\x,0.15) -- (\x,-0.15) node[below] {$\x$};
\fill[red] (25.5,0) circle (2.5pt) node[above] {$25{,}5$};
\fill[red] (27,0) circle (2.5pt) node[above] {$27$};
\fill[red] (30.2,0) circle (2.5pt) node[above] {$30{,}2$};
\fill[red] (35.6,0) circle (2.5pt) node[above] {$35{,}6$};
\fill[red] (40.8,0) circle (2.5pt) node[above] {$40{,}8$};
\end{tikzpicture}
\end{document}
```
h) 
```tikz
\begin{document}
\begin{tikzpicture}[x=1.3cm, y=0.4cm]
\draw[->, thick] (0,24) -- (6,24) node[right] {$n$};
\draw[->, thick] (0,24) -- (0,43) node[above] {$u_n$};
\foreach \x in {1,...,5}
  \draw (\x,24.2) -- (\x,23.8) node[below] {$\x$};
\foreach \y in {25,30,35,40}
  \draw (0.07,\y) -- (-0.07,\y) node[left] {$\y$};
\draw[dashed, gray] (1,24) -- (1,25.5) -- (0,25.5);
\draw[dashed, gray] (2,24) -- (2,27) -- (0,27);
\draw[dashed, gray] (3,24) -- (3,30.2) -- (0,30.2);
\draw[dashed, gray] (4,24) -- (4,35.6) -- (0,35.6);
\draw[dashed, gray] (5,24) -- (5,40.8) -- (0,40.8);
\fill[red] (1,25.5) circle (2.5pt) node[above] {$25{,}5$};
\fill[red] (2,27) circle (2.5pt) node[above] {$27$};
\fill[red] (3,30.2) circle (2.5pt) node[above] {$30{,}2$};
\fill[red] (4,35.6) circle (2.5pt) node[above] {$35{,}6$};
\fill[red] (5,40.8) circle (2.5pt) node[above] {$40{,}8$};
\end{tikzpicture}
\end{document}
```
## Exemple 2.2
On considère une suite $(u_{n})_{n\geq_{0}}$
Donner, dans chacun des cas ci dessous, le nom du terme qui précède et le nom du terme qui suit les termes suivants :
$$
\def\arraystretch{2}
\begin{array}{|c|c|c|}
\hline
\text{Terme précédent} & \text{Terme considéré} & \text{Terme suivant} \\
\hline
u_{o} & u_1 & u_{2}\\
\hline
0 & u_0 & u_{1} \\
\hline
u_{2025} & u_{2026} & u_{2027}\\
\hline
u_{n-1} & u_n & u_{n+1}\\
\hline
u_{n} & u_{n+1} & u_{n+2}\\
\hline
u_{n-2} & u_{n-1} & u_{n}\\
\hline
u_{p-1} & u_p & u_{p+1}\\
\hline
u_{2n-1} & u_{2n} & u_{2n+1}\\
\hline
\end{array}
$$
Attentin $u_{n+1} \neq u_{n}+1$ 

## Exemple 2.3

```tikz
\begin{document}
\begin{tikzpicture}[x=1.3cm, y=0.8cm]
\draw[gray!40] (0,-3) grid (8,8);
\draw[thick] (0,0) -- (8,0);
\draw[thick] (0,-3) -- (0,8);
\foreach \x in {0,...,8}
  \node[below right] at (\x,0) {$\x$};
\foreach \y in {-3,...,8}
  \node[left] at (0,\y) {$\y$};
\fill[blue] (0,-2) circle (3pt);
\fill[blue] (1,1.5) circle (3pt);
\fill[blue] (2,3.2) circle (3pt);
\fill[blue] (3,4.6) circle (3pt);
\fill[blue] (4,5) circle (3pt);
\fill[blue] (5,4.2) circle (3pt);
\fill[blue] (6,7) circle (3pt);
\end{tikzpicture}
\end{document}
```
a) Combien de termes sont représentés ?
7 termes sont représentés
b) En donner une valeur approchée
$$
\begin{align}
u_{0} = -2 \\
u_{1} \approx 1,5 \\
u_{2} \approx 3,2 \\
u_{3} \approx 4,5 \\
u_{4} = 5 \\
u_{5} \approx 4,2 \\
u_{6} = 7
\end{align}
$$
c) Montrer que la suite n'est pas croissante.
On dit qu'une suite $u$ est croissante si chaque terme est plus grand que le précédent.
# Suite arithméthiques
## Exemple 3.1
Voici les $4$ premiers termes d'une suite $(u_{n})_{n\geq_{0}}$ 
$1,8$ ; $2,4$ ; $3$ ; $3,6$ 
a) Comment passe t on d'un terme à un autre ?
On ajoute $0,6$.
b) Exprimer $u_{n+1}$ en fonction de $u_{n}$ 
$u_{n+1}=u_{n}+0,6$ 
c) Déterminer les $10$ premiers termes
$$
\begin{aligned}
u_{0} &= 1{,}8 \\
u_{1} &= 2{,}4 \\
u_{2} &= 3 \\
u_{3} &= 3{,}6 \\
u_{4} &= 4{,}2 \\
u_{5} &= 4{,}8 \\
u_{6} &= 5{,}4 \\
u_{7} &= 6 \\
u_{8} &= 6{,}6 \\
u_{9} &= 7{,}2
\end{aligned}
$$

d) Déterminer le $2026^{ème}$ terme.
$u_{2025} = u_{0} + 2025\times{0},6$ 
e) Justifier que la suite est croissante.
La suite est toujours croissante car $u_{n+1}>u_{n}$ 

## Définition
On dit qu'une suite $(u_{n})_{n\geq_{0}}$ est arithmétique si il existe un réel $r$ appelé raison tel que $\forall$ $n$ $\in$ $\mathbb N$ $u_{n+1} = u_{n}+r$ 

## Exemple 3.2
a) Que peut on dire de la suite de l'exemple 3.1 ? 
Elle est arithmétique de raison $0,6$
b) Voici les 5 premiers termes d'une suite $(v_{n})_{n\geq_{0}}$.
$7,1$ $9,1$ $11,1$ $13,1$ $16,1$
La suite $(v_{n})_{n\geq_{0}}$ est elle arithmétique ? 
Non elle ne l'est pas.
c) Soit la suite $(w_{n})_{n\geq_{0}}$ par $w_{n}=n^{2}$ 
La suite est elle arithmétique ?
Non elle ne l'est pas.
## Formule fondamentale
$$
\begin{align}
&\forall n,\text{ } p\text{ dans } \mathbb {N} \\
&u_{n} = u_{p}+(n-p) r \\ \\
&r= \frac{u_{n}-u_{p}}{n-p}
\end{align}
$$
Pour toute suite arithmétique.

## Exemple 3.3
a) La suite $(u_{n})n\geq_{0}$ est arithmétique de raison $-5$. On sait de plus que $u_{1940}=52$ 
Déterminer $u_{2016}$ et $u_{1664}$ 

$$
\begin{align}
&u_{2016}=u_{1940}+(n-p)r \\
&u_{2016} = 52+(1940-2016)(-5) \\
&u_{2016} = 52+76(-5) \\
&u_{2016} = 52+(-380) \\
&u_{2016} = -328
\end{align}
$$

$$
\begin{align}
&u_{1664} = u_{1940} + (n+p)r \\
&u_{1664} = 52 + (1664-1940) (-5) \\
&u_{1664} = 52+(-276)(-5) \\
&u_{1664} = 52 + 1380 \\
&u_{1664} = 1432
\end{align}
$$


b) La suite $(v_{n})_{n\geq_{0}}$ est arithmétique. On sait que $u_{1515}=35,5$ et que $u_{1000} = -16$ 
Déterminer la raison.
$$
\begin{align}
&r = \frac{u_{n}-u_{p}}{n-p} \\
&r= \frac{35.5+16}{1515-1000} \\
&r= \frac{51,5}{515} \\
&r= 0.1
\end{align}
$$
#### Finir a la maison

## Exemple 3.4

La suite $(u_{n})_{n\geq_{0}}$ est arithmétique de raison 2 et de premier terme 1
	a)Exprimer $u_{n}$ en fonction de $n$ 
	b) Représenter la suite $(u_{n})n\geq_{0}$ 

$$
\begin{align} \\
&\text{Réponse a)} \\
&u_n = u_0 + (n - 0)\,r = 1 + 2n \\
&\boxed{u_n = 2n + 1}
\end{align}
$$
## Exemple 3.5
La suite $(v_{n})_{n\geq_{0}}$ est arithmétique de raison $-2$ et de $30^{ème}$ terme $-250$
Exprimer $v_{n}$ en fonction de $n$ 

$$\begin{align}
v_n &= v_{29} + (n - 29)\,r \\
&= -250 + (n - 29)\times(-2) \\
&= -250 - 2n + 58 \\
&= -2n - 192
\end{align}
$$
### Remarque
Dans une suite arithmétique le terme est une fonction affine du rang.
$$
\begin{align}
&u_{n} = u_{0} +(n-0) \times r \\
&u_{n} = u_{0} + n\times r \\
&u_{n} = r\times n+u_{0} \\
\end{align}
$$

## Exemple 3.6
La suite $(w_{n})_{n\geq_{0}}$ est arithmétique de raison $0$ et de premier terme $2017$
Exprimer $w_{n}$ en fonction de $n$ 
$$
\begin{align}
&w_n = w_0 + (n - 0)\,r = 2017 + n \times 0 \\
&\boxed{w_n = 2017}
\end{align}
$$
## Exemple 3.10
a) Calculer 1+2+3+4+...+99+100
b) Calculer 1+2+3+4+...+999+1000
c) Calculer 1+2+3+4+...+2024+2025
### Propriétés
$$
1+2+\dots+n = \frac{n\times (n+1)}{2}
$$
## Exemple 3.11
### Propriétés
Considérons une suite arithmétique $(u_{n})_{n\geq_{0}}$ 

$$
u_{p}+u_{p+1}+\dots+u_{n} = (n - p + 1)\frac{u_{p}+u_{n}}{2}
$$