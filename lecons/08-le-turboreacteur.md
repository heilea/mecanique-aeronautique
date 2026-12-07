# Leçon 8 — Le turboréacteur 🔥💨

> ⏱️ 25 minutes · 🎯 Objectif : comprendre ce qu'il y a dans le gros « tube » sous l'aile d'un avion de ligne

![Le turboréacteur](../images/08-turboreacteur.svg)

## 🎈 Le principe : le ballon de baudruche

Gonfle un ballon et lâche-le : l'air **sort par derrière**… et le ballon **file vers l'avant**. 🎈💨
C'est le principe **action ↔ réaction** : si tu **pousses de l'air vers l'arrière**, il te **pousse vers l'avant**.

Un réacteur fait ça **en continu**, avec **des tonnes d'air** par minute.

## 🔁 Les 4 temps… en continu !

Surprise : un réacteur fait **les mêmes 4 étapes** qu'un moteur à pistons (leçon 6). La différence : au lieu de les faire **l'une après l'autre dans un cylindre**, il les fait **toutes en même temps**, chacune **à un endroit différent**, comme une **chaîne de montage**. 🏭

| Étape | Moteur à pistons 🛩️ | Réacteur ✈️ |
|---|---|---|
| ① **Aspirer** | le piston descend | la **soufflante** (le grand ventilateur à l'avant) |
| ② **Comprimer** | le piston remonte | les **compresseurs** : plein de rangées de petites pales qui serrent l'air de plus en plus |
| ③ **Brûler** | la bougie allume, ça explose | la **chambre de combustion** : on injecte du **kérosène** qui brûle **en continu** 🔥 |
| ④ **Détendre / éjecter** | le piston est chassé, puis échappement | les gaz chauds font tourner les **turbines**, puis sortent par la **tuyère** à grande vitesse |

## 🚗 Tu connais déjà… le turbo !

Dans une voiture **turbo**, les gaz d'échappement font tourner une petite **turbine**, qui fait tourner un **compresseur** sur le même axe, qui **gave** le moteur d'air.

Un réacteur, c'est **la même idée en géant** :
- la **turbine** (à l'arrière, dans les gaz chauds) est reliée par un **arbre** au **compresseur** (à l'avant) ;
- les gaz chauds font tourner la turbine → la turbine fait tourner le compresseur → le compresseur envoie de l'air dans la chambre → ça brûle → les gaz chauds font tourner la turbine… 🔁
- Une fois lancé, **ça s'entretient tout seul** tant qu'on met du carburant !

## 🌬️ Le « double flux » : le secret des réacteurs modernes

Regarde l'entrée d'un réacteur d'A320 : tu vois surtout un **énorme ventilateur**, la **soufflante**.
L'air aspiré se sépare en deux :

| Flux | Par où il passe | Rôle |
|---|---|---|
| 🔵 **Flux froid** (secondaire) | **autour** du cœur, sans brûler | il fait **~80 % de la poussée** ! |
| 🔴 **Flux chaud** (primaire) | **dans** le cœur (compresseurs, chambre, turbines) | il fait tourner les turbines… qui font tourner la soufflante |

Sur un A320neo, il passe environ **11 fois plus d'air autour du cœur que dedans** : c'est le **taux de dilution** (on dit 11:1).

🚣 Pourquoi ? Pour avancer en barque, il vaut mieux pousser **beaucoup d'eau doucement** (une grande rame) que **peu d'eau très vite** (une cuillère agitée frénétiquement). Pareil avec l'air : plus de flux froid = **moins de carburant** et **moins de bruit**. 🤫

💡 Au fond, un turbofan c'est… **une hélice carénée**, entraînée par un **petit réacteur** au milieu !

## 🎛️ Ce que le pilote voit sur ses écrans

| Indication | Ça veut dire | 🚗 Équivalent |
|---|---|---|
| **N1** (en %) | vitesse de rotation de la **soufflante** (arbre basse pression) — c'est l'indicateur principal de la **poussée** | le compte-tours |
| **N2** (en %) | vitesse de l'**arbre haute pression** (le cœur) | un 2ᵉ compte-tours |
| **EGT** (°C) | la **température des gaz** à la sortie : on surveille qu'elle ne soit **jamais trop haute** 🌡️ | la température moteur |
| **FF** (*fuel flow*) | la **consommation** en kg/h | la conso instantanée |
| Pression / température **d'huile** | santé du graissage | le voyant d'huile |

Et un ordinateur, le **FADEC**, gère tout : le pilote pousse la manette, et le FADEC dose le carburant au millilitre près. 🚗 C'est le **calculateur moteur** de ta voiture.

## 🔥 Quelques chiffres fous

- 🌡️ Dans la chambre, les gaz dépassent **1 500 °C**… plus chaud que la température de **fusion** du métal des aubes de turbine ! Elles survivent grâce à des **trous minuscules** qui soufflent de l'air plus frais à leur surface, et à un **revêtement céramique**.
- 🌀 Le bout des pales de la soufflante tourne à environ **1 500 km/h** : plus vite que le son !
- 💪 Un réacteur d'A320 pousse environ **12 tonnes**. Les plus gros réacteurs (Boeing 777) dépassent **50 tonnes**.

## 🔑 Le démarrage

1. Le pilote tourne le sélecteur sur **START**.
2. De l'**air comprimé** (venu de l'**APU**, leçon 9) fait tourner un **démarreur pneumatique** → l'arbre HP (N2) se met à tourner.
3. Vers ~20 % de N2 : **kérosène + allumeurs** (de grosses bougies ⚡) → la flamme s'allume.
4. Le moteur **accélère tout seul** jusqu'au **ralenti**. Le démarreur se coupe.

🚗 Même idée que le démarreur de ta voiture… mais à **air** au lieu d'électricité.

## 🔧 Si tu ouvres les capots…

Les grands **capots de soufflante** s'ouvrent comme des **ailes de papillon** 🦋. Dedans, sous le moteur, tu vois le **boîtier d'accessoires** : une boîte d'engrenages entraînée par le moteur, sur laquelle sont branchés :
- ⚡ la **génératrice** (l'électricité de l'avion)
- 💧 la **pompe hydraulique**
- ⛽ la **pompe à carburant** et 🛢️ la **pompe à huile**
- 🔑 le **démarreur**

🚗 C'est exactement comme la **courroie d'accessoires** d'une voiture, qui entraîne l'alternateur, la pompe de direction assistée et la clim !

## ↩️ Les inverseurs de poussée

À l'atterrissage, des **portes** (ou un capot qui **coulisse vers l'arrière**) se déploient et **renvoient le flux froid vers l'avant** → ça aide à **freiner**. 🛑
❗ Le moteur **ne tourne pas à l'envers** : on **dévie** juste l'air.

## 🧑‍🔧 Ce que fait le mécano

- 🔦 **Endoscopie** (*boroscope*) : on glisse une **caméra** par de petits trous pour inspecter les aubes **sans démonter**. C'est une **coloscopie de moteur** 😅
- 🛢️ Vérifier le **niveau d'huile** (après le vol, moteur encore chaud).
- 🐦 Après un **choc d'oiseau** : inspection de la soufflante (les moteurs sont testés en **tirant des oiseaux** dedans au canon pendant leur certification !).
- 🪨 Surveiller les **FOD** (*Foreign Object Damage*) : un boulon ou un caillou aspiré peut abîmer les pales. D'où les **ramassages de débris** sur les parkings.
- 🔄 Un réacteur reste souvent **plusieurs années** sous l'aile avant une grosse révision en atelier. Et quand il faut le **changer**, une équipe peut le faire en **une journée** environ.

## ⚠️ Idées reçues et dangers

- ☠️ Devant un réacteur qui tourne : **zone d'aspiration** (on peut être **aspiré**). Derrière : le **souffle** peut renverser un camion. 🚚💨
- ❌ « Un réacteur brûle tout l'air qu'il avale » → non, la plupart de l'air **ne brûle pas** (le flux froid).
- ❌ « Le turboréacteur, c'est une technologie à part » → c'est un **moteur 4 temps en continu** + un **turbo géant**.

## 🏋️ À toi de jouer

1. Cite dans l'ordre les 4 étapes dans un réacteur.
2. Qui fait tourner le compresseur ?
3. Sur un réacteur moderne, quel flux produit le plus de poussée ?
4. Qu'est-ce que le N1, et pourquoi le pilote le regarde-t-il ?
5. Quel élément de voiture ressemble le plus au boîtier d'accessoires ?
6. À l'atterrissage, le moteur tourne-t-il à l'envers quand on met les inverseurs ?

<details markdown="1">
<summary markdown="span">💡 Voir les réponses</summary>

1. **Aspirer** (soufflante), **comprimer** (compresseurs), **brûler** (chambre), **détendre / éjecter** (turbines, tuyère).
2. La **turbine**, via un **arbre** (comme un turbo de voiture).
3. Le **flux froid** (secondaire), poussé par la soufflante : ~80 %.
4. La vitesse de la **soufflante** en % : c'est l'indicateur principal de la **poussée**.
5. La **courroie d'accessoires** (alternateur, pompes…).
6. **Non** : des portes ou un capot coulissant **dévient** l'air vers l'avant.
</details>

---
⬅️ [Leçon 7](07-lhelice.md) · ➡️ [Leçon 9 : Turbopropulseur, hélico et APU](09-turbopropulseur-et-apu.md) · 🏠 [Sommaire](../README.md)
