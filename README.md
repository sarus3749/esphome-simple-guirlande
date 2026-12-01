# Micro guirlande 3 V → Home Assistant (ESPHome)

Firmware ESPHome pour piloter une **micro guirlande 3 V** (fil de cuivre, à piles) avec un **ESP01 (ESP8266, 1 Mo)** et un **MOSFET IRLZ44N**. La guirlande apparaît dans Home Assistant comme une lumière dimmable, avec des effets (respiration, scintillement, clignotant, étincelles).

![ESPHome](https://img.shields.io/badge/ESPHome-2026.11-000?logo=esphome)
![Carte](https://img.shields.io/badge/carte-ESP01__1M-blue)
![Licence](https://img.shields.io/badge/licence-MIT-green)

## Points forts

- **Luminosité réglable** par PWM, avec une courbe de gamma pour un réglage progressif à l'œil.
- **Cinq effets** : Respiration, Battement de cœur, Scintillement, Clignotant, Étincelles, avec **vitesse** et **luminosité** réglables depuis Home Assistant.
- **Reprise de l'effet** : un simple « allumer » après une extinction (automatisation, bouton) relance l'effet qui tournait, y compris après une coupure de courant. L'effet est mémorisé en flash ; pour repartir sans effet, choisir « aucun effet » et laisser la lumière allumée 3 secondes.
- **Plafond de luminosité** (`puissance_max`) pour ménager la guirlande.
- **Démarrage propre** : la guirlande reste éteinte pendant le boot et après une coupure (sauf état mémorisé allumé).
- **Un seul modèle pour toutes les guirlandes** : chaque guirlande n'est qu'un fichier de 4 substitutions qui charge ce dépôt à distance.

## Matériel

- **ESP01** (ESP8266, 1 Mo) et son adaptateur USB-série 3,3 V pour le premier flash.
- **IRLZ44N** : MOSFET N « logic level » (seuil de grille 1 à 2 V), commandable directement en 3,3 V. Pas de diode de roue libre : une guirlande de LED n'est pas inductive.
- **Régulateur 3,3 V** (AMS1117-3.3 ou équivalent) et une alimentation **5 V, 1 A**.
- **R1** : 10 Ω en série avec la guirlande (voir [Calibrage](#calibrage)). **R2** : 10 kΩ entre gâchette et masse.
- **C2** : 100 µF sur la sortie du régulateur.

La liste complète est dans [`bom/bom-wledger.csv`](bom/bom-wledger.csv), au format d'import de [WLedger](https://github.com/sarus3749/wledger) (*Projets* → import de BOM CSV).

## Câblage

La guirlande est reliée au 3,3 V (via R1) et **commutée côté masse** : son fil « − » va au drain de l'IRLZ44N, la source est à la masse, la gâchette est commandée par l'ESP01.

![Schéma de câblage ESP01 ↔ IRLZ44N ↔ micro guirlande](docs/schema-cablage-esp01-irlz44n.svg)

(version PNG : [`docs/schema-cablage-esp01-irlz44n.png`](docs/schema-cablage-esp01-irlz44n.png))

| ESP01 / composant | Relié à | Remarque |
|---|---|---|
| VCC | 3,3 V du régulateur | Jamais 5 V sur l'ESP01 |
| EN (CH_PD) | 3,3 V | Directement ou via 10 kΩ |
| GND | masse commune | |
| RX (GPIO3) | gâchette de l'IRLZ44N | `led_pin: GPIO3` ; R2 (10 kΩ) entre la gâchette et la masse |
| GPIO0 | libre (10 kΩ vers 3,3 V conseillé) | À la masse uniquement pour flasher au câble |
| GPIO2, TX, RST | libres | |
| Guirlande + | 3,3 V via R1 | |
| Guirlande − | drain (D) de l'IRLZ44N | |
| Source (S) | masse commune | |

**Pourquoi GPIO3 (RX) et pas GPIO2 ?** GPIO2 doit être à l'état haut au démarrage, ce qui interdit la résistance de rappel à la masse qui garde la gâchette basse. GPIO3 n'a aucune contrainte de boot. Le journal série est donc désactivé (`log_baud_rate: "0"`) et les logs passent par l'API.

**Flash au câble** : RX sert à la liaison série, débrancher le fil RX → gâchette, et couper l'alimentation 5 V.

## Installation

### 1. Les secrets

Dans le `secrets.yaml` de votre dossier ESPHome (voir [`exemples/secrets.yaml.exemple`](exemples/secrets.yaml.exemple)) :

```yaml
wifi-iot_ssid: "MonWifi"
wifi-iot_password: "motdepasse"
api_key: "..."   # openssl rand -base64 32
```

### 2. Un fichier par guirlande

Dans ESPHome Device Builder, créer un appareil et remplacer son contenu par :

```yaml
substitutions:
  name: guirlande-micro            # nom réseau (minuscules, tirets)
  friendly_name: Micro guirlande   # nom de l'appareil dans Home Assistant
  led_pin: GPIO3                   # broche reliée à la gâchette
  log_baud_rate: "0"               # "0" obligatoire si led_pin est GPIO1 ou GPIO3
  # puissance_max: "80%"           # facultatif : plafond de luminosité

packages:
  commun:
    url: https://github.com/sarus3749/esphome-simple-guirlande
    ref: main
    files: [guirlande-commun.yaml]
    refresh: always   # sinon ESPHome garde la configuration en cache 24 h
```

Exemple prêt à l'emploi : [`exemples/guirlande.yaml`](exemples/guirlande.yaml).

`refresh: always` force la récupération du modèle depuis GitHub à chaque compilation. Sans lui, ESPHome garde la copie en cache jusqu'à un jour. Une fois la guirlande au point, remplacer `ref: main` par un tag ou un commit pour figer une version, et retirer `refresh`.

### 3. Compiler et flasher

> **Toujours la carte `esp01_1m`** (c'est le cas dans le modèle), sinon plus de mise à jour sans fil possible.

Première fois au câble : *Install* → *Manual download* → format « Modern », puis [ESPHome Web](https://web.esphome.io) (GPIO0 à la masse au démarrage). Ensuite : *Install* → *Wirelessly*.

## Dans Home Assistant

| Entité | Catégorie | Rôle |
|---|---|---|
| *Micro guirlande* (light) | | Allumer/éteindre, luminosité, effets |
| Vitesse des effets | Configuration | 10 à 300 % (100 % = vitesse normale) |
| Luminosité des effets | Configuration | Pic de luminosité pendant un effet, 5 à 100 % |
| Redémarrer | Configuration | |
| Signal Wi-Fi | Diagnostic | |

Pendant un effet, c'est `Luminosité des effets` qui fixe le pic. Le curseur de luminosité de la lumière sert hors effet (mode « aucun effet »).

## Calibrage

La guirlande est prévue pour 3 V (2 piles) et reçoit ici 3,3 V : un peu plus que nominal.

1. Partir de **R1 = 10 Ω** et `puissance_max: "100%"`.
2. Allumer à 100 % et **mesurer le courant** au multimètre en série. Comparer avec la consommation d'origine (guirlande sur piles neuves).
3. Si le courant dépasse l'original ou si les LED chauffent : augmenter R1, ou baisser `puissance_max` (80 % par exemple).

Ces valeurs sont un point de départ : la résistance interne des micro guirlandes varie d'un modèle à l'autre.

## Fichiers

| Fichier | Rôle |
|---|---|
| [`guirlande-commun.yaml`](guirlande-commun.yaml) | Le modèle : toute la logique, chargé à distance |
| [`exemples/guirlande.yaml`](exemples/guirlande.yaml) | Le fichier à créer pour une guirlande |
| [`exemples/secrets.yaml.exemple`](exemples/secrets.yaml.exemple) | Les clés à mettre dans votre `secrets.yaml` |
| [`bom/bom-wledger.csv`](bom/bom-wledger.csv) | Liste des composants, importable dans WLedger |
| [`docs/`](docs/) | Schéma de câblage (SVG + PNG) |

## Licence

MIT
