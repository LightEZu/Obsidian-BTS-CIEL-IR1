---
titre: Nombre dérivé et tangente
matière: Mathématiques
formation: BTS CIEL IR
tags:
  - maths
  - analyse
  - dérivation
  - BTS-CIEL
statut: à relire
---

# Nombre dérivé et tangente

> [!warning] Source
> Fiche reconstituée à partir de la **fiche d'exercices** (pas du cours du prof). Les notions et méthodes sont celles mobilisées par les exos. À comparer avec ton cours si tu le retrouves.

**Plan** : [[#1. Coefficient directeur d'une droite]] · [[#2. Tangente à une courbe]] · [[#3. Nombre dérivé]] · [[#4. Calculer un nombre dérivé avec la définition]] · [[#5. Équation de la tangente]] · [[#6. Méthodes types]]

---

## 1. Coefficient directeur d'une droite

> [!abstract] Définition
> Une droite $(d)$ non verticale a pour équation $y = mx + p$.
> - $m$ = **coefficient directeur** (la pente)
> - $p$ = **ordonnée à l'origine**

> [!note] Formule
> Pour deux points $A(x_A ; y_A)$ et $B(x_B ; y_B)$ de $(d)$ avec $x_A \neq x_B$ :
> $$m = \frac{y_B - y_A}{x_B - x_A}$$

### Lecture graphique
On part d'un point de la droite, on avance de **1 carreau vers la droite**, et on lit de combien on **monte (+) ou descend (−)** : c'est $m$.

| Droite | Coefficient directeur |
|---|---|
| Monte de gauche à droite | $m > 0$ |
| Descend de gauche à droite | $m < 0$ |
| **Horizontale** | $m = 0$ |
| **Verticale** | pas de coefficient directeur (ce n'est pas la courbe d'une fonction) |

### Tracer une droite connaissant $m$ et un point
Exemple : $m = \frac{4}{3}$ passant par $D(2 ; 3)$.
1. Placer $D$.
2. Avancer de **3** vers la droite, monter de **4** → nouveau point.
3. Tracer la droite par les deux points.

> [!tip] Pente $-3$
> $m = -3 = \frac{-3}{1}$ : avancer de 1, **descendre** de 3.

> [!info] Équation d'une droite de pente $m$ passant par $A(x_A ; y_A)$
> $$y - y_A = m\,(x - x_A)$$

---

## 2. Tangente à une courbe

> [!abstract] Définition (intuitive)
> La **tangente** à la courbe $C_f$ au point $A$ est la droite qui « colle » à la courbe en $A$ : elle la touche en $A$ et a la même direction que la courbe en ce point.

### Tracer une tangente
- Se placer au point voulu.
- Tracer la droite qui épouse la courbe en ce point, sans la « traverser » localement.
- On l'utilise ensuite pour **lire sa pente** → c'est le nombre dérivé (voir section suivante).

> [!example] Cas particuliers
> - Sommet d'une « bosse » (maximum) ou creux (minimum) : la tangente est **horizontale**.
> - Courbe qui monte : tangente de pente positive. Courbe qui descend : pente négative.

---

## 3. Nombre dérivé

### Interprétation géométrique

> [!abstract] Définition
> Le **nombre dérivé** de $f$ en $a$, noté $f'(a)$, est le **coefficient directeur de la tangente** à $C_f$ au point d'abscisse $a$.

Sur un graphique avec le point $A(a ; f(a))$ :
- $f(a)$ = **ordonnée** du point $A$ de la courbe
- $f'(a)$ = **pente** de la tangente en $A$

> [!tip] Réflexe pour les exos de lecture graphique
> Pour trouver $f'(a)$ : repérer la tangente en $x = a$, prendre deux points de cette tangente, calculer $\frac{\Delta y}{\Delta x}$.
> - tangente horizontale → $f'(a) = 0$
> - tangente qui descend → $f'(a) < 0$

### Remplir un tableau $a$ / $f'(a)$ / $f(a)$
| $a$ | … | … |
|---|---|---|
| $f'(a)$ | pente de la tangente en $a$ | |
| $f(a)$ | ordonnée du point de la courbe | |

### Tracer une courbe à partir de données
Exemple : $f(-1)=2,\ f'(-1)=1,\ f(2)=4,\ f'(2)=0,\ f(5)=-2,\ f'(5)=-\frac{4}{3}$.

Méthode :
1. Placer les points $(-1 ; 2)$, $(2 ; 4)$, $(5 ; -2)$.
2. En chaque point, tracer la **tangente** $T_a$ de pente $f'(a)$ (ici : $T_{-1}$ de pente 1, $T_2$ horizontale, $T_5$ de pente $-\frac43$).
3. Tracer une courbe **lisse** passant par les points et tangente aux droites tracées.

### Du taux d'accroissement à la tangente

Soit $A(a ; f(a))$ et $M(x ; f(x))$ un point de $C_f$, avec $x \neq a$.

> [!note] Coefficient directeur de la sécante $(AM)$ = taux d'accroissement
> $$\frac{f(x) - f(a)}{x - a}$$

Quand $x$ se rapproche de $a$ ($x \to a$) :
- le point $M$ se rapproche de $A$
- la droite $(AM)$ (sécante) **se rapproche de la tangente** en $A$
- son coefficient directeur **se rapproche de $f'(a)$**

> [!abstract] Définition du nombre dérivé
> $$f'(a) = \lim_{x \to a} \frac{f(x) - f(a)}{x - a}$$
> Forme équivalente avec $h = x - a$ :
> $$f'(a) = \lim_{h \to 0} \frac{f(a+h) - f(a)}{h}$$

---

## 4. Calculer un nombre dérivé avec la définition

### Méthode
1. Écrire le taux d'accroissement $\dfrac{f(x) - f(a)}{x - a}$.
2. **Simplifier** (factoriser le numérateur pour faire apparaître $x - a$ et le simplifier).
3. Faire tendre $x$ vers $a$.

### Exemple : $f(x) = x^2$

$$\frac{x^2 - a^2}{x - a} = \frac{(x-a)(x+a)}{x-a} = x + a \xrightarrow[x \to a]{} 2a$$

Donc $f'(a) = 2a$ :

| $a$ | $2$ | $0$ | $-1$ | $-2$ |
|---|---|---|---|---|
| $f'(a)$ | $4$ | $0$ | $-2$ | $-4$ |

### Exemple : $f(x) = x^3$

> [!note] Identité à connaître (à savoir démontrer)
> $$a^3 - b^3 = (a-b)(a^2 + ab + b^2)$$
> *Preuve : développer le membre de droite, les termes $a^2b$ et $ab^2$ se simplifient.*

$$\frac{x^3 - a^3}{x - a} = \frac{(x-a)(x^2 + ax + a^2)}{x-a} = x^2 + ax + a^2 \xrightarrow[x \to a]{} 3a^2$$

Donc $f'(a) = 3a^2$ :

| $a$ | $1$ | $2$ | $0$ | $-1$ | $-2$ |
|---|---|---|---|---|---|
| $f'(a)$ | $3$ | $12$ | $0$ | $3$ | $12$ |

> [!tip] Astuce
> Les deux exemples suivent le même schéma : $x^n - a^n$ se factorise par $(x-a)$, ce qui permet de simplifier.

---

## 5. Équation de la tangente

> [!note] Formule
> La tangente $T_a$ à $C_f$ au point d'abscisse $a$ a pour équation :
> $$\boxed{y = f'(a)\,(x - a) + f(a)}$$
> (c'est la droite de pente $f'(a)$ passant par $A(a ; f(a))$)

### Méthode
1. Calculer $f(a)$.
2. Calculer $f'(a)$.
3. Remplacer dans la formule, puis développer.

### Exemple : $f(x) = x^2$

| Tangente | $f(a)$ | $f'(a)$ | Équation |
|---|---|---|---|
| $T_{-2}$ | $4$ | $-4$ | $y = -4(x+2) + 4 = -4x - 4$ |
| $T_0$ | $0$ | $0$ | $y = 0$ |
| $T_1$ | $1$ | $2$ | $y = 2(x-1) + 1 = 2x - 1$ |

Même méthode pour $f(x) = x^3$ avec $f'(a) = 3a^2$ (ex : en $a=1$, $f(1)=1$, $f'(1)=3$ → $y = 3x - 2$).

---

## 6. Méthodes types

> [!check] Checklist pour les exos
> - **Pente d'une droite** : $\dfrac{y_B - y_A}{x_B - x_A}$, ou lecture « avancer de 1, monter de $m$ ».
> - **Tracer une droite** : point + pente.
> - **Tracer une tangente** : droite qui épouse la courbe au point donné.
> - **Lire $f'(a)$** : pente de la tangente en $a$.
> - **Lire $f(a)$** : ordonnée du point de la courbe d'abscisse $a$.
> - **Calculer $f'(a)$ par la définition** : taux d'accroissement → factoriser → simplifier → $x \to a$.
> - **Équation de tangente** : $y = f'(a)(x-a) + f(a)$.
> - **Sens géométrique de $g(b)$ et $g'(b)$** : $g(b)$ = ordonnée du point $B$ d'abscisse $b$ ; $g'(b)$ = coefficient directeur de la tangente en $B$.
> - **Que devient $(AM)$ quand $x \to a$ ?** Elle devient la tangente en $A$, et son coefficient directeur tend vers $f'(a)$.

## Vocabulaire

- **Sécante** : droite passant par deux points de la courbe
- **Tangente** : droite qui touche la courbe en un point avec la même direction
- **Taux d'accroissement** : coefficient directeur d'une sécante
- **Nombre dérivé** : limite du taux d'accroissement = pente de la tangente

## Liens

- [[Fonctions dérivées]]
- [[Variations d'une fonction]]
- [[Limites]]
