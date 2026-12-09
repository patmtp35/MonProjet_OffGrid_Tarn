# Garage Tarn — installation 100 % off-grid

Ma petite maison autonome dans le Tarn : une résidence secondaire **sans aucun raccordement au réseau EDF**, alimentée uniquement par le solaire, avec supervision sous Home Assistant.

Ce dépôt documente l'installation telle qu'elle est aujourd'hui (**V1.5**) et la suite prévue (**V2**), au fil de son évolution.

> Dernière mise à jour : 9 décembre 2026 — état **V1.5** (en cours d'élaboration)

---

## 1. Le projet en bref

| | |
|---|---|
| **Site** | Chalet de vacances dans le Tarn, occupation saisonnière, ~1000 m d'altitude |
| **Objectif** | Électricité 100 % solaire, fiable, peu de maintenance, supervisée à distance |
| **Réseau électrique** | Aucun (pas d'EDF, pas de groupe en fonctionnement normal) |
| **Secours** | Aucun en V1.5. Un petit groupe Parkside (≈ 1000 W continu, à confirmer sur la plaque) est prévu avec la V2, uniquement si les jours gris s'enchaînent |
| **Batteries (V1.5)** | 6× 12 V / 200 Ah gel en 2S3P → 24 V / 600 Ah nominal, ~10 ans |
| **Tension du système** | 24 V |
| **Supervision** | Home Assistant (HA Green) + ESPHome + Zigbee2MQTT |

### Charges principales

Aspirateur (~800 W), petit micro-ondes, réfrigérateur, cafetière 750 W, sanibroyeur 400 W, plus l'éclairage et l'électronique.

Le « talon » en occupation est estimé à 80–100 W (frigo compris), valeur à confirmer par mesure. Hors occupation, Home Assistant relève seulement 2 à 8 W au repos. La nuit, l'électronique du système (Epever, BMV, balancer, ESP) consomme environ 19 W.

### Contraintes qui guident les choix

- Pas de réseau de secours : tout doit tenir sur la batterie et le soleil.
- Installation souvent sans personne sur place : sécurité d'abord, protections matérielles plutôt que logicielles.
- Hiver rude, neige : structures de panneaux pensées pour être rabattues.
- Budget maîtrisé : réemploi de matériel, composants ESPHome maison.

### Deux modes de fonctionnement

| Période | Ce qui tourne |
|---|---|
| **Occupation** (printemps à automne) | L'installation principale 24 V (V1.5 aujourd'hui), avec tout ce qu'elle alimente |
| **Hiver, chalet fermé** | L'installation principale est **entièrement coupée**. Seule la **mini installation 12 V** reste en service, sans aucun lien avec le 24 V, pour alimenter Home Assistant, une caméra et un galet 4G (section 3.7) |

Conséquence : en hiver, les capteurs de l'installation 24 V (BMV, etc.) apparaissent « indisponibles » dans Home Assistant, c'est normal.

---

## 2. Versions

| Version | État | Contenu |
|---|---|---|
| **V1** | Historique | Pool gel 24 V, Epever UP1500 + eSmart3 + SmartSolar 100/30. D'après la photo, pas encore de GTN-1000 ni de tableau garage |
| **V1.5** | **En service (actuelle)** | Pool gel 24 V, Epever UP1500 + eSmart3 + SmartSolar 100/30, GTN-1000 en appoint, routeur solaire, HA |
| **V2** | Prévue | 2× batteries LiFePO4 Cloud Energy 24 V 150 Ah en parallèle, Victron EasySolar-II GX 24/3000 |

### Photos du tableau

| **V1.5 (actuelle)** | **V1 (historique)** |
|:---:|:---:|
| <img src="images/v1-5-tableau-garage.jpg" alt="Tableau de la V1.5 : GTN-1000, Epever UP1500, eSmart3, SmartSolar 100/30, tableau garage" width="420"> | <img src="images/v1-tableau-garage.jpg" alt="Tableau de la V1 : Epever UP1500, eSmart3, SmartSolar 100/30, combiner PV HA-8Ways" width="420"> |

De gauche à droite et de haut en bas sur la V1.5 : tableau garage, combiner PV, sectionneurs DC, SmartSolar 100/30, GTN-1000, Epever UP1500, eSmart3, équilibreur, busbars et shunt, Shelly EM.

---

## 3. État des lieux V1.5

### 3.1 Stockage

- **Pool gel** : 6 batteries 12 V / 200 Ah en 2S3P, soit 24 V / 600 Ah nominal (~14,4 kWh nominaux). Âge d'environ 10 ans : la capacité réelle est inférieure, estimée à 4–5 kWh utilisables.
- **Moniteur de batterie Victron (BMV, Bluetooth)** : capacité programmée à 550 Ah, valeur volontairement inférieure aux 600 Ah de la plaque pour tenir compte de l'âge du pack.
- **Équilibreur Victron** sur les points milieux du 2S3P (un seul pour les trois branches). Il ne rattrape pas une batterie vraiment vieillie, il peut masquer un défaut.
- **Comportement observé** : tension qui retombe d'environ 25 V à environ 23 V à l'aube pour un courant de seulement −0,8 A, puis remonte dès que le solaire revient. Cause non identifiée à ce jour (voir points ouverts).

### 3.2 Production photovoltaïque

Trois contrôleurs MPPT travaillent sur le même busbar, avec leurs propres champs de panneaux.

| Contrôleur | Limites | Panneaux raccordés |
|---|---|---|
| **eSmart3 40 A MPPT** | 150 V max, 40 A | 2× **Bourgeois 515 BC** (BGPV54G12RT-515BVBFTBN) en série : 1030 Wc, Voc 81,5 V, Isc 15,83 A |
| **Epever UP1500-M3222** (onduleur-chargeur) | 100 V max, 30 A | 2× **LDK-205P-18** en série (Voc 66 V, Isc 8,36 A) |
| **Victron SmartSolar 100/30** | 100 V max, 30 A | Installé, entrée PV libre aux derniers relevés. Projet : 2 LDK en série |

**Chaîne eSmart3** (câble 4 mm², 4 m) :
Bourgeois (série) → combiner HA-8Ways (fusibles PV 25 A, 2 parafoudres BDP-40) → disjoncteur DC NKB3-63DC 50 A → eSmart3.
Les 2 panneaux dépassent le courant du régulateur par grand soleil : écrêtage possible, sans danger.

**Chaîne Epever** : 2 LDK (série) → sectionneur DC LQB1-63Z 32 A → Epever. Mesuré par temps nuageux : 61,4 V / 4 A / 160 W.

Les LDK ont plus de 15 ans et produisent peu. Un disjoncteur C30 (YJB1Z-63) est disponible pour équiper l'entrée du Victron.

Ordre de démarrage appliqué sur les trois contrôleurs : **batterie d'abord, PV ensuite**.

### 3.3 Réglages de charge du pool gel

Trois contrôleurs sur un bus commun doivent charger selon le même profil, sinon celui qui a la consigne la plus haute impose la tension.

| | Epever | eSmart3 | Victron 100/30 |
|---|---|---|---|
| Absorption | 28,4 V | 28,4 V (profil GEL figé) | 28,4 V (cible, était 28,6 V) |
| Float | 27,6 V | 27,6 V | 27,6 V |
| Égalisation | aucune (profil GEL) | 0 min | désactivée |
| Courant de charge max | 50 A total (PV 30 A) | 40 A | 30 A |
| Compensation en température | non | non | coupée (cible, était −32,4 mV/°C) |

Autres valeurs cibles :
- BMV : tension chargée 27,1 V (était 26,4 V), courant de queue 1,5 %.
- Epever : coupure basse 22,8 V (était 21,6 V).

Ce sont des valeurs cibles : leur application sur les appareils reste à confirmer, en particulier l'enregistrement de l'égalisation à 0 sur l'eSmart3.

### 3.4 Conversion et distribution AC

- **Epever UP1500** : produit le 230 V de la maison (jusqu'à 1200 W). C'est la seule source du tableau.
- **Soyosource GTN-1000** : injecteur utilisé en **appoint ponctuel (« boost »)** pour les grosses charges. Il est piloté par un ESP (compteur virtuel RS485, module « SoyoSource Display & RS485 ») qui lit la puissance sur la ligne de l'Epever. Il ne produit qu'au-delà d'environ 950 W et ne doit **jamais injecter dans l'Epever**.
- **Mesure** : Shelly EM gen 1, une pince sur la ligne venant de l'Epever, une sur la phase du GTN. La consommation maison est la somme des deux.
- **Tableau garage** (3 m du tableau maison, câble 4 mm²) : différentiel 30 mA 2P 40 A type A en tête, départ C20 vers la maison, départ C10 vers une prise dédiée au GTN-1000. Piquet de terre commun maison/garage, refait avec la liaison garage – tableau maison (résistance de terre non encore mesurée).

### 3.5 Routeurs solaires (dérivation du surplus)

Deux routeurs indépendants, tous deux issus du travail de SeByDocKy, lisent la batterie en Bluetooth (annonces Victron) sans dépendre de Home Assistant. Ils dévient le surplus solaire vers une résistance quand la batterie est pleine.

**offsr** : ESP32, DAC GP8403 (0–10 V), SSR à angle de phase LSA, PZEM-004T pour le retour de puissance réelle.
- Composant ESPHome `offsr`, adapté au 24 V (puis 12/24/48 V sélectionnable à la volée).
- Charge actuelle (V1.5) : radiateur à bain d'huile à thermostat mécanique, en test. Test en 24 V validé le 10 novembre 2026.
- **V2 : radiateur Acova 1000 W**, dont le thermostat électronique d'origine a été remplacé par un thermostat mécanique 16 A à sonde capillaire (sonde à environ 2 cm du corps de chauffe), ce qui rend la charge purement résistive et compatible avec l'angle de phase.
- Boîtier imprimé en 3D (3 modules, fixation murale).

**La mini** : ESP32, une sortie, écran OLED 0,66", sonde de température DS18B20, version ESPHome 24/48 V. Pas de PZEM. La pince Hall HSTS016L reste en secours, la mesure de batterie se fait en Bluetooth.
- Testée sur le pool gel réel aux vacances de la Toussaint 2026 avec un radiateur soufflant modifié : il a chauffé quand il y avait du surplus et la batterie pleine.
- **V2 : ballon d'eau chaude 1200 W**, la sonde de température servant à suivre le ballon.

### 3.6 Supervision et domotique

| Élément | État |
|---|---|
| **Home Assistant Green** (installation vierge, accès distant Nabu Casa) | En service |
| **Zigbee2MQTT** (clé Nabu Casa) pour les capteurs | En service |
| **Shelly EM** (conso maison, GTN) | En service |
| **BMV** (tension, courant, SOC) | En service en occupation, indisponible en hiver (24 V coupé). Le SOC affiché était trop optimiste (resynchronisation trop précoce), correction en cours |
| **SmartSolar 100/30** via VE.Direct / ESPHome | Adaptation du code en cours |
| **eSmart3** via ESP32 + RS485 (ESPHome) | Test du 9 nov. sans réponse du régulateur, piste Bluetooth BT-02 à l'étude |
| **Epever UP1500** (données) | Lecture directe sans résultat pour l'instant ; le boîtier WiFi Epever fonctionne par le cloud. Sujet devenu secondaire avec le remplacement prévu en V2 |
| **RFLink 433 MHz** + sondes Alecto/Oregon/Auriol | En service sur place. La sonde Auriol du garage remonte la température (pile faible) |

Boîtiers ESP imprimés en 3D sur rail DIN, alimentés en 5 V depuis le bus batterie par un convertisseur 24 V → 5 V avec porte-fusible.

### 3.7 Installation 12 V d'hiver (indépendante)

Quand le chalet est fermé, tout le 24 V est éteint. Une **mini installation 12 V**, totalement indépendante, reste en service. Elle n'alimente que : **Home Assistant (HA Green), une caméra et un galet 4G**.

| | |
|---|---|
| **Batteries** | 3× gel 12 V / 18 Ah du même lot en parallèle : 54 Ah, 648 Wh bruts, environ 324 Wh utiles à 50 % de décharge. Chargées à fond séparément avant le couplage |
| **Panneaux** | Superwatt SR110-36M (110 W, Voc 22,65 V, Isc 6,22 A) + Photowatt PW6-BIPV1-276 (120 Wp, Voc 21,89 V, Isc 7,67 A, courant inverse max 24 A). Posés au sol contre le mur (sud-est / sud, inclinaisons différentes), câblés **en série** |
| **Contrôleur** | Victron SmartSolar MPPT 75/15 (a remplacé un contrôleur Y&H 40 A) + Smart Battery Sense en VE.Smart |
| **Charges** | Toutes sur la **sortie LOAD** du contrôleur, jamais directement sur les batteries : HA Green via un convertisseur 12 V, galet 4G via un module USB Linkstyle 3 ports (78 W, ports indépendants), caméra |

**Pourquoi la série** : en parallèle, par temps gris, la tension des panneaux (36 cellules) est trop basse pour que le Victron démarre (il lui faut environ la tension batterie + 5 V). En série, Voc ≈ 44,5 V (≈ 56 V à froid), sous les 75 V du contrôleur, et le courant du string reste d'environ 6 A. La contrepartie est une perte par dépareillement des deux panneaux, estimée à 10–25 % par soleil direct.

#### Mesures relevées dans Home Assistant (25 novembre – 9 décembre)

| | Valeur |
|---|---|
| Consommation sur la sortie LOAD | ≈ 0,31 A en moyenne, soit environ 4 W ou 90–95 Wh par jour |
| Production | de 10 à 230 Wh par jour, ≈ 165 Wh en moyenne ; journées grises à 40 et 50 Wh |
| Autonomie sans soleil (calcul) | ≈ 324 Wh / 4 W, soit environ 3,4 jours depuis une batterie pleine |
| Tension batterie | moyenne journalière de 11,6 à 13,0 V ; **creux à 10,5–10,8 V à 5 reprises** ; pics de 15 à 16 V à 4 reprises |

Les deux capteurs (Smart Battery Sense et contrôleur) donnent les mêmes valeurs. Quelques pics de courant au-delà de 15 A sur la sortie LOAD dépassent sa limite : ce sont très probablement des lectures aberrantes.

---

## 4. Schéma V1.5

```mermaid
flowchart LR
    PV1["2× Bourgeois 515 BC (série)"] --> HA8["Combiner HA-8Ways<br/>fusibles + parafoudres"]
    HA8 --> NK["NKB3 50 A"]
    NK --> ES["eSmart3 40 A"]
    PV2["2× LDK 205 W (série)"] --> LQ["LQB1-63Z 32 A"]
    LQ --> EP["Epever UP1500"]
    PV3["Entrée libre<br/>(projet : LDK)"] -.-> VI["SmartSolar 100/30"]
    ES --> BUS["Busbar 24 V<br/>+ BMV"]
    VI --> BUS
    EP <--> BUS
    BUS <--> BAT["Pool gel 24 V / 600 Ah<br/>6× 12 V 200 Ah (2S3P)<br/>+ équilibreur"]
    BUS --> GTN["GTN-1000<br/>(appoint)"]
    BUS -. "mesure BLE" .-> RT["Routeur solaire offsr<br/>ESP32 + GP8403 + LSA"]
    RT --> ECS["Radiateur bain d'huile (test)<br/>V2 : Acova 1000 W"]
    EP -->|"230 V"| TG["Tableau garage"]
    GTN -->|"230 V"| TG
    TG --> TM["Tableau maison"]
    SH["Shelly EM"] -.-> HA["Home Assistant"]
    BUS -.-> HA
```

---

## 5. V2 prévue

Le passage en V2 s'appuie sur l'arrivée des **deux batteries LiFePO4 Cloud Energy 24 V 150 Ah** (fabriquées en août 2024 et août 2025), montées en parallèle.

| | V1.5 | V2 |
|---|---|---|
| Stockage | Pool gel 24 V / 600 Ah (~10 ans) | 2× Cloud Energy 24 V 150 Ah LiFePO4 en parallèle |
| Capacité | ~14,4 kWh nominaux, 4–5 kWh utilisables | ≈ 7,7 kWh nominaux, ≈ 6,9 kWh utilisables |
| Onduleur-chargeur | Epever UP1500 | Victron EasySolar-II GX 24/3000/70-32 |
| Appoint | Soyosource GTN-1000 | Supprimé |
| Contrôleurs solaires | eSmart3, SmartSolar 100/30, UP1500 | eSmart3, SmartSolar 100/30 |
| Moniteur de batterie | BMV à 550 Ah + équilibreur | BMV à 300 Ah, équilibreur retiré |
| Supervision | Shelly + ESPHome | Écosystème Victron (GX) + Home Assistant |
| Recharge de secours | Aucune | Groupe Parkside via l'EasySolar |
| Routage du surplus | offsr : radiateur bain d'huile (test) | offsr : radiateur Acova 1000 W, la mini : ballon 1200 W |

### Données constructeur (fiche revendeur, à confirmer sur l'étiquette)

- **Cloud Energy 24 V 150 Ah** : 25,6 V, 3 840 Wh par batterie, BMS 100 A en charge et en décharge, charge recommandée 30 A (0,2 C), charge de 0 à 50 °C, jusqu'à 10 en parallèle, tension de charge 28,4 à 29,2 V, pas de port de communication.
- **EasySolar-II GX 24/3000/70-32** : 2400 W continus, 5500 W en pic, chargeur 70 A, MPPT 250/70 (jusqu'à 2000 W de PV à 24 V), 13 W à vide.

### Réglages cibles V2

- Victron et EasySolar : profil LiFePO4, absorption 28,4 V, float 27,0–27,2 V, compensation en température coupée, égalisation désactivée.
- eSmart3 : non pilotable par le GX, à régler à la main aux mêmes valeurs. L'absorption doit rester sous 29,2 V (un pic de 29,5 V a été relevé le 10 novembre avec l'ancien réglage).
- BMV : 300 Ah, Peukert 1,05, rendement 99 %. Pas de communication BMS, donc le BMV reste la référence de SOC.

### Autonomie sans soleil (≈ 6,9 kWh utilisables)

| Talon moyen (AC) | Autonomie |
|---|---|
| 30 W | environ 6 jours |
| 50 W | environ 4 jours |
| 100 W | environ 2,5 jours |

### À valider avant la bascule

- **Courant** : 2 BMS de 100 A donnent 200 A au total, pour un pic de l'onduleur de l'ordre de 240 A à 5500 W. Sans problème pour l'usage prévu (≈ 85 A au pire cas courant), mais éviter de démarrer le sanibroyeur en même temps que le micro-ondes et la cafetière. Le partage du courant entre les deux batteries n'est pas égal.
- **Mise en parallèle** : même modèle, charger chaque batterie seule à 100 %, ne coupler qu'avec moins de 0,1 V d'écart, câbles de même longueur vers une barre omnibus, un fusible par batterie plus un fusible commun côté onduleur (calibres selon manuel Victron).
- **Ancien pack gel** : ne pas le garder en parallèle, profils de charge incompatibles.
- **Hiver, chalet fermé** : laisser les batteries à 50–70 % de charge, ouvrir le sectionneur positif et éteindre l'onduleur.
- **Température du garage** : mesurée par une sonde Auriol. Elle est passée d'environ 15 °C mi-octobre à 5,2 °C le 9 décembre, en baisse continue, avec un extérieur proche de 0 °C. Le minimum de 8 °C estimé auparavant est déjà dépassé et l'hiver commence. Le stockage hors charge ne pose pas de problème au LiFePO4, mais la charge est interdite sous 0 °C : vérifier la température du garage au retour au printemps avant de relancer les chargeurs.
- **Routeurs et charges cumulées** : 1000 W (Acova) + 1200 W (ballon) = 2200 W, pour 2400 W continus à l'EasySolar. Si les deux routent à fond, il reste environ 200 W pour la maison. Les deux routeurs ne se parlent pas : à seuils identiques ils se disputent le surplus. Décaler leurs tensions de démarrage.
- **Radiateur Acova** : le thermostat électronique a été remplacé par un mécanique 16 A à sonde capillaire, sonde à environ 2 cm du corps de chauffe. Il coupe donc selon la température du radiateur et non celle de la pièce, ce qui protège contre la surchauffe. Pour le routage réel, régler la consigne assez haut pour que le radiateur absorbe le surplus, et bloquer la butée de la molette au maximum voulu. Un fusible thermique en série reste une option si le radiateur route sans surveillance. Un SSR qui claque en court-circuit laisse la charge à pleine puissance : le thermostat est alors le dernier rempart.
- **Groupe de secours** : limiter le courant d'entrée AC de l'EasySolar à environ 3,5 A (≈ 800 W), déclarer l'entrée « Générateur » dans le GX, groupe toujours à l'extérieur. Seuil conseillé de lancement : environ 30 % de SOC.

---

## 6. Points ouverts

- [ ] **Chute de tension inexpliquée à l'aube** sur le pool gel : mesurer la tension des 6 batteries avant le lever du soleil, noter le voyant du balancer, mesurer le courant par branche
- [ ] Appliquer et vérifier les réglages cibles de charge (section 3.3)
- [ ] Corriger la resynchronisation du SOC du BMV (courant de queue)
- [ ] Mesurer la **résistance de la prise de terre** (piquet et liaison garage – tableau maison refaits, mais résistance jamais mesurée, alors que les parafoudres et le différentiel en dépendent)
- [ ] Remplacer la pile de la sonde Auriol du garage (batterie faible)
- [ ] Raccorder des panneaux sur le SmartSolar 100/30 et le protéger (disjoncteur C30 disponible)
- [ ] Remonter les données de l'eSmart3 vers Home Assistant
- [ ] **Mini installation** : vérifier le réglage de la sortie LOAD du SmartSolar 75/15 (coupure vers 11,8 V, reconnexion vers 13 V, mode BatteryLife désactivé) : des creux à 10,5–10,8 V montrent que la coupure ne joue pas comme prévu
- [ ] **Mini installation** : vérifier le profil de charge gel et la compensation en température du 75/15 (pics de 15–16 V)
- [ ] **Mini installation** : le pack se comporte comme s'il avait bien moins que 54 Ah (descente de 12,1 V à 10,5 V en quelques heures sous 0,3 A). Une des trois batteries est soupçonnée faible depuis le départ. Au retour sur place, les tester une par une (tension à vide après charge séparée, test en charge, fusible, câble) et retirer celle qui décroche
- [ ] Tableau garage définitif (le tableau actuel est minimal)
- [ ] Routeur offsr : remplacer le radiateur de test par le radiateur Acova 1000 W en V2
- [ ] La mini : raccorder le ballon 1200 W en V2
- [ ] Décaler les seuils des deux routeurs pour qu'ils ne se concurrencent pas
- [ ] Mesurer le vrai talon de consommation en occupation (80–100 W estimés)
- [ ] Bascule V2 (batteries et EasySolar-II)

---

## 7. Dépôts liés

Composants et projets réalisés pour cette installation :

- [`offsr-24-48v`](https://github.com/patmtp35/offsr-24-48v) — composant ESPHome du routeur solaire, version 12/24/48 V
- [`BiOffSr`](https://github.com/patmtp35/BiOffSr) — routeur à 2 sorties, boîtier 3D
- [`Routeur-OFFGRID-La-Mini-V1.6`](https://github.com/patmtp35/Routeur-OFFGRID-La-Mini-V1.6) — la « mini », version ESPHome
- [`Esphome_Esmart3`](https://github.com/patmtp35/Esphome_Esmart3) — composant ESPHome eSmart3, boîtier DIN
- [`Alim-Convert-12_24V-5v`](https://github.com/patmtp35/Alim-Convert-12_24V-5v) — alimentation 5 V sur rail DIN

---

## Avertissement

Installation réalisée à titre personnel. Les schémas et valeurs sont donnés pour documenter ce montage précis et ne constituent pas des recommandations : un système 24 V à forte capacité présente des risques d'incendie et de court-circuit, chacun reste responsable de ses propres protections.
