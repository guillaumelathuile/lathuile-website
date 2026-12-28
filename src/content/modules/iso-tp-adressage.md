---
title: "ISO-TP et adressage sur CAN"
parcours: "architecture-diagnostic"
order: 2
access: "gratuit"
summary: "Comment un message de diagnostic long traverse un bus CAN : segmentation ISO-TP, adressage physique et fonctionnel, et introduction à l’OBD-II."
---

**Durée :** environ 20 minutes. **Prérequis :** le module précédent (le diagnostic UDS) et les modules sur le CAN.

<iframe src="../../../slides/iso-tp-adressage.html" title="Diaporama : ISO-TP et adressage sur CAN" allowfullscreen style="width:100%;aspect-ratio:16/10;border:1px solid var(--line);border-radius:6px"></iframe>

<p><a href="../../../slides/iso-tp-adressage.html">Ouvrir le diaporama en plein écran</a></p>

**À la fin de ce module, vous saurez :**

- expliquer pourquoi le diagnostic a besoin d’une couche de transport ;
- décrire les quatre types de trames ISO-TP et leur octet de contrôle ;
- décoder une transmission segmentée ;
- distinguer adressage physique et fonctionnel ;
- lire une requête et une réponse OBD-II.

Tous les exemples de ce module sont **fictifs**, construits avec les valeurs normalisées.

## 1. Pourquoi une couche de transport ?

Au module précédent, la réponse à la lecture du numéro de châssis comptait **20 octets** (`62 F1 90` suivi de 17 caractères). Or une trame CAN classique ne transporte que **8 octets**. Il faut donc un mécanisme pour **découper** un message long en plusieurs trames, le **transporter**, puis le **recomposer**.

C’est le rôle de **ISO-TP** (*Transport Protocol*, norme **ISO 15765-2**) : une couche placée au-dessus du CAN, qui ne change rien au bus lui-même.

| Couche | Rôle | Exemple |
|---|---|---|
| Application | Les services de diagnostic | UDS (`22 F1 90`) |
| Transport | Découper et recomposer les messages | ISO-TP |
| Liaison et physique | Transporter les trames | CAN |

## 2. L’octet de contrôle (PCI)

Chaque trame ISO-TP commence par un **octet de contrôle** (PCI) placé au début du champ de données CAN. Ses 4 bits de poids fort indiquent le **type de trame** :

| Quartet | Type | Rôle |
|---|---|---|
| `0` | **Single Frame** (SF) | Message complet en une seule trame. |
| `1` | **First Frame** (FF) | Première trame d’un message long. |
| `2` | **Consecutive Frame** (CF) | Trames suivantes. |
| `3` | **Flow Control** (FC) | Envoyée par le récepteur pour régler le débit. |

## 3. Le message court : Single Frame

Si le message tient en 7 octets ou moins (CAN classique), une seule trame suffit. L’octet de contrôle vaut `0x0N`, où **N est la longueur** des données.

La requête UDS `22 F1 90` fait 3 octets. Elle est envoyée dans la trame :

```
03 22 F1 90 xx xx xx xx
```

`03` : Single Frame, 3 octets de données. Les octets `xx` sont du **remplissage** (padding) pour atteindre 8 octets. Leur valeur n’est pas imposée par la norme (on rencontre souvent `0x00`, `0xAA`, `0x55` ou `0xCC`).

## 4. Le message long : First Frame, Flow Control, Consecutive Frames

Pour un message de plus de 7 octets, l’échange se déroule en trois temps :

<div style="overflow-x:auto">
<svg viewBox="0 0 640 220" width="100%" role="img" aria-label="Échange ISO-TP : First Frame, Flow Control, puis Consecutive Frames" style="max-width:640px;height:auto" fill="none" stroke="currentColor" stroke-width="2" font-size="12" font-family="inherit">
<line x1="110" y1="35" x2="110" y2="210"/><line x1="530" y1="35" x2="530" y2="210"/>
<path d="M114 65 H526 M518 59 L526 65 L518 71"/><path d="M526 100 H114 M122 94 L114 100 L122 106" stroke="var(--accent)" stroke-width="3"/><path d="M114 135 H526 M518 129 L526 135 L518 141"/><path d="M114 170 H526 M518 164 L526 170 L518 176"/>
<g fill="currentColor" stroke="none" text-anchor="middle"><text x="110" y="25" font-size="13">Émetteur</text><text x="530" y="25" font-size="13">Récepteur</text>
<text x="320" y="58">First Frame (longueur + premières données)</text><text x="320" y="93">Flow Control (« continue », taille de bloc, délai)</text><text x="320" y="128">Consecutive Frame 1</text><text x="320" y="163">Consecutive Frame 2 …</text></g>
</svg>
</div>

1. **First Frame (FF).** L’émetteur annonce la **longueur totale** du message (12 bits, soit jusqu’à 4 095 octets) et envoie les 6 premiers octets. L’octet de contrôle est `0x1` suivi des 4 bits de poids fort de la longueur, puis un second octet avec le reste de la longueur.
2. **Flow Control (FC).** Le récepteur répond pour dire s’il est prêt (voir section 5).
3. **Consecutive Frames (CF).** L’émetteur envoie les données restantes, **7 octets par trame**. L’octet de contrôle est `0x2N`, où **N est un numéro de séquence** : il commence à 1 pour la première CF, puis monte jusqu’à `F` et repasse à `0`.

### Exemple : la réponse au numéro de châssis

Le message à transporter fait 20 octets :

```
62 F1 90 | 41 42 43 44 45 46 47 48 31 32 33 34 35 36 37 38 39
```

| Ordre | Émetteur ou récepteur | Trame CAN | Lecture |
|---|---|---|---|
| 1 | Émetteur | `10 14 62 F1 90 41 42 43` | First Frame : `0x014` = 20 octets au total, puis 6 octets de données. |
| 2 | Récepteur | `30 00 00 xx xx xx xx xx` | Flow Control : continuer (`0`), pas de limite de bloc, pas de délai. |
| 3 | Émetteur | `21 44 45 46 47 48 31 32` | Consecutive Frame n° 1 : 7 octets. |
| 4 | Émetteur | `22 33 34 35 36 37 38 39` | Consecutive Frame n° 2 : 7 octets. |

Le récepteur recompose : 6 + 7 + 7 = 20 octets, dont le premier est `0x62`, la réponse positive au service `0x22`. Les 17 derniers octets sont le numéro de châssis en ASCII, « ABCDEFGH123456789 » (fictif).

## 5. Le contrôle de flux

La trame Flow Control a trois octets utiles :

| Octet | Champ | Signification |
|---|---|---|
| 0 | `0x3S` | `S` = état : `0` continuer (CTS), `1` attendre (WT), `2` dépassement (OVFLW). |
| 1 | **BS** (taille de bloc) | Nombre de CF avant le prochain Flow Control. `0` = pas de limite : tout le reste est envoyé d’un coup. |
| 2 | **STmin** | Délai minimal entre deux CF. `0x00` à `0x7F` : 0 à 127 ms. `0xF1` à `0xF9` : 100 à 900 µs. |

Exemple : `30 08 0A` signifie « continuez, par blocs de 8 trames, avec au moins 10 ms entre deux CF ». Le récepteur protège ainsi son tampon : il impose son rythme à l’émetteur.

Des **délais d’attente** (de l’ordre de la seconde) surveillent l’échange : si la trame attendue n’arrive pas, la transmission est abandonnée.

## 6. Avec le CAN FD

Avec le CAN FD, les trames peuvent contenir jusqu’à 64 octets, et ISO-TP en profite : les trames ISO-TP sont plus grandes, et les messages courts ont une extension de longueur. Les mécanismes (SF, FF, CF, FC) restent les mêmes, et l’on transporte beaucoup plus de données par trame. C’est un atout pour la reprogrammation des calculateurs.

## 7. L’adressage

ISO-TP doit aussi savoir **qui parle à qui**. Sur un bus CAN, on utilise les identifiants.

- **Adressage normal :** un identifiant CAN désigne le couple émetteur/récepteur, et toutes les données de la trame suivent l’octet de contrôle. C’est le cas le plus courant.
- **Adressage étendu :** le premier octet de données porte l’adresse du destinataire, ce qui laisse un octet de moins pour les données.

On distingue aussi deux modes d’adressage du point de vue du diagnostic :

| Adressage | Destinataire | Particularité |
|---|---|---|
| **Physique** | Un seul calculateur | Tous les types de trames sont possibles, y compris les messages longs. |
| **Fonctionnel** | Plusieurs calculateurs à la fois (diffusion) | Réservé aux messages courts (**Single Frame** seulement), car plusieurs calculateurs ne peuvent pas tous répondre par un contrôle de flux. |

## 8. Introduction à l’OBD-II

L’**OBD-II** est le diagnostic embarqué **réglementaire**, lié aux émissions polluantes. Sur CAN, il utilise ISO-TP et des identifiants normalisés (norme ISO 15765-4), avec les identifiants 11 bits suivants :

| Identifiant | Usage |
|---|---|
| `0x7DF` | Requête **fonctionnelle** (diffusion à tous les calculateurs concernés). |
| `0x7E0` à `0x7E7` | Requêtes **physiques** vers un calculateur précis. |
| `0x7E8` à `0x7EF` | Réponses (identifiant de la requête physique + 8). |

Par exemple, le calculateur moteur répond souvent sur `0x7E8` à une requête sur `0x7E0`.

Les services OBD-II s’appellent des **modes** (norme SAE J1979). Quelques-uns :

| Mode | Rôle |
|---|---|
| `01` | Lire des données courantes. |
| `02` | Lire les données figées au moment d’un défaut. |
| `03` | Lire les codes défaut enregistrés. |
| `04` | Effacer les codes défaut. |
| `09` | Lire des informations sur le véhicule (par exemple le numéro de châssis). |

Chaque mode est complété par un **PID** (identifiant de paramètre). La réponse positive reprend le mode augmenté de `0x40`, comme en UDS.

### Exemple : lire la vitesse du véhicule

| Identifiant | Données | Lecture |
|---|---|---|
| `0x7DF` | `02 01 0D xx xx xx xx xx` | Single Frame de 2 octets : mode `01`, PID `0D` (vitesse). |
| `0x7E8` | `03 41 0D 3C xx xx xx xx` | Single Frame de 3 octets : réponse `0x41`, PID `0D`, valeur `0x3C` = 60, soit **60 km/h**. |

Pour le PID `0D`, la valeur brute est directement la vitesse en km/h.

### Exemple : lire le régime moteur

Pour le PID `0C`, la réponse porte deux octets A et B, et le régime vaut **(256 × A + B) / 4** tr/min. Avec la réponse `04 41 0C 1A F8` : A = `0x1A` = 26, B = `0xF8` = 248, soit (26 × 256 + 248) / 4 = **1 726 tr/min**.

Retrouvez ici les notions du module sur les trames : un **facteur** (1/4) appliqué à une valeur sur deux octets. De même, la température du liquide de refroidissement (PID `05`) se lit avec un **décalage** de −40 : valeur brute − 40, en °C.

### OBD-II et UDS

L’OBD-II et l’UDS partagent le même principe (requête, réponse positive = service + `0x40`) et le même transport (ISO-TP). L’OBD-II est imposé par la réglementation et limité aux émissions, tandis que l’UDS est un protocole bien plus complet, défini par chaque constructeur dans ses spécifications.

## 9. À retenir

1. **ISO-TP** découpe les messages de plus de 7 octets en trames CAN et les recompose.
2. L’octet de contrôle (**PCI**) distingue **SF** (`0`), **FF** (`1`), **CF** (`2`) et **FC** (`3`).
3. Une transmission longue : **FF**, puis **FC**, puis des **CF** numérotées de 1 à `F`.
4. Le **Flow Control** impose la taille de bloc (BS) et le délai minimal (STmin).
5. L’adressage **physique** vise un calculateur, le **fonctionnel** vise tous (messages courts seulement).
6. **OBD-II** : requête fonctionnelle sur `0x7DF`, réponses sur `0x7E8` à `0x7EF`, modes et PID normalisés.

## 10. Exercices

<details>
<summary>Exercice 1 : que signifie la trame `10 14 62 F1 90 41 42 43` ?</summary>

C’est une **First Frame** (`0x1`), dont la longueur totale est `0x014` = 20 octets. Les 6 premiers octets de données sont `62 F1 90 41 42 43` : une réponse positive (`0x62` = `0x22` + `0x40`) à la lecture de l’identifiant `0xF190`.
</details>

<details>
<summary>Exercice 2 : combien de trames faut-il pour envoyer 100 octets en CAN classique ?</summary>

La First Frame en porte 6, il reste 94 octets. Chaque Consecutive Frame en porte 7, et 94 / 7 ≈ 13,4, soit **14 CF**. Au total : 1 FF + 14 CF = **15 trames** (sans compter le Flow Control envoyé par le récepteur).
</details>

<details>
<summary>Exercice 3 : décodez la trame Flow Control `30 08 0A`.</summary>

`0x30` : Flow Control, état « continuer ». `0x08` : taille de bloc de 8 CF. `0x0A` : STmin = 10 ms. L’émetteur enverra 8 CF espacées d’au moins 10 ms, puis attendra un nouveau Flow Control.
</details>

<details>
<summary>Exercice 4 : à quoi correspond la réponse `04 41 0C 1A F8` ?</summary>

Single Frame de 4 octets : réponse au mode `01`, PID `0C` (régime moteur). Valeur brute sur deux octets `0x1AF8` : (26 × 256 + 248) / 4 = **1 726 tr/min**.
</details>

<details>
<summary>Exercice 5 : pourquoi une requête en adressage fonctionnel doit-elle tenir dans une Single Frame ?</summary>

Parce que plusieurs calculateurs la reçoivent en même temps. Un message long exigerait que chacun réponde par un Flow Control, et ces réponses entreraient en conflit. Seule la Single Frame, qui n’en demande aucun, est donc autorisée.
</details>

## Pour aller plus loin

- **ISO 15765-2** (transport), **ISO 15765-4** (OBD sur CAN) et **SAE J1979** (modes OBD) : les normes de référence (payantes).
- Prochain module : l’**architecture logicielle AUTOSAR**.
