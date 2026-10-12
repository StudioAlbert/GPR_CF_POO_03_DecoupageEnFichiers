# Découpage en fichiers — companion GPR-CF-POO-03

Une étape par point du cours, une target par étape.

| Étape | Ce qu'elle montre |
|---|---|
| `01_forward_declaration` | deux classes qui se connaissent mutuellement : l'inclusion circulaire, et la déclaration anticipée qui la coupe. |

## Compiler et lancer

```powershell
cmake -S . -B build
cmake --build build
```

Puis `build/01_forward_declaration/01_forward_declaration.exe`.

## Voir le problème, puis la sortie

`include/arme.h` porte les deux versions, l'une commentée :

```cpp
// Probleme : inclusion circulaire -- decommenter pour voir l'erreur.
// #include "joueur.h"

// Solution : une declaration anticipee suffit, Arme ne stocke qu'un pointeur.
class Joueur;
```

Commenter l'annonce **et** décommenter le `#include` — les deux, sinon l'annonce
suffit encore et le projet compile. Recompiler, puis **lire l'erreur** :

```text
arme.h(18): error C2143: erreur de syntaxe: absence de ';' avant '*'
```

`joueur.h` a besoin d'`arme.h`, puisqu'il garde une `Arme` par valeur et qu'il
lui faut sa taille. `arme.h`, de son côté, inclut `joueur.h`. Qui que ce soit qui
arrive le premier, la garde de l'autre casse la boucle — et celui qui est lu en
second n'a jamais vu la déclaration dont il a besoin.

L'annonce `class Joueur;` suffit parce qu'`Arme` ne garde qu'un **pointeur** : sa
taille est connue sans connaître le type. Elle ne suffirait ni pour un attribut
par valeur, ni pour appeler une méthode de `Joueur` — l'essayer et lire ce que
dit le compilateur fait partie de l'exercice.

## Conventions

En-têtes `.h` dans `include/`, implémentations `.cc` dans `src/` : voir
`01 courses/companion projects/CLAUDE.md` et la skill `programmation-cpp`.
