# Théorème de Fourier

> [!quote] Introduction
> Tout signal périodique est une somme de sinusoïdes : une **composante continue** (la valeur moyenne), une **fondamentale** à la fréquence $f_0 = \dfrac{1}{T_0}$ et des **harmoniques** aux fréquences $n \cdot f_0$.

## Équation

$$\boxed{S(t) = a_0 + \sum_{n=1}^{\infty} \Big( a_n \cos(n\,\omega_0\,t) + b_n \sin(n\,\omega_0\,t) \Big)}$$

| Terme | Signification |
|---|---|
| $S(t)$ | signal périodique de période $T_0$ |
| $a_0$ | composante continue (valeur moyenne), notée $V_0$ sur le spectre |
| $\sum_{n=1}^{\infty}$ | addition des harmoniques depuis la fondamentale |
| $n$ | rang : $1, 2, 3, \dots$ |

## Rang $n$

- $n = 1$ : **fondamentale**
- $n \geq 2$ : **harmoniques**

## Pulsation

$$\omega_0 = 2\pi f_0 = \frac{2\pi}{T_0} \qquad (\text{rad}\cdot\text{s}^{-1})$$

> [!note] Remarque
> La pulsation $\omega_0$ est la même chose que la fréquence $f_0$, mais exprimée en $\text{rad}\cdot\text{s}^{-1}$.

Le terme $n\,\omega_0\,t$ est un **angle en radians** qui avance $n$ fois plus vite que celui de la fondamentale, pour l'harmonique de rang $n$.

## Cercle trigonométrique et période

$$2\pi = 1\ \text{tour} = T$$

Exemple du schéma : 3 périodes $T$ en 1 seconde, donc

$$f = \frac{1}{T} = 3\ \text{Hz}$$

## Spectre

Le spectre représente l'**amplitude** en fonction de la fréquence $f$. Chaque raie correspond à un terme de la somme :

| Couleur | Composante | Fréquence |
|---|---|---|
| 🔴 Rouge | composante continue $V_0$ | $0$ |
| 🔵 Bleu | fondamentale | $f_0$ |
| 🟢 Vert | harmoniques | $n \cdot f_0$, avec $n \geq 2$ |

- **Vue 3D** : le signal temporel est la somme des sinusoïdes de chaque raie.
- **Vue 2D** : on ne garde que les raies d'amplitude ; l'amplitude des harmoniques **décroît** quand la fréquence augmente.