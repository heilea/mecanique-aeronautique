# Leçon 12 — L'électricité de bord ⚡

> ⏱️ 20 minutes · 🎯 Objectif : savoir d'où vient le courant dans un avion, et ce qui se passe quand une source tombe en panne

![L'électricité](../images/12-electricite.svg)

## 🛩️ Le Cessna : comme ta voiture

Dans un petit avion, c'est **exactement le système d'une voiture** :

| Pièce | Rôle | 🚗 Dans ta voiture |
|---|---|---|
| **Alternateur** (entraîné par une courroie) | produit le courant quand le moteur tourne | pareil |
| **Batterie** (12 ou 24 V) | démarre le moteur, sert de secours | pareil |
| **Interrupteur général** (*master*) | allume / coupe tout le circuit | la clé de contact |
| **Disjoncteurs** | protègent chaque circuit : un petit bouton qui **ressort** en cas de problème | les **fusibles** (ou ton tableau électrique à la maison 🏠) |

⚠️ Rappel de la leçon 6 : l'**allumage** du moteur ne dépend **pas** de ce circuit (ce sont les **magnétos**). Si toute l'électricité tombe en panne, le moteur **continue de tourner** !

## ✈️ L'avion de ligne : deux sortes de courant

| | Courant **alternatif** (AC) | Courant **continu** (DC) |
|---|---|---|
| Tension | **115 V**, **400 Hz** | **28 V** |
| 🏠 Comparaison | ta maison : 230 V, 50 Hz | une batterie de camion (24 V) |
| Pour… | les **gros** consommateurs : cuisines, pompes, chauffage des pare-brise | les choses **vitales** : écrans, calculateurs, radios |

💡 **Pourquoi 400 Hz** et pas 50 Hz comme à la maison ? Parce qu'à 400 Hz, les **transformateurs et moteurs électriques** peuvent être **beaucoup plus petits et plus légers**. En avion, chaque kilo compte ! 🪶

Le **TR** (transformateur-redresseur) transforme l'AC en DC, comme le **chargeur** de ton téléphone transforme le 230 V de la prise en 5 V. 🔌

## 🔌 D'où vient le courant ?

| Source | Quand | Remarque |
|---|---|---|
| ⚙️ **Génératrices moteur** (une par moteur) | en vol, normalement | la source **principale** |
| 🔋 **Génératrice de l'APU** | au sol, ou en secours en vol | leçon 9 |
| 🔌 **Prise de sol** (GPU) | au parking | un gros câble branché **sous le nez** de l'avion |
| 🌀 **Générateur de secours** | si toutes les génératrices sont perdues | entraîné par l'**éolienne de secours** (RAT, leçon 11) |
| 🔋🔋 **Batteries** | pour démarrer l'APU, et en **tout dernier** secours | elles ne tiennent que **peu de temps** |

### 🎛️ Le casse-tête de la fréquence (IDG)

Le moteur tourne plus ou moins vite selon la phase de vol… mais le courant doit **toujours** être à **400 Hz**.
Sur l'A320, chaque génératrice est donc précédée d'une sorte de **boîte de vitesses automatique** 🚗 qui la fait tourner à **vitesse constante**, quelle que soit la vitesse du moteur. L'ensemble s'appelle l'**IDG**.

Anecdote : si une IDG chauffe trop, le pilote peut la **débrayer** d'un bouton… mais **seul un mécano au sol** peut la réembrayer. 🔧

## 🧠 Quand une source tombe en panne

L'avion **réorganise tout seul** ses circuits (des « contacteurs » basculent) :
1. Une génératrice tombe en panne → l'**autre** (ou celle de l'APU) alimente **tout l'avion**.
2. S'il manque de puissance, l'avion **déleste** : il coupe d'abord ce qui n'est **pas vital**… et le premier sacrifié, ce sont… les **cuisines** ! ☕❌ (Pas de café, mais l'avion vole normalement 😄)
3. Si **tout** est perdu : l'éolienne de secours sort et alimente les **équipements essentiels** (quelques écrans, une radio, les commandes de vol).

## 🔋 Les chiffres

- Une génératrice d'A320 : environ **90 kVA** (de quoi alimenter une dizaine de maisons 🏠).
- Le **Boeing 787**, « l'avion électrique », a **6 grosses génératrices** et dépasse **1 mégawatt** au total : chez lui, même la pressurisation et le dégivrage des ailes sont **électriques**.
- Un **A380** contient environ **500 km de câbles** ! 🧵

## 👀 À observer : les petites « antennes » au bord des ailes

Regarde le **bord de fuite** des ailes et de l'empennage : il y a de petites **tiges noires** pointues.
Ce sont des **déperditeurs d'électricité statique**. En frottant contre l'air (et la pluie, la neige), l'avion **se charge** d'électricité statique, comme un pull en laine 🧶. Ces tiges la **relâchent** doucement dans l'air… sinon, ça ferait **grésiller les radios** !

Et entre les pièces mobiles (gouvernes, volets…), des **tresses métalliques** relient tout pour que l'avion reste au **même potentiel** électrique partout.

## 🧑‍🔧 Ce que fait le mécano (spécialiste avionique)

- 🔍 Inspecter les **faisceaux de câbles** : un câble qui **frotte** contre la structure finit par s'user et faire un **court-circuit** (cause de plusieurs incendies dans l'histoire).
- 🔌 Vérifier les **connecteurs** (corrosion, broches tordues).
- 🔋 Contrôler et remplacer les **batteries**.
- 🏷️ **Sécurité** : avant de travailler sur un circuit, il **tire le disjoncteur** et y met une **bague de verrouillage** + une **étiquette** pour que personne ne le réenclenche par erreur. ⚠️

En aviation, il y a deux grandes spécialités de mécanos : **B1** (mécanique, moteurs, structure) et **B2** (avionique : électricité, électronique, instruments). On en reparle à la leçon 17.

## ⚠️ Idées reçues

- ❌ « L'électricité de l'avion vient des batteries » → les batteries servent surtout à **démarrer l'APU** et en **dernier secours**. Le courant vient des **génératrices**.
- ❌ « Si les génératrices tombent en panne, l'avion tombe » → il reste l'**éolienne de secours** et les batteries, et les commandes essentielles restent alimentées.
- ❌ « Les tiges au bord des ailes sont des antennes radio » → ce sont des **déperditeurs d'électricité statique**.

## 🏋️ À toi de jouer

1. Dans un Cessna, si l'alternateur tombe en panne, le moteur s'arrête-t-il ?
2. Quelles sont les 2 tensions d'un avion de ligne ?
3. Pourquoi utiliser du 400 Hz ?
4. Un A320 perd une génératrice. Quel équipement risque d'être coupé en premier ?
5. À quoi sert l'IDG ?
6. Qu'est-ce que les petites tiges noires au bord de fuite des ailes ?

<details markdown="1">
<summary markdown="span">💡 Voir les réponses</summary>

1. **Non** : l'allumage vient des **magnétos**, indépendantes. La batterie alimente encore la radio un moment.
2. **115 V AC** (400 Hz) et **28 V DC**.
3. Les transformateurs et moteurs électriques sont **plus petits et plus légers**.
4. Les **cuisines** (fours, cafetières) : on **déleste** d'abord ce qui n'est pas vital.
5. À faire tourner la génératrice à **vitesse constante** (donc un courant toujours à 400 Hz), quel que soit le régime du moteur.
6. Des **déperditeurs d'électricité statique** : ils évacuent l'électricité accumulée par le frottement de l'air.
</details>

---
⬅️ [Leçon 11](11-lhydraulique.md) · ➡️ [Leçon 13 : Le train et les freins](13-train-et-freins.md) · 🏠 [Sommaire](../README.md)
