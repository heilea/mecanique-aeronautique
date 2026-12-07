# Leçon 15 — Instruments et avionique 🖥️📡

> ⏱️ 25 minutes · 🎯 Objectif : comprendre comment l'avion « sait » sa vitesse, son altitude et sa position, et ce que sont les boîtes électroniques

![Les instruments](../images/15-instruments.svg)

## 🌬️ Mesurer avec l'air : le circuit Pitot-statique

Trois instruments essentiels fonctionnent **uniquement avec la pression de l'air**, sans aucune électronique (sur les vieux avions).

| Capteur | Où ? | Ce qu'il mesure |
|---|---|---|
| **Tube de Pitot** | un petit tube en « L » qui dépasse **sous le nez** (ou sous l'aile du Cessna), ouvert **vers l'avant** | la pression de l'air qui **arrive dessus** (plus on va vite, plus ça pousse) |
| **Prises statiques** | de petits **trous** affleurants sur le côté du fuselage | la pression de l'air **ambiant** (qui baisse quand on monte) |

✋🚗 **Le tube de Pitot, c'est ta main par la fenêtre** (leçon 2) : plus la voiture va vite, plus l'air pousse fort sur ta paume.

| Instrument | Utilise | Principe |
|---|---|---|
| **Anémomètre** (vitesse) | Pitot **et** statique | la **différence** entre les deux = la vitesse |
| **Altimètre** | statique | c'est un **baromètre** gradué en pieds ! La pression baisse quand on monte |
| **Variomètre** | statique | mesure si la pression **change** → on monte ⬆️ ou on descend ⬇️ |

🧑‍🔧 **Pourquoi c'est vital pour le mécano** : si un tube de Pitot ou une prise statique est **bouché**, les instruments **mentent**. Des accidents réels ont été causés par un **nid d'insectes** dans un tube de Pitot, par de la **glace**, ou par du **ruban adhésif** oublié sur des prises statiques après un **lavage** de l'avion. 😱
➡️ C'est pour ça que :
- au parking, on met des **caches** sur les tubes, avec des **flammes rouges** « **REMOVE BEFORE FLIGHT** » 🚩 bien visibles ;
- les tubes de Pitot sont **chauffés** électriquement en vol (ne les touche jamais au sol, ça **brûle** 🔥) ;
- après un lavage, on vérifie que **tout est retiré**.

## 🪀 Mesurer avec une toupie : les gyroscopes

Une **toupie** qui tourne très vite **garde sa direction** dans l'espace, quoi que fasse l'avion autour. 🚲 Comme une **roue de vélo** qui tourne vite et reste droite.

| Instrument | Il indique |
|---|---|
| **Horizon artificiel** | l'**assiette** : le nez est-il en haut, en bas ? les ailes sont-elles penchées ? (indispensable dans les nuages ☁️) |
| **Conservateur de cap** | la **direction** (Nord, Sud…) de façon stable |
| **Indicateur de virage** | si on tourne, et si le virage est bien **coordonné** (la « bille ») |

📱 Aujourd'hui, les toupies mécaniques sont remplacées par des **capteurs électroniques** (comme ceux qui font **pivoter l'écran** de ton téléphone !) ou, sur les avions de ligne, par des **gyroscopes laser** ultra-précis.

## 🖥️ Le « glass cockpit » : tout sur des écrans

Les 6 cadrans du Cessna se retrouvent **sur un seul écran**, le **PFD** (*Primary Flight Display*) :
- 🔵 **vitesse** sur une **bande à gauche** ;
- 🟣 **horizon** au **milieu** ;
- 🔵 **altitude** sur une **bande à droite** ;
- 🟣 **cap** **en bas**.

Sur un A320, il y a **6 écrans** :

| Écran | Rôle | 🚗 Comme… |
|---|---|---|
| **PFD** (×2, un par pilote) | pilotage : vitesse, altitude, horizon | le compteur de vitesse |
| **ND** (×2) | navigation : la carte, la route, la météo du radar | le **GPS** de la voiture |
| **ECAM** (×2, au centre) | moteurs, carburant, et **toutes les alarmes** avec la marche à suivre | le **tableau de bord** avec ses voyants… mais qui t'explique **quoi faire** |

Même un Cessna récent peut avoir un glass cockpit (le célèbre *Garmin G1000*).

## 🤖 Pilote automatique et ordinateur de navigation

| Système | Ce qu'il fait | 🚗 Comme… |
|---|---|---|
| **Pilote automatique** | tient le cap, l'altitude, suit la route | le **maintien de voie** |
| **Auto-manette** (*autothrust*) | gère la poussée pour tenir une vitesse | le **régulateur de vitesse** |
| **FMS** | l'ordinateur où l'on rentre **tout le trajet** : il calcule la route, le carburant, les horaires | **Waze** 🗺️ |

Sur un avion de ligne, le pilote auto est branché **la plupart du vol** ; il peut même **atterrir tout seul** par brouillard (sur des pistes équipées). Mais ce sont toujours les **pilotes** qui décident et **surveillent**. Le décollage, lui, est **manuel**.

## 📡 Les radios et la navigation

| Équipement | Rôle |
|---|---|
| **Radio VHF** 📻 | parler avec le contrôle aérien |
| **Transpondeur** | répond aux radars au sol avec un **code** à 4 chiffres + l'altitude : l'avion apparaît sur l'écran du contrôleur |
| **GPS** 🛰️ | la position, comme partout |
| **ILS** | des antennes au bout de la piste envoient un **faisceau** qui guide l'avion jusqu'au sol, même sans visibilité |
| **TCAS** | les avions **se parlent** entre eux : en cas de risque de collision, une voix ordonne « *CLIMB !* » à l'un et « *DESCEND !* » à l'autre |
| **Radar météo** | dans le **nez** (sous le radôme, leçon 1) : il voit les orages ⛈️ |
| **Balise de détresse** (ELT) | émet automatiquement en cas de crash pour qu'on retrouve l'avion |

## 🟧 Les boîtes noires… qui sont orange !

Il y en a **deux**, dans la **queue** (la partie qui résiste le mieux aux chocs) :
- 🎙️ le **CVR** enregistre les **voix et sons** du cockpit ;
- 📊 le **FDR** enregistre des **milliers de paramètres** (vitesse, altitude, position des commandes…).

Elles sont **orange vif** pour qu'on les **retrouve** facilement, résistent à un **choc énorme** et à un **feu violent**, et ont une **balise** qui « ping » sous l'eau pendant des semaines. 🌊

## 🧑‍🔧 Le mécano avionique (B2)

- 📦 L'avionique d'un avion de ligne est rangée dans des **boîtiers** standardisés, sur des **étagères** dans la **soute électronique** (sous le cockpit). Un boîtier en panne ? On le **débranche** et on en **remplace** un neuf en quelques minutes : ce sont des **LRU** (éléments remplaçables en ligne). Le boîtier défectueux part en atelier.
- 🔌 L'avion a un **système de maintenance** intégré qui enregistre les pannes : le mécano le consulte sur un écran du cockpit. 🚗 C'est la **valise de diagnostic** (prise OBD) de ta voiture !
- 🌬️ **Tester le circuit Pitot-statique** : on branche un appareil qui simule la vitesse et l'altitude, et on vérifie que les instruments affichent la bonne valeur.
- 💾 **Télécharger les données** de vol pour les analyses (et vérifier que les boîtes noires fonctionnent).

## ⚠️ Idées reçues

- ❌ « Les boîtes noires sont noires » → elles sont **orange** 🟧.
- ❌ « Le pilote automatique fait tout » → il **exécute** ; les pilotes **programment, surveillent et reprennent la main**.
- ❌ « L'altimètre mesure la distance jusqu'au sol » → l'altimètre normal mesure la **pression de l'air** (il faut le **régler** selon la météo du jour). Seul le **radioaltimètre** (une petite radio qui envoie un signal vers le sol et attend l'écho) mesure la vraie hauteur au-dessus du sol, utile près de l'atterrissage.

## 🏋️ À toi de jouer

1. Quels sont les deux capteurs du circuit Pitot-statique, et où sont-ils ?
2. L'altimètre, au fond, c'est quel appareil de météo ?
3. Pourquoi met-on des caches avec des flammes rouges sur les tubes de Pitot au parking ?
4. Qu'est-ce qu'un PFD ? Où y lit-on la vitesse ?
5. Quel système fait dire « CLIMB ! » à un avion ?
6. De quelle couleur sont les boîtes noires, et pourquoi ?
7. Quel outil de garagiste ressemble au système de maintenance intégré d'un A320 ?

<details markdown="1">
<summary markdown="span">💡 Voir les réponses</summary>

1. Le **tube de Pitot** (sous le nez, ouvert vers l'avant) et les **prises statiques** (petits trous sur le côté du fuselage).
2. Un **baromètre**.
3. Pour éviter que des **insectes** ou de la saleté les bouchent ; les flammes rouges rappellent de les **retirer avant le vol**.
4. L'écran de pilotage principal ; la vitesse est sur la **bande de gauche**.
5. Le **TCAS** (anticollision).
6. **Orange**, pour qu'on les **retrouve** facilement.
7. La **valise de diagnostic** branchée sur la prise OBD.
</details>

---
⬅️ [Leçon 14](14-air-et-pressurisation.md) · ➡️ [Leçon 16 : Givre, feu et lumières](16-givre-feu-et-lumieres.md) · 🏠 [Sommaire](../README.md)
