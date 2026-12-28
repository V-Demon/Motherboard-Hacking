# 📖 Bible du Hardware Hacking — Director's Cut

> *« We are all beyond good and evil. »* — The Pop Group, Bristol, 1979
>
> Ouvrage de référence pour l'analyse, le dump et la modification de cartes mères, consoles, IoT, lecteurs DVB-S/T, véhicules et tout équipement embarqué.
>
> **Règle d'or** : Regarder → Écouter → Interroger → Sauvegarder (×2) → puis seulement Modifier.
>
> **Règle d'argent** : La datasheet et la sérigraphie font toujours foi. En cas de doute, on ne flashe pas.
>
> **Règle de bronze** : Un dump non vérifié n'est pas un dump. C'est un vœu pieux.

---

## 🗺️ Sommaire

1. [Le Rituel : réflexes de sécurité](#1-le-rituel)
2. [L'Armoire : outils logiques](#2-larmoire)
3. [L'Établi : outils physiques](#3-létabli)
4. [Bus Pirate v3.6/v4 : parler aux composants](#4-bus-pirate)
5. [CH341A : le marteau-pilon](#5-ch341a)
6. [Analyseur logique : observer sans piloter](#6-analyseur-logique)
7. [USBasp : dumper les AVR](#7-usbasp)
8. [ST-Link / J-Link : les classiques ARM](#8-st-link-j-link)
9. [Jeff Probe / Black Magic : ARM sans serveur](#9-jeff-probe)
10. [Nu-Link Plus : Nuvoton](#10-nu-link-plus)
11. [FT2232H / Picoprobe : les sondes ouvertes](#11-sondes-ouvertes)
12. [Playbooks de séance](#12-playbooks)
13. [Protections, verrous et comment les contourner](#13-protections)
14. [Outils logiciels : la trousse du reverseur](#14-outils-logiciels)
15. [Lois immuables et anti-patterns](#15-lois)
16. [Annexes techniques](#16-annexes)

---

## 1. Le Rituel : réflexes de sécurité

*À réciter avant chaque branchement, sans exception. Idéalement à voix basse, lumière tamisée, The Pop Group en fond.*

### Les 6 classiques

1. **Masse commune (GND) en premier, toujours.**
2. **Vérifier la tension de la cible** (1,8 V / 3,3 V / 5 V) au multimètre.
3. **Une seule source d'alimentation** : la cible ou l'outil, jamais les deux.
4. **Brancher et débrancher les fils hors tension.**
5. **Repérer la broche 1** (triangle, point, pastille carrée, fil rouge de la nappe).
6. **Lire et sauvegarder avant d'écrire ou d'effacer.** Deux dumps identiques sinon ça n'a pas eu lieu.

### Les 4 renforcements

- **Niveaux logiques** : 5 V sur une entrée 3,3 V ou 1,8 V = destruction quasi certaine. Adaptateur de niveaux obligatoire.
- **RS-232 ≠ UART TTL** : les ±12 V du RS-232 détruisent Bus Pirate, analyseur, USBasp, Jeff Probe. Convertisseur MAX3232 requis.
- **Courant d'alimentation limité des outils** (Bus Pirate surtout). Alimentation externe pour les cibles gourmandes.
- **Puce verrouillée** (RDP, lock bits, eFuse) : un effacement pour déverrouiller détruit le contenu. Dumper d'abord si possible.

### Les 3 lois physiques

- **ESD** : bracelet antistatique relié à la terre, surtout en hiver, surtout sur les Flash NAND et les ARM.
- **Plomb** : les soudures anciennes contiennent du plomb. Ventiler, se laver les mains, ne pas manger en soudant.
- **Fumées de flux** : hotte ou extracteur. Les vapeurs de colophane ne sont pas anodines.
- **Condensateurs chargés** : une alim à découpage débranchée peut garder 400 V pendant des minutes. Décharger avant de toucher.

### Linux : préparer la séance

```bash
sudo usermod -aG dialout $USER   # puis se reconnecter
ls /dev/ttyUSB* /dev/ttyACM*     # repérer les ports
```

Refus d'accès USB : règles udev ou groupe `dialout`. Pour les sondes commerciales (J-Link, ST-Link), installer les règles udev du constructeur.

---

## 2. L'Armoire : outils logiques

| Je veux… | Outil | Liaison | Notes |
|---|---|---|---|
| Interroger capteur / EEPROM / flash | Bus Pirate v3.6 / v4 | SPI, I²C, UART, 1-Wire, JTAG (v4) | Maître SPI seulement (v3.6) |
| Dumper une Flash SPI sans dessouder | CH341A + pince SOIC8 | SPI | Low-cost, lent, brut |
| Voir ce qui circule sur les fils | Analyseur logique (fx2lafw, DSLogic, Saleae) | 8–16 entrées | Passif, ne pilote rien |
| Lire / écrire un AVR | USBasp | ISP | Numérotation 10 ↔ 6 pins différente |
| Déboguer / dumper un STM32 | ST-Link V2 / V3 | SWD / JTAG | Outil officiel, le plus courant |
| Déboguer / dumper un ARM Cortex | Jeff Probe / Black Magic | SWD / JTAG | Serveur GDB intégré |
| Déboguer ARM multi-sondes | FT2232H / Picoprobe | SWD / JTAG | OpenOCD, CMSIS-DAP |
| Déboguer un Nuvoton | Nu-Link Plus | SWD / ICP | Outil officiel + OpenOCD 0.12+ |
| Déboguer commercial | J-Link (Segger) | SWD / JTAG | Rapide, cher, universel |
| Piloter un bus CAN | CANable, USBtin, Kvaser | CAN | Le Bus Pirate seul ne le gère pas |

### Réflexes d'outillage

- **Couleurs des câbles** : varient selon les clones. Se fier au brochage, pas à la couleur.
- **Puce 1,8 V** : adaptateur de niveaux obligatoire avec Bus Pirate, USBasp ou CH341A.
- **Flash SPI sur carte** : le processeur peut perturber le bus. Maintenir en reset ou dessouder.
- **Clone de sonde** : vérifier le firmware, certains ST-Link clones ont un firmware bridé.

---

## 3. L'Établi : outils physiques

*Le hardware hacking ne se fait pas qu'avec des sondes. Il faut aussi un établi digne de ce nom.*

### Le minimum vital

| Outil | Usage | Notes |
|---|---|---|
| **Multimètre** (True RMS) | Continuité, tension, résistance | Le premier outil à acheter. Fluke, Brymen, ou au moins Uni-T |
| **Fer à souder** (station) | 350 °C typique, panne fine | Hakko FX-888D, JBC, ou au moins un clone correct |
| **Pince SOIC8** | Saisir les Flash sans dessouder | Qualité médiocre = lectures foireuses. Prévoir plusieurs tailles |
| **Loupe binoculaire** ou microscope USB | Inspecter, souder du 0402 | Indispensable dès qu'on fait du SMD |
| **Alimentation de labo** | 0–30 V, 0–5 A, protection court-circuit | Pour alimenter les cibles proprement |
| **Pompe à dessouder + tresse** | Retirer la soudure | Tresse tressée large (2–3 mm) |
| **Air chaud** (détacheur) | Dessouder QFP, QFN, BGA | 300–350 °C, flux obligatoire |
| **Flux** (gel ou pâte) | Partout, toujours | Amtech, Chip Quik, ou un clone correct |
| **Bracelet ESD** | Protection statique | Relié à la terre, pas au neutre |
| **Tapis anti-statique** | Isoler la zone de travail | Relié à la terre |

### Le confort qui change tout

- **Troisième main** avec loupe : pour tenir la carte pendant qu'on sonde.
- **Pointes de touche fines** : pour sonder les CMS sans court-circuiter.
- **Pinces croco à crochet** : pour maintenir les fils sur les pads CMS.
- **Câbles silicone** : souples, résistent à la chaleur, ne fondent pas sur le fer.
- **Étiqueteuse** : pour marquer les câbles, les dumps, les cartes.

---

## 4. Bus Pirate : parler aux composants

Terminal série qui pilote SPI, I²C, UART, 1-Wire et GPIO sans écrire de programme. Le **v3.6** est le plus répandu ; le **v4** ajoute le JTAG, un meilleur débit et un firmware plus propre.

### Connexion

```bash
screen /dev/ttyUSB0 115200      # ou PuTTY / minicom
```

### Cheatsheet de commandes

| Commande | Effet |
|---|---|
| `?` | Aide |
| `i` | Version matériel et firmware |
| `m` | Choisir le mode |
| `W` / `w` | Alimentation cible : marche / arrêt |
| `P` / `p` | Résistances de tirage : marche / arrêt |
| `v` | État et tension des broches |
| `[` `]` | Début / fin de transaction |
| `r:N` | Lire N octets |

Les tirages internes ne fonctionnent que si `VPU` est reliée à 3,3 V ou 5 V.

### Grimoire I²C

Câblage : `MOSI → SDA`, `CLK → SCL`, `3V3 → VCC et VPU`, `GND → GND`.

Scanner le bus :
```
HiZ> m          (4 : I2C, ~100 kHz)
I2C> W          alimente la cible
I2C> P          active les tirages
I2C> (1)        macro : scan des adresses
0xEC(0x76 W) 0xED(0x76 R)
```

Le Bus Pirate affiche les adresses sur 8 bits : `0x76` (7 bits) donne `0xEC` en écriture et `0xED` en lecture.

Identifier un BMP280 (registre `0xD0` = ID) :
```
I2C> [0xEC 0xD0 [0xED r]
```
Réponse attendue : `0x58` pour un BMP280 (`0x60` pour un BME280).

Lire une EEPROM AT24C256 (adresse `0x50`, 16 octets depuis `0x0000`) :
```
I2C> [0xA0 0x00 0x00 [0xA1 r:16]
```

### Grimoire Flash SPI (dumper une W25Q32, 3,3 V)

| Broche flash (SOIC8) | Bus Pirate |
|---|---|
| 1 /CS | CS |
| 2 DO | MISO |
| 3 /WP | 3V3 |
| 4 GND | GND |
| 5 DI | MOSI |
| 6 CLK | CLK |
| 7 /HOLD | 3V3 |
| 8 VCC | 3V3 |

Mode `SPI` : réglages par défaut, sortie Normal (3,3 V / GND) et non open drain.

```
SPI> W
SPI> [0x9F r:3]
0xEF 0x40 0x16        Winbond, 32 Mbit (4 Mo)
SPI> [0x03 0x00 0x00 0x00 r:256]
```

Dump complet avec flashrom (quitter le terminal d'abord) :
```bash
flashrom -p buspirate_spi:dev=/dev/ttyUSB0,spispeed=1M -r dump1.bin
flashrom -p buspirate_spi:dev=/dev/ttyUSB0,spispeed=1M -r dump2.bin
cmp dump1.bin dump2.bin && echo "Lecture fiable"
```

Sur une carte (pince SOIC8), le processeur peut perturber le bus. Si les deux lectures diffèrent : maintenir le processeur en reset, raccourcir les fils ou dessouder la puce.

### Grimoire UART (écouter un GPS, une console…)

Câblage : `TX cible → MISO`, `GND → GND`, `3V3 → VCC`. Croiser TX/RX en mode bidirectionnel.

```
HiZ> m          (3 : UART, 9600 bauds, 8N1)
UART> W
UART> (2)       macro : écoute en direct
$GPGGA,123519,4807.038,N,01131.000,E,1,08,0.9,545.4,M,46.9,M,,*47
```

### Grimoire 1-Wire (DS18B20)

Câblage : `MOSI → DQ`, résistance 4,7 kΩ entre DQ et 3V3, alimentation 3V3 + GND.

```
1-WIRE> W
1-WIRE> [0xCC 0x44]          lance la conversion (attendre 750 ms)
1-WIRE> [0xCC 0xBE r:2]      lit 2 octets : LSB puis MSB
```

Température = `(MSB × 256 + LSB) / 16` en °C. **Attention aux négatifs** : si le bit 15 du mot 16 bits est à 1, la température est négative. Exemple : `0xF2 0xFF` → -14 × 16 = -0,875 °C.

### Limites du Bus Pirate

- **Lent** : un dump de plusieurs Mo prend du temps.
- **Maître SPI seulement** (v3.6) : ne simule pas un capteur esclave.
- **Courant limité** : alim externe recommandée pour cibles gourmandes.
- **Pas de JTAG** (v3.6) : le v4 le gère.

---

## 5. CH341A : le marteau-pilon

Le programmateur à 8 € qui sauve des vies. Lent, brutal, mais il lit et écrit les Flash SPI et les EEPROM I²C sans poser de questions.

### Matériel

- **CH341A noir** (version classique) : USB, pince SOIC8, adaptateur 24/25/93.
- **CH341A + EEPROM Tool** : logiciel Windows basique, à éviter si possible.
- **AsProgrammer** ou **ch341eeprom** (Linux) : bien meilleurs.

### Installation Linux

```bash
sudo apt install ch341eeprom          # ou compiler depuis GitHub
# ou utiliser AsProgrammer via Wine
```

### Câblage pince SOIC8

| Pince (broche) | CH341A |
|---|---|
| 1 /CS | CS |
| 2 DO | MISO |
| 3 /WP | VCC (via adaptateur) |
| 4 GND | GND |
| 5 DI | MOSI |
| 6 CLK | CLK |
| 7 /HOLD | VCC (via adaptateur) |
| 8 VCC | VCC |

**Attention** : le CH341A sort du 5 V par défaut. Pour une Flash 3,3 V, utiliser l'adaptateur fourni ou un adaptateur de niveaux.

### Dump

```bash
ch341eeprom -f 25q32 -r dump1.bin
ch341eeprom -f 25q32 -r dump2.bin
cmp dump1.bin dump2.bin && echo "Lecture fiable"
```

### Quand l'utiliser

- Flash SPI sur carte, sans dessouder, quand le Bus Pirate est trop lent.
- EEPROM 24Cxx en I²C (via l'adaptateur).
- Dépannage de BIOS/UEFI corrompu.

### Quand l'éviter

- Cibles 1,8 V (sans adaptateur).
- Flash en-circuit avec SoC actif (préférer flashrom + Bus Pirate).
- Quand on veut du JTAG ou du SWD (ce n'est pas son métier).

---

## 6. Analyseur logique : observer sans piloter

Il écoute sans piloter. Il traduit des chronogrammes en octets lisibles.

### Installation

```bash
sudo apt install pulseview sigrok-cli sigrok-firmware-fx2lafw
sigrok-cli --scan
```

Le firmware `fx2lafw` est chargé en RAM à chaque branchement : rien à flasher.

Sous Windows : pilote WinUSB avec Zadig.

`CH1…CH8` du boîtier = `D0…D7` dans sigrok. Plage 0–5 V, jamais de RS-232 en direct.

### Quelle fréquence d'échantillonnage ?

Viser 4 à 10 fois la fréquence du signal.

| Signal | Réglage conseillé |
|---|---|
| UART 115200 | 1 MHz |
| I²C 400 kHz | 4 MHz |
| SPI 1 MHz | 8 à 12 MHz |
| SPI 5 MHz | 24 MHz (limite pratique) |
| JTAG 10 MHz | 48 MHz+ |

### Dépanner un I²C muet

`CH1 → SCL`, `CH2 → SDA`, `GND`. PulseView : 4 MHz, 1 M échantillons, déclenchement front descendant de D1, décodeur I²C.

```bash
sigrok-cli -d fx2lafw -c samplerate=4m --samples 1m \
  --triggers D1=f -P i2c:scl=D0:sda=D1
```

| Ce que l'on voit | Piste |
|---|---|
| Adresse puis NACK | Mauvaise adresse (0x76 ou 0x77 selon SDO), capteur non alimenté |
| Lignes toujours à 0 | Tirages absents, court-circuit |
| Rien du tout | Bus jamais initialisé, mauvaises broches |

### Vérifier un driver SPI

`CH1=CS`, `CH2=CLK`, `CH3=MOSI`, `CH4=MISO`.

```bash
sigrok-cli -d fx2lafw -c samplerate=12m --samples 2m \
  --triggers D0=f -P spi:cs=D0:clk=D1:mosi=D2:miso=D3
```

Comparer aux octets de la datasheet. S'ils sont faux : mode SPI (CPOL/CPHA) d'abord, puis ordre des bits.

### Trouver la vitesse d'un UART inconnu

Capturer TX et mesurer l'impulsion la plus courte avec les curseurs. `débit ≈ 1 / durée d'un bit` : 104 µs → 9600 bauds ; 8,68 µs → 115200 bauds.

### Exercice rituel

Espionner le Bus Pirate en parallèle sur `[0x9F r:3]` : on doit retrouver `9F` sur MOSI puis `EF 40 16` sur MISO. Le meilleur exercice pour débuter.

---

## 7. USBasp : dumper les AVR

### Câblage

Les numéros diffèrent entre les deux connecteurs :

| Signal | USBasp 10 broches | ICSP 6 broches du Nano |
|---|---|---|
| MOSI | 1 | 4 |
| VCC | 2 | 2 |
| RESET | 5 | 5 |
| SCK | 7 | 3 |
| MISO | 9 | 1 |
| GND | 4, 6, 8, 10 | 6 |

Le plus sûr : adaptateur 10 → 6 broches. Débrancher l'USB du Nano si le USBasp l'alimente.

Cavaliers des clones (lire la sérigraphie) : alimentation cible (souvent `JP1`), mise à jour du USBasp (`JP2`), horloge lente (`JP3`).

### Étape 1 : vérifier la communication

```bash
avrdude -c usbasp -p m328p -v
```

Signature attendue : `0x1e950f` (ATmega328P). Un clone peut annoncer `0x1e9516` (328PB, `-p m328pb`).

En cas d'échec : câblage, puis `-B 10` (horloge ISP ralentie).

### Étape 2 : lire les fusibles et les verrous

```bash
avrdude -c usbasp -p m328p -U lfuse:r:-:h -U hfuse:r:-:h \
        -U efuse:r:-:h -U lock:r:-:h
```

Noter ces valeurs. Sur un Nano, `lfuse = 0xFF` (quartz 16 MHz) est habituel.

| Verrou lock | Signification |
|---|---|
| 0xFF, 0xCF, 0x0F | Lecture possible (les bits hauts protègent la zone bootloader) |
| 0xFE | Écriture bloquée, lecture possible |
| 0xFC | Lecture et écriture bloquées |

Les deux bits de poids faible décident. Une puce verrouillée ne se débloque qu'avec un effacement complet, qui détruit le programme.

### Étape 3 : dumper

```bash
avrdude -c usbasp -p m328p \
  -U flash:r:nano_flash.hex:i \
  -U eeprom:r:nano_eeprom.hex:i
```

La flash contient le programme et le bootloader (fin de mémoire).

### Étape 4 : analyser

```bash
avr-objcopy -I ihex -O binary nano_flash.hex nano_flash.bin
strings -n 4 nano_flash.bin
avr-objdump -D -b binary -m avr5 nano_flash.bin > nano.asm
```

Ghidra sait aussi charger le fichier (processeur AVR8). On ne récupère pas le code source `.ino` : noms de variables et de fonctions perdus.

### Étape 5 : restaurer ou cloner

```bash
avrdude -c usbasp -p m328p -U flash:w:nano_flash.hex:i -U eeprom:w:nano_eeprom.hex:i
```

L'écriture de la flash efface d'abord la puce. Restaurer les fusibles notés à l'étape 2, puis le verrou en dernier.

### Variante sans USBasp

Le bootloader permet de relire la flash par le simple câble USB :

```bash
avrdude -c arduino -p m328p -P /dev/ttyUSB0 -b 115200 \
  -U flash:r:nano_serie.hex:i
# ancien bootloader : -b 57600
```

---

## 8. ST-Link / J-Link : les classiques ARM

### ST-Link V2 / V3

La sonde officielle STMicroelectronics. La plus répandue au monde pour les STM32.

**Câblage SWD** (connecteur 4 broches typique) :

| ST-Link | Cible |
|---|---|
| 3,3 V | VDD (optionnel, si alim par sonde) |
| SWDIO | SWDIO |
| GND | GND |
| SWCLK | SWCLK |

**Installation Linux** :

```bash
sudo apt install stlink-tools openocd gdb-multiarch
```

**Règles udev** (si refus d'accès) :

```bash
sudo tee /etc/udev/rules.d/99-stlink.rules <<EOF
SUBSYSTEM=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="3748", MODE="0666"
SUBSYSTEM=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="374b", MODE="0666"
EOF
sudo udevadm control --reload-rules
```

**Utilisation** :

```bash
st-info --probe                     # identifier la cible
st-flash read dump.bin 0x08000000 0x10000   # dumper 64 Ko
st-flash write firmware.bin 0x08000000
```

**Avec OpenOCD** :

```bash
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg
# Second terminal :
gdb-multiarch firmware.elf
(gdb) target extended-remote :3333
(gdb) monitor reset halt
(gdb) load
```

### J-Link (Segger)

La sonde commerciale de référence. Rapide, universelle, chère. Les clones chinois existent mais ont un firmware bridé.

**Câblage** : identique au ST-Link pour le SWD (SWDIO, SWCLK, GND, VTref).

**Installation** :

```bash
# Télécharger depuis segger.com
sudo dpkg -i JLink_Linux_V*.deb
```

**Utilisation** :

```bash
JLinkExe
> connect
> Device? STM32F103C8
> Interface? SWD
> Speed? 4000
> readmem 0x08000000 0x10000 dump.bin
> savebin dump.bin 0x08000000 0x10000
> exit
```

**Avec OpenOCD** :

```bash
openocd -f interface/jlink.cfg -f target/stm32f1x.cfg
```

### Quand choisir quoi

| Sonde | Usage | Prix |
|---|---|---|
| ST-Link V2 clone | STM32, débutant | 3 € |
| ST-Link V3 | STM32 avancé, multi-cibles | 30 € |
| J-Link EDU | Éducation, tout ARM | 50 € |
| J-Link BASE | Pro, rapide | 400 €+ |
| Picoprobe | Open, RP2040, ARM | 5 € |

---

## 9. Jeff Probe / Black Magic : ARM sans serveur

Dérivée de la Black Magic Probe (tensions cible : 1,8 à 5 V). Le serveur GDB est dans la sonde : ni OpenOCD, ni CMSIS-DAP. Elle apparaît comme deux ports série : le premier pour GDB, le second pour l'UART de la cible. Toujours commencer par `monitor version`.

### Connecteur ARM 10 broches (1,27 mm)

| Broche | Signal | Broche | Signal |
|---|---|---|---|
| 1 | VTref (tension cible) | 2 | SWDIO / TMS |
| 3 | GND | 4 | SWCLK / TCK |
| 5 | GND | 6 | SWO / TDO |
| 7 | absent | 8 | TDI |
| 9 | GND detect | 10 | nRESET |

En SWD avec des Dupont : VTref, SWDIO, SWCLK, GND (et nRESET si possible).

### Première connexion (STM32 « Blue Pill »)

```bash
sudo apt install gdb-multiarch
gdb-multiarch firmware.elf
(gdb) target extended-remote /dev/ttyACM0
(gdb) monitor version
(gdb) monitor swdp_scan        # monitor jtag_scan pour du JTAG
(gdb) attach 1
```

Sous Windows : `target extended-remote COM3`.

### Flasher et déboguer

```
(gdb) load                     # écrit le .elf en flash
(gdb) compare-sections         # vérifie
(gdb) break main
(gdb) run
(gdb) next                     # ligne suivante
(gdb) step                     # entre dans la fonction
(gdb) print compteur
(gdb) watch compteur           # stoppe quand la variable change
(gdb) backtrace
(gdb) info registers
```

### Dumper la flash d'un STM32F103 (64 Ko)

```
(gdb) target extended-remote /dev/ttyACM0
(gdb) monitor swdp_scan
(gdb) attach 1
(gdb) dump binary memory stm32_flash.bin 0x08000000 0x08010000
(gdb) detach
```

Ne pas faire `load` avant la sauvegarde. Si la protection RDP est active, la lecture échoue.

### Console série en même temps

Câbler TX/RX de la cible au câble série de la sonde :

```bash
screen /dev/ttyACM1 115200
```

### Et les autres architectures ?

Le firmware part d'une version ancienne (v1.6) de Black Magic, orientée ARM. N'y pas compter pour RISC-V, MIPS ou les FPGA :

- **ESP32-C3** : son USB-JTAG intégré avec l'OpenOCD d'Espressif (`openocd -f board/esp32c3-builtin.cfg`).
- **Multi-architectures** : adaptateur FT2232H avec OpenOCD, ou J-Link (commercial).

---

## 10. Nu-Link Plus : Nuvoton

La sonde officielle Nuvoton (Cortex-M, et certains 8051).

### Câblage SWD

| Nu-Link | Cible |
|---|---|
| VCC | VDD |
| ICE_DAT | SWDIO |
| ICE_CLK | SWCLK |
| RST | nRESET |
| GND | GND |

Vérifier la sérigraphie et le réglage de tension du modèle avant de relier VCC.

### Voie 1 : outils Nuvoton (le plus simple, Windows)

NuMicro ICP Programming Tool : connecter, identifier, lire/sauvegarder, programmer. Débogage dans Keil MDK, IAR ou NuEclipse avec le pilote Nu-Link.

Sur une puce verrouillée : lecture impossible, et un effacement détruit son contenu.

### Voie 2 : OpenOCD (Linux)

OpenOCD 0.12 sait piloter le Nu-Link :

```bash
openocd -f interface/nulink.cfg -f target/numicro.cfg
```

Second terminal :

```
gdb-multiarch firmware.elf
(gdb) target extended-remote :3333
(gdb) monitor reset halt
(gdb) load
(gdb) continue
```

Prise en charge variable selon la puce et la version de sonde. En cas d'échec, essayer le fork OpenOCD-Nuvoton (GitHub OpenNuvoton).

---

## 11. FT2232H / Picoprobe : les sondes ouvertes

### FT2232H

Le chip FTDI double canal. Un canal pour JTAG/SWD, l'autre pour UART. La base de nombreuses sondes ouvertes (Tigard, C232HM, clones).

**Avec OpenOCD** :

```bash
openocd -f interface/ftdi/tigard.cfg -f target/stm32f1x.cfg
```

**Tigard** (sonde moderne basée sur FT2232H) : gère SWD, JTAG, SPI, I²C, UART, 1-Wire. La recommandation actuelle pour du multi-protocoles ouvert.

### Picoprobe

Un Raspberry Pi Pico transformé en sonde SWD/JTAG + UART. 5 €, open source, rapide.

**Firmware** :

```bash
git clone https://github.com/raspberrypi/picoprobe
cd picoprobe && mkdir build && cd build
cmake .. && make
# Flasher via BOOTSEL
```

**Câblage** :

| Pico | Cible |
|---|---|
| GP2 | SWCLK |
| GP3 | SWDIO |
| GP4 | UART TX (vers cible RX) |
| GP5 | UART RX (vers cible TX) |
| GND | GND |
| 3V3 | VTref (optionnel) |

**Avec OpenOCD** :

```bash
openocd -f interface/cmsis-dap.cfg -f target/rp2040.cfg
```

### CMSIS-DAP

Standard ouvert ARM. De nombreuses sondes (DAPLink, Picoprobe, certains clones) le supportent.

```bash
openocd -f interface/cmsis-dap.cfg -f target/stm32f1x.cfg
```

---

## 12. Playbooks de séance

### Playbook A : la carte inconnue

*À faire sur du matériel qui vous appartient ou que vous êtes autorisés à analyser.*

1. **Regarder** : photographier les deux faces, relever les références des puces, chercher les datasheets.
2. **Mesurer hors tension** : repérer GND en continuité, repérer les connecteurs non soudés (UART, SWD, JTAG).
3. **Mesurer sous tension** : relever les niveaux au multimètre.
4. **Écouter (analyseur logique)** : capturer le démarrage. Une ligne qui bavarde est souvent le TX d'une console.
5. **Interroger (Bus Pirate)** : scanner l'I²C, lire l'ID de la flash SPI.
6. **Sauvegarder (flashrom, avrdude, GDB)** : deux lectures identiques.
7. **Analyser** : `strings`, `binwalk dump.bin`, puis Ghidra.
8. **Déboguer (Jeff Probe ou Nu-Link)** : seulement après la sauvegarde.

### Playbook B : console / carte mère

1. Chercher les connecteurs UART/JTAG non peuplés : souvent les trous les plus accessibles de la carte. Brancher l'analyseur, capturer le boot, repérer le débit avec les curseurs.
2. Console série trouvée ? Écouter avec le Bus Pirate ou le port série de la Jeff Probe. Chercher un shell, un menu de recovery, des messages de log.
3. Identifier la flash SPI (souvent SOIC8). Lire l'ID avec `[0x9F r:3]`, puis dump complet avec flashrom sur pince SOIC8.
4. Si le SoC brouille le bus : maintenir le SoC en reset, ou dessouder la puce.
5. ARM Cortex identifié (SoC, décodeur vidéo…) ? Sonde SWD avec la Jeff Probe : `swdp_scan` puis dumper la mémoire avant toute modification.
6. JTAG trouvé sur la carte ? Chercher les TDI/TDO en chaîne, lire les IDCODE, chercher les fichiers BSDL.
7. **Toujours deux dumps identiques avant de flasher quoi que ce soit.** Garder une copie du dump d'origine intouchée.

### Playbook C : lecteur DVB-S/T

1. Le firmware vit presque toujours dans une flash SPI : commencer par l'ID puis le dump (Playbook B, étapes 3–4).
2. Les réglages utilisateur (chaînes, positions rotor) sont souvent en EEPROM I²C : scanner le bus I²C (adresses fréquentes : `0x50` EEPROM, `0x68` RTC…), la lire avec le Bus Pirate.
3. Le tuner/démodulateur parle souvent en I²C : l'écouter à l'analyseur logique pendant un zapping pour repérer les adresses.
4. Analyser le dump : `binwalk` pour repérer le(s) système(s) de fichiers embarqués, `strings` pour les indices (noms de modules, versions).
5. Frontend verrouillé ou menu caché : ne toucher à rien avant un dump double, vérifié, et sauvegardé ailleurs.

### Playbook D : IoT (caméra IP, routeur, box, électroménager « smart »)

1. **Identifier le SoC** : souvent MediaTek, Realtek, HiSilicon, Qualcomm Atheros, Broadcom. Chercher la référence, trouver la datasheet ou au moins un pinout.
2. **UART** : 90 % des IoT ont un UART de debug non peuplé. 4 pads en ligne, souvent marqués `TX`, `RX`, `GND`, `VCC` (ou juste 4 trous). Commencer à 115200, puis 57600, puis 9600.
3. **Flash** : SPI NOR (W25Qxx, GD25Qxx) ou NAND. Lire l'ID, dumper.
4. **Analyser** : `binwalk -e dump.bin` pour extraire le firmware. Chercher `squashfs`, `cramfs`, `ubifs`.
5. **Backdoors classiques** : telnet ouvert, dropbear sans mot de passe, compte `root`/`root`, port 23/tcp non filtré.
6. **Modification** : ajouter `telnetd` dans le script de démarrage, ou remplacer le firmware par OpenWrt si supporté.

### Playbook E : véhicule / CAN

1. **Port OBD2** : 16 broches, broche 6 = CAN-H, broche 14 = CAN-L, broche 4/5 = GND, broche 16 = +12 V.
2. **Matériel** : CANable (clone), USBtin, Kvaser, ou un simple MCP2515 sur Arduino.
3. **Capture** :
   ```bash
   sudo slcand -o -c -s6 /dev/ttyUSB0 can0
   sudo ip link set can0 up
   candump can0
   ```
4. **Analyse** : `savvycan` (GUI), ou `can-utils` en CLI.
5. **Injection** : `cansend can0 123#DEADBEEF` (ID 0x123, données DEADBEEF).
6. **Attention** : injecter n'importe quoi peut déclencher des airbags, bloquer les freins, ou mettre le moteur en mode dégradé. **Ne jamais tester sur la route.**

### Playbook F : trouver le JTAG sur une carte inconnue

1. **Chercher les IDCODE** : en JTAG, la première réponse d'une puce est son IDCODE (32 bits). Avec un analyseur logique, capturer TCK, TMS, TDI, TDO, et chercher les patterns.
2. **JTAGenum** (Arduino) : script qui balaye les broches pour trouver le JTAG.
   ```bash
   # Flasher JTAGenum.inon sur un Arduino
   # Connecter les pins de l'Arduino à la carte cible
   # Lire la sortie série
   ```
3. **Outil `jtag` de l'analyseur logique** : sigrok peut décoder le JTAG et extraire les IDCODE.
4. **Fichiers BSDL** : une fois l'IDCODE connu, chercher le fichier BSDL du composant (Boundary-Scan Description Language). Il décrit les broches et les registres.

---

## 13. Protections, verrous et comment les contourner

### STM32 : RDP (Readout Protection)

| Niveau | Effet |
|---|---|
| 0 (défaut) | Flash totalement ouverte. Debug, boot RAM, bootloader : tout est possible. |
| 1 | Accès debug à la flash et SRAM2 interdit (bus error). Le code utilisateur fonctionne. |
| 2 | Toutes les protections du niveau 1, **plus** : option bytes figés, JTAG/SWV/ETM/boundary scan désactivés **définitivement**. |
| 0.5 (TrustZone uniquement) | Debug non-sécurisé autorisé, flash sécurisée protégée. |

**Régression** : passer de RDP 1 à 0 déclenche un effacement massif de la flash, SRAM2 et backup registers. Le contenu est perdu.

**Conséquence pratique** : un STM32 en RDP 1 ne peut pas être dumpé. Tenter de le déverrouiller efface tout. La seule « lecture » possible est le code qui tourne déjà.

**Contournement** :
- **Fault injection** : glitch sur VDD ou sur le clock au moment du boot, pour sauter l'instruction qui vérifie le RDP. Matériel : glitcher (ChipSHouter, Riscure), oscilloscope, trigger.
- **BootROM exploits** : certaines versions de bootROM STM32 ont des failles (ex : AN2606 pour le boot depuis la SRAM).
- **Side-channel** : power analysis (DPA/SPA) pour extraire la clé de chiffrement si la flash est chiffrée.
- **Décapage** : retirer le package de la puce, lire directement la matrice de silicium au FIB/SEM. Cher, destructif, ultime recours.

### AVR : Lock Bits

| Verrou | Lecture | Écriture |
|---|---|---|
| 0xFF, 0xCF, 0x0F | Possible | Possible (bits hauts = protection bootloader) |
| 0xFE | Possible | Bloquée |
| 0xFC | Bloquée | Bloquée |

Les deux bits de poids faible décident. Une puce verrouillée ne se débloque qu'avec un chip erase complet, qui détruit le programme.

**Contournement** : fault injection sur le signal de reset pendant le chip erase, pour annuler l'effacement mais garder le déverrouillage. Technique décrite dans les papiers de Skorobogatov.

### Nuvoton : LOCK et KEYLOCK

Le bit `LOCK` dans `CONFIG0[1]` contrôle le chiffrement de la flash. Quand il est actif (0 = chiffré), seuls l'ID device, `Config0` et `Config1` restent lisibles via SWD/ICP ; le reste est verrouillé à `0xFFFFFFFF`.

Le KEYLOCK (sécurité par clé) verrouille APROM, LDROM, SPROM et CONFIG en écriture. Seul un effacement complet (whole chip erase) peut lever le verrou, et il détruit tout.

### ESP32 : Secure Boot et eFuses

L'ESP32 utilise des eFuses (bits OTP) pour :

- **Secure Boot** : vérification de signature RSA/ECDSA du bootloader et des applications. Une fois activé, seul un firmware signé avec la clé correcte démarre.
- **Flash Encryption** : chiffrement du contenu de la flash externe.
- **Désactivation JTAG** : si Secure Boot ou Flash Encryption est actif, JTAG est désactivé.
- **UART Download Mode** : peut être restreint ou désactivé définitivement.

**Conséquence** : un ESP32 avec Secure Boot activé et JTAG désactivé est incassable par les outils standards. Le dump de la flash donnera des données chiffrées.

**Contournement** : si le développeur a laissé `UART Download Mode` actif, on peut encore flasher (pas lire). Sinon, fault injection sur le boot pour bypasser la vérification de signature.

### RP2040 / RP2350 : OTP et verrouillage

Le RP2040 permet de désactiver définitivement le port SWD par un bit OTP (`picotool lock`). Cette opération est irréversible. Le RP2350 ajoute Secure Boot, Encrypted Boot et des mécanismes de verrouillage matériel (hard lock / soft lock).

### Tableau récapitulatif

| Famille | Mécanisme | Effet | Contournement |
|---|---|---|---|
| AVR | Lock bits | Lecture/écriture bloquée | Chip erase (détruit tout) ou fault injection |
| STM32 | RDP 1 | Debug interdit, code tourne | Effacement massif si régression, ou fault injection |
| STM32 | RDP 2 | Debug mort définitivement | Décapage (FIB/SEM) |
| Nuvoton | LOCK / KEYLOCK | Lecture/écriture bloquée | Whole chip erase |
| ESP32 | Secure Boot + eFuse | Firmware signé, JTAG off | Fault injection si UART Download actif |
| RP2040 | OTP SWD disable | Debug mort | Irréversible |

### Glitching : principes

Le glitching consiste à perturber brièvement l'alimentation (VDD) ou l'horloge (CLK) d'un microcontrôleur au moment précis où il exécute une instruction critique (ex : vérification de RDP).

**Matériel** :
- **Glitcher** : ChipSHouter (NewAE), Riscure Inspector, ou un DIY (MOSFET + Arduino + oscilloscope).
- **Trigger** : un signal de la cible (ex : front montant sur une broche au boot) qui déclenche le glitch avec un délai précis.
- **Oscilloscope** : pour visualiser le trigger et ajuster le délai.

**Méthode** :
1. Identifier l'instruction critique (ex : `LDR R0, [RDP]` puis `CMP R0, #0`).
2. Trouver le trigger (ex : front montant sur une broche au boot).
3. Balayer les délais (de 0 à quelques µs après le trigger).
4. Pour chaque délai, observer le comportement (la cible boot-elle normalement ? le debug est-il actif ?).
5. Répéter des milliers de fois pour trouver le délai qui bypass la vérification.

**Résultat** : la cible boot avec le debug actif, on peut dumper la flash.

---

## 14. Outils logiciels : la trousse du reverseur

### Dump et extraction

| Outil | Usage |
|---|---|
| **flashrom** | Dump/flash de Flash SPI, parallel, I²C. Supporte des centaines de programmateurs. |
| **binwalk** | Analyse de firmware : détecte les systèmes de fichiers, compresseurs, exécutables. |
| **firmware-mod-kit** | Extraction et reconstruction de firmwares (surtout routeurs). |
| **ubireader** | Extraction de UBI/UBIFS (NAND flash). |
| **jefferson** | Extraction de JFFS2. |
| **cramfsswap** | Extraction de cramfs. |

**Workflow binwalk** :

```bash
binwalk dump.bin                 # analyse
binwalk -e dump.bin              # extraction
binwalk -E dump.bin              # entropie (visualiser les zones chiffrées/compressées)
```

### Reverse engineering

| Outil | Usage |
|---|---|
| **Ghidra** | Désassembleur/décompilateur gratuit (NSA). Multi-architectures. |
| **IDA Free / Pro** | Le standard commercial. |
| **radare2 / rizin** | Framework CLI, puissant, scriptable. |
| **Cutter** | GUI pour radare2/rizin. |
| **Binary Ninja** | Commercial, excellente UX. |
| **Hopper** | Commercial, macOS/Linux, bon pour ARM/MIPS. |

**Workflow Ghidra** :

1. Créer un projet, importer le binaire.
2. Choisir le processeur (ARM, MIPS, AVR, etc.).
3. Analyser (Auto Analyze).
4. Chercher les chaînes (`strings`), les fonctions intéressantes (`main`, `check_password`, etc.).
5. Décompiler, lire, annoter.

### Analyse de protocoles

| Outil | Usage |
|---|---|
| **PulseView / sigrok** | Analyseur logique, décodeurs de protocoles. |
| **Wireshark** | Analyse de paquets réseau (y compris CAN via plugin). |
| **SavvyCAN** | Analyse et injection CAN. |
| **UART/Serial terminal** : `screen`, `minicom`, `picocom`, `PuTTY` | Console série. |

### Analyse de circuits

| Outil | Usage |
|---|---|
| **KiCad** | CAO électronique, pour documenter un circuit reverse-engineered. |
| **Fritzing** | Plus simple, pour schémas rapides. |

---

## 15. Lois immuables et anti-patterns

### Les 10 commandements du hardware hacker

1. **Tu ne flasheras pas sans deux dumps identiques.**
2. **Tu ne dessouderas pas sans photographier avant.**
3. **Tu ne brancheras pas sans vérifier les niveaux logiques.**
4. **Tu ne mélangeras pas les alimentations.**
5. **Tu ne confondras pas RS-232 et UART TTL.**
6. **Tu ne feras pas confiance aux couleurs des câbles.**
7. **Tu ne toucheras pas à une puce verrouillée sans avoir sauvegardé.**
8. **Tu ne testeras pas sur la route (CAN).**
9. **Tu ne souderas pas sans ventilation.**
10. **Tu douteras toujours de ton câblage avant de douter de la cible.**

### Les anti-patterns qui tuent

| Anti-pattern | Conséquence |
|---|---|
| Flasher sans dump de sauvegarde | Brick irréversible |
| Brancher du 5 V sur du 1,8 V | Puce morte |
| Confondre TX et RX | Rien ne marche, mais rien ne brûle (sauf si les deux drivers forcent) |
| Alimenter la cible ET la sonde en même temps | Conflits de régulateurs, fumée |
| Dessouder sans flux | Pads arrachés, pistes liftées |
| Utiliser une pince SOIC8 pourrie | Lectures corrompues, perte de temps |
| Ignorer le reset du SoC sur une flash en-circuit | Dump invalide |
| Chip erase une puce verrouillée « pour voir » | Contenu perdu |
| Tester du glitching sans oscilloscope | Perte de temps, aucun résultat |
| Faire du CAN sans protection | Boîtier de contrôle brické, airbag déclenché |

### Les arnaques à connaître

- **Clone de sonde** : certains ST-Link ou J-Link clones ont un firmware bridé ou buggé. Vérifier la version.
- **Faux composants** : des Flash SPI contrefaites existent, avec des ID usurpés. Si le dump est incohérent, la puce est peut-être fausse.
- **Pince SOIC8 « compatible »** : les pinces à 2 € ont des contacts médiocres. Prévoir plusieurs tailles (SOIC8 150 mil, 208 mil, etc.).
- **Bus Pirate clone** : certains clones ont un firmware corrompu ou des composants de mauvaise qualité. Privilégier les sources reconnues.

---

## 16. Annexes techniques

### Annexe A : JTAG et SWD

**JTAG (IEEE 1149.1)** : conçu pour tester les soudures, puis utilisé pour programmer et déboguer.

| Fil | Rôle |
|---|---|
| TCK | Horloge |
| TMS | Pilote l'automate d'état |
| TDI | Données entrantes |
| TDO | Données sortantes |
| TRST | Reset (optionnel) |

TAP : automate à 16 états commandé par TMS.
IR / DR : charger une instruction, puis échanger des données.
IDCODE : 32 bits (version, référence, fabricant, bit à 1).
BYPASS : registre d'1 bit pour traverser une puce.
Boundary-scan : lire ou forcer les broches (fichier BSDL).
Chaîne : plusieurs puces en série, `TDO` de l'une vers `TDI` de la suivante.

JTAG transporte des bits. Le débogage processeur est défini par une couche propre à chaque architecture : CoreSight (ARM), Debug Module (RISC-V), EJTAG (MIPS). Il faut une sonde et un logiciel qui connaissent la cible, et un port non verrouillé.

**SWD** : alternative ARM à deux fils, `SWDIO` et `SWCLK`. `SWO`, optionnel, envoie des traces sans arrêter le processeur.

**ISP / ICSP / ICP** : programmation d'une puce déjà soudée. Chez AVR, l'ISP utilise le SPI et la broche RESET. Ce n'est pas du débogage.

### Annexe B : les mémoires

| Type | Volatile | Effacement | Usage |
|---|---|---|---|
| SRAM | oui | — | RAM des MCU, caches |
| DRAM / SDRAM / DDR | oui (rafraîchie) | — | Mémoire principale |
| Mask ROM | non | impossible | Code gravé en usine |
| PROM / OTP / eFuse | non | impossible | Clés, configuration définitive |
| EPROM | non | UV | Anciennes cartes |
| EEPROM | non | électrique, par octet | Réglages, calibration |
| Flash NOR | non | par secteur | Firmware, exécution directe possible |
| Flash NAND | non | par bloc | Stockage de masse, correction d'erreurs |
| eMMC | non | géré par contrôleur | NAND + contrôleur |
| FRAM | non | réécriture directe | Écritures très fréquentes |

En flash, programmer fait passer des bits de 1 à 0 ; revenir à 1 exige un effacement. L'endurance est limitée.

### Annexe C : PROM, PLA, PAL, GAL, CPLD, FPGA

| Composant | Principe | Reprogrammable |
|---|---|---|
| PROM | Matrice ET fixe, OU programmable | non |
| PLA | ET et OU programmables | selon modèle |
| PAL | ET programmable, OU fixe | non (fusibles) |
| GAL | PAL effaçable, sorties configurables | oui |
| CPLD | Plusieurs blocs type PAL, configuration conservée | oui |
| FPGA | Milliers de LUT et bascules, configuration souvent en RAM | oui |

Un PAL/GAL remplace de la logique câblée (décodage d'adresses). Description en CUPL ou ABEL, programmateur dédié.

Un FPGA se décrit en VHDL ou Verilog ; un FPGA à RAM recharge son bitstream au démarrage, souvent depuis une flash SPI.

Un PAL combinatoire protégé peut parfois être reconstitué en relevant sa table de vérité. Bien plus difficile avec des bascules internes.

### Annexe D : microprocesseur, microcontrôleur, SoC

|  | Contenu | Exemples |
|---|---|---|
| Microprocesseur (MPU) | Processeur seul, mémoire externe | 8086, 68000 |
| Microcontrôleur (MCU) | Processeur, flash, RAM, périphériques | ATmega328P, STM32, NuMicro |
| SoC | Système complexe intégré | Puces de smartphone, de routeur |

Vocabulaire : registres, GPIO, timers, interruptions, ADC/DAC, watchdog (redémarre un programme bloqué), bootloader (démarrage et mise à jour), fuses (réglages persistants).

### Annexe E : les protocoles

| Protocole | Fils (hors GND) | Horloge | Adressage | Débit courant |
|---|---|---|---|---|
| UART | TX, RX | non | aucun | 9600 à 115200 bauds et plus |
| SPI | SCK, MOSI, MISO, CS | oui | un CS par esclave | plusieurs dizaines de MHz |
| I²C | SDA, SCL | oui | 7 bits (ou 10) | 100 kHz, 400 kHz et plus |
| 1-Wire | DQ | non | identifiant 64 bits | environ 16 kbit/s |
| CAN | CANH, CANL | non | identifiant de message | jusqu'à 1 Mbit/s (classique) |

**UART** : ligne au repos à 1, bit de départ, 8 bits (poids faible d'abord), bit de stop (`8N1`). Croiser TX et RX.

**SPI** : full duplex, le maître fournit l'horloge. Quatre modes :

| Mode | CPOL | CPHA | Horloge au repos | Échantillonnage |
|---|---|---|---|---|
| 0 | 0 | 0 | basse | front montant |
| 1 | 0 | 1 | basse | front descendant |
| 2 | 1 | 0 | haute | front descendant |
| 3 | 1 | 1 | haute | front montant |

**I²C** : lignes à drain ouvert, résistances de tirage obligatoires (souvent 2,2 à 10 kΩ). Trame : START, adresse + bit R/W, ACK, données, STOP. Adresses fréquentes : `0x50` (EEPROM), `0x68` (DS3231, MPU-6050), `0x76/0x77` (BMP280), `0x3C` (écrans OLED).

**1-Wire** : reset et présence, puis commandes ROM et fonction. Résistance de tirage 2–10 kΩ toujours requise.

**CAN** : paire différentielle avec 120 Ω à chaque extrémité, transceiver obligatoire ; le Bus Pirate v3.6 seul ne le gère pas.

### Annexe F : niveaux logiques

3,3 V et 5 V ne sont pas toujours compatibles. Chercher « 5 V tolerant » dans la datasheet.

Adaptateur de niveaux : indispensable pour les puces 1,8 V avec Bus Pirate, USBasp ou CH341A.

RS-232 n'est pas un UART TTL : ses tensions détruisent les outils sans convertisseur.

### Annexe G : dépannage express

| Symptôme | Vérifier |
|---|---|
| Lecture de `0x00` ou `0xFF` partout | Alimentation, MISO, CS, masse |
| `target doesn't answer` (avrdude) | Câblage, `-B 10`, cavalier d'horloge lente, quartz de la cible |
| Scan I²C vide | VPU, tirages, SDA/SCL inversés |
| Caractères illisibles en UART | Débit, masse, polarité |
| Sonde SWD sans cible | VTref, reset, broches SWD réaffectées par le programme |
| Accès USB refusé (Linux) | Règles udev, groupe `dialout` |
| Dump SPI incohérent en-circuit | SoC qui parasite le bus, maintenir en reset ou dessouder |
| Glitching ne donne rien | Trigger mal synchronisé, fenêtre de glitch trop large, oscilloscope mal réglé |

### Annexe H : dessoudage SMD (pour accéder à la flash)

Quand la pince SOIC8 ne suffit pas (bus perturbé par le SoC, accès physique difficile), il faut dessouder.

**Air chaud** : méthode pratique pour SOIC, QFP, QFN. Température de départ 300–350 °C pour la plupart des travaux sans plomb. Flux obligatoire avant chauffe. Balayer la buse en petits cercles pour chauffer uniformément. Soulever la puce seulement quand tous les joints sont fondus, sans tordre ni faire levier.

**Précautions** :
- Photographier la zone avant intervention (repère broche 1, polarités).
- Protection ESD si la carte ou la puce est sensible.
- Flux avant chauffe, bouclier thermique (Kapton) pour les composants voisins.
- Débit d'air modéré : trop fort déplace les passifs environnants.

**Alternative** : alliage de démontage à basse température (fusion 58–91 °C) pour limiter le stress thermique.

### Annexe I : pinouts courants

**SOIC8 (Flash SPI typique, vue de dessus, repère broche 1 en haut à gauche)** :

```
    ┌──────┐
 1 │°     │ 8  VCC
 2 │      │ 7  /HOLD
 3 │      │ 6  CLK
 4 │      │ 5  DI (MOSI)
    └──────┘
 GND /WP  DO (MISO) /CS
```

**Connecteur JTAG 10 broches (2 × 5, pas 2,54 mm)** :

```
    ┌──────────┐
 1  │ TCK  TDO │ 2
 3  │ TMS  GND │ 4
 5  │ TDI  GND │ 6
 7  │ GND  GND │ 8
 9  │ GND  3V3 │ 10
    └──────────┘
```

**Connecteur ARM Cortex 10 broches (2 × 5, pas 1,27 mm)** :

```
    ┌──────────┐
 1  │ VTref SWDIO │ 2
 3  │ GND   SWCLK │ 4
 5  │ GND   SWO   │ 6
 7  │ n.c.  n.c.  │ 8
 9  │ GND   nRESET│ 10
    └──────────┘
```

**Port OBD2 (16 broches, vu de face, connecteur femelle)** :

```
    ┌──────────────────────┐
 1  │  2  3  4  5  6  7  8 │
 9  │ 10 11 12 13 14 15 16│
    └──────────────────────┘
```

Broches utiles :
- 4 : Chassis GND
- 5 : Signal GND
- 6 : CAN-H (ISO 15765-4)
- 14 : CAN-L (ISO 15765-4)
- 16 : +12 V batterie

### Annexe J : mini-glossaire

- **Dump** : copie du contenu d'une mémoire.
- **Flasher** : écrire en mémoire flash.
- **ELF / HEX / BIN** : exécutable avec symboles / texte avec adresses / octets bruts.
- **Breakpoint / watchpoint** : arrêt sur une instruction / sur un accès mémoire.
- **Datasheet** : documentation du composant, à lire en premier.
- **RDP** : Readout Protection (STM32).
- **eFuse** : bit OTP utilisé pour la configuration de sécurité (ESP32, RP2040).
- **Glitch** : perturbation brève de VDD ou CLK pour bypasser une vérification.
- **Fault injection** : famille d'attaques incluant glitching, laser, EM.
- **Side-channel** : attaque par observation (consommation, temps, émissions).
- **Decapping** : retrait du package d'une puce pour accéder au die.
- **FIB** : Focused Ion Beam, pour modifier un circuit au niveau nanométrique.
- **SEM** : Scanning Electron Microscope, pour lire directement la matrice de silicium.

### Annexe K : ressources en ligne

- **Datasheets** : [datasheetarchive.com](https://datasheetarchive.com), [alldatasheet.com](https://alldatasheet.com), [szlcsc.com](https://lcsc.com)
- **Firmwares** : [openwrt.org](https://openwrt.org), [fwupd.org](https://fwupd.org)
- **Outils** : [flashrom.org](https://flashrom.org), [sigrok.org](https://sigrok.org), [ghidra-sre.org](https://ghidra-sre.org), [radare.org](https://radare.org)
- **Forums** : [badcaps.net](https://badcaps.net), [eevblog.com](https://eevblog.com), [reddit.com/r/AskElectronics](https://reddit.com/r/AskElectronics), [reddit.com/r/ReverseEngineering](https://reddit.com/r/ReverseEngineering)
- **Livres** : *The Hardware Hacking Handbook* (J. O.M. et al.), *Practical Reverse Engineering* (Dang et al.), *The Art of Memory Forensics*.

### Annexe L : checklist de séance (imprimable)

```
[ ] 1. Matériel autorisé ? Documentation légale ?
[ ] 2. Photographié avant ?
[ ] 3. ESD : bracelet, tapis ?
[ ] 4. Tension cible vérifiée au multimètre ?
[ ] 5. Niveaux logiques compatibles ?
[ ] 6. GND commun en premier ?
[ ] 7. Une seule source d'alim ?
[ ] 8. Broche 1 identifiée ?
[ ] 9. Deux dumps identiques ?
[ ] 10. Dump d'origine préservé, copié ailleurs ?
[ ] 11. Notes prises (câblage, adresses, commandes) ?
[ ] 12. Zone nettoyée, fer éteint, flux refermé ?
```

---

## Sources vérifiées

- STMicroelectronics, *Readout protection (RDP)*, AN2606, AN3969
- Espressif, *Secure Boot* et *Flash Encryption*
- Nuvoton, *LOCK / KEYLOCK*
- Raspberry Pi, *RP2350 Security Features*
- JLCPCB, *How to Desolder SMD Components*
- Bus Pirate, *Command Reference*
- Jeff Probe : https://flirc.tv/products/flirc-jeffprobe
- Black Magic Probe : https://github.com/blackmagic-debug/blackmagic/wiki
- OpenOCD : https://openocd.org
- NewAE, *ChipSHouter* et *Glitching studies*
- Skorobogatov et al., *Fault injection attacks on AVR*
