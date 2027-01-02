# RECAP — Jeu de MJ (titre provisoire)

> Dernière mise à jour : 2027-01-02 (V2.4 validée comme boucle de base, refonte UX/UI d'après le croquis d'Enguy)
> Document de continuité. Il est dans le repo GitHub [EnguerrandM/GM-Tycoon](https://github.com/EnguerrandM/GM-Tycoon) et dans les docs du projet claude.ai « jeu Simulation mJ », avec `PROTO.md` / `PROTO_MJSIMU2_V2.md` (les données du proto). **Ce RECAP fait foi** : le doc PROTO a un peu de retard sur les traits et les variantes de la V2.3.

---

## 1. Le concept (validé)

**Pitch :** un tycoon narratif en pixel art où tu es Maître du Jeu. Tu prépares des parties pour tes potes, tu improvises pendant les séances et tu deviens un MJ légendaire… jusqu'à ce que les Grands Anciens s'invitent dans tes rêves.

- **Références :** Game Dev Tycoon (boucle et combinaisons), Knights of Pen & Paper (méta, humour, pixel art), Chroma Squad (gestion, méta, humour).
- **Ton :** drôle, tendre, familial. Le volet Cthulhu parodie la panique morale des années 90 autour du JDR (« c'est des satanistes ! »).
- **Twist :** en milieu de partie, les Grands Anciens donnent au MJ des objectifs secrets qui vont contre le fun de sa table (jauge de santé mentale, potes qui se doutent de quelque chose).
- **Plateforme :** smartphone Android en portrait, sessions courtes, publication sur le Play Store à terme.
- **Coupé de la V1 :** la commercialisation et la diffusion (risque de clone de GDT), le multijoueur, l'écriture de campagnes complètes.

**Recherche de concurrence (nov. 2026) :** pas de « tycoon de MJ » commercial trouvé. Les jeux proches sont Knights of Pen & Paper (côté joueurs), Dungeon Master Simulator (itch, un puzzle de donjon) et les modes MJ de Sword Coast Legends et Divinity OS2. La niche a l'air libre, sans doute parce que **rendre l'improvisation fun en mécanique est difficile**.

---

## 2. Historique du prototype

| Version | Principe | Verdict |
|---|---|---|
| **V1** | 6 événements à besoin unique, cartes à 2 ou 3 tags, on choisit le tag joué | ❌ « Je réponds à l'événement, pas à mes joueurs. » |
| **V2** | Séance en 4 scènes A/B, besoins multiples, bulles des potes, sablier global | ✅ « Beaucoup plus MJ, beaucoup plus fun. » |
| **V2.1** | Multi-tags, besoins alternatifs, pioche, sablier réglable, plusieurs cartes d'un coup, variante pioche payante | Testée avec la V2.2. |
| **V2.2** | Bulles mono-tag, carte Brume, jugement par besoins manquants, bulle comblée via la scène | ✅ **« Beaucoup plus fun qu'avant. La boucle de base commence vraiment à être intéressante. »** (Enguy, 2026-12-06) |
| **V2.3** | Trait de Jacques corrigé, durée idéale par scène, besoins libres, bulles = avertissement, interface mobile (dock en bas) | Testée le 2026-12-31 : « Senti MJ ? Peu » avec les symboles visibles. |
| **V2.4** | Cartes mystère, refonte des cartes (28, doubles tags), pioche gratuite + pioche de secours « fun », plus de bulles d'avertissement, la scène écoute aussi les potes, sablier = total des besoins | ✅ **« Beaucoup plus fun ! »** · « Ça me semble pas mal du tout comme ça honnêtement !!! » (Enguy, 2026-12-31) · « Très cool comme ça pour la boucle de base » (2027-01-02). **Config de référence.** |

**Leçons apprises :**
- Si un bonus collectif (scène) écrase les réactions individuelles, les joueurs deviennent des jauges passives.
- Trop d'informations cachées en même temps, c'est du hasard, pas de l'intuition.
- Les cartes littérales (« Gobelin nul », « Barde dragueur ») donnent le ton et le plaisir de détourner une carte.
- Le **sablier global** crée la décision clé (bâcler une scène pour garder du temps). On le garde.
- Deux variables changées dans le même test, c'est une conclusion impossible : un seul changement par test.

---

## 3. Règles actuelles (V2.4)

**Préparation :** 15 cartes choisies parmi 28 (22 avant la refonte du 2026-12-31), qui forment le deck mélangé. Main de départ : 9. Les réglages de test sont dans un panneau « ⚙️ Réglages du test » (**sablier = total des besoins des 4 scènes tirées** (`timeFromNeeds`, idée d'Enguy), soit 14 avec les scènes actuelles ; décoché, sablier manuel de 4 à 30, 15 par défaut ; et les variantes, chacune étant un booléen dans `CFG`).

**Séance :** 4 étapes (intro, déclencheur, péripétie, climax), chacune tirée au hasard entre une variante A et une variante B.

**Chaque carte jouée = −1 ⏳.** Au choix :
- **Sur la scène** (on glisse la carte sur la table ; depuis le 2027-01-02, une carte à la fois) : la carte joue **tous** ses tags. Chaque tag remplit un besoin s'il le peut. Pour chaque tag, les 3 potes réagissent (goûts + traits).
- **Sur un pote qui a une bulle** (on glisse la carte sur lui) : +2 si un des tags correspond, sinon 0. Un pote sans bulle refuse la carte.
- **Scène suivante** (gratuit) : jugement, puis on pioche 2 cartes.
- **Pioche de secours** (`emergencyDraw`, idée d'Enguy, à tester) : bouton « 📝 Fouiller mes notes ». Version `fun` (par défaut) : 3 cartes pour −1 à chaque pote, sans temps. Version `time` : 1 carte pour 1 ⏳. Choix dans ⚙️.

**Besoins :** un bloc fixe (ex. 🔥🔥) plus des besoins à choisir.
- `🔥/⚔️` : une case qu'on remplit avec l'un **ou** l'autre.
- **Besoins libres** (`freeGroups`, activé par défaut, idée d'Enguy) : un groupe `(🔎🔎 ou ⚔️⚔️)` devient deux cases `🔎/⚔️`, qu'on peut mélanger (🔎⚔️ est valide). *Effet de bord accepté : `(⚔️⚔️ ou 🪄🔎)` devient deux cases ⚔️/🪄/🔎, donc 🪄🪄 passe aussi.* Désactivé, on revient au verrouillage du groupe à la 1ʳᵉ carte.

**Jugement d'une scène (besoins manquants) :** 0 : +1 à tous · 1 : 0 · 2 : −1 · 3 ou plus : −2 (`CFG.judgeByMissing`). Si le temps tombe à 0, la scène en cours est jugée automatiquement, et chaque scène non jouée coûte −2.

**Bulles :**
- **Mode avertissement** (`bubbleWarning`, **désactivé par défaut** depuis le 2026-12-31, idée d'Enguy) : un pote ne prend la parole que si son fun est **sous 5** (`bubbleBelow`). Au plus une bulle tous les 3 ⏳ par pote. Désactivé, on revient à une bulle tous les 3 ⏳ sur un pote au hasard.
- Patience de 2 ⏳, −2 si on l'ignore. Une seule demande par pote : Pierre ⚔️, Paul 🔎, Jacques 🗣️.
- **Bulle via la scène** (`bubbleFromScene`, activé par défaut) : un tag qui ne sert pas la scène comble la bulle d'un pote (+2). 1 tag = 1 usage, la scène passe en premier.
- **La scène écoute aussi les potes** (`bubbleAlsoOnFill`, activé par défaut le 2026-12-31, à tester) : un tag qui remplit la scène comble **en plus** la bulle d'un pote qui demande ce tag (+2). Ça corrige « la bulle mangée par la scène ».

**Pioche payante** (`drawCostsTime`, **désactivée par défaut** depuis le 2026-12-31, retour à la pioche gratuite de 2 cartes en fin de scène) : pas de pioche gratuite, un bouton « Piocher 2 pour −1 ⏳ ». Piocher fait aussi vieillir les bulles.

**Durée idéale par scène** (`sceneOverrun`, **activée par défaut** depuis le 2026-12-31) : durée idéale = nombre de besoins + 1 ⏳. Chaque ⏳ au-delà, « la scène traîne » : −1 à tous. Le sablier reste global.

**Potes, tous les traits lisent la carte précédente :**
- **Pierre** (action) : ⚔️++ 🔥+. Se lasse : ⚔️ = 0 si la carte précédente avait ⚔️.
- **Paul** (échecs, science) : 🔎++ 📜+. Veut du contexte : −1 sur 🔎 si ni la carte précédente ni la carte jouée n'ont 📜.
- **Jacques** (débutant) : 🗣️++ 🪄+. Entre dans son rôle : +1 sur 🗣️ si la carte précédente avait 🗣️.

**Prototype jouable :** https://enguerrandm.github.io/GM-Tycoon/proto/ (GitHub Pages, fichier `proto/index.html`). L'artifact « Proto séance MJ » sur claude.ai existe toujours mais est en retard (il affiche encore V2.2). Les données sont en haut du code, comme des Data Tables (`CFG`, `POTES`, `CARDS`, `SCENES`).

---

## 4. Décisions

### 2027-01-02 (UX/UI)
- **Demandé par Enguy :** cartes affichées **en main** (éventail) · on joue en **glisser-déposer** sur la table ou sur un pote qui a une bulle · **petits personnages en pixel art** pour les potes · une vraie **table** dans une ambiance fantasy · l'indice (« a l'air d'aimer l'action ») **seulement quand on touche le pote** · panneau d'info réduit au **nom de l'étape + 4 cases** (cases blanches jusqu'à l'étape en cours).
- **Fait par Claude :** sprites 16×16 dessinés dans les données (`SPRITES`, une lettre = une couleur, comme une Data Table), rendus en pixel net. Originaux : Pierre (bandeau rouge, barbe), Paul (lunettes, pull bleu à col blanc), Jacques (blond en pétard, sweat violet). Taverne (mur, torches), table en planches, parchemin pour la scène, 2 bougies en pixel art. Un simple toucher **soulève** une carte pour lire son nom en entier.
- **Retours d'Enguy (« ça a l'air mieux ! ») et ajustements :** parchemin centré (titre, texte, besoins) · potes réduits à des **visages 8×8** (idée d'Enguy) · **balayer la main du doigt** fait passer les cartes devant à la suite (on lit les noms sans relâcher), et **faire monter** la carte soulevée vers la table la joue.
- **Demandé par Enguy (référence : un visuel de table en bois avec un tissu et des objets, pris comme inspiration d'ambiance, pas copié) :** table épaisse plus détaillée, accessoires posés dessus, **grimoire ouvert** à la place du parchemin avec animation d'écriture, **éclairage qui se traduit dans la couleur des pixels**, et l'idée de **tables évolutives ou à débloquer**.
- **Fait par Claude :** la table est une image pixel art générée par le code (1 pixel = 4 pixels écran) avec une **passe d'éclairage** : ambiance sombre, bougies qui réchauffent les pixels proches (falloff + trame de Bayer), vacillement léger, runes qui émettent une lueur bleue. **Deux tables au choix dans ⚙️** (`CFG.table`) : **bois et tissu** (planches, veinures, bord épais, chemin de table indigo à liseré orange et franges) ou **pierre et runes** (blocs décalés, runes gravées, certaines lumineuses). Accessoires en pixel art : 2 bougies, crâne, potions rouge et bleue, d20, plume et encrier, chope. **Grimoire** : cuir, coins dorés, pli central, ruban. L'étape et le texte sont sur la page de gauche, les besoins sur celle de droite. Le texte **s'écrit** lettre par lettre et les besoins **apparaissent à l'encre** à chaque nouvelle scène (désactivé si le téléphone demande moins d'animations).
- **Croquis d'Enguy (2027-01-02), mis en œuvre :** **scène unique en pixel art** (96×106 px affichés en ×4) dessinée par le code : mur de pierre avec **2 torches**, **bustes des potes plus réalistes** (22×26 px, 3 tons de peau, ombres ; Pierre bandeau et barbe, Paul lunettes et cheveux longs, Jacques grande mèche blonde et sweat), **table épaisse en perspective** (bois ou pierre), **coin de jeu devant chaque pote** (feuille de perso, dés), bougies, fiole, crâne, chope, potion, plume, **tissu qui retombe devant la table** avec franges, **grimoire au centre** : l'étape, les 4 cases et les **besoins sur la page de gauche**, le **texte de la scène en capitales sur la page de droite**. **Sablier en pixel art** en haut. Les torches et les bougies éclairent aussi les visages. La plaque de chaque pote (nom et jauge) et sa bulle sont au-dessus de sa tête. Le grand titre est masqué pendant la partie, les boutons sont sur une ligne, et le résultat détaillé passe sous la main pour que tout tienne sur un écran de téléphone.
- **Conséquences (Claude) :** le jeu de **plusieurs cartes d'un coup** disparaît (une carte par glisser). Ça ne change rien au coût (1 ⏳ par carte), mais l'interface des futurs combos sera à repenser. Avec 9 cartes ou plus, les noms sont coupés dans l'éventail : il faut toucher la carte pour lire. Un pote sans bulle refuse la carte.

### 2026-12-31 (fin de session, V2.4)
- **Validé par Enguy :** la config actuelle devient la **référence V2.4** (« ça me semble pas mal du tout comme ça »).
- **Idée d'Enguy, codée :** **sablier = nombre total de besoins de la partie**. « Un MJ prévoit sa partie en fonction de la durée, mais oublie parfois ses échecs, l'envie des joueurs ou le temps passé à relire ses notes. En revanche, il fait parfois d'une pierre deux coups » (les doubles tags). Les variantes sont maintenant tirées dès le lancement pour calculer le sablier.
- **Remarque de Claude :** toutes les variantes de scène ont aujourd'hui le même nombre de besoins (3, 3, 4, 4), donc le sablier vaut **toujours 14**. La règle prendra son sens quand les scénarios auront des longueurs différentes. Elle fait aussi du scénario la seule source du rythme, ce qui est sain pour le futur contenu.

### 2026-12-31 (fin d'après-midi)
- **Validé par Enguy après test :** bulles d'avertissement **désactivées** par défaut (« c'est mieux comme ça ») · pioche **gratuite** en fin de scène par défaut (« cool de piocher un peu quand tu finis une scène »).
- **Idée d'Enguy, à tester :** pioche de secours quand on n'a plus rien à jouer. Deux versions codées : −1 à chaque pote pour 3 cartes (thème : le MJ fouille ses notes, la table attend), ou 1 ⏳ pour 1 carte.
- **Remarque de Claude :** le deck est limité à 15 cartes, déjà entièrement pioché au climax avec la pioche gratuite. La pioche de secours **avance** des cartes, elle n'en **ajoute** pas. La version « fun » est plus intéressante, parce que le temps n'est plus rare (4 ⏳ restants sur les deux dernières parties).

### 2026-12-31 (réglages par défaut)
- **Validé par Enguy :** toutes les variantes activées par défaut (pioche payante, bulle via la scène, durée idéale par scène, besoins libres, bulles d'avertissement), toujours modifiables dans « ⚙️ Réglages du test » · sablier par défaut à **15**.
- **Idée d'Enguy, testée et validée :** **cartes mystère** (`hideCardTags`) : les cartes n'affichent que leur nom, la bulle d'un pote montre l'emote demandée. « Beaucoup plus de fun sans les symboles, même si c'est beaucoup plus dur. L'apprentissage est méga intéressant, c'est comme si je redécouvrais mes cartes. »
- **Demandé par Enguy :** le temps de scène restant s'affiche en orange au bout du sablier, avec « scène N » à côté.
- **Chantier lancé par Enguy :** réécrire les noms des cartes pour qu'ils collent à leurs tags (en mode mystère, le nom EST l'information).
- **Fait par Enguy (intuition à tester) :** refonte des cartes : **28 cartes** (contre 22), beaucoup de **doubles tags**, **50 tags** au total (contre 30). Idée : des cartes plus puissantes compensent la difficulté du mode mystère. Reporté dans le code par Claude (orthographe et catégories harmonisées).
- **Points de vigilance (Claude) :** chaque tag fait réagir les 3 potes, donc les doubles tags doublent aussi les variations de fun (Pierre +4 sur ⚔️⚔️, Paul −2). La spirale de Paul pourrait s'accélérer. Le compte n'est plus équilibré : 🔥 10, 🗣️ 9 mais 🔎 7, alors que 🔎 est le goût préféré de Paul, déjà la victime des tests. Le deck de 15 contient environ 27 tags pour environ 14 besoins : les scènes vont devenir faciles, et la difficulté va se déplacer sur les potes (ce qui est plutôt dans l'esprit du jeu).

### 2026-12-07 (GitHub)
- **Validé par Enguy :** repo `EnguerrandM/GM-Tycoon` en **public** (gratuit, nécessaire pour GitHub Pages sans abonnement) · GitHub Pages activé depuis `main` / racine, testé sur téléphone : ça marche.
- **Proposé par Claude (pas encore validé) :** le repo devient **la référence** du proto, l'artifact n'est plus qu'un aperçu. Sinon les deux copies divergent.

### 2026-12-06 soir (V2.3)
- **Validé par Enguy :** trait de Jacques en option (b) · tester la durée idéale par scène · garder le sablier global · besoins à choisir libres · bulles seulement sous 5 de fun (avertissement) · un peu d'UX/UI.
- **UX faite (proposée par Claude) :** sablier collé en haut, actions dans un dock collé en bas, résultat du dernier coup au-dessus de la main, réglages regroupés et résumés.
- **Choix de Claude (à valider au test) :** durée idéale = besoins + 1 · bulle d'avertissement immédiate sous le seuil, avec 3 ⏳ minimum entre deux bulles d'un même pote · pénalité d'une bulle ignorée gardée à −2.

### 2026-12-06 après-midi (V2.2)
- **Validé par Enguy :** bulles mono-tag · carte Brume · intro A à 3 besoins, péripétie B `🪄⚔️⚔️📜` · jugement par besoins manquants · bulle comblée via la scène.
- **Interprété par Claude :** 3ᵉ bulle de Jacques = 🗣️ · « réussie à 2 besoins » = 2 manquants.

### 2026-12-03 (V2.1)
- **Validé par Enguy :** multi-tags · besoins alternatifs · pioche (9 sur 15, +2 par scène) · climax `🔥/⚔️` · pioche payante en booléen · sablier réglable · plusieurs cartes d'un coup.
- **Proposé par Claude :** tous les tags font réagir · verrouillage des groupes à la 1ʳᵉ carte (remplacé par les besoins libres) · pioche payante 2 cartes pour 1 ⏳ · multi-cartes à 1 ⏳ par carte.

---

## 5. Observations des tests

**Test V2.2 n°1** (pioche payante, sablier 12, deck chargé en 📜/🔎) : le sablier met enfin la pression (climax raté, 3 cartes jamais jouées). Jacques a décroché : Paul et Jacques ont des goûts **exactement opposés** (📜🔎), et les multi-tags ont doublé les dégâts.

**Test V2.2 n°2** (pioche payante, bulle via la scène, sablier 16, deck équilibré) : sans-faute, 3 potes conquis (9/10/10). **Deux variables ont changé**, donc on ne conclut pas. Intuition de Claude : 16, c'est trop généreux, 12 trop serré, et 14 serait un bon candidat. Paul a plafonné à 10 dès la 1ʳᵉ scène.

**Tests V2.3 n°1 et n°2** (2026-12-31, tout activé, sablier 15) : « Senti MJ ? Peu » au n°1. Dans les deux parties, Paul est le seul à parler, part en spirale (bulles ignorées à −2) et décroche au n°2. Pierre est conquis dès l'intro (⚔️/🔥 partout), Jacques ne parle jamais. Enguy : le ressenti dépend de s'il **lit les cartes** ou regarde **juste les symboles**.
- **Bug de design repéré (Claude) :** si un pote demande 🔎 et qu'on joue une carte 🔎 sur une scène qui a besoin de 🔎, le tag sert la scène et la bulle compte comme ignorée. Le jeu contredit la fiction. → Corrigé le 2026-12-31 (`bubbleAlsoOnFill`).

**Test cartes mystère** (2026-12-31) : beaucoup plus fun, plus dur, apprentissage des cartes très intéressant (voir Décisions).

**Test cartes mystère + refonte des cartes** (2026-12-31, réglages par défaut) : **« Beaucoup plus fun ! Il y a des moments où je suis à peu près sûr de moi sur une carte, d'autres où il faut que j'expérimente, c'est cool ça ! »** Les 3 potes ont parlé (Pierre 3 fois, Jacques 3 fois) : les doubles tags font passer les potes sous 5 plus souvent, et la table vit. Enguy a répondu 2 fois directement à Pierre (vrai choix entre la scène et un pote). Jacques décroche après 2 bulles ignorées, avec un deck chargé en 🔎/📜. **La spirale des bulles d'avertissement est constatée 3 fois sur 3** et touche n'importe quel pote, pas seulement Paul. Encore 3 pioches (3 ⏳ sur 15), climax à 3/4, temps à 0. Les tags en double qui ne servent pas la scène font quand même réagir les potes.

**Test pioche gratuite** (2026-12-31, réglages par défaut sauf **pioche payante décochée**, un seul changement) : meilleure partie jusqu'ici. **Personne ne décroche (9/10/6)**, 3 scènes réussies et 1 à 3/4, **4 ⏳ restants**. Pierre parle 3 fois (1 bulle ignorée), une bulle comblée via la scène (Garde douteux). La péripétie A est ratée (3/4) parce que le deck ne contenait **aucune carte 🪄** : c'est la conséquence de la prépa à l'aveugle (tu découvres tes cartes, y compris ce qui manque à ton deck). Pas de réponses écrites.
- **Hypothèse (Claude) :** la spirale des bulles est liée à la **pression du temps**. Avec la pioche payante, il n'y a plus de ⏳ pour répondre aux bulles ; avec la pioche gratuite, on a de la marge et personne ne décroche. Contrepartie : 4 ⏳ restants, c'est peut-être trop confortable.

**Test sans bulles d'avertissement** (2026-12-31, pioche gratuite, sablier 15) : personne ne décroche (3/10/10), 2 scènes réussies et 2 à 3/4, 4 ⏳ restants. Les bulles tombent au hasard sur Jacques (×2) et Paul (×1), **Pierre ne parle jamais et finit à 3** (il est descendu à 1). Le deck contenait peu de ⚔️ (choisi à l'aveugle). Enguy préfère sans les bulles d'avertissement.

**Test sablier 13 + pioche de secours « fun »** (2026-12-31, **deux changements**, donc pas de conclusion ferme) : 8/8/4, 3 scènes réussies et 1 à 2/3, 2 ⏳ restants. La pioche de secours n'a servi qu'une fois, **dès l'intro** (pour préparer, pas parce qu'Enguy était bloqué). Jacques est resté bas toute la partie (deck 🔎/📜, et les bulles au hasard ne l'ont jamais fait parler). **Le bug de la bulle mangée revient** : Salle secrète 🔎 remplit la scène pendant que Paul demande 🔎, puis « Paul : bulle ignorée, −2 ». C'est la 2ᵉ fois qu'on le voit, donc correction codée (`bubbleAlsoOnFill`).

**Test sablier 13 + secours n°2** (2026-12-31) : joué avec l'**ancienne version** (cache du navigateur), donc sans la correction des bulles. Le bug est revenu 2 fois sur Pierre (Araignée géante ⚔️⚔️, puis Mage fou ⚔️ joués sur la scène pendant qu'il demandait ⚔️). Pierre est descendu à 1. La pioche de secours a encore servi **au début** (2 fois sur 2) : elle sert de « préparation », pas de dépannage. Beau moment de cartes mystère : Vieux fou du village joué sur Jacques (« mal compris », raté), puis PNJ au coin du feu (+2, réussi). 5/7/8, 3 scènes sur 4 réussies.

**Test V2.4 n°1** (2027-01-02, bonne version, config de référence, sablier 14) : **« Je trouve ça très cool comme ça pour la boucle de base de gameplay ! »** Partie parfaite : **4 scènes sur 4 réussies, 10/9/8, 5 ⏳ restants, 6 cartes jamais jouées.** 2 bulles comblées via la scène (Barde dragueur pour Jacques, Vieux fou du village pour Paul), aucune ignorée. La pioche de secours est encore prise **dès le début** (3 fois sur 3).
- **Remarque de Claude :** c'est une seule partie, mais elle penche vers le **trop facile** (les doubles tags remplissent vite les scènes, comme prévu). Pas grave à ce stade : la difficulté viendra du contenu (scènes plus exigeantes, potes plus durs, plus de potes). À surveiller sur les prochaines parties.

**Doutes ouverts (Claude) :**
- ~~Bulles d'avertissement : spirale 3 fois sur 3~~ → réglé : désactivées par défaut (test du 2026-12-31).
- **Besoins libres :** les scènes deviennent plus faciles à remplir. À compenser peut-être par un sablier plus court.
- La bulle via la scène peut tuer le dilemme « scène ou pote ». Piste : +1 au lieu de +2.
- La voie ⚔️ au climax et la lassitude de Pierre.

---

## 6. Plus tard (backlog)

**Boucle de séance**
- **Combos écrits à la main** (idée d'Enguy) : ex. Gobelin nul + Tambours de bataille dans une embuscade = bonus. Le jeu à plusieurs cartes d'un coup en est l'interface naturelle. Ça demande beaucoup de contenu, donc après la stabilisation de la boucle.
- Bonus quand un pote est conquis tôt (pour ne pas perdre le surplus au-delà de 10).
- Des cartes qui coûtent 2 ⏳ (grosses scènes).
- ~~Différencier Brume et Necronomicon~~ → fait par la refonte (Necronomicon 🪄🔎).

**Méta (notes en vrac d'Enguy, rien n'est décidé)**
- Hésitation entre procédural et full narratif. *Remarque de Claude : le proto est déjà hybride, avec des scénarios écrits et des variantes A/B tirées au hasard.*
- Premiers niveaux : des scénarios complets (intro, déclencheur, péripétie, fin).
- Puis des **campagnes** avec certains potes : un épisode 1 d'introduction, puis un épisode 2, etc.
- Gagner des cartes entre les parties (type deckbuilder).
- La préparation comme vraie phase (écrire des PNJ, faire une playlist… pour gagner des cartes).
- Nouveaux potes, réputation, le twist des Grands Anciens, le titre du jeu.
- **Tables à débloquer** (idée d'Enguy) : la table évolue avec la progression du MJ. Le système est prêt (`CFG.table`, 2 tables aujourd'hui).

---

## 7. Décisions techniques

- **GitHub : fait le 2026-12-07.** Repo public [EnguerrandM/GM-Tycoon](https://github.com/EnguerrandM/GM-Tycoon) : `README.md`, `RECAP.md`, `PROTO.md`, `proto/index.html`. Pages sert le proto à https://enguerrandm.github.io/GM-Tycoon/proto/ et se met à jour à chaque push sur `main`. **Vérifié (doc GitHub, déc. 2026) :** avec GitHub Free, Pages ne marche que sur un repo public ; en privé il faut GitHub Pro, et le site reste public de toute façon.
- **Limites côté Claude :** Claude peut pousser des commits, mais pas changer les réglages du repo (visibilité, Pages) : c'est bloqué par le proxy, Enguy le fait à la main. Pour un nouveau repo, il faut l'ajouter dans l'app GitHub « Claude » (Settings → Applications → Configure).
- **Moteur :** à décider entre **web** (comme Duality Companion, puis empaquetage pour le Play Store) et **Godot** (éditeur Android, logique de nodes proche des Blueprints). Pour un jeu de cartes et de menus, le web reste très viable.
- **Play Store :** compte développeur payant (paiement unique), et pour les nouveaux comptes personnels, une phase de test fermé avec un nombre minimum de testeurs avant la production. **Chiffres à vérifier le moment venu.**

---

## 8. Prochaine session

1. **Tester la nouvelle interface** (glisser-déposer, éventail, sprites, indices au toucher) : est-ce que c'est agréable au doigt, est-ce que les noms coupés gênent, est-ce que la table donne envie ?
2. **Choisir la suite :** du contenu pour la séance (scènes, cartes, un 4ᵉ pote), des scénarios de longueurs différentes, ou le méta (backlog, à lancer seulement si Enguy insiste). Reco de Claude : contenu d'abord.
3. La partie V2.4 n°1 était peut-être **trop facile** (5 ⏳ restants, 4/4 scènes). À confirmer sur d'autres parties.
4. La pioche de secours est prise en début de partie (3 fois sur 3) : l'assumer comme « le MJ relit ses notes » ?
5. Les bulles tirées au hasard peuvent oublier un pote. À surveiller.
