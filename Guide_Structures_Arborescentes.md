# Guide complet — Structures Arborescentes
**Module : Algorithmique Avancée et Programmation — BDIA1 / S2**
*Basé sur les Séances 4&5, le TD n°2 (suite) et le TP n°2*

---

## Sommaire

0. [Vue d'ensemble : pourquoi ce chapitre ?](#0-vue-densemble)
1. [Vocabulaire des arbres](#1-vocabulaire-des-arbres)
2. [Arbres binaires et parcours (DFS / BFS)](#2-arbres-binaires-et-parcours)
3. [Arbres Binaires de Recherche (ABR)](#3-arbres-binaires-de-recherche-abr)
4. [Arbres AVL — le cœur du chapitre](#4-arbres-avl)
5. [B-arbres](#5-b-arbres)
6. [Résolution détaillée des exercices du TD (Ex 10, 11, 12)](#6-resolution-detaillee-des-exercices)
7. [Guide pour le TP Python](#7-guide-pour-le-tp-python)
8. [Mémo : astuces et pièges fréquents](#8-memo-astuces-et-pieges)
9. [Plan de révision en 3 jours](#9-plan-de-revision)

---

## 0. Vue d'ensemble

### Pourquoi étudier les arbres ?
Imagine que tu dois **chercher un mot dans un dictionnaire de 100 000 mots**.
- Avec une **liste non triée** → tu vérifies un à un → **O(n)** = jusqu'à 100 000 comparaisons.
- Avec un **arbre équilibré** → tu coupes en deux à chaque étape → **O(log n)** ≈ 17 comparaisons.

Donc le but de tout ce chapitre est **un seul** :

> **Comment organiser des données pour rechercher / insérer / supprimer le plus vite possible ?**

### La progression logique du chapitre
On part du plus simple et on rajoute des contraintes pour aller plus vite :

| Structure | Idée clé | Complexité (recherche) |
|---|---|---|
| **Arbre binaire** | Hiérarchie, max 2 fils par nœud | O(n) — pas d'ordre |
| **ABR** | + Règle d'ordre : gauche < nœud < droite | O(h) — h = hauteur |
| **AVL** | + Équilibrage automatique (\|FE\| ≤ 1) | **O(log n)** garanti |
| **B-arbre** | Plusieurs clés par nœud, toutes les feuilles au même niveau | O(log n) avec moins de niveaux |

**Astuce mentale :** chaque nouvelle structure résout une *limite* de la précédente. Retiens cette chaîne :
> Arbre binaire → trop libre → ABR → peut se déséquilibrer → AVL → trop strict pour le disque → B-arbre.

---

## 1. Vocabulaire des arbres

C'est le **B.A.-BA** : si tu maîtrises ce vocabulaire, tu comprends 50 % du chapitre.

### Schéma de référence
```
                1            ← Racine (Niveau 0)
              / | \
             2  3  4         ← Nœuds internes (Niveau 1)
            /| | |\
           5 6 7 8 9         ← Feuilles (Niveau 2)
```

### Définitions à mémoriser

| Terme | Définition | Exemple sur le schéma |
|---|---|---|
| **Racine** | Le tout premier nœud, sans parent | `1` |
| **Nœud interne** | A au moins un fils | `1, 2, 3, 4` |
| **Feuille (nœud externe)** | N'a aucun fils | `5, 6, 7, 8, 9` |
| **Parent / Fils** | Relation directe (haut/bas) | `1` est parent de `2` ; `2` est fils de `1` |
| **Frères** | Même parent | `2, 3, 4` sont frères |
| **Branche** | Chemin de la racine à une feuille | `1 → 2 → 5` |
| **Descendants de X** | Tous les nœuds sous X | Descendants de 2 : `5, 6` |
| **Ascendants de X** | Tous les nœuds entre X et la racine | Ascendants de 9 : `4, 1` |
| **Sous-arbre issu de X** | X et tous ses descendants | Sous-arbre de 3 : `3, 7` |

### Mesures d'un arbre

| Mesure | Définition | Sur le schéma |
|---|---|---|
| **Taille** | Nombre total de nœuds | 9 |
| **Degré d'un nœud** | Nombre de ses fils | degré(2) = 2 ; degré(4) = 2 |
| **Degré de l'arbre** | Degré maximal (parmi tous les nœuds) | 3 (le nœud `1` a 3 fils) |
| **Niveau (profondeur) d'un nœud** | Distance à la racine | niveau(racine) = 0 |
| **Hauteur** | Plus grand niveau | 2 |

> **Astuce visuelle :** la **hauteur** se compte avec les **arêtes**, pas les niveaux. Une racine seule a hauteur 0.

### Types d'arbres selon le degré max
- **Unaire** : ≤ 1 enfant (= une liste chaînée déguisée).
- **Binaire** : ≤ 2 enfants (le plus utilisé).
- **Ternaire / m-aire** : ≤ 3 / ≤ m enfants.

---

## 2. Arbres binaires et parcours

### 2.1 Définition
Un **arbre binaire** = chaque nœud a **au plus 2 fils** :
- un **fils gauche** (à gauche)
- un **fils droit** (à droite)

> ⚠️ **Piège classique** : `gauche` et `droite` sont **distincts** même s'il manque l'un. Un nœud avec uniquement un fils droit n'est PAS la même chose qu'un nœud avec uniquement un fils gauche.

### 2.2 Les 4 parcours fondamentaux

C'est LE point sur lequel on te piégera en examen. Apprends-les par cœur avec ce moyen mnémotechnique :

| Parcours | Ordre | Mnémotechnique |
|---|---|---|
| **Préfixe** (NLR) | Racine → Gauche → Droite | "**P**ère d'abord" (Pré = avant les fils) |
| **Infixe** (LNR) | Gauche → Racine → Droite | "**I**ntercalé" (la racine est au milieu) |
| **Postfixe** (LRN) | Gauche → Droite → Racine | "**P**ère en dernier" (Post = après les fils) |
| **En largeur** (BFS) | Niveau par niveau, gauche→droite | "Étage par étage" |

### 2.3 Exemple complet

```
        1
       / \
      2   3
     / \   \
    4   5   6
```

| Parcours | Résultat | Comment on le trouve |
|---|---|---|
| Préfixe | **1, 2, 4, 5, 3, 6** | Visite **1**, puis tout le sous-arbre gauche en préfixe (2,4,5), puis le droit (3,6) |
| Infixe | **4, 2, 5, 1, 3, 6** | Sous-arbre gauche en infixe (4,2,5), **1**, sous-arbre droit (3,6) |
| Postfixe | **4, 5, 2, 6, 3, 1** | Sous-arbre gauche (4,5,2), sous-arbre droit (6,3), **1** |
| En largeur | **1, 2, 3, 4, 5, 6** | Niveau 0 (1), Niveau 1 (2,3), Niveau 2 (4,5,6) |

### 2.4 Astuce pour ne jamais se tromper sur les parcours en profondeur

**Méthode de la "promenade autour de l'arbre"** :
- Trace une boucle qui longe l'arbre par la gauche.
- À chaque nœud, tu passes **3 fois** : avant la visite gauche, entre les deux visites, et après la visite droite.
  - **Préfixe** = je note quand je passe à GAUCHE du nœud (1ère fois)
  - **Infixe** = je note quand je passe au-DESSOUS du nœud (2ème fois)
  - **Postfixe** = je note quand je passe à DROITE du nœud (3ème fois)

### 2.5 Recherche dans un arbre binaire (DFS vs BFS)

- **DFS (Profondeur d'abord)** : on plonge à fond dans une branche, et on remonte si on ne trouve pas.
- **BFS (Largeur d'abord)** : on visite niveau par niveau.

**Quand l'un est plus rapide que l'autre ?**

```
       1
      / \
     2   3
    /|  /|
   4 5 6 7
```
- Cherche `4` → DFS gagne (1→2→4 = 3 étapes), BFS = 4 étapes.
- Cherche `3` → BFS gagne (1→2→3 = 3 étapes), DFS = 1→2→4→5→3 = 5 étapes.

> **Règle pratique :** si la cible est **profonde sur la première branche** → DFS. Si elle est **proche de la racine** → BFS.

### 2.6 Limites de l'arbre binaire
- **Pas d'ordre** entre les valeurs → il faut tout parcourir pour rechercher.
- D'où : on passe à l'**ABR**.

---

## 3. Arbres Binaires de Recherche (ABR)

### 3.1 La règle d'or
> Pour **chaque** nœud :
> - tout dans le **sous-arbre gauche** est **strictement inférieur** à la valeur du nœud
> - tout dans le **sous-arbre droit** est **strictement supérieur** à la valeur du nœud

⚠️ La règle vaut pour **tout** le sous-arbre, pas juste les fils directs !

### 3.2 Exemple : c'est un ABR ou pas ?

**Arbre A — ABR valide ✅**
```
        5
       / \
      2   9
     / \  /
    1   4 8     ← 8 est fils GAUCHE de 9 : on doit avoir 5 < 8 < 9 ✓
```
Vérification :
- 8 est dans le sous-arbre **droit** de 5 → on doit avoir 8 > 5 ✓
- 8 est dans le sous-arbre **gauche** de 9 → on doit avoir 8 < 9 ✓

**Arbre B — pas un ABR ❌ (piège classique)**
```
        5
       / \
      2   9
     / \   \
    1   4   8   ← 8 est fils DROIT de 9 : il faudrait 8 > 9, or 8 < 9 → INVALIDE
```

⚠️ **Erreur fréquente** : se contenter de vérifier la règle avec le parent direct (8 > 5 et 8 < 9 semblent "ok"). Mais la règle dit que dans le sous-arbre **droit** de 9, **toutes les valeurs doivent être > 9**.

> **La règle "transitive" :** pour chaque nœud, regarde **tous les ancêtres**. À chaque virage à GAUCHE depuis un ancêtre `A`, la valeur doit être < A ; à chaque virage à DROITE, > A. Le nœud doit respecter **toutes** ces inégalités.

**Arbre C — pas un ABR ❌**
```
        5
       / \
      2   9
     / \
    1   7         ← 7 est dans le sous-arbre gauche de 5, mais 7 > 5 → INVALIDE
```

> **Astuce détection rapide :** fais un **parcours infixe**. Si le résultat n'est **pas trié en ordre croissant**, ce n'est pas un ABR.

### 3.3 Recherche dans un ABR

```
algo rechercher(arbre, cle):
    si arbre est vide → non trouvé
    si cle == arbre.valeur → trouvé
    si cle < arbre.valeur → rechercher dans sous-arbre gauche
    si cle > arbre.valeur → rechercher dans sous-arbre droit
```

**Exemple :** chercher `2` dans
```
        5
       / \
      3   8
     /     \
    2       9
```
Chemin : `5 → 3 → 2` ✅ (2 < 5, donc gauche ; 2 < 3, donc gauche ; trouvé).

**Chercher `10`** : `5 → 8 → 9 → vide` → non trouvé.

### 3.4 Insertion dans un ABR
Même principe que la recherche, mais on s'arrête **à la première position vide** et on y place la nouvelle valeur.

**Exemple :** insérer `1` puis `6` dans :
```
        5
       / \
      3   8
     /     \
    2       9
```
- Insertion de `1` : 1 < 5 → gauche ; 1 < 3 → gauche ; 1 < 2 → gauche (vide) ✅
- Insertion de `6` : 6 > 5 → droite ; 6 < 8 → gauche (vide) ✅

Résultat :
```
         5
        / \
       3   8
      /   / \
     2   6   9
    /
   1
```

> **Astuce :** la **première valeur insérée devient la racine**. Donc l'ordre d'insertion change l'arbre obtenu !

### 3.5 Suppression dans un ABR — les **3 cas**

C'est la partie la plus piégeuse. Apprends les 3 cas :

#### Cas 1 — Le nœud est une **feuille**
On la supprime simplement.

```
Avant :          Après suppression de 2 :
    5                    5
   / \                  / \
  3   8                3   8
 /                          \
2                            9
 \
  9 ?
```
*(suppression directe, l'arbre se simplifie)*

#### Cas 2 — Le nœud a **un seul fils**
On le remplace par son fils (qui "monte" d'un cran).

```
Avant suppression de 8 :     Après :
    5                          5
   / \                        / \
  3   8                      3   9
       \
        9
```

#### Cas 3 — Le nœud a **deux fils** (le plus délicat)
Deux stratégies équivalentes :

**Stratégie A — Successeur** : remplace par le **minimum du sous-arbre droit**.
**Stratégie B — Prédécesseur** : remplace par le **maximum du sous-arbre gauche**.

**Exemple :** supprimer `3` dans
```
        5
       / \
      3   9
     / \   \
    2   4   8
```

- **Stratégie min (successeur)** : min du sous-arbre droit de 3 = `4`. On remplace 3 par 4 :
```
        5
       / \
      4   9
     /     \
    2       8
```

- **Stratégie max (prédécesseur)** : max du sous-arbre gauche de 3 = `2`. On remplace 3 par 2 :
```
        5
       / \
      2   9
       \   \
        4   8
```

> **Astuce :** "**min à droite**" et "**max à gauche**" — c'est l'inverse de ce qu'on attendrait, justement parce qu'on cherche la valeur la plus proche de celle qu'on supprime.

### 3.6 Complexité dans un ABR
- Recherche, insertion, suppression : **O(h)** où h = hauteur.
- **Cas idéal** (arbre équilibré) : h ≈ log₂(n) → O(log n).
- **Pire cas** (arbre dégénéré, en peigne) : h ≈ n → O(n).

### 3.7 La grande limite
Si on insère `1, 2, 3, 4, 5` dans cet ordre, on obtient :
```
1
 \
  2
   \
    3
     \
      4
       \
        5
```
→ une **liste chaînée** déguisée ! La recherche redevient O(n).

D'où l'idée de **forcer l'équilibre** → arbre **AVL**.

---


## 4. Arbres AVL

### 4.1 Pourquoi AVL ?
On a vu qu'un ABR mal construit dégénère en peigne (O(n)). Un **arbre AVL** garantit toujours **h ≈ log n**, donc des opérations en **O(log n)** dans tous les cas.

### 4.2 Définition formelle
Un **arbre AVL** = un ABR qui respecte en plus :

> Pour **chaque nœud** : `|hauteur(sous-arbre gauche) − hauteur(sous-arbre droit)| ≤ 1`

On appelle **facteur d'équilibre (FE)** la quantité :
> **FE = hₘ(gauche) − hₘ(droite)**

| Valeur de FE | Interprétation |
|---|---|
| `0` | parfaitement équilibré |
| `+1` | léger déséquilibre à **gauche** (toléré) |
| `−1` | léger déséquilibre à **droite** (toléré) |
| `+2` | **déséquilibre à gauche** → rotation nécessaire |
| `−2` | **déséquilibre à droite** → rotation nécessaire |

> ⚠️ **Convention de hauteur** (utilisée dans le cours) : la hauteur d'une **feuille** est **0**, la hauteur d'un sous-arbre **vide** est **−1**.

### 4.3 Calculer un FE — exemple guidé
```
     5         FE(5) = h(g=3) − h(d=8) = 1 − 0 = 1
    / \
   3   8       FE(3) = h(g=2) − h(d=4) = 0 − 0 = 0
  / \
 2   4         FE(8) = h(g=vide) − h(d=vide) = −1 − (−1) = 0
```
Tous les |FE| ≤ 1 → c'est bien un **AVL**.

### 4.4 Les 4 rotations — la partie centrale du chapitre

Quand on insère ou supprime, l'arbre peut devenir déséquilibré. On le rétablit avec une **rotation**. Il y a **4 cas**, identifiés par 2 lettres : la **direction du déséquilibre**, puis celle du **sous-déséquilibre**.

#### Méthode universelle (à appliquer à chaque insertion)
1. **Remonter** depuis le nœud inséré jusqu'à la racine.
2. **Repérer le PREMIER nœud** (le plus bas) dont |FE| = 2 → c'est le **nœud déséquilibré (X)**.
3. Regarder le **fils du côté lourd** de X → c'est le **fils Y**.
4. Selon les signes de FE(X) et FE(Y), choisir la rotation.

| Cas | FE(X) | FE(Y) | Rotation |
|---|---|---|---|
| **LL** (gauche-gauche) | +2 | +1 ou 0 | **rotation simple à droite** sur X |
| **RR** (droite-droite) | −2 | −1 ou 0 | **rotation simple à gauche** sur X |
| **LR** (gauche-droite) | +2 | −1 | **rotation à gauche sur Y, puis à droite sur X** |
| **RL** (droite-gauche) | −2 | +1 | **rotation à droite sur Y, puis à gauche sur X** |

#### 4.4.1 Cas LL — rotation simple à droite

```
Avant (X=3, Y=2, déséquilibre LL) :   Après rotation droite sur 3 :
        3 (FE=+2)                              2
       /                                      / \
      2 (FE=+1)                              1   3
     /
    1
```
**Étapes :** le fils gauche `Y` prend la place de `X` ; `X` devient le fils droit de `Y` ; l'ancien fils droit de `Y` (s'il existait) devient le fils gauche de `X`.

#### 4.4.2 Cas RR — rotation simple à gauche (symétrique)

```
Avant (X=1, Y=2, déséquilibre RR) :   Après rotation gauche sur 1 :
   1 (FE=−2)                                  2
    \                                        / \
     2 (FE=−1)                              1   3
      \
       3
```

#### 4.4.3 Cas LR — rotation double gauche-droite

```
Avant (X=3, Y=1, FE(X)=+2, FE(Y)=−1) :
       3
      /
     1
      \
       2
```
**Étape 1 :** rotation à **gauche sur Y (le fils gauche de X)**.
```
       3
      /
     2
    /
   1
```
**Étape 2 :** rotation à **droite sur X (le nœud déséquilibré)**.
```
     2
    / \
   1   3
```

> **Astuce** : LR = "le souci vient en zigzag gauche-droite" → on **redresse d'abord le bas**, puis on tourne en haut.

#### 4.4.4 Cas RL — rotation double droite-gauche (symétrique)

```
Avant :        Étape 1 (rotation droite sur Y=3) :        Étape 2 (rotation gauche sur X=1) :
   1                       1                                       2
    \                       \                                     / \
     3                       2                                   1   3
    /                         \
   2                           3
```

### 4.5 Méthode pas à pas pour TOUTE insertion en AVL

1. **Insère** la valeur comme dans un ABR classique.
2. **Recalcule les FE** en remontant des feuilles vers la racine.
3. **Trouve le premier** (plus bas) nœud avec `|FE| = 2`.
4. **Identifie le cas** (LL, RR, LR, RL) en regardant le fils du côté lourd.
5. **Applique la rotation** correspondante.
6. **Repars** au point 2 si nécessaire (rare, mais possible après suppression).

### 4.6 Astuce visuelle pour identifier le cas

Trace le **chemin** de la racine vers la nouvelle valeur en notant Gauche (G) ou Droite (D) à chaque étape, **uniquement à partir du nœud déséquilibré X**.
- Si tu vas **G → G** depuis X → cas **LL**
- Si tu vas **D → D** depuis X → cas **RR**
- Si tu vas **G → D** depuis X → cas **LR**
- Si tu vas **D → G** depuis X → cas **RL**

C'est la méthode la plus rapide en examen.

---

## 5. B-arbres

### 5.1 Le problème que résolvent les B-arbres
Un AVL est génial **en mémoire vive**. Mais en base de données / sur disque, **chaque accès au disque coûte cher**. Or un AVL fait beaucoup d'accès car chaque nœud ne contient qu'**1 valeur**.

> **Idée géniale :** stocker **plusieurs clés par nœud** pour réduire la hauteur.

### 5.2 Définition d'un B-arbre d'ordre m

Un **B-arbre d'ordre m** vérifie :
- Chaque nœud contient **au plus m − 1 clés** (et au moins ⌈m/2⌉ − 1, sauf la racine).
- Chaque nœud interne a **au plus m fils** (et au moins ⌈m/2⌉).
- Si un nœud a **k clés**, il a **k + 1 fils**.
- Les clés d'un nœud sont **triées**.
- **Toutes les feuilles sont au même niveau** (équilibre parfait).

> **À retenir :** "**Si k clés alors k+1 fils**" — fondamental pour comprendre la structure.

### 5.3 Exemple : B-arbre d'ordre 4
- max **3 clés** par nœud (m−1 = 3)
- max **4 fils** par nœud
```
            [30 | 50 | 70]
           /     |    |   \
       [5,10] [35,40] [55,60] [80,90]
```
- valeurs < 30 → 1er fils
- 30 < valeurs < 50 → 2e fils
- 50 < valeurs < 70 → 3e fils
- valeurs > 70 → 4e fils

### 5.4 Comment retrouver l'ordre d'un B-arbre ?
Compte le **nombre maximum de fils** d'un nœud (ou le **nombre max de clés + 1**).
- Si max(fils) = 3 → ordre = 3
- Si max(fils) = 4 → ordre = 4

### 5.5 Recherche dans un B-arbre

```
algo rechercher(nœud, cle):
    pour chaque clé c du nœud (triées) :
        si cle == c → trouvé
        si cle < c → descendre dans le fils à GAUCHE de c
    si on dépasse toutes les clés → descendre dans le DERNIER fils
    si on est sur une feuille et non trouvé → ABSENT
```

**Exemple :** rechercher `37` dans
```
            [20 | 40]
           /    |    \
       [5,10] [25,35] [50,60]
       /  | \   /  | \  / | \
      4 8 15 22 30 37 45 55 65
```
Chemin : `[20|40] → 37 entre 20 et 40 → fils du milieu [25|35] → 37 > 35 → dernier fils [30,37,45 ?]` … en fait dans cet exemple les feuilles sont [30, 37] → trouvé.

**Rechercher `70`** : `[20|40] → 70 > 40 → dernier fils [50|60] → 70 > 60 → dernier fils [55,65]` → 70 absent.

### 5.6 Insertion dans un B-arbre

L'insertion se fait **toujours dans une feuille**. Deux cas :

#### Cas 1 — Le nœud feuille n'est pas plein
On insère directement la nouvelle clé en respectant l'ordre croissant.

#### Cas 2 — Le nœud feuille est plein
On doit **diviser** (split) :
1. La **clé médiane** du nœud (plein + nouvelle clé) **remonte** vers le parent.
2. Les autres clés sont **séparées** en deux nœuds (gauche / droite).
3. Si le parent devient plein à son tour → on **propage** la division vers le haut.
4. Si la racine se divise → l'arbre **gagne un niveau**.

> **Convention du cours** : si le nœud à diviser a un nombre **pair** de clés, on choisit la **clé droite** comme médiane (ex : sur 4 clés, on prend la 3ᵉ).

#### Exemple progressif (B-arbre d'ordre 4)

État initial :
```
        [30 | 50 | 70]
        /    |    |   \
   [5,10] [35,40] [55,60] [80,90]
```

**Insertion de 65** : descend vers `[55,60]` qui n'est pas plein → on insère :
```
        [30 | 50 | 70]
        /    |    |   \
   [5,10] [35,40] [55,60,65] [80,90]
```

**Insertion de 58** : descend vers `[55,60,65]` qui devient `[55,58,60,65]` → **plein**.
- Médiane (clé droite des 2 du milieu, soit la 3ᵉ) = `60`.
- `60` remonte vers le parent.
- Le nœud se sépare en `[55,58]` et `[65]`.
- Le parent devient `[30,50,60,70]` → **plein** lui aussi.
- Médiane = `60` (3ᵉ clé) ou `50` selon la convention. D'après le cours (clé droite) : `60` remonte.

⚠️ Petite subtilité : ici c'est exactement ce que le cours montre — le parent `[30,50,60,70]` se split en `[30,50]` et `[70]`, et `60` devient la nouvelle racine.

État final :
```
                  [60]
                 /    \
        [30 | 50]      [70]
        /   |   \      /   \
   [5,10] [35,40] [55,58]  [65] [80,90]
```

### 5.7 Suppression dans un B-arbre

#### Cas 1 — La clé est dans une **feuille**
On la supprime directement, sauf si la feuille devient **sous-remplie** (moins du minimum) → voir §5.8.

#### Cas 2 — La clé est dans un **nœud interne**
On la remplace par :
- son **prédécesseur** (la plus grande clé du sous-arbre gauche), OU
- son **successeur** (la plus petite clé du sous-arbre droit),
puis on supprime cette valeur dans la feuille (cas 1).

### 5.8 Sous-remplissage : emprunt ou fusion

Après suppression, si une feuille a **moins que le minimum de clés**, on rééquilibre **dans cet ordre** :

1. **Emprunt à un frère** (gauche **ou** droit) :
   - On prend une clé du frère qui en a "trop".
   - Cette clé passe **par le parent** : la clé du parent descend dans le nœud appauvri, et la clé du frère monte chez le parent.
2. Si **aucun frère** ne peut prêter → **fusion** :
   - On regroupe le nœud appauvri avec un frère + la clé du parent qui les sépare.
   - Si le parent devient lui-même sous-rempli → on **propage** la réorganisation.

> **À retenir :** "**emprunter d'abord, fusionner si pas le choix**".

---


## 6. Résolution détaillée des exercices

### 6.1 Exercice 10 — AVL : insérer 30, 20, 40, 10, 25, 22, 50, 60, 55

Convention : on note FE(x) = h(g) − h(d). Hauteur d'un sous-arbre vide = −1.

#### Étape 1 — Insertion de 30
```
30   FE=0
```
Pas de déséquilibre.

#### Étape 2 — Insertion de 20
20 < 30 → fils gauche.
```
   30  (FE=+1)
  /
 20  (FE=0)
```
Pas de déséquilibre.

#### Étape 3 — Insertion de 40
40 > 30 → fils droit.
```
   30  (FE=0)
  /  \
 20   40
```
Équilibré.

#### Étape 4 — Insertion de 10
10 < 30 → gauche ; 10 < 20 → gauche.
```
       30  (FE=+1)
      /  \
     20   40
    /
   10
```
Tous les FE ≤ 1 → équilibré.

#### Étape 5 — Insertion de 25
25 < 30 → gauche ; 25 > 20 → droite.
```
        30  (FE=+1)
       /  \
      20   40   (FE=0)
     / \
    10  25
```
Équilibré.

#### Étape 6 — Insertion de 22 ⚠️ premier déséquilibre
22 < 30 → gauche ; 22 > 20 → droite ; 22 < 25 → gauche.
```
        30  (FE=+2) ❌
       /  \
      20   40
     / \
    10  25  (FE=+1)
        /
       22
```
- **Premier nœud déséquilibré (en remontant) : 30**, FE = +2.
- Côté lourd : gauche → fils Y = 20.
- FE(20) = h(10) − h(25) = 0 − 1 = **−1** → côté lourd de Y = droite.
- Cas **LR** (gauche-droite) → **rotation double gauche-droite**.

**Étape 1** : rotation à gauche sur Y = 20.
```
        30
       /  \
      25   40
     /
    20
   / \
  10  22
```

**Étape 2** : rotation à droite sur X = 30.
```
         25  (FE=0)
        /  \
       20   30
      / \    \
     10 22   40
```
Tous les FE OK ✅.

#### Étape 7 — Insertion de 50
50 > 25 → droite ; 50 > 30 → droite ; 50 > 40 → droite.
```
         25
        /  \
       20   30  (FE=−2) ❌
      / \    \
     10 22   40  (FE=−1)
                 \
                  50
```
- Premier nœud déséquilibré : **30**, FE = −2.
- Côté lourd : droite → Y = 40.
- FE(40) = −1 → côté lourd de Y = droite.
- Cas **RR** → **rotation simple à gauche** sur 30.

```
         25
        /  \
       20   40  (FE=0)
      / \   / \
     10 22 30  50
```
✅

#### Étape 8 — Insertion de 60
60 > 25 → D ; 60 > 40 → D ; 60 > 50 → D.
```
         25
        /  \
       20   40  (FE=−1)
      / \   / \
     10 22 30  50  (FE=−1)
                \
                 60
```
Tous les FE ∈ {−1, 0, +1} → équilibré ✅.

#### Étape 9 — Insertion de 55 ⚠️ déséquilibre
55 > 25 → D ; 55 > 40 → D ; 55 > 50 → D ; 55 < 60 → G.
```
         25
        /  \
       20   40  (FE=−2) ❌
      / \   / \
     10 22 30  50  (FE=−2) ❌  ← attention, premier rencontré en remontant
                \
                 60  (FE=+1)
                /
               55
```
- En remontant depuis 55 : 60 (FE=+1, OK), **50 (FE=−2 → premier déséquilibré)**.
- Côté lourd de 50 : droite → Y = 60.
- FE(60) = +1 → côté lourd de Y : gauche.
- Cas **RL** → **rotation double droite-gauche**.

**Étape 1** : rotation à droite sur Y = 60.
```
50 → droite : 60
60 → gauche : 55      ─────►   50 → droite : 55, 55 → droite : 60
```
Localement :
```
        50
         \
          55
           \
            60
```

**Étape 2** : rotation à gauche sur X = 50.
```
         55
        /  \
       50   60
```

**Arbre final après l'Ex 10 :**
```
            25
           /  \
          20   40
         / \   / \
        10 22 30  55
                  / \
                 50  60
```

#### Parcours de l'arbre final
- **Préfixe (R-G-D)** : 25 → 20 → 10 → 22 → 40 → 30 → 55 → 50 → 60
- **Infixe (G-R-D)** : 10 → 20 → 22 → 25 → 30 → 40 → 50 → 55 → 60 *(✓ trié, donc ABR valide)*
- **En largeur** : 25 → 20 → 40 → 10 → 22 → 30 → 55 → 50 → 60

---

### 6.2 Exercice 11 — AVL : insérer 50, 30, 70, 20, 40, 35, 10, 5, 45, 60, 80, 65

#### Étapes 1 à 5 (sans déséquilibre)
Insertions de 50, 30, 70, 20, 40 :
```
       50
      /  \
     30   70
    / \
   20  40
```

#### Étape 6 — Insertion de 35 ⚠️
35 < 50 G ; 35 > 30 D ; 35 < 40 G.
```
        50  (FE=+2) ❌
       /  \
      30   70
     / \
    20  40
        /
       35
```
- Déséquilibré : 50, FE = +2 (G).
- Y = 30, FE(30) = h(20) − h(40) = 0 − 1 = −1 (D).
- Cas **LR** → rotation **gauche sur 30**, puis **droite sur 50**.

Étape 1 (gauche sur 30) :
```
       50
      /  \
     40   70
    /
   30
  / \
 20  35
```
Étape 2 (droite sur 50) :
```
       40
      /  \
     30   50
    / \    \
   20 35   70
```
✅

#### Étape 7 — Insertion de 10
10 < 40 G ; 10 < 30 G ; 10 < 20 G.
```
       40  (FE=+1)
      /  \
     30   50
    / \    \
   20 35   70
   /
  10
```
Équilibré ✅.

#### Étape 8 — Insertion de 5 ⚠️
5 < 40 G ; 5 < 30 G ; 5 < 20 G ; 5 < 10 G.
```
         40  (FE=+1)
        /  \
       30   50
      / \    \
     20 35   70   (FE=+2 sur 20 ❌)
     /
    10
   /
  5
```
- En remontant depuis 5 : 10 (FE=+1), **20 (FE=+2 → premier déséquilibré)**.
- Y = 10, FE(10) = +1 (G).
- Cas **LL** → **rotation simple à droite** sur 20.

Localement :
```
   20            10
   /            / \
  10    →      5  20
  /
 5
```
Arbre complet :
```
       40
      /  \
     30   50
    / \    \
   10 35   70
   / \
  5   20
```
✅

#### Étape 9 — Insertion de 45
45 > 40 D ; 45 < 50 G.
```
       40  (FE=+1)
      /  \
     30   50
    / \   / \
   10 35 45  70
   / \
  5   20
```
Équilibré ✅.

#### Étape 10 — Insertion de 60
60 > 40 D ; 60 > 50 D ; 60 < 70 G.
```
       40
      /  \
     30   50
    / \   / \
   10 35 45  70
   / \      /
  5  20    60
```
Tous les FE ≤ 1 ✅.

#### Étape 11 — Insertion de 80
80 > 40 D ; 80 > 50 D ; 80 > 70 D.
```
       40
      /  \
     30   50
    / \   / \
   10 35 45  70
   / \      / \
  5  20    60 80
```
Équilibré ✅.

#### Étape 12 — Insertion de 65 ⚠️
65 > 40 D ; 65 > 50 D ; 65 < 70 G ; 65 > 60 D.
```
       40
      /  \
     30   50  (FE=−2) ❌
    / \   / \
   10 35 45  70  (FE=+1)
   / \      / \
  5  20    60 80
              \
               65
```
- En remontant depuis 65 : 60 (FE=−1), 70 (FE=+1), **50 (FE=−2 → premier déséquilibré)**.
- Y = 70 (côté droit lourd), FE(70) = h(60) − h(80) = 1 − 0 = **+1** (G).
- Cas **RL** → **rotation droite sur 70**, puis **rotation gauche sur 50**.

Étape 1 (rotation droite sur 70) :
```
   50              50
   / \             / \
  45  70    →    45  60
      / \              \
     60 80              70
      \                / \
       65             65  80
```

Étape 2 (rotation gauche sur 50) :
```
        50                   60
       /  \                 /  \
      45  60         →     50   70
            \              /     / \
             70           45    65 80
            / \
           65  80
```

**Arbre AVL final** :
```
              40
             /  \
            30   60
           / \   / \
          10 35 50  70
         / \    /   / \
        5  20  45  65  80
```

#### Parcours de l'arbre final
- **Préfixe** : 40 → 30 → 10 → 5 → 20 → 35 → 60 → 50 → 45 → 70 → 65 → 80
- **Infixe** : 5 → 10 → 20 → 30 → 35 → 40 → 45 → 50 → 60 → 65 → 70 → 80 *(✓ trié)*
- **En largeur** : 40 → 30 → 60 → 10 → 35 → 50 → 70 → 5 → 20 → 45 → 65 → 80

---

### 6.3 Exercice 12 — Étude d'un B-arbre

> ⚠️ Tu n'as pas inclus le schéma exact du B-arbre de l'exercice 12 (il est dans le PDF du TD sous forme d'image). Je donne ci-dessous **la méthode complète** à appliquer ; tu pourras la suivre en remplaçant simplement par les valeurs réelles de ton arbre.

#### 1. Identifier racine, nœuds internes, feuilles, hauteur
- **Racine** : le nœud tout en haut.
- **Nœuds internes** : ceux qui ont au moins un fils.
- **Feuilles** : tous les nœuds du dernier niveau (rappel : dans un B-arbre, **toutes** les feuilles sont au même niveau).
- **Hauteur** : nombre de niveaux − 1 (avec niveau 0 = racine).

#### 2. Déterminer l'ordre minimal
Soit `Mc` = nombre maximum de clés observé dans un nœud, et `Mf` = nombre maximum de fils.

> Ordre m = max(Mc + 1, Mf)

Justification : par définition, `m − 1 ≥ Mc` et `m ≥ Mf`. L'ordre est donc le plus petit `m` qui respecte ces deux inégalités.

**Exemple** : si un nœud contient 3 clés et qu'un autre nœud a 4 fils → ordre = 4.

#### 3. Vérifier les propriétés
À cocher :
- ☐ Toutes les clés de chaque nœud sont triées ?
- ☐ Tous les nœuds (sauf la racine) ont entre `⌈m/2⌉ − 1` et `m − 1` clés ?
- ☐ Si k clés alors k+1 fils ?
- ☐ Toutes les feuilles au même niveau ?

#### 4. Recherche de 48, 54, 75 — méthode

Pour chaque clé `c` à chercher :
1. Comparer `c` aux clés du nœud courant (de gauche à droite).
2. Si `c == clé` → **trouvée**, fin.
3. Si `c < première clé` → descendre dans le 1ᵉʳ fils.
4. Sinon, si `c < clé suivante` → descendre dans le fils correspondant.
5. Sinon → descendre dans le dernier fils.
6. Si on est sur une feuille et qu'on n'a pas trouvé → **absente**.

À chaque étape, **note** :
- les nœuds visités,
- le nombre de comparaisons,
- le résultat (trouvée / absente).

#### 5. Insertion successive de 12, 46, 49

Pour chaque insertion :
1. Recherche la **bonne feuille** (celle où `c` doit aller).
2. Si la feuille **n'est pas pleine** (nb clés < m − 1) → insère directement, en respectant l'ordre.
3. Si elle est **pleine** :
   - Ajoute `c` virtuellement à la feuille pleine.
   - Trouve la **clé médiane** (en cas d'ambiguïté entre 2 clés du milieu, prends la **droite** d'après le cours).
   - La médiane **remonte** au parent.
   - Le nœud se sépare en deux : `[clés < médiane]` et `[clés > médiane]`.
4. Si le parent devient plein → **propage** la division.
5. Si la racine elle-même se divise → l'arbre **gagne un niveau**.

#### 6. Suppression successive de 48, 40, 65

Pour chaque suppression :
1. **Localise** la clé `c`.
2. **Cas A — c est dans une feuille** : supprime simplement.
3. **Cas B — c est dans un nœud interne** : remplace `c` par son **prédécesseur** (max du sous-arbre gauche) ou son **successeur** (min du sous-arbre droit), puis supprime cette valeur dans la feuille (cas A).
4. Si la feuille concernée a **moins que le minimum** de clés (sous-remplie) :
   - **Tente d'abord d'emprunter** à un frère gauche ou droit qui a plus que le minimum.
   - **Sinon, fusionne** la feuille avec un frère + la clé du parent qui les sépare.
   - Si le parent devient sous-rempli → **propage** la réorganisation.

#### Exemple générique d'emprunt et de fusion (B-arbre d'ordre 4)
État initial :
```
        [40 | 70]
       /    |    \
   [10,20] [50] [80,90]
```

**Suppression de 50** → feuille `[ ]` vide, sous-remplie.
- **Frère gauche `[10,20]`** : a 2 clés, peut prêter.
- → **Emprunt** : la clé 40 du parent descend, la clé 20 du frère gauche monte au parent.
```
        [20 | 70]
       /    |    \
    [10]  [40]  [80,90]
```

Si maintenant les frères avaient eux aussi le minimum (donc impossible de prêter) :
- → **Fusion** : on regroupe `[40]` (descendue) avec un frère, formant un seul nœud, et on remonte la responsabilité au parent.

---


## 7. Guide pour le TP Python

Le TP demande d'implémenter en Python les opérations sur les 4 types d'arbres. Voici les **squelettes commentés** pour démarrer chaque exercice. Tu n'as qu'à compléter là où c'est indiqué.

### 7.1 Exercice 1 — Arbre binaire quelconque

```python
# 1. Création de la structure
def creer_noeud(valeur, gauche=None, droite=None):
    """Crée un nœud sous forme de dictionnaire."""
    return {"valeur": valeur, "gauche": gauche, "droite": droite}

def construire_arbre_binaire():
    """Construit un arbre binaire de test :
            1
           / \
          2   3
         / \   \
        4   5   6
    """
    return creer_noeud(1,
        creer_noeud(2, creer_noeud(4), creer_noeud(5)),
        creer_noeud(3, None, creer_noeud(6)))

# 2. Propriétés de l'arbre
def taille_arbre(arbre):
    if arbre is None:
        return 0
    return 1 + taille_arbre(arbre["gauche"]) + taille_arbre(arbre["droite"])

def hauteur_arbre(arbre):
    if arbre is None:
        return -1   # convention : sous-arbre vide a hauteur -1
    return 1 + max(hauteur_arbre(arbre["gauche"]), hauteur_arbre(arbre["droite"]))

def nombre_feuilles(arbre):
    if arbre is None:
        return 0
    if arbre["gauche"] is None and arbre["droite"] is None:
        return 1
    return nombre_feuilles(arbre["gauche"]) + nombre_feuilles(arbre["droite"])

def nombre_noeuds_internes(arbre):
    return taille_arbre(arbre) - nombre_feuilles(arbre)

# 3. Parcours
def parcours_prefixe(arbre):
    if arbre is None:
        return []
    return [arbre["valeur"]] + parcours_prefixe(arbre["gauche"]) + parcours_prefixe(arbre["droite"])

def parcours_infixe(arbre):
    if arbre is None:
        return []
    return parcours_infixe(arbre["gauche"]) + [arbre["valeur"]] + parcours_infixe(arbre["droite"])

def parcours_postfixe(arbre):
    if arbre is None:
        return []
    return parcours_postfixe(arbre["gauche"]) + parcours_postfixe(arbre["droite"]) + [arbre["valeur"]]

def parcours_largeur(arbre):
    if arbre is None:
        return []
    resultat, file = [], [arbre]
    while file:
        n = file.pop(0)
        resultat.append(n["valeur"])
        if n["gauche"]:  file.append(n["gauche"])
        if n["droite"]:  file.append(n["droite"])
    return resultat
```

> **Astuce de test :** sur l'arbre construit ci-dessus, vérifie : préfixe = `[1,2,4,5,3,6]`, infixe = `[4,2,5,1,3,6]`, postfixe = `[4,5,2,6,3,1]`, largeur = `[1,2,3,4,5,6]`.

### 7.2 Exercice 2 — Arbre Binaire de Recherche (ABR)

```python
def inserer_abr(arbre, cle):
    if arbre is None:
        return creer_noeud(cle)
    if cle < arbre["valeur"]:
        arbre["gauche"] = inserer_abr(arbre["gauche"], cle)
    elif cle > arbre["valeur"]:
        arbre["droite"] = inserer_abr(arbre["droite"], cle)
    # si cle == valeur : on ignore (pas de doublons)
    return arbre

def construire_abr(valeurs):
    arbre = None
    for v in valeurs:
        arbre = inserer_abr(arbre, v)
    return arbre

def rechercher_abr(arbre, cle):
    if arbre is None:        return False
    if cle == arbre["valeur"]: return True
    if cle < arbre["valeur"]: return rechercher_abr(arbre["gauche"], cle)
    return rechercher_abr(arbre["droite"], cle)

def _min_noeud(arbre):
    while arbre["gauche"] is not None:
        arbre = arbre["gauche"]
    return arbre

def supprimer_abr(arbre, cle):
    if arbre is None:
        return None
    if cle < arbre["valeur"]:
        arbre["gauche"] = supprimer_abr(arbre["gauche"], cle)
    elif cle > arbre["valeur"]:
        arbre["droite"] = supprimer_abr(arbre["droite"], cle)
    else:  # trouvé
        # cas 1 et 2
        if arbre["gauche"] is None:  return arbre["droite"]
        if arbre["droite"] is None:  return arbre["gauche"]
        # cas 3 : remplacer par successeur (min sous-arbre droit)
        succ = _min_noeud(arbre["droite"])
        arbre["valeur"] = succ["valeur"]
        arbre["droite"] = supprimer_abr(arbre["droite"], succ["valeur"])
    return arbre
```

### 7.3 Exercice 3 — AVL

Le secret : on ajoute un champ `hauteur` dans chaque nœud, et après chaque insertion/suppression, on **rééquilibre** en remontant.

```python
def creer_noeud_avl(valeur, gauche=None, droite=None):
    return {"valeur": valeur, "gauche": gauche, "droite": droite, "hauteur": 0}

def hauteur_noeud(n):
    return n["hauteur"] if n else -1

def maj_hauteur(n):
    n["hauteur"] = 1 + max(hauteur_noeud(n["gauche"]), hauteur_noeud(n["droite"]))

def facteur_equilibre(n):
    if n is None: return 0
    return hauteur_noeud(n["gauche"]) - hauteur_noeud(n["droite"])

# --- Rotations ---
def rotation_droite(y):
    x = y["gauche"]
    T2 = x["droite"]
    x["droite"] = y
    y["gauche"] = T2
    maj_hauteur(y); maj_hauteur(x)
    return x

def rotation_gauche(x):
    y = x["droite"]
    T2 = y["gauche"]
    y["gauche"] = x
    x["droite"] = T2
    maj_hauteur(x); maj_hauteur(y)
    return y

def rotation_gauche_droite(n):
    n["gauche"] = rotation_gauche(n["gauche"])
    return rotation_droite(n)

def rotation_droite_gauche(n):
    n["droite"] = rotation_droite(n["droite"])
    return rotation_gauche(n)

def inserer_avl(arbre, cle):
    if arbre is None:
        return creer_noeud_avl(cle)
    if cle < arbre["valeur"]:
        arbre["gauche"] = inserer_avl(arbre["gauche"], cle)
    elif cle > arbre["valeur"]:
        arbre["droite"] = inserer_avl(arbre["droite"], cle)
    else:
        return arbre  # pas de doublons

    maj_hauteur(arbre)
    fe = facteur_equilibre(arbre)

    # 4 cas
    if fe > 1 and cle < arbre["gauche"]["valeur"]:    # LL
        return rotation_droite(arbre)
    if fe < -1 and cle > arbre["droite"]["valeur"]:   # RR
        return rotation_gauche(arbre)
    if fe > 1 and cle > arbre["gauche"]["valeur"]:    # LR
        return rotation_gauche_droite(arbre)
    if fe < -1 and cle < arbre["droite"]["valeur"]:   # RL
        return rotation_droite_gauche(arbre)
    return arbre
```

> **Astuce :** la suppression AVL suit le même principe que ABR + appel à `maj_hauteur` et test des 4 cas en remontant. Pour le test de cas après suppression, on regarde le FE du **fils** (pas la valeur insérée).

### 7.4 Exercice 4 — B-arbre d'ordre 4

```python
def creer_noeud_b_arbre(feuille=True):
    return {"cles": [], "fils": [], "feuille": feuille}

def est_feuille(noeud):
    return noeud["feuille"]

def est_plein(noeud, ordre):
    return len(noeud["cles"]) == ordre - 1

def rechercher_b_arbre(arbre, cle):
    i = 0
    while i < len(arbre["cles"]) and cle > arbre["cles"][i]:
        i += 1
    if i < len(arbre["cles"]) and cle == arbre["cles"][i]:
        return True
    if est_feuille(arbre):
        return False
    return rechercher_b_arbre(arbre["fils"][i], cle)
```

L'**insertion** et la **suppression** sont longues à coder ; utilise la structure :
- `diviser_noeud(parent, indice, ordre)` → split d'un fils plein.
- `inserer_non_plein(noeud, cle, ordre)` → insertion quand on sait que le nœud n'est pas plein.
- `inserer_b_arbre(arbre, cle, ordre)` → s'occupe du cas où la racine est pleine, puis appelle `inserer_non_plein`.

Pour la suppression, inspire-toi du pseudo-code classique de Cormen (CLRS) chapitre 18.

### 7.5 Exercice 5 — Menu interactif

```python
def main():
    while True:
        print("\n======= MENU PRINCIPAL =======")
        print("1. Arbre binaire de recherche (ABR)")
        print("2. Arbre AVL")
        print("3. B-arbre")
        print("0. Quitter")
        choix = input("Votre choix : ")
        if choix == "0":   break
        if choix == "1":   menu_abr()
        elif choix == "2": menu_avl()
        elif choix == "3": menu_b_arbre()

def menu_abr():
    arbre = None
    while True:
        print("\n----- MENU ABR -----")
        print("1. Insérer une valeur")
        print("2. Rechercher une valeur")
        print("3. Parcours infixe")
        print("0. Retour")
        c = input("Choix : ")
        if c == "0": break
        if c == "1":
            v = int(input("Valeur : "))
            arbre = inserer_abr(arbre, v)
        elif c == "2":
            v = int(input("Valeur : "))
            print("Trouvée" if rechercher_abr(arbre, v) else "Absente")
        elif c == "3":
            print(parcours_infixe(arbre))

if __name__ == "__main__":
    main()
```

---

## 8. Mémo : astuces et pièges fréquents

### Vocabulaire
- **Hauteur d'une feuille = 0** (convention du cours).
- **Hauteur d'un sous-arbre vide = −1** (souvent oubliée → erreur de FE).
- **Niveau** = distance à la racine ; **profondeur** = synonyme de niveau.

### Parcours
- En ABR, le **parcours infixe est toujours trié** → c'est la meilleure méthode pour vérifier qu'un arbre est un ABR valide.
- Le parcours **postfixe** est utile pour libérer de la mémoire (suppression d'arbre).
- Le parcours **en largeur** se code avec une **file** (FIFO) ; le DFS avec une **pile** (LIFO) ou récursivement.

### ABR
- ⚠️ La règle "gauche < nœud < droite" vaut **pour tout le sous-arbre**, pas juste les fils directs.
- ⚠️ Suppression d'un nœud à 2 fils : "**min à droite**" ou "**max à gauche**", pas l'inverse.

### AVL — les pièges classiques
- ⚠️ **Le premier nœud déséquilibré** est celui le plus **proche de la feuille insérée**, pas la racine.
- ⚠️ Après une rotation, **mets à jour les hauteurs** ; sans cela, le FE du nœud parent sera faux.
- ⚠️ Pour reconnaître **LR vs LL** : regarde le **fils** du côté lourd, pas la nouvelle valeur insérée. Une seule insertion peut suffire à différencier les deux.
- ⚠️ Une **suppression peut entraîner plusieurs rotations** en cascade ; une **insertion** n'en entraîne **jamais plus d'une** (simple ou double).
- 🎯 **Astuce direction** : si tu vas G puis G depuis X → LL ; G puis D → LR ; D puis D → RR ; D puis G → RL.

### B-arbres — les pièges classiques
- ⚠️ Distinguer **ordre m** (souvent noté ainsi dans le cours) et **degré t** (notation Cormen, où m = 2t).
- ⚠️ Si **k clés alors k+1 fils** — toujours vrai dans un nœud interne.
- ⚠️ Toutes les **feuilles au même niveau** : si après une opération ce n'est plus le cas, il y a une erreur.
- ⚠️ Lors d'une division avec un nombre **pair de clés** (ex. 4 clés à diviser pour ordre 4), prends la **médiane droite** d'après le cours (la 3ᵉ).
- ⚠️ Lors d'une suppression : **emprunter d'abord, fusionner ensuite**. Et pour une clé interne, **descends-la d'abord** dans une feuille (via prédécesseur ou successeur).

### Complexités à connaître par cœur

| Opération | ABR (moy.) | ABR (pire) | AVL | B-arbre |
|---|---|---|---|---|
| Recherche | O(log n) | O(n) | **O(log n)** | **O(log n)** |
| Insertion | O(log n) | O(n) | O(log n) | O(log n) |
| Suppression | O(log n) | O(n) | O(log n) | O(log n) |

---

## 9. Plan de révision en 3 jours

### Jour 1 — Fondations
- ✅ Apprendre par cœur **le vocabulaire** (§1).
- ✅ Maîtriser les **4 parcours** : faire 5 arbres au papier et donner les 4 parcours à chaque fois.
- ✅ Coder en Python l'**Exercice 1** du TP.

### Jour 2 — ABR + AVL (le plus important !)
- ✅ Refaire **Exercice 10** sans regarder la correction.
- ✅ Refaire **Exercice 11** sans regarder.
- ✅ Inventer une suite de 8-10 valeurs et insérer dans un AVL → vérifier l'équilibrage.
- ✅ Coder **Exercice 2** (ABR) et **Exercice 3** (AVL) en Python.

### Jour 3 — B-arbres + révision globale
- ✅ Reprendre l'**Exercice 12** (insertion + suppression) en suivant la méthode du §6.3.
- ✅ Tableau de comparaison (§8) à savoir refaire de tête.
- ✅ S'entraîner à **identifier le cas LL/LR/RR/RL** sur 5 arbres déséquilibrés.
- ✅ Coder le **menu interactif** (Exercice 5) qui rassemble tout.

---

## Annexe — Lexique français/anglais

| Français | Anglais |
|---|---|
| Arbre binaire | Binary tree |
| Arbre binaire de recherche (ABR) | Binary Search Tree (BST) |
| Facteur d'équilibre | Balance factor |
| Rotation simple à droite | Right rotation |
| Rotation double gauche-droite | Left-Right rotation |
| Parcours préfixe / infixe / postfixe | Pre-order / In-order / Post-order traversal |
| Parcours en largeur | Breadth-First Search (BFS) / Level-order traversal |
| B-arbre d'ordre m | B-tree of order m |
| Diviser un nœud | Split a node |
| Fusionner | Merge |
| Emprunter | Borrow / Redistribute |

---

*Bon courage ! N'hésite pas à demander des exercices supplémentaires ou des corrections.*
