---
title: TP02 - Explication de genemdp.cpp
tags:
  - BTS-CIEL
  - cpp
  - linux
  - TP
---

# Génération aléatoire de mot de passe 2

> [!abstract] Objectif
> Demander un alphabet et un nombre de caractères, vérifier ces saisies, puis générer un mot de passe **aléatoire**. Dans le TP précédent, le mot de passe généré n'était pas aléatoire.

## Code complet

```cpp
#include <iostream>
#include <string>
#include <cstdlib>   // rand() et srand()
#include <ctime>     // time()
using namespace std;
 
int main()
{
    // Declaration des variables
    string alphabet;
    int nbCaracteres;
    string motDePasse;
 
    // Initialisation du point de depart (graine) du generateur aleatoire.
    // A faire UNE SEULE FOIS, avant tout appel a rand()
    srand(time(NULL));
 
    // Message 1.1
    cout << "Entrez un alphabet: ";
    // getline lit toute la ligne, espaces compris (cin >> s'arreterait au premier espace)
    getline(cin, alphabet);
 
    // Un alphabet vide ou contenant un espace n'est pas viable
    if (alphabet.empty() || alphabet.find(' ') != string::npos)
    {
        // Message 3.4
        cout << "alphabet incorrect" << endl;
    }
    else
    {
        // Message 2.1
        cout << "Entrez un nombre de caractères pour le mot de passe: ";
        cin >> nbCaracteres;
 
        // Contrainte : entre 8 et 25 caracteres
        if (nbCaracteres >= 8 && nbCaracteres <= 25)
        {
            for (int i = 0; i < nbCaracteres; i++)
            {
                // rand() donne un grand nombre aleatoire,
                // le % le ramene a une position valide dans l'alphabet
                motDePasse += alphabet[rand() % alphabet.size()];
            }
            cout << motDePasse;
        }
        else
        {
            // Message 3.3
            cout << "nombre incorrect" << endl;
        }
    }
 
    return 0;
}
```

## Cahier des charges

| Règle | Traduction dans le code |
|---|---|
| Pas d'espace dans l'alphabet | `alphabet.find(' ') != string::npos` |
| Entre 8 et 25 caractères | `nbCaracteres >= 8 && nbCaracteres <= 25` |
| Résultat différent selon le lancement | `srand(time(NULL))` |

| N° | Message imposé |
|---|---|
| 1.1 | `Entrez un alphabet: ` |
| 2.1 | `Entrez un nombre de caractères pour le mot de passe: ` |
| 3.3 | `nombre incorrect` |
| 3.4 | `alphabet incorrect` |

> [!warning] Tests GitHub
> Les messages doivent être recopiés **au caractère près** (accents, espaces, ponctuation).

## Déroulement du programme

```mermaid
flowchart TD
    A([Début]) --> B["srand(time(NULL))"]
    B --> C[/Saisie de l'alphabet/]
    C --> D{Vide ou contient un espace ?}
    D -- oui --> E[/alphabet incorrect/]
    D -- non --> F[/Saisie du nombre/]
    F --> G{Entre 8 et 25 ?}
    G -- non --> H[/nombre incorrect/]
    G -- oui --> I[Boucle de génération]
    I --> J[/Affichage du mot de passe/]
    E --> K([Fin])
    H --> K
    J --> K
```

## Explication du code

### 1. Les bibliothèques

```cpp
#include <iostream>
#include <string>
#include <cstdlib>   // rand() et srand()
#include <ctime>     // time()
using namespace std;
```

| Élément | Rôle |
|---|---|
| `<iostream>` | Entrées et sorties : `cin`, `cout`, `endl` |
| `<string>` | Type `string` et fonction `getline` |
| `<cstdlib>` | `rand()` et `srand()` |
| `<ctime>` | `time()` |
| `using namespace std;` | Permet d'écrire `cout` au lieu de `std::cout` |

### 2. Les variables

```cpp
string alphabet;
int nbCaracteres;
string motDePasse;
```

- `alphabet` contient les caractères autorisés.
- `nbCaracteres` contient la longueur demandée.
- `motDePasse` est vide au départ et se remplit dans la boucle.

### 3. La graine aléatoire

```cpp
srand(time(NULL));
```

`rand()` est **pseudo-aléatoire** : avec la même graine (*seed*), elle produit toujours la même suite de nombres.

- `time(NULL)` renvoie l'heure actuelle, en secondes depuis le 1er janvier 1970 sous Linux.
- `srand()` utilise cette valeur comme point de départ.

> [!important]
> `srand()` s'appelle **une seule fois**, avant les appels à `rand()`. Placée dans la boucle, elle réinitialiserait la suite avec la même seconde et répéterait le même caractère.

### 4. La saisie de l'alphabet

```cpp
cout << "Entrez un alphabet: ";
getline(cin, alphabet);
```

`cin >> alphabet` s'arrête au premier espace : avec `abc def`, on ne récupérerait que `abc`, et l'erreur passerait inaperçue. `getline` lit **toute la ligne**, espaces compris.

### 5. La vérification de l'alphabet

```cpp
if (alphabet.empty() || alphabet.find(' ') != string::npos)
{
    cout << "alphabet incorrect" << endl;
}
```

- `alphabet.empty()` est vrai si rien n'a été saisi.
- `alphabet.find(' ')` renvoie la position du premier espace.
- `string::npos` est la valeur renvoyée quand **rien n'est trouvé**.
- `||` signifie **OU** : une seule condition vraie suffit.

> [!note] Pourquoi tester `empty()` ?
> Avec un alphabet vide, `alphabet.size()` vaut 0 et `rand() % 0` est une division par zéro.

### 6. La vérification du nombre

```cpp
cin >> nbCaracteres;

if (nbCaracteres >= 8 && nbCaracteres <= 25)
```

`&&` signifie **ET** : les deux conditions doivent être vraies. Les bornes 8 et 25 sont acceptées.

Si l'utilisateur tape du texte comme `huit`, la lecture échoue, `nbCaracteres` reçoit 0 et le programme affiche `nombre incorrect`.

### 7. La génération

```cpp
for (int i = 0; i < nbCaracteres; i++)
{
    motDePasse += alphabet[rand() % alphabet.size()];
}
cout << motDePasse;
```

La boucle fait un tour par caractère demandé :

1. `rand()` donne un entier entre 0 et `RAND_MAX`.
2. `% alphabet.size()` garde le reste de la division, donc une position entre 0 et `size() - 1`.
3. `alphabet[...]` lit le caractère à cette position.
4. `+=` l'ajoute à la fin du mot de passe.

> [!example] Avec l'alphabet `abc123` (taille 6)
> Si `rand()` renvoie 5432, alors `5432 % 6 = 2`. Le caractère à la position 2 est `c`, car on compte à partir de 0.

## Tests

Résultats obtenus en compilant le code avec `g++ -Wall -Wextra` (aucun avertissement).

| Alphabet | Nombre | Résultat obtenu |
|---|---|---|
| `abc123` | 12 | Mot de passe de 12 caractères |
| `abc def` | non demandé | `alphabet incorrect` |
| ligne vide | non demandé | `alphabet incorrect` |
| `abc` | 7 | `nombre incorrect` |
| `abc` | 8 | Mot de passe de 8 caractères |
| `abc` | 25 | Mot de passe de 25 caractères |
| `abc` | 26 | `nombre incorrect` |
| `abc` | `huit` | `nombre incorrect` |
| `abc` | `12abc` | ⚠️ Accepté comme 12 |
| `abc` | `8.5` | ⚠️ Accepté comme 8 |
| `abc`, tabulation, `def` | 10 | ⚠️ Accepté, la tabulation peut sortir dans le mot de passe |
| `é` | 8 | ❌ Caractères illisibles |
| `a` | 8 | `aaaaaaaa` |

## Limites du programme

> [!bug] Les accents
> En UTF-8, `é` occupe **2 octets**. `alphabet[...]` n'en prend qu'un à la fois, ce qui casse le caractère. Il faut utiliser un alphabet sans accents ni symboles comme `€`.

- `cin >>` lit le début d'une saisie comme `12abc` ou `8.5` et ignore le reste.
- Seul l'espace est refusé, pas la tabulation.
- Deux lancements dans la même seconde, avec les mêmes saisies, donnent le même mot de passe.
- `rand()` n'est pas adapté à de vrais mots de passe, car sa suite est prévisible. Elle convient pour ce TP.

## À retenir

| Notion | Résumé |
|---|---|
| `getline` | Lit une ligne entière |
| `find` / `npos` | Cherche un caractère / indique « non trouvé » |
| `if` / `else` | Choisit selon une condition |
| `for` | Répète un nombre connu de fois |
| `%` | Reste de la division |
| `srand` / `rand` | Initialise / tire un nombre pseudo-aléatoire |

## Avant de rendre

- [ ] Compléter la fiche de tests fournie (attendus manquants et tests à ajouter)
- [ ] Vérifier que les nouveaux fichiers n'écrasent pas ceux du TP précédent
- [ ] Faire valider les exercices par le professeur
- [ ] Faire un **commit** puis un **push** avec GitHub Desktop
- [ ] Vérifier la coche verte sur GitHub
