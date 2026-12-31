# PROTO V2.2 — Séance de JDR (scènes + bulles + temps + pioche)

> Version 0.22. Données de référence du proto. Les règles qui font foi sont dans `RECAP.md`.
> Objectif du test : **est-ce que je me sens MJ ?** (jongler entre le scénario, la table et le temps)

---

## 0. Ce qui change

**V2.1 (par rapport à la V2)**
- **Cartes multi-tags :** une carte joue **tous** ses tags. Chaque tag remplit un besoin s'il le peut, et chaque tag fait réagir les 3 potes.
- **Besoins alternatifs :** une scène dit **quoi**, le MJ choisit **comment** (voir la notation en section 4).
- **Pioche :** deck de 15, main de départ de 9, +2 cartes à chaque fin de scène. Sablier à 12 (réglable en prépa).
- **Variante à tester (booléen `drawCostsTime`) :** pas de pioche gratuite. À la place, un bouton « Piocher 2 cartes pour −1 ⏳ ».
- **Plusieurs cartes d'un coup** sur la scène, dans l'ordre choisi. Chacune coûte toujours 1 ⏳.

**V2.2**
- **Bulles mono-tag :** toutes les répliques d'un pote demandent le même tag (Pierre ⚔️, Paul 🔎, Jacques 🗣️).
- **Nouvelle carte :** Brume 🔥🪄.
- **Intro A** passe à 3 besoins, **péripétie B** demande ⚔️⚔️ au lieu de 🪄🪄.
- **Jugement par besoins manquants** (voir section 6).

---

## 1. Les tags

- ⚔️ **Danger** : combat, menace, tension physique
- 🗣️ **Social** : discussion, négociation, PNJ
- 📜 **Info** : indice, révélation, lore
- 🔥 **Ambiance** : atmosphère, immersion, sensations
- 🔎 **Enquête** : mystère, puzzle, énigme
- 🪄 **Magie** : sortilège, occulte, créatures fantastiques

---

## 2. Les potes

Réaction à un tag : `++` (+2), `+` (+1), `0`, `-` (−1). Les goûts sont **cachés**.
La jauge de fun commence à **5** (max 10). **À 0, le pote décroche.**
Chaque pote n'a qu'**un seul** besoin de bulle : toutes ses répliques demandent le même tag.

### Pierre
- **Indice visible** : « a l'air d'aimer l'action »
- **Goûts cachés** : ⚔️ `++` · 🗣️ `-` · 📜 `0` · 🔥 `+` · 🪄 `0` · 🔎 `-`
- **Trait** : se lasse si la carte précédente contenait déjà ⚔️ (le ⚔️ compte pour 0)
- **Bulles** (⚔️) :
  - "On s'ennuie là, il se passe un truc ?"
  - "Bastooooon"
  - "Rien de tel qu une bière et un bon combat !"

### Paul
- **Indice visible** : « Scientifique et chercheur, champion d'échecs »
- **Goûts cachés** : 🔎 `++` · 📜 `+` · 🗣️ `0` · ⚔️ `-` · 🔥 `0` · 🪄 `-`
- **Trait** : déteste les contradictions (−1 sur 🔎 si ni la carte précédente ni la carte jouée ne contiennent 📜)
- **Bulles** (🔎) :
  - "Je pense qu il faut qu on fasse un point là"
  - "Attendez, laissez moi relire mes notes"
  - "Ça vaut le coup de fouiller la pièce non ?"

### Jacques
- **Indice visible** : « aucune idée de ce qu'il fait là »
- **Goûts cachés** : 🗣️ `++` · 🪄 `+` · ⚔️ `0` · 🔎 `-` · 🔥 `0` · 📜 `-`
- **Trait** : comédien dans l'âme (chaque 🗣️ rapporte +1 de plus que le précédent)
- **Bulles** (🗣️) :
  - "J adore les PNJ de ce scénar'"
  - "Faut qu on aille en ville parler aux gens"
  - "Les dialogues manquent de profondeur je trouve"

---

## 3. Les cartes (28)

> Refonte d'Enguy le 2026-12-31 : noms retravaillés pour coller aux tags (mode cartes mystère), 6 cartes en plus, beaucoup de doubles tags.

- PNJ au coin du feu — 🗣️ 📜 🔥 — Écrire des PNJ
- Gobelin nul — ⚔️ — Préparer les combats
- Potion de mana — 🪄 — Créer des objets magiques
- PNJ de taverne — 🗣️ — Écrire des PNJ
- Musique entraînante — 🔥 — Préparer la musique
- Panneau municipal — 📜 — Travailler le scénario
- Lettre cachetée — 🔎 — Travailler le scénario
- Statuette étrange — 🪄 🔎 — Travailler le scénario
- Aubergiste sympathique — 📜 🗣️ — Travailler le scénario
- Bruits de tempête — 🔥 🔥 — Préparer la musique
- Tambours de bataille — ⚔️ 🔥 — Préparer la musique
- Discussion au coin du feu — 🗣️ 🗣️ — Préparer les quêtes secondaires
- Salle secrète — 🔎 📜 — Travailler le scénario
- Enfants orphelins — 🗣️ 📜 — Écrire des PNJ
- Voyage paisible en charrette — 🗣️ 🗣️ — Travailler le scénario
- Embuscade en charrette — ⚔️ ⚔️ — Préparer les combats
- Mage fou — ⚔️ 🪄 — Préparer les combats
- Garde douteux — 📜 ⚔️ — Écrire des PNJ
- Necronomicon — 🪄 🔥 — Créer des objets magiques
- Flûte enchantée — 🪄 🔥 — Créer des objets magiques
- Barde dragueur — 🗣️ 🔥 — Préparer la musique
- Torrent déchaîné — 🔥 — Préparer les combats
- Vieux grimoire — 📜 🔎 — Créer des objets magiques
- Cristal de mana — 🪄 🪄 — Créer des objets magiques
- Traces de sang — 🔎 🔎 — Travailler le scénario
- Vieux fou du village — 🔎 📜 — Écrire des PNJ
- Araignée géante — ⚔️ ⚔️ — Préparer les combats
- Brume — 🔥 🪄 — Travailler le scénario

**Compte par tag :** ⚔️ 8 · 🗣️ 9 · 📜 8 · 🔎 7 · 🔥 10 · 🪄 8 (total 50 tags, contre 30 avant)

---

## 4. Les scènes (4 étapes × 2 variantes)

**Notation :** `🔥/⚔️` = un besoin rempli par 🔥 **ou** ⚔️. `(🔥🔥 ou 📜📜)` = un groupe : la première carte qui touche une option verrouille le groupe sur cette option.

| Étape | Variante | Besoins |
|---|---|---|
| 1. Intro | A — « Vous commencez votre aventure à la taverne » | 🗣️🗣️ + 🔥/📜 |
| 1. Intro | B — « Vous vous retrouvez enchaînés au fond d'une cellule » | 🔥🔥 + 🔎/⚔️ |
| 2. Déclencheur | A — « Vous tombez dans une embuscade » | 📜 + (⚔️⚔️ ou 🗣️🗣️) |
| 2. Déclencheur | B — « Une brume étrange se répand dans la ville » | 🔥 + (🔎🔎 ou 🪄🪄) |
| 3. Péripétie | A — « Des cultistes se cachent parmi les habitants » | 🪄🔎🔎📜 |
| 3. Péripétie | B — « Vous traversez une forêt sombre et enchantée » | 🪄⚔️⚔️📜 |
| 4. Climax | A — « Votre aventure vous mène à la porte d'un donjon » | 🔥/⚔️ 🔥/⚔️ + (⚔️⚔️ ou 🪄🔎) |
| 4. Climax | B — « Un gouffre s'ouvre sous vos pieds… salle bien mystérieuse » | 🔥/⚔️ 🔥/⚔️ + (🪄🪄 ou ⚔️🔎) |

---

## 5. Réglages

| Réglage | Valeur |
|---|---|
| Cartes dans le deck (choisies à la prépa) | 15 parmi 22 |
| Main de départ | 9 |
| Pioche gratuite en fin de scène | +2 |
| Sablier | 12 par défaut, réglable en prépa (4 à 30) |
| Fréquence des bulles | 1 tous les 3 points de temps |
| Patience d'une bulle | 2 points de temps |
| `drawCostsTime` (variante) | non par défaut, case à cocher en prépa |
| Pioche payante | 2 cartes pour 1 point de temps |
| Jugement (`judgeByMissing`) | 0 manquant : +1 · 1 : 0 · 2 : −1 · 3 ou plus : −2 |

---

## 6. Règles

**Prépa** : choisis 15 cartes. Elles sont mélangées, tu en pioches 9.

**Pendant une scène** (chaque carte jouée = −1 temps), au choix :
- **Jouer une ou plusieurs cartes sur la scène** (dans l'ordre choisi) : chacun des tags d'une carte remplit un besoin restant s'il le peut, les autres sont hors sujet. Pour **chaque** tag, les 3 potes réagissent (goûts + traits).
- **Jouer une carte sur un pote qui a une bulle** : si un des tags correspond à la bulle, +2 pour ce pote et la bulle disparaît. Sinon 0. La scène n'avance pas.
- **Passer à la scène suivante** (gratuit) : la scène est jugée, puis tu pioches 2 cartes (sauf variante).
- **Variante : piocher** : 2 cartes pour −1 temps.

**Jugement d'une scène** (selon le nombre de besoins **manquants**)
- 0 manquant : **+1 à tous**.
- 1 manquant : **0**.
- 2 manquants : **−1 à tous**.
- 3 manquants ou plus : **−2 à tous** (« on n'a rien compris »).

**Bulles** : une bulle apparaît tous les 3 points de temps au-dessus d'un pote au hasard. Ignorée pendant 2 points de temps : **−2 pour ce pote**, et elle disparaît.

**Fin de séance** : le temps tombe à 0, ou le climax est jugé. Chaque scène non jouée : **−2 à tous**. Un pote à **8 ou plus** est conquis, un pote à **0** a décroché.

**Combos** : toujours mis de côté.

---

## 7. Questions de fin de test

- As-tu dû choisir entre faire avancer la scène et répondre à un pote ?
- As-tu manqué de temps ? Trop ou pas assez ?
- As-tu volontairement bâclé une scène pour garder du temps ?
- Est-ce que tu t'es senti MJ ?
- Les cartes multi-tags : puissantes, piégeuses, ou les deux ?
- La pioche (gratuite ou payante) : intéressante ou frustrante ?
- Qu'est-ce qui t'a ennuyé ?
