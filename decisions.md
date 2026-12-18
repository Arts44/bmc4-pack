# Journal des décisions — BMC4

Pourquoi le serveur est réglé comme il l'est. Chaque entrée dit ce qui a
été décidé, quand, et surtout **pourquoi** — c'est le pourquoi qui se perd.

---

## Serveur et performances

### Difficulté en normal — 7 septembre

Le serveur tournait en `easy`. Le pack est équilibré pour `normal`, et
Cataclysm comme l'Aether n'ont aucun sens en facile.

### Distance de simulation à 6 — 7 septembre

Ramenée de 10 à 6. Moins d'entités calculées autour de chaque joueur, en
prévision de la montée en charge. La distance de vue reste à 10 : aucune
différence visible pour les joueurs.

### 32 mods clients retirés du serveur — 7 septembre

Des mods purement graphiques étaient chargés côté serveur pour rien :
fancymenu (24 Mo), EuphoriaPatcher, les trois Xaero, entityculling,
chat_heads, MouseTweaks et 25 autres. Déplacés dans `/mods-clients`,
restaurables en une commande.

Résultat : journal de démarrage de 10 067 à 6 396 lignes, démarrage en
4,6 secondes.

Gardés malgré tout : pingwheel, watut et nochatreports, qui ont besoin du
serveur ; la famille JEI, qui sert de dépendance ; et Jade.

### Watchdog à 300 secondes — 8 septembre

`max-tick-time` passé de 60 000 à 300 000 ms.

Le serveur se tuait au bout d'une minute de blocage. Avec cinq minutes, il
a le temps de se dépêtrer d'un pic au lieu de mourir. C'est un pansement,
mais il a évité une coupure le jour même.

### Prégénération de huit dimensions — 7 septembre

Chunky, environ 175 000 chunks. Overworld rayon 2000, les sept autres
dimensions rayon 1000. Disque de 3,2 à 4,4 Go.

La génération de terrain à la volée était la première source de pics CPU.

### Redémarrage quotidien à 5 h

Planning MineStrator, avec préavis à 5 min et à 1 min, forceload des deux
bases, suppression des objets au sol, `save-all`, `stop`, puis `start`
90 secondes après.

**Stop + start plutôt que restart** : le bug de chargement aléatoire de
Quark laisse parfois le serveur en état zombie, et `restart` n'en sort pas.

---

## Claims et factions

### Open Parties and Claims désactivé — 8 septembre

Deux systèmes de claim tournaient en parallèle. Seul Arts_Vio utilisait
OPAC, avec 9 chunks (x −35 à −33, z 64 à 66). Ils ont été migrés vers FTB
Chunks, puis OPAC désactivé — claims **et** parties.

Sans ça, le règlement de raid était ambigu sur ce qui est « hors claim ».

Le mod reste chargé ; à retirer à la prochaine mise à jour du pack.

### Visibilité des claims en privé — 9 septembre

`def_claim_visibility` passé de `public` à `private`, et les deux équipes
existantes modifiées.

Par défaut, chacun voyait les revendications de tous sur la carte sans
avoir exploré. Incompatible avec la règle sur le secret des coordonnées.

⚠️ **FTB Teams garde ses données en mémoire et réécrit ses fichiers en
sauvegardant.** Une première tentative serveur allumé a été écrasée. Toute
modification des fichiers d'équipe exige un arrêt.

### Alliance HelXo1 ↔ Farmer's supprimée — 9 septembre

HelXo1 figurait comme `ally` de l'équipe Farmer's depuis fin août, ce qui
lui donnait accès à leurs claims et rendait sa position visible — alors
qu'il joue pour Apex. Personne ne l'avait décidé.

---

## Équilibrage

### Vol autorisé, mod Theft conservé — 8 septembre

Première réaction : couper la génération des gants, le mod contredisant la
règle « pas de vol ». **Décision inverse après discussion** : le vol au
gant fait partie du jeu, et c'est le règlement qui a été réécrit.

La frontière est le claim, pas l'objet. Dedans, rien n'est permis ; dehors,
le gant l'est, sans accord de la victime.

### Chances d'œufs de dragon relevées — 8 septembre

Les huit structures de `dragonmounts-common.toml` :

```
Bastion              35 → 45 %
Temple de la jungle  30 → 40 %
Manoir               20 → 30 %
Igloo                20 → 30 %
Trésor enfoui      17,5 → 30 %
Donjon simple        15 → 25 %
Mineshaft           9,5 → 20 %
Pyramide           7,5 → 20 %
```

Impossible d'ajouter les structures modées : les clés de configuration sont
fixes.

### Errance des dragons réduite — 9 septembre

`dragon_wander_range` de 30 à 8, soit un cube de 16 blocs au lieu de 60.
Les dragons montaient à trente blocs et disparaissaient.

### Dragons dans une équipe sans tir allié — 9 septembre

Datapack : tous les dragons rejoignent l'équipe `bmc4_dragons`, avec
`friendlyFire false`.

Minecraft ignore les représailles entre alliés. Un dragon touché par le
souffle d'un autre ne le prend plus pour cible — ça arrêtait les bagarres
en chaîne entre dragons de joueurs différents.

---

## Incidents

### 4 597 objets au sol — 8 septembre

Le serveur a planté deux fois le matin, 96 puis 70 secondes après la
connexion de GhostFrost016, puis est resté hors ligne trois heures.

Cause : des os et des flèches accumulés autour de la base des Farmer's,
chargés d'un coup à son arrivée. Chaque objet déclenchait l'événement
`onEntityStep` de Blueprint, et le tick partait à 60 secondes.

**Mécanisme à retenir** : un objet au sol ne disparaît que pendant que son
chunk est chargé. Quand les joueurs partent, le compteur se fige et tout
s'accumule d'une session à l'autre.

### Kit de départ en boucle — 8 septembre

Un advancement déclenché à chaque tick donnait le kit, se révoquait, et se
redéclenchait. **4 120 objets générés en deux minutes**, serveur figé huit
secondes, joueur déconnecté.

Réécrit avec un compteur de tableau de score : `unless score matches 0..`
n'est vrai que pour un score jamais inscrit, et un score écrit reste écrit.

**Leçon** : ne jamais déployer un datapack non testé sur un serveur en
production.

---

## La v60 — 20 septembre

### Six mods ajoutés

Quatre venaient du vote, dans le fil « ✅ Suggestions acceptées » :

```
Iron's Spells 'n Spellbooks   3.16.3
Hazen 'N Stuff                1.1.2 watered down edition
CC: Tweaked                   1.120.2
```

Deux sont des choix d'administration, sans vote :

```
Pipez                1.2.26    tuyaux simples pour l'automatisation
Cinematic Respawn    1.3.0     purement visuel, à la mort
Immersive Portals    3.0.7     portails traversés sans écran de chargement
```

Trois dépendances ont suivi automatiquement : **Iron's Lib 2.1.0**,
**playerAnimator** et **GTBC's SpellLib 2.2.0**. GeckoLib et Curios
étaient déjà présents et n'ont pas été réinstallés — deux versions
chargées cassent le démarrage.

### Identity Mask refusé

Le vote l'a écarté. Il entre en **réserve** : le vainqueur d'un raid
pourra le repêcher avec `!mods repecher`.

C'était le mod le moins éprouvé du lot — publié le 28 août 2026, une
seule version marquée bêta, licence « tous droits réservés » qui
aurait posé un problème de redistribution dans le pack.

### CC: Tweaked a fait tomber le serveur

Le premier démarrage a échoué :

```
NoClassDefFoundError:
com/simibubi/create/content/contraptions/BlockMovementChecks$AttachedCheck
  at dan200.computercraft.shared.integration.CreateIntegration.setup
```

**CC: Tweaked 1.113.1 — la dernière version listée sur CurseForge —
n'est pas compatible avec Create 6.0.8.** L'intégration Create du mod
cherche une classe que Create a déplacée dans sa version 6.

La 1.120.2, publiée en août 2026, corrige le problème. Elle n'existe
que **sur Modrinth** : la page CurseForge du mod n'est plus mise à
jour pour 1.20.1.

⚠️ **Leçon** : chercher un mod sur les deux plateformes avant de
conclure qu'une version est la plus récente. CurseForge peut être
figé là où Modrinth continue.

### Open Parties and Claims a disparu de lui-même

Le jar n'était plus dans `/mods` : la mise à jour du pack du
20 septembre l'avait déjà retiré. Ses fichiers de configuration
restent dans `/world/serverconfig`, sans effet.

### Le redémarrage s'est bloqué

Le serveur est resté en « stopping » — le bug de chargement aléatoire
de Quark. `kill` puis `start` l'a débloqué, comme prévu au mémo staff.
Un `restart` seul ne suffit jamais dans ce cas.

---

## La v61 — 4 octobre

### Open Parties and Claims était encore chargé

`decisions.md` disait, à la v60, que le jar avait « disparu de lui-même ».
C'était faux : `open-parties-and-claims-forge-1.20.1-0.27.5.jar` était
dans `/mods` et le log du 4 octobre au matin le chargeait (« Loading
Open Parties and Claims! »). Retiré ce jour, des deux côtés. Ses données
restent dans `/world/data/openpartiesandclaims` pour pouvoir revenir en
arrière.

### Simple Voice Chat : le port avant tout

Le mod a besoin d'un port UDP à lui. MineStrator attribue le numéro
(49846 ici), on ne le choisit pas. Il va dans
`config/voicechat/voicechat-server.properties`, pas dans
`server.properties`, et pas dans le `voicechat-server.toml` que décrit
le tutoriel MineStrator — c'est l'ancien emplacement, d'avant la 2.4.0.

Version retenue : 2.6.22, la dernière marquée « release ». Les 2.6.23
et 2.6.24 sont des bêtas.

### Lootr et les coffres déjà pillés

La FAQ de l'auteur est nette : un coffre de butin jamais ouvert est
converti au chargement, un coffre déjà ouvert ne l'est pas, parce que le
jeu efface sa table de butin à la première ouverture. Il faut le dire
aux joueurs avant qu'ils retournent dans les donjons de septembre.

Lootr ne touche à aucune table de butin : Loot Integrations continue de
faire son travail. Réserve : par défaut Lootr ne convertit que les
coffres vanilla ; les coffres propres à un mod demandent des tags.

### Le jar dragonmounts a survécu

Rien ne l'a touché : 3 136 837 octets, modifié le 29 septembre, la
taille du patch v2. Mesuré avant et après, par la liste des fichiers.
Une empreinte SHA demanderait SFTP ; la taille distingue déjà les trois
versions connues (original 3 136 744, patch v1 3 123 256, v2 3 136 837).

### Publication retenue

La release v61 est en brouillon sur GitHub. Le test de connexion réel
avec l'instance d'Arthur n'a pas été fait — personne d'autre ne peut
lancer son client. Tant qu'il n'est pas passé, ni release ni annonce.

## La v62 — 6 octobre

### KubeJS ne tient pas sur le serveur seul

Le kit de BMC-91 l'affirmait, en lisant le code : KubeJS déclare
`IGNORESERVERONLY` et ses canaux réseau acceptent un client sans lui. Le
premier essai de la maintenance l'a démenti. Arthur, avec le pack v61,
s'est vu refuser la connexion : « Failed to synchronize registry data from
server, closing connection », puis « Votre client n'a pas les mods
suivants… KubeJS — Vous avez besoin de 2001.6.5-build.26 ».

La cause : KubeJS enregistre des entrées dans les registres du jeu, et
Forge synchronise les registres à la connexion. `IGNORESERVERONLY` ne
règle que l'affichage de la vérification de version, pas les registres.
FTB Ranks et FTB Essentials, eux, sont bien passés : seul KubeJS est cité.

La décision d'Arthur : on garde KubeJS et on l'ajoute au pack client,
avec Rhino, sa dépendance. Pas de retour arrière. D'où la v62.

### Les jars du serveur, pas ceux de CurseForge

Les fichiers CurseForge de ces deux versions (KubeJS projet 238086,
fichier 8020595 ; Rhino projet 416294, fichier 6186971) ne sont pas
octet pour octet ceux du serveur, venus du Maven des auteurs : même
build, mais deux empaquetages (horodatage du manifeste, ordre de deux
lignes de l'`accesstransformer.cfg` de KubeJS). Pour que client et serveur
aient les mêmes empreintes SHA-1, les deux jars vont dans
`overrides/mods/`, comme CC: Tweaked, et non dans le manifeste.

### Ce que KubeJS crée côté client

Lu dans son code : un dossier `kubejs/` avec un `README.txt`, des
sous-dossiers vides (`data`, `assets`, `config`), et un `example.js` dans
`startup_scripts` et `client_scripts` qui écrit « Hello, World! » dans
le journal, sans rien montrer au joueur ni toucher aux recettes. Rien à
retirer du pack.

### Publication retenue

La release v62 est en brouillon. Ni publication ni annonce tant que le test
de connexion d'Arthur n'est pas passé.

### 17/12/2026 — port du vocal après la migration

Depuis la migration du serveur par MineStrator (23/11/2026, nouvel id
518423), le port UDP de Simple Voice Chat est **46330**, et non plus
49846. `config/voicechat/voicechat-server.properties` porte `port=46330`
sur le serveur ; `config/README.md` est corrigé. La section « Simple
Voice Chat : le port avant tout » plus haut reste juste sur le principe,
seul le numéro a changé.

### 17/12/2026 — bilans des guides tenus par le bot, format iPhone

- Les sections « Où on en est » des guides ne sont plus écrites à la main pour les boss : le bot Structure poste et réécrit un message « 📍 Où on en est » en bas de #progression (tous les boss) et des salons Twilight, Aether, extensions de l'Aether, Blue Skies, Cataclysm, Mowzie's, Deeper and Darker, Iron's Spells, #donjons-et-butin et #créatures-et-raids (discord-factions, `bilans.js`). Un message à part, parce que les guides sont signés par CV et qu'un bot ne modifie que ses propres messages.
- Non suivis par le bot, laissés au texte des guides : Chevaliers Fantômes, Sculpteur, Conjurer, Œil de la Tempête.
- Tous les blocs de code des guides et du palmarès tiennent en 28 caractères par ligne : au-delà, Discord sur iPhone coupe la ligne et mélange les colonnes.
- Quark : tri d'inventaire et transfert rapide réactivés (`quark-common.toml`), serveur redémarré.

### 18/12/2026 — Immersive Portals retiré (v69)

- Avec un shader Oculus actif, Immersive Portals 3.0.7 (dernière version Forge 1.20.1) appelle `glCopyImageSubData` (OpenGL 4.3) ; macOS s'arrête à 4.1 → crash natif sans rapport. Aucun réglage ne l'évite, et le mod est requis des deux côtés.
- Retiré du serveur (jar dans `/.ai-backups`, snapshot « avant-v69-sans-immersive-portals ») et du pack v69. Portails vanilla ; NetherPortalFix et Passengers Portal Fix restent. Le miroir de Paladin's Furniture redevient décoratif.
