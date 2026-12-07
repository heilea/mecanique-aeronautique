# Leçon 9 — Turbopropulseur, hélicoptère et APU 🛩️🚁🔋

> ⏱️ 20 minutes · 🎯 Objectif : voir que le même « cœur » de turbine sert à faire plein de choses différentes

![La famille des turbines](../images/09-famille-turbines.svg)

## 🔥 Un même cœur, plusieurs métiers

À la leçon 8, on a vu le **cœur** d'un réacteur : **comprimer → brûler → détendre**, avec une **turbine** qui récupère de l'énergie.
Ce cœur s'appelle un **générateur de gaz**. Et selon **ce qu'on branche dessus**, on obtient des moteurs très différents :

| On branche… | On obtient… | Exemple |
|---|---|---|
| une **soufflante** | un **turboréacteur** ✈️ | A320 |
| un **réducteur + une hélice** | un **turbopropulseur** 🛩️ | ATR 72 |
| un **réducteur + un rotor** | un **turbomoteur** d'hélicoptère 🚁 | Écureuil (H125) |
| une **génératrice + de l'air** | un **APU** 🔋 | dans la queue de l'A320 |

🚗 C'est comme un même **moteur de base** qu'un constructeur monte dans une citadine, un utilitaire ou un groupe électrogène.

## 🛩️ Le turbopropulseur

Une turbine… qui fait tourner une **hélice**.

- Une **turbine « libre »** (séparée de celle du cœur) récupère presque **toute** l'énergie des gaz.
- Elle tourne à **des dizaines de milliers de tours/minute**, beaucoup trop vite pour une hélice → un **réducteur** (une boîte d'engrenages ⚙️) ralentit la rotation vers **~1 000 à 1 200 tr/min**.
- L'hélice est **à pas variable** (leçon 7) : drapeau en cas de panne, **pas inverse** pour freiner à l'atterrissage.

**Pourquoi des hélices en 2026 ?** 🤔
Sur les **vols courts** (moins de ~1 h), un turbopropulseur consomme **nettement moins** qu'un réacteur. Il vole moins vite (~500 km/h) et moins haut, mais sur un Paris–Nantes, ça ne change presque rien… sauf la **facture de carburant** ⛽.

💡 **Astuce de l'ATR** : il n'a souvent **pas d'APU**. Au sol, il fait tourner son **moteur droit** avec l'hélice **bloquée** par un **frein d'hélice** : c'est le **mode « Hotel »**. Le moteur fournit électricité et air conditionné… sans que l'hélice tourne ! 🏨

| | Moteur à pistons 🛩️ | Turbopropulseur 🛩️ | Turboréacteur ✈️ |
|---|---|---|---|
| Exemple | Cessna 172 | ATR 72 | A320 |
| Vitesse de croisière | ~200 km/h | ~500 km/h | ~830 km/h |
| Altitude typique | 1 à 3 km | 5 à 7 km | 10 à 12 km |
| Carburant | AVGAS (essence) | **kérosène** (Jet A-1) | kérosène (Jet A-1) |
| Points forts | simple, pas cher | économe sur courte distance | rapide, confortable |

⚠️ Une hélice ne veut **pas** dire « vieux moteur à pistons » : un ATR, c'est une **turbine** moderne !

👉 Toute la famille ATR (42 et 72) est détaillée dans la [leçon bonus 19](19-atr-42-et-72.md).

## 🚁 Le turbomoteur d'hélicoptère

Même principe : une turbine libre → un **réducteur** → mais cette fois, le **rotor principal** (les grandes pales au-dessus).

- La pièce maîtresse : la **boîte de transmission principale** (BTP), qui ralentit énormément la rotation et porte **tout le poids** de l'hélico. Elle est surveillée de **très près** (analyse des **particules métalliques** dans l'huile 🔬).
- Le **rotor de queue** empêche l'hélico de **tourner sur lui-même** (le rotor principal fait tourner la cabine dans l'autre sens, par réaction).
- 🇫🇷 Fun fact : la France est l'un des leaders mondiaux des moteurs d'hélicoptères (Safran, près de Pau) et des hélicoptères (Airbus Helicopters, à Marignane).

Les commandes de l'hélico, en bref :
| Commande | Effet |
|---|---|
| **Pas collectif** (levier à gauche) | toutes les pales prennent plus d'angle → l'hélico **monte** ⬆️ |
| **Cyclique** (manche) | le rotor **penche** → l'hélico **avance**, recule, va sur le côté |
| **Palonnier** | règle le rotor de queue → le nez tourne **à gauche/droite** |

## 🔋 L'APU (groupe auxiliaire de puissance)

Un **petit réacteur** caché dans la **queue** de l'avion de ligne. Il ne pousse **pas** l'avion : il fabrique de l'**énergie** quand les gros moteurs sont arrêtés.

| Il fournit… | Pour… |
|---|---|
| ⚡ **Électricité** | les écrans, la lumière, la cuisine (fours, cafetières ☕) |
| 💨 **Air comprimé** | la **climatisation** de la cabine au sol, et le **démarrage des moteurs** (leçon 8) |

- Il démarre grâce aux **batteries** de l'avion.
- En vol, il sert de **secours** (si une génératrice moteur tombe en panne).
- 👀 Repère-le : un **trou d'échappement** au bout de la queue, et une **grille** d'entrée d'air sur le côté du fuselage arrière.
- 👂 Le **sifflement** aigu qu'on entend à l'embarquement, alors que les moteurs sont arrêtés ? C'est souvent l'APU !

🏕️ **Comparaison** : c'est le **groupe électrogène** du camping-car… sauf qu'il produit aussi de l'**air comprimé**.

🌱 Beaucoup d'aéroports **limitent** l'usage de l'APU (bruit, pollution) : l'avion se branche alors sur une **prise électrique au sol** (le **GPU**) et sur un gros **tuyau d'air climatisé** depuis la passerelle.

## ⚠️ Idées reçues

- ❌ « Avion à hélice = vieil avion » → l'ATR est un turbopropulseur moderne, très utilisé.
- ❌ « L'APU, c'est un 3ᵉ moteur pour voler » → il ne pousse pas du tout ! C'est un **générateur**.
- ❌ « Un turbopropulseur, ça roule à l'essence comme le Cessna » → non, au **kérosène**, comme un réacteur.

## 🏋️ À toi de jouer

1. Qu'ont en commun un turboréacteur, un turbopropulseur et un APU ?
2. Pourquoi un turbopropulseur a-t-il besoin d'un réducteur ?
3. Pourquoi les compagnies utilisent-elles encore des ATR sur les vols courts ?
4. Quelles sont les 2 choses que fournit l'APU ?
5. Sur un hélico, quelle commande fait monter l'appareil ?
6. Un ATR au parking a un moteur qui tourne mais une hélice immobile. Panne ?

<details markdown="1">
<summary markdown="span">💡 Voir les réponses</summary>

1. Le même **cœur** (générateur de gaz) : comprimer, brûler, détendre dans une turbine.
2. Parce que la turbine tourne **beaucoup trop vite** pour une hélice : le réducteur ralentit la rotation.
3. Parce que sur les vols courts, il consomme **nettement moins** de carburant.
4. De l'**électricité** ⚡ et de l'**air comprimé** 💨.
5. Le **pas collectif**.
6. Non ! C'est le **mode Hotel** : le moteur droit tourne, l'hélice est bloquée par le **frein d'hélice**, et le moteur sert d'APU. 🏨
</details>

---
⬅️ [Leçon 8](08-le-turboreacteur.md) · ➡️ [Leçon 10 : Le carburant](10-le-carburant.md) · 🏠 [Sommaire](../README.md)
