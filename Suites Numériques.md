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


