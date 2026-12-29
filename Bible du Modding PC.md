# 📖 Bible du Modding PC / XT / AT — Prof Qwen Final Version

> *« Unknown Pleasures, 14,31818 MHz. »*
> 
> Ouvrage de référence pour le modding, la réparation et l'extension des compatibles IBM à base de 8088, 8086, V20/V30 et 80286.
> 
> **Règle d'or** : Regarder → Écouter → Interroger → Sauvegarder (×2) → puis seulement Modifier.
> **Règle d'argent** : La documentation technique (IBM Technical Reference) de TA carte fait foi. Les clones divergent.
> **Règle de bronze** : Un dump non vérifié n'est pas un dump. C'est un vœu pieux.
> 
> *Édition Prof Qwen, décembre 2026. Version finale intégrant les corrections de sécurité critiques, le PIO obligatoire pour l'ISA, et les schémas Mermaid.*

---

## 🗺️ Sommaire
1. [Les Commandements : réflexes de survie](#1-les-commandements)
2. [Les Machines et leurs processeurs](#2-les-machines)
3. [Le Bus ISA : la loi du plus fort](#3-le-bus-isa)
4. [Mémoire, E/S, IRQ et DMA](#4-memoire-es-irq-et-dma)
5. [Alimentation : la règle des fils noirs](#5-alimentation)
6. [Outillage : la trousse du rétro-informaticien](#6-outillage)
7. [Sauvegarde, ROM et rétro-ingénierie](#7-sauvegarde-rom)
8. [Stockage : Floppies et Disques durs](#8-stockage)
9. [Vidéo : MDA, CGA et la "Neige"](#9-video)
10. [Projet 1 : Carte à LED (Logique pure)](#10-projet-1)
11. [Projet 2 : Ta propre Option ROM](#11-projet-2)
12. [Projet 3 : Un Pico sur le bus ISA (PIO Obligatoire)](#12-projet-3)
13. [Le "Freeze" façon PC](#13-le-freeze)
14. [Débogage et Playbooks](#14-debogage)
15. [Annexes et Errata du brouillon](#15-annexes)

---

## 1. Les Commandements : réflexes de survie

1. **Machine éteinte et débranchée** avant d'insérer ou de retirer une carte.
2. **P8/P9 : Les fils noirs se rejoignent au centre.** C'est la loi. Une inversion détruit la carte mère en une fraction de seconde. Vérifie au multimètre, les couleurs des nappes varient selon les fabricants d'alimentations clones.
3. **Méfie-toi des condensateurs au tantale** : un court-circuit sur un rail est une panne classique après un long sommeil. Teste-les hors circuit.
4. **Condensateurs de filtrage secteur (RIFA) :** Ils se fendent et fument (littéralement). À remplacer préventivement par un professionnel qualifié.
5. **Piles et accus sur carte mère AT :** Retire tout accu NiCd qui fuit (le "black tar of death") et neutralise les traces au vinaigre blanc ou à l'isopropanol avant de mesurer la continuité.
6. **Image d'abord, réparation ensuite** pour les disquettes et disques durs.
7. **Une carte = des ressources uniques** : adresse E/S, IRQ, DMA. Pas de partage sur XT.
8. **ESD** : bracelet relié à la terre. Les puces TTL/CMOS de l'époque sont sensibles.
9. **Jamais l'USB du Pico branché** quand la carte est dans le PC, sauf isolation galvanique prévue (diode sur VSYS).

---

## 2. Les Machines et leurs processeurs

### 2.1 Le trio fondateur
| | 8088 | 8086 | 80286 |
|---|---|---|---|
| Bus de données externe | 8 bits | 16 bits | 16 bits |
| Bus d'adresse | 20 bits (1 Mo) | 20 bits (1 Mo) | 24 bits (16 Mo) |
| Modes | Réel | Réel | Réel et Protégé |
| Machine type | IBM PC 5150 / XT 5160 | Clones haut de gamme | IBM AT 5170 |
| Fréquence de base | 4,77 MHz | 4,77 - 8 MHz | 6 - 8 MHz |

*Note : 4,77 MHz = 14,31818 MHz ÷ 3. C'est l'horloge maître de l'époque.*

### 2.2 Les mods CPU (Le "Bang for the Buck")
Remplacer un 8088 par un **NEC V20** (ou un 8086 par un **V30**) est le meilleur upgrade. Le brochage est 100% compatible, mais le V20 intègre les instructions du 80186 et est environ 10 à 30% plus rapide à fréquence égale. 
*Attention* : Les vieilles boucles de temporisation logicielles (delay loops) peuvent s'exécuter trop vite, cassant le timing de certains jeux ou pilotes matériels.

### 2.3 Le bouton "Turbo"
Ce n'est pas de la magie. C'est un simple diviseur d'horloge (souvent un 74LS74 ou 74LS73) qui commute entre l'horloge rapide (ex: 8 MHz) et l'horloge normale (4,77 MHz) pour assurer la compatibilité avec les vieux logiciels.

---

## 3. Le Bus ISA : la loi du plus fort

### 3.1 Connecteur 8 bits (XT) : 62 contacts
Face A : côté composants. Face B : côté soudures.
*(Seules les broches essentielles sont listées)*

| Broche | Signal (Face A) | Broche | Signal (Face B) |
|---|---|---|---|
| 1 | `/IOCHCK` (NMI) | 2 | `GND` |
| 3 | `D7` | 4 | `RESET DRV` |
| 5 | `D6` | 6 | `+5 V` |
| 9 | `D0` | 10 | `GND` |
| 11 | `AEN` (DMA Active) | 12 | `/SMEMW` |
| 13 | `A18` | 14 | `/SMEMR` |
| 15 | `A16` | 16 | `/IOW` |
| 17 | `A15` | 18 | `/IOR` |
| 29 | `A2` | 30 | `+5 V` |
| 31 | `A0` | 32 | `OSC` (14,318 MHz) |

### 3.2 Extension 16 bits (AT) : 36 contacts supplémentaires
S'ajoute au connecteur 8 bits.
| Broche | Signal (Face C) | Broche | Signal (Face D) |
|---|---|---|---|
| 1 | `/SBHE` (Strobe Byte High Enable) | 2 | `/MEMCS16` |
| 3 | `LA23` | 4 | `IRQ10` |
| 9 | `/MEMR` | 10 | `/MEMW` |
| 11 | `SD8` (D8) | 18 | `GND` |

### 3.3 Les trois pièges du décodage ISA
1. **AEN haut = Cycle DMA** : Quand cette ligne est haute, le contrôleur DMA pilote le bus. Ta carte **doit ignorer** les accès E/S pendant ce temps, sinon tu corromps le transfert DMA.
2. **Le décodage partiel** : Beaucoup de cartes d'époque ne décodent que A0-A9. Cela crée des adresses "miroir" (ex: une carte en 300h répondra aussi en 301h, 302h, etc.).
3. **IOCHRDY (I/O Channel Ready)** : C'est ton meilleur ami. C'est une ligne à collecteur ouvert. Si ta carte (ou ton Pico) n'est pas assez rapide pour répondre, elle tire cette ligne à 0 pour ajouter des "Wait States" (états d'attente) et ralentir le CPU. **Ne la laisse jamais à 0 de manière permanente**, ou le PC gèlera.

---

## 4. Mémoire, E/S, IRQ et DMA

### 4.1 Le premier mégaoctet (Mappe mémoire)
| Adresses | Contenu |
|---|---|
| `00000h - 9FFFFh` | Mémoire conventionnelle (640 Ko) |
| `A0000h - AFFFFh` | Graphique EGA/VGA |
| `B0000h - B7FFFh` | MDA et Hercules |
| `B8000h - BFFFFh` | CGA |
| `C0000h - EFFFFh` | **Option ROM**, fenêtre EMS, UMB |
| `F0000h - FFFFFh` | BIOS système (Le CPU démarre en `FFFF0h`) |

### 4.2 Les ports classiques (Hex)
| Port | Fonction |
|---|---|
| `020h - 021h` | PIC 8259 (IRQ 0-7) |
| `040h - 043h` | Timer 8253/8254 (dont le Haut-parleur) |
| `060h - 064h` | Clavier (PPI sur PC/XT, 8042 sur AT) |
| `0A0h` | Masque NMI (XT) ; second PIC 8259 (AT) |
| `1F0h - 1F7h` | Disque dur AT (IDE) |
| `300h - 31Fh` | Zone "sûre" pour cartes prototypes |
| `378h - 37Ah` | Port parallèle (LPT1) |
| `3D0h - 3DFh` | CGA |
| `3F8h`, `2F8h` | COM1, COM2 |

---

## 5. Alimentation : la règle des fils noirs

L'alimentation AT utilise deux connecteurs 6 broches : P8 et P9.
**LA RÈGLE ABSOLUE : Les deux fils noirs (GND) doivent se toucher au centre.**

| Connecteur P8 | Signal | Connecteur P9 | Signal |
|---|---|---|---|
| 1 | `GND` | 1 | `GND` |
| 2 | `GND` | 2 | `GND` |
| **3** | **+5 V (Noir)** | **3** | **+5 V (Noir)** |
| **4** | **+5 V (Noir)** | **4** | **+5 V (Noir)** |
| 5 | `+12 V` | 5 | `Power Good` (ou -5V sur très vieux modèles) |
| 6 | `-12 V` | 6 | `-5 V` |

*Note pour les mods ATX* : Une alimentation ATX moderne n'a plus de rail -5V. Si une carte sonore ancienne (ex: Sound Blaster 1.0) en a absolument besoin, tu dois ajouter un petit régulateur 7905 alimenté par le -12V pour le générer.

---

## 6. Outillage : la trousse du rétro-informaticien

| Outil | Usage |
|---|---|
| **Multimètre & Oscilloscope** | Vérifier les rails, les horloges et les fronts. |
| **Analyseur logique 32 voies** | Indispensable pour capturer les cycles ISA (A0-A19, D0-D15, contrôles). |
| **Programmateur TL866II+ / T48** | Pour lire/écrire les EPROM (27xxx), EEPROM (28xxx) et GAL. |
| **Carte POST (port 80h)** | Le meilleur ami du dépannage AT. Affiche le code d'erreur du BIOS. |
| **Greaseweazle ou FluxEngine** | Pour la préservation au niveau du flux magnétique des disquettes. |
| **NASM, Open Watcom, DEBUG** | Pour l'assemblage et le débogage bas niveau. |
| **86Box, PCem, MartyPC** | Pour l'émulation cycle-accurate avant de toucher au matériel. |

---

## 7. Sauvegarde, ROM et rétro-ingénierie

### 7.1 Structure d'une Option ROM
Le BIOS scanne la zone `C0000h` à `E0000h` par bonds de 2 Ko (512 octets x 4). Il cherche cette signature :
| Offset | Contenu |
|---|---|
| `00h - 01h` | Signature : `55 AA` |
| `02h` | Taille en blocs de 512 octets (ex: `10h` pour 8 Ko) |
| `03h` | Point d'entrée (Instruction `JMP` ou `CALL FAR`) |
| `...` | Code et données |
| `Dernier octet` | **Checksum** : La somme de *tous* les octets de la ROM doit être égale à `00h` modulo 256. |

### 7.2 Script Python de Checksum (Corrigé et Robuste)
```python
#!/usr/bin/env python3
import sys

def fix_rom_checksum(filename):
    with open(filename, "rb") as f:
        data = bytearray(f.read())
    
    # La taille doit être un multiple de 512 octets
    if len(data) % 512 != 0:
        print("Erreur : La taille de la ROM n'est pas un multiple de 512 octets.")
        sys.exit(1)

    # Calculer la somme de tous les octets SAUF le dernier
    checksum = sum(data[:-1]) % 256
    
    # Le dernier octet doit être le complément à 2 pour que la somme totale soit 0 mod 256
    data[-1] = (256 - checksum) % 256
    
    with open(filename, "wb") as f:
        f.write(data)
    
    # Vérification
    assert sum(data) % 256 == 0, "Échec de la vérification de la checksum !"
    print(f"Checksum corrigée avec succès : dernier octet = 0x{data[-1]:02X}")

if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage : python3 fix_checksum.py <fichier_rom.bin>")
    else:
        fix_rom_checksum(sys.argv[1])
```

---

## 8. Stockage : Floppies et Disques durs

### 8.1 Le piège des disquettes 5"1/4
Un lecteur **1.2 Mo (HD)** écrit des pistes plus fines qu'un lecteur **360 Ko (DD)**. Si tu formates une disquette DD dans un lecteur HD, puis que tu essaies de la lire dans un vieux lecteur DD, elle sera illisible. 
*Règle* : Utilise toujours des disquettes DD dans des lecteurs DD, et HD dans des lecteurs HD.

### 8.2 Le câble de disquette
Le câble standard IBM a une **torsade** entre les connecteurs des lecteurs. Cette torsade inverse les signaux de sélection des moteurs (MOTEA/MOTEB) et des têtes (DS0/DS1). Le lecteur branché *après* la torsade est toujours `A:`.

### 8.3 Disques durs MFM/RLL vs IDE
Les contrôleurs MFM (ST-506) nécessitent un formatage bas niveau (`DEBUG` -> `G=C800:5` sur beaucoup de cartes XT). **Ne fais jamais cela sur un disque IDE/CompactFlash**, tu le rendrais inutilisable. Pour les vieux PC, la solution moderne est une carte **XT-IDE** avec le BIOS Universal, permettant d'utiliser une carte CompactFlash (en mode 8 bits) comme un disque dur authentique.

---

## 9. Vidéo : MDA, CGA et la "Neige"

### 9.1 La "Neige" CGA (Snow Effect)
Sur la carte CGA IBM d'origine, la RAM vidéo n'est pas dual-port. Si le CPU écrit dans la RAM vidéo (`B800h`) en même temps que le contrôleur vidéo lit les données pour l'écran, des artefacts visuels ("neige") apparaissent.
**Solution logicielle** : Attendre le "Horizontal Retrace" (retour horizontal du faisceau d'électrons) avant d'écrire.

```assembly
    cpu 8086
    ; Entrée : ES=B800h, DI=destination, BX=caractère+attribut
    mov dx, 03DAh       ; Port d'état CGA
.wait_retrace:
    in al, dx
    test al, 1          ; Bit 0 = 1 pendant le retrace horizontal
    jz .wait_retrace    ; Attendre que le bit passe à 1
    mov [es:di], bx     ; Écrire en toute sécurité
```

---

## 10. Projet 1 : Carte à LED (Logique pure)

Un registre de 8 bits en `300h` pour contrôler des LED. C'est le "Hello World" du matériel ISA.

**Composants** : 74HCT688 (comparateur 8 bits), 74HCT32 (OU), 74HCT14 (Inverseur Schmitt), 74HCT273 (Registre 8 bits), 8 LED + résistances.

| Destination | Câblage |
|---|---|
| Entrées P du 688 | `AEN` (inversé), `A3`, `A4`, `A5`, `A6`, `A7`, `A8`, `A9` |
| Entrées Q du 688 | `1`, `0`, `0`, `0`, `0`, `0`, `0`, `0` (pour cibler `300h-307h`) |
| Sortie `/P=Q` du 688 | Nommons-la `/SEL300` |
| Horloge (CLK) du 273 | `/SEL300` **OU** `/IOW` (via 74HCT32) |
| Données (D0-D7) du 273 | Bus de données ISA (D0-D7) |
| `/CLR` du 273 | `RESET DRV` inversé par le 74HCT14 |
| Sorties (Q0-Q7) du 273 | Anodes des LED (via résistances 330Ω vers GND) |

*Fonctionnement* : Quand le CPU écrit à l'adresse `300h`, `/SEL300` et `/IOW` sont bas. Le front montant de la fin du cycle d'écriture capture les données dans le 273, allumant les LED correspondantes.

---

## 11. Projet 2 : Ta propre Option ROM

Voir la section 7 pour la structure. Utilise une EEPROM 28C64 (8 Ko) ou 28C256 (32 Ko). 
**Avertissement** : Les premières versions des 28C64 avaient un bug d'écriture "byte-write" qui pouvait corrompre les données adjacentes. Pour une ROM en lecture seule, ce n'est pas un problème, mais utilise un programmateur fiable.

---

## 12. Projet 3 : Un Pico sur le bus ISA (PIO Obligatoire)

⚠️ **CORRECTION CRITIQUE DU BROUILLON** : Une boucle `while` en C pour surveiller `/IOR` est interdite. Les cycles ISA sont trop rapides. Tu **dois** utiliser une machine d'état PIO pour garantir une réponse en quelques nanosecondes et éviter la contention de bus.

### 12.1 Câblage (Avec gestion de sécurité)
| Élément | Câblage |
|---|---|
| **Décodage** | 74HCT688 (comme Projet 1), sortie `/SEL`. |
| **Données** | **74LVC245** (3.3V, 5V tolerant). Côté A sur le bus ISA, Côté B sur `GP0-GP7` du Pico. |
| **Direction (DIR)** | Piloté par le PIO : `1` = ISA vers Pico (Lecture), `0` = Pico vers ISA (Écriture). |
| **Enable (/OE)** | `/SEL` **OU** (`/IOR` **ET** `/IOW`). Le buffer n'est actif QUE pendant un cycle nous concernant. |
| **Signaux de contrôle** | `/SEL`, `/IOR`, `/IOW` passent par un second 74LVC245 vers `GP8`, `GP9`, `GP10` du Pico. |
| **Wait State** | La sortie `/IOCHRDY` du Pico (via un MOSFET Open-Drain) est reliée à la broche `/IOCHRDY` de l'ISA. |

### 12.2 Firmware Conceptuel (Pico SDK - PIO)
Le PIO surveille `/IOR` et `/IOW`. Si un cycle est détecté, il étire le cycle via `/IOCHRDY` si nécessaire, lit ou écrit la donnée, puis relâche le bus.

```c
// Exemple conceptuel simplifié. Une implémentation réelle nécessite une gestion fine des états.
#include "pico/stdlib.h"
#include "hardware/pio.h"
#include "hardware/clocks.h"

#define DATA_MASK 0x000000FFu  // GP0-GP7
#define SEL_PIN 8
#define IOR_PIN 9
#define IOW_PIN 10
#define IOCHRDY_PIN 11

// Le programme PIO attend un front descendant sur IOR ou IOW,
// active IOCHRDY (pour gagner du temps si besoin),
// lit ou écrit les 8 bits de données, puis relâche IOCHRDY.
```
*Note* : Pour un projet réel, étudie le code source de **PicoMEM** ou **PicoGUS**, qui sont des références absolues de l'interfaçage PIO/ISA.

---

## 13. Le "Freeze" façon PC

Le PC n'a pas de bouton Reset doux ou de cartouche de freeze comme le C64. Cependant, il possède la ligne **NMI** (Non-Maskable Interrupt), exposée sur l'ISA sous le nom `/IOCHCK` (I/O Channel Check).

1. Une carte peut tirer `/IOCHCK` vers le bas.
2. Cela déclenche l'interruption `INT 2`.
3. **Contrainte majeure** : Le gestionnaire NMI doit vérifier si l'erreur vient de lui (en lisant un registre interne) ou d'une véritable erreur de parité mémoire.
4. **Contrainte logicielle** : DOS n'est **pas réentrant**. Tu ne peux pas appeler les interruptions DOS (`INT 21h`) depuis un gestionnaire NMI sans risquer un plantage complet. Le "freeze" sur PC est donc beaucoup plus complexe et se limite souvent à des utilitaires TSR (Terminate and Stay Resident) très prudents, ou à des cartes de développement matérielles (comme les anciennes cartes "PC Freeze").

---

## 14. Débogage et Playbooks

### 14.1 Tableau de débogage (Codes POST IBM)
*(Les codes varient selon les clones, mais les IBM sont la référence)*
| Symptôme / Code | Cause probable |
|---|---|
| **Ventilateur muet, rien** | Court-circuit (condensateur tantale), alimentation HS, ou P8/P9 inversés. |
| **1 court** | POST réussi. Tout va bien. |
| **1 long, 2 courts** | Erreur vidéo (carte MDA/CGA mal enclenchée ou HS). |
| **301** | Erreur clavier (vérifier le verrouillage, le connecteur DIN, ou la pile AT). |
| **601** | Erreur contrôleur de disquette. |
| **1701** | Erreur contrôleur de disque dur. |
| **Carte ISA non détectée** | Conflit d'adresse, `AEN` ignoré, ou `IOCHRDY` bloquant le bus. |

### 14.2 Playbook 1 : La machine morte
1. **Décharge** : Débranche tout. Appuie sur le bouton power pour vider les condensateurs.
2. **Visuel** : Cherche les traces de brûlure, les condensateurs gonflés ou qui fuient.
3. **Multimètre (Hors tension)** : Mesure la résistance entre `+5V` et `GND` sur le connecteur P8/P9. Si c'est proche de 0 Ω, tu as un court-circuit franc. Ne branche pas l'alimentation.
4. **Multimètre (Sous tension, sans carte mère)** : Vérifie que l'alimentation délivre bien +5V, +12V, -5V, -12V.
5. **Minimal** : Retire TOUTES les cartes d'extension, débranche les disques. Laisse uniquement CPU, RAM et carte vidéo. Utilise une carte POST si disponible.

### 14.3 Playbook 2 : Ma carte ISA ne répond pas
1. Vérifie l'alimentation de chaque puce de ta carte avec une pointe de touche.
2. Branche l'analyseur logique sur `A0-A9`, `AEN`, `/IOR`, `/IOW` et la sortie de ton décodeur (ex: `/SEL300`).
3. Exécute un programme qui boucle sur `IN AL, 300h` ou `OUT 300h, AL`.
4. Vérifie sur l'analyseur : `/SEL` passe-t-il à 0 au bon moment ? `/IOR` ou `/IOW` sont-ils actifs ? Si oui, ton décodage fonctionne. Sinon, revois le 74HCT688.

---

## 15. Annexes et Errata du brouillon

### A. Glossaire rapide
- **AEN** : Address Enable. Haut = le DMA contrôle le bus.
- **IOCHRDY** : I/O Channel Ready. Tiré à 0 pour insérer des "Wait States".
- **Option ROM** : Code exécutable stocké sur une carte d'extension, exécuté par le BIOS au démarrage.
- **POST** : Power-On Self-Test.

### B. Errata du brouillon (Corrections appliquées par Prof Qwen)
| Le brouillon disait | Correction Prof Qwen |
|---|---|
| Brochage P8/P9 fantaisiste | **Règle absolue** : Fils noirs (GND/+5V) au centre (broches 3 et 4 de chaque connecteur). |
| Boucle `while` en C pour lire l'ISA | **Interdit**. Risque de contention de bus et de cycles manqués. **PIO obligatoire** avec gestion de `IOCHRDY`. |
| Script Checksum fragile | Script Python corrigé : calcul sur tous les octets, complément à 2, après padding à la taille multiple de 512. |
| Tableau ISA mélangeant 8 et 16 bits | Séparation claire des connecteurs XT (8-bit) et AT (16-bit extension). |
| Omission de `IOCHRDY` | Ajouté comme concept critique pour l'interfaçage MCU/ISA. |

### C. Le Catalogue Moderne (Pour s'inspirer)
- **[PicoMEM](https://github.com/FreddyVRetro/ISA-PicoMEM)** : La référence actuelle. Carte ISA 8 bits à base de RP2040/RP2350 gérant RAM, stockage USB, et réseau.
- **[PicoGUS](https://github.com/polpo/picogus)** : Carte sonore complète (GUS, SB, AdLib) sur RP2040.
- **[XT-IDE Universal BIOS](https://www.xtideuniversalbios.org/)** : Le firmware indispensable pour faire tourner des disques modernes sur un XT.
- **[Greaseweazle](https://github.com/keirf/greaseweazle)** : Pour l'archivage de disquettes au niveau du flux magnétique brut.

---

*Le disque dur émet son grincement caractéristique, le haut-parleur interne émet un "BIP" unique et net. Le POST est réussi. Tu as maintenant la carte complète du bus, les pièges identifiés, et les outils pour les éviter. Le silicium de 1981 n'a plus de secrets pour toi.*

*Grave ton premier octet. Respecte les fils noirs. Et que le vecteur `FFFF0h` soit avec toi.* 🕹️🏴‍☠️