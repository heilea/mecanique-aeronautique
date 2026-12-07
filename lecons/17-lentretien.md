# Leçon 17 — L'entretien des avions 🧑‍🔧📋

> ⏱️ 25 minutes · 🎯 Objectif : comprendre comment on garde un avion en parfait état, qui a le droit d'y toucher, et pourquoi tout est écrit

![L'escalier de l'entretien](../images/17-entretien.svg)

## 🚗 vs ✈️ La grande différence

Ta voiture, tu l'entretiens **quand tu y penses** 😅 et tu la répares **quand elle tombe en panne**.
Un avion, c'est l'inverse : on fait surtout de l'entretien **préventif**, **programmé à l'avance**, pour que la panne **n'arrive jamais**.

## 🪜 Les niveaux de visite

| Visite | Quand ? (A320, ordres de grandeur) | Durée | Ce qu'on fait | 🚗 Comme… |
|---|---|---|---|---|
| 👀 **Tour avion** | avant **chaque vol** | 10 à 30 min | un tour à pied : pneus, fuites, trappes fermées, sondes libres… (leçon 18) | le coup d'œil aux pneus |
| 🔦 **Journalière** | tous les 1 à 2 jours | 1 à 2 h | niveaux (huile, hydraulique), pneus, freins, état général | vérifier les niveaux |
| 🔧 **Visite A** | ~toutes les **750 heures** de vol | une **nuit** | inspections plus poussées, graissage, filtres, tests | la **vidange** |
| 🛠️ **Visite C** | tous les ~**2 ans** | 1 à 3 **semaines** en hangar | on ouvre beaucoup de trappes, on inspecte la structure, on teste tous les systèmes | la **grosse révision** |
| 🏗️ **Grande visite** | tous les ~**6 à 12 ans** | 1 à 2 **mois** | l'avion est **presque entièrement démonté** : sièges, planchers, peinture… On inspecte **chaque recoin** de la structure | une **restauration** complète |

💡 On compte en **heures de vol**, en **cycles** (décollages-atterrissages, leçon 5) et en **temps calendaire** : c'est la **première limite atteinte** qui déclenche la visite.

## ⏳ Trois façons d'entretenir une pièce

| Stratégie | Principe | Exemple |
|---|---|---|
| ⏰ **Durée de vie fixe** | on change la pièce à une date ou un nombre de cycles précis, **même si elle a l'air parfaite** | les **disques de turbine** du réacteur, certaines pièces du train |
| 🔍 **Selon l'état** | on **inspecte** régulièrement, et on change seulement si c'est usé | **freins** (témoin d'usure), **pneus** |
| 📈 **Surveillance** | on laisse la pièce tourner, et on surveille ses **données** pour voir si elle se dégrade | **moteurs** (températures, vibrations envoyées par l'avion en temps réel 📡) |

🚗 Pour ta voiture : la **courroie de distribution** se change à kilométrage fixe (durée de vie fixe), les **plaquettes** quand elles sont usées (selon l'état), et le **voyant moteur** surveille le reste.

## 🎓 Qui a le droit de toucher un avion ?

On ne s'improvise pas mécano avion ! En Europe, il faut une **licence** (règles de l'EASA, l'agence européenne) :

| Licence | Spécialité |
|---|---|
| **A** | les tâches simples en escale (changer une roue, une ampoule…) |
| **B1** | la **mécanique** : structure, moteurs, hydraulique, carburant… |
| **B2** | l'**avionique** : électricité, électronique, instruments, radios |
| **C** | la **coordination** des grandes visites en hangar |

Et les mécanos doivent travailler dans un **atelier agréé** (en Europe, on parle d'organisme « **Part-145** »).
🇫🇷 En France, on y entre souvent par un **Bac Pro** ou un **BTS aéronautique**, puis de l'expérience et des **qualifications** par type d'avion (A320, ATR…).

✍️ **La signature magique** : après une intervention, l'avion ne peut **pas** repartir tant qu'un mécano habilité n'a pas **signé** une **approbation pour remise en service** (l'**APRS**). En signant, il **engage sa responsabilité** : « cet avion est apte au vol ». 🖊️

## 📚 La documentation : on ne travaille jamais de mémoire

| Document | C'est quoi | 🚗 Comme… |
|---|---|---|
| **AMM** (manuel de maintenance) | **chaque tâche** décrite étape par étape : outils, couples de serrage, tests à faire | la **Revue Technique Automobile** |
| **IPC** (catalogue des pièces) | la référence **exacte** de chaque vis, joint, boîtier | le catalogue de pièces du garage |
| **Schémas électriques** | tous les fils, tous les connecteurs | le schéma électrique de la RTA |
| **SRM** (réparations structurales) | ce qu'on a le droit de réparer, et comment (ex. une bosse, leçon 5) | — |
| **MEL** (liste minimale d'équipements) | ce qui peut être **en panne** sans empêcher de voler (et sous quelles conditions) | — |

🔑 **Règle d'or** : la doc est **ouverte** pendant le travail, même pour une tâche faite 100 fois.

### 🟡 La MEL, concrètement
Un avion avec **une** pompe à carburant en panne sur deux peut parfois voler, **avec conditions**, et doit être réparé dans un **délai** fixé (quelques jours). Une **machine à café** en panne ? Pas grave. ☕ Un **frein** ou une **alarme incendie** ? Pas question !
🚗 C'est comme ta voiture : tu peux rouler avec la **clim** en panne, pas avec les **freins**.

## 🔩 Traçabilité et rigueur

- 🏷️ **Chaque pièce** montée sur un avion a ses **papiers** (un certificat qui prouve d'où elle vient et qu'elle est bonne). Une pièce sans papiers = une pièce **interdite** (risque de **contrefaçon**).
- 🧰 **Le contrôle des outils** : les outils sont rangés sur des **panneaux à silhouettes** (chaque outil a sa forme dessinée). En fin de travail, on vérifie qu'**aucun outil ne manque**… et qu'il n'a donc pas été **oublié dans un moteur** ! 😱
- 👥 **Double inspection** pour les tâches critiques (commandes de vol, leçon 3) : une **deuxième personne** vérifie.
- 🧠 **Facteurs humains** : la **fatigue**, la **pression du temps**, la **routine**, les **mauvaises transmissions** entre équipes… sont les causes classiques d'erreurs. Les mécanos sont **formés** à les reconnaître.

## 🌙 Une nuit de mécano en escale (exemple)

| Heure | Ce qui se passe |
|---|---|
| 22h00 | L'A320 se pose, dernier vol de la journée. Le mécano lit le **carnet de bord technique** (*techlog*) où les pilotes ont noté : « *feu de navigation gauche HS* », « *lavabo arrière bouché* ». |
| 22h30 | Visite journalière : pneus, freins (un **témoin d'usure** est presque à fleur sur la roue n°3 → **changement de frein** prévu), niveaux d'huile moteur. |
| 23h30 | Changement de l'**ampoule** du feu de navigation (doc AMM ouverte), **test** : ✅ |
| 01h00 | Changement de la **roue et du frein n°3** : cric, couples de serrage, test des freins. ✅ |
| 03h00 | Le lavabo : non vital → **reporté** selon la MEL (réparation à faire sous quelques jours), avec une étiquette « hors service ». |
| 05h00 | Tout est noté et **signé** dans le techlog. **APRS** signée ✍️ |
| 06h15 | L'avion décolle avec ses premiers passagers… qui ne sauront jamais tout ça. 😊✈️ |

## ⚠️ Idées reçues

- ❌ « On répare un avion quand il tombe en panne » → l'essentiel est **préventif**, programmé.
- ❌ « Un mécano avion répare tout » → il y a des **spécialités** (B1, B2) et des **qualifications par type d'avion**.
- ❌ « Un vieil avion est forcément moins sûr » → un vieil avion **bien entretenu** est sûr ; ce qui compte, c'est le **suivi** (heures, cycles, inspections).

## 🏋️ À toi de jouer

1. Classe du plus fréquent au plus rare : visite C, tour avion, grande visite, visite A.
2. Pourquoi change-t-on un disque de turbine qui a l'air parfait ?
3. Quelle licence faut-il pour travailler sur les radios et l'électronique ?
4. Qu'est-ce qu'une APRS, et qui la signe ?
5. À quoi sert la MEL ? Donne un exemple de panne acceptable et un exemple inacceptable.
6. Pourquoi les outils sont-ils rangés sur des panneaux à silhouettes ?
7. Quel document de garage ressemble à l'AMM ?

<details markdown="1">
<summary markdown="span">💡 Voir les réponses</summary>

1. **Tour avion** → **visite A** → **visite C** → **grande visite**.
2. Parce que c'est une pièce à **durée de vie fixe** : la **fatigue** du métal est invisible, et une rupture serait catastrophique.
3. La licence **B2** (avionique).
4. L'**approbation pour remise en service** : un mécano **habilité** la signe pour déclarer l'avion **apte au vol** après une intervention.
5. Elle liste ce qui peut être **en panne** sans empêcher de voler, avec conditions et délais. Acceptable : une machine à café, un lavabo. Inacceptable : un frein, la détection incendie.
6. Pour voir **immédiatement** s'il manque un outil… et ne jamais en **oublier** un dans l'avion.
7. La **Revue Technique Automobile** (RTA).
</details>

---
⬅️ [Leçon 16](16-givre-feu-et-lumieres.md) · ➡️ [Leçon 18 : Mini-projet, le tour avion](18-mini-projet-tour-avion.md) · 🏠 [Sommaire](../README.md)
