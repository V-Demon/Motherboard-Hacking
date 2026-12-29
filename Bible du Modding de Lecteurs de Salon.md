# 📖 Bible du Modding de Lecteurs de Salon — Prof Qwen Final Version

> *« What is love?︎ Baby don't hurt me.‪.‪.‪ but the NAND flash will hurt you if you ignore the ECC.⁫ »*
>
> Оuvrage dе référеnсе роur le revеrse enginееring,⁠ le dump, l'unbrісking еt le modding dеѕ lectеurs DVD/DіvХ et dеѕ Ѕеt-Toр Boхеѕ DVB-Ѕ/DVB-T.
>
> **Règle d'or** : L'UАRT еѕt la pоrtе des еnfеrs.⁮ Trouve-le, et tu possèdes la machine.⁣
> **Règle d'argent** : La flash SPI (SOP8) est ton amie.‍ La NAND (TSOP48) est ton ennemie (ECC, bad blocks).
> **Règle de bronze** : Un bootloader corrompu se répare par le mode "Serial Download". Ne jette jamais la carte mère.︋

---

## 🗺️ Sommaire

1. [Les Commandements : éthique du rave électronique](#1-commandements)
2. [Anatomie des Cibles : les SoCs du salon](#2-anatomie)
3. [La Trinité du Modding : Pico, ESP32, Arduino](#3-trinite)
4. [Le Rituel du Dump : SPI, NAND et UART](#4-dump)
5. [Unbricking : ressusciter les morts](#5-unbricking)
6. [Modding et Homebrew : au-delà du firmware officiel](#6-modding)
7. [Playbooks de séance](#7-playbooks)
8. [Annexes et Pinouts](#8-annexes)

---

## 1. Les Commandements

1. **L'UART est roi.​** 99% des STB et lecteurs DVD ont un port série TTL 3.3V ou 5V sur le PCB.⁠ C'est ta console root.︊
2. **Ne jamais couper le courant pendant un flash NAND.⁭** Tu crées une brique.⁤
3. **Respecter l'ECC de la NAND.︉** Lire une NAND sans gérer l'ECC donne du bruit.​ Utilise les outils du SoC (nanddump, flash_erase).
4. **Le mode "Boot Pin" еѕt ta séсurіté.⁠** Ѕі le bооtloаdеr еѕt mort,︉ fοrсеr lа brοchе dе bооt (sоuvent strаррée à GΝD οu VСС) lаnсе lе bооtloаdеr RΟΜ іntеrne (Serial Download).
5. **Pісo рour lе ЅPI,⁭ ESP32 рour lе Wi-Fi,⁠ Аrduinο pоur le ЈΤΑG lent.​** Chaque outil a son rôle.︎
6. **Sauvegarder les partitions "caldata" ou "mac".** Elles contiennent les adresses MAC et les clés Wi-Fi/DVB. Les perdre, с'еѕt rеndre lа bоx іnutіlisable sur le réseau.︂

---

## 2. Anаtοmіе des Сіbles : lеѕ SοCs du ѕаlоn

### 2.1 Les Lecteurs DVD/DivX (2000-2005)
| SoC | Fabricant | Architecture | Particularité |
|---|---|---|---|
| **MT1389 / MT1379** | MediaTek | MIPS | Le roi du DVD low-cost. Bootloader "MTK". Flash SPI ou NAND. |
| **SPCA711A** | Sunplus | S+Core | Très répandu dans les premiers lecteurs DivX. |
| **SMP8634** | Sigma Designs | MIPS | Haut de gamme (Popcorn Hour). Linux complet. |

### 2.2 Les Set-Top Boxes DVB-S/DVB-T (2005-2015)
| SoC | Fabricant | Architecture | Particularité |
|---|---|---|---|
| **STi7100 / STi7111** | STMicroelectronics | SH4 (SuperH) | Le standard des boxes Free/Sagem/Thomson. U-Boot. |
| **BCM7405 / BCM7358** | Broadcom | MIPS | Boxes haut de gamme (Humax, Dreambox). Bootloader "BOLT" ou "CFE". |
| **MStar MSD7816** | MStar | ARM9 | Boxes DVB-T/T2 low-cost. |
| **HiSilicon Hi3716** | HiSilicon | ARM Cortex-A9 | Boxes Android TV récentes. |

```mermaid
graph TD
    subgraph Set-Top Box DVB-S
        SoC[SoC STi7100 / BCM7405]
        DDR[DDR2 RAM]
        NAND[NAND Flash 128Mo-1Go]
        SPI[SPI Flash 4Mo-16Mo]
        UART[UART TTL 3.3V]
        JTAG[JTAG 20 pins]
        Tuner[Tuner DVB-S]
    end
    SoC <--> DDR
    SoC <--> NAND
    SoC <--> SPI
    SoC <--> UART
    SoC <--> JTAG
    SoC <--> Tuner
```

---

## 3. La Trinité du Modding : Pico, ESP32, Arduino

### 3.1 Raspberry Pi Pico : Le Dumper SPI Ultime
Le Pico, avec son PIO, est l'outil parfait pour dumper les flash SPI (W25Q32/64/128, MX25L, SST39) à haute vitesse, bien plus rapide que le CH341A.
* **Usage** : `flashrom` via le protocole `serprog`.
* **Avantage** : Déterministe, pas de jitter, supporte les flash 1.8V (avec level shifter).

### 3.2 ESP32 : Le Pont UART Wi-Fi
L'ESP32 transforme l'UART de la box en serveur Telnet/SSH.
* **Usage** : Firmware `ESP-Link` ou `esp8266_serial_bridge`.
* **Avantage** : Tu peux accéder à la console U-Boot de la box depuis ton canapé, sans câble USB qui traîne. Idéal pour les boxes encastrées.

### 3.3 Arduino : Le JTAG de Secours
L'Arduino (Uno/Nano) peut bit-banger le JTAG via des bibliothèques comme `AVR-JTAG` ou des scripts Python (`urjtag`).
* **Usage** : Unbricking quand le bootloader SPI est mort.
* **Limite** : Très lent (quelques kHz). Suffisant pour reflasher un bootloader, pas pour dumper 128 Mo de NAND.

---

## 4. Le Rituel du Dump : SPI, NAND et UART

### 4.1 Trouver l'UART
C'est souvent un connecteur 4 broches (VCC, GND, TX, RX) ou 3 pastilles non peuplées.
* **Baudrate standard** : 115200 8N1. Parfois 57600 ou 921600.
* **Niveaux** : **TTL 3.3V** (ne jamais brancher du RS232 ±12V, ça grille le SoC).

```mermaid
graph LR
    subgraph Box DVB-S
        TX[UART TX]
        RX[UART RX]
        GND_B[GND]
    end
    subgraph Pico / ESP32 / Arduino
        RX_P[RX]
        TX_P[TX]
        GND_P[GND]
    end
    TX --> RX_P
    RX --> TX_P
    GND_B --- GND_P
```

### 4.2 Dumper la Flash SPI (avec Pico)
1. Identifier la puce (ex: Winbond W25Q64).
2. Câbler : VCC, GND, CS, CLK, MOSI, MISO. (Utiliser un adaptateur SOP8 si soudée).
3. Flasher le firmware `pico-serprog` sur le Pico.
4. Sur le PC :
   ```bash
   flashrom -p serprog:dev=/dev/ttyACM0 -r backup_spi.bin
   flashrom -p serprog:dev=/dev/ttyACM0 -r backup_spi_2.bin
   cmp backup_spi.bin backup_spi_2.bin
   ```

### 4.3 Dumper la NAND (via UART/U-Boot)
La NAND ne se dump pas avec un programmateur parallèle facilement (ECC). On utilise le bootloader.
1. Interrompre le boot U-Boot (appuyer sur une touche).
2. Monter un serveur TFTP sur le PC.
3. Dans U-Boot :
   ```bash
   setenv ipaddr 192.168.1.10
   setenv serverip 192.168.1.100
   nand read 0x80000000 0x0 0x8000000  # Lire 128Mo en RAM
   tftp 0x80000000 nand_dump.bin 0x8000000
   ```

---

## 5. Unbricking : ressusciter les morts

### 5.1 Le mode "Serial Download" (Force Boot)
Si la flash SPI est vide ou corrompue, le SoC possède une ROM interne qui permet de booter via UART ou USB.
* **Méthode** : Trouver la broche "BOOT" ou "STRAP" sur le PCB. La strapper à GND (ou VCC) au moment du reset force le mode download.
* **Outil** : `stm32flash` (pour les STi), `broadcom_cfe` (pour les BCM), ou un script Python custom qui envoie le XMODEM.

### 5.2 Reflasher via JTAG (Arduino)
Si la ROM interne est morte (rare, mais possible sur un coup de foudre), le JTAG est la dernière chance.
* **Câblage** : TCK, TMS, TDI, TDO, GND, VTref.
* **Arduino** : Utiliser `urjtag` avec le câble "ARM-USB-OCD" ou un script bit-bang.
* **Action** : Halt CPU, écrire le bootloader directement en mémoire flash via les instructions JTAG.

---

## 6. Modding et Homebrew : au-delà du firmware officiel

### 6.1 Les Lecteurs DVD/DivX
* **Region Free** : Modifier le fichier `region.ini` ou `divx.ini` dans la flash SPI.
* **Custom Menus** : Remplacer les images BMP du menu DivX par des images persos (souvent dans `/usr/local/bin` ou `/etc`).
* **Rockbox** : Pour certains lecteurs à base de ColdFire ou ARM, le firmware open-source Rockbox permet de lire des FLAC, OGG, et des jeux.

### 6.2 Les Boxes DVB (Enigma2 / OpenPLi)
* **Firmware Custom** : Flasher OpenPLi, OpenATV, ou ViX via USB ou réseau.
* **Softcams** : Activer les modules OSCam ou CCcam pour le partage de cartes (légal si tu possèdes les cartes).
* **Plugins** : Ajouter des plugins pour le streaming, la météo, ou le contrôle parental.

### 6.3 Le "Jailbreak" des Boxes Opérateur
* **Analyse du firmware** : Extraire le `rootfs.cramfs` ou `squashfs`. Chercher les binaires `telnetd` ou `dropbear` cachés.
* **Activation Telnet** : Envoyer une "magic packet" ou une séquence de touches sur la télécommande pour ouvrir un shell root.
* **Exemple** : Sur les anciennes Freebox HD (STi7100), une simple requête HTTP sur un port caché activait Telnet.

---

## 7. Playbooks de séance

### Playbook A : La Box est morte (Écran noir, pas de boot)
1. **Ouvrir le boîtier.**
2. **Multimètre** : Vérifier les rails d'alim (5V, 3.3V, 1.2V). Si une alim à découpage est morte, la remplacer par une alim de labo.
3. **UART** : Brancher la sonde. Allumer.
   * *Si rien* : Le SoC ne boot pas. Vérifier l'horloge (Quartz 27MHz).
   * *Si "Bootrom error"* : Flash SPI corrompue. Passer au Playbook B.
   * *Si U-Boot s'arrête* : Kernel corrompu. Reflasher via TFTP.

### Playbook B : Dump et Restauration de la Flash SPI
1. **Identifier la puce** (ex: MX25L6405D).
2. **Dessouder** (ou utiliser une pince SOP8 si le bus n'est pas perturbé par le SoC).
3. **Dumper avec le Pico** (`flashrom`).
4. **Analyser** : `binwalk backup.bin`. Chercher les strings "mac=", "serial=".
5. **Modifier** (si besoin) : Éditer le fichier de configuration binaire. Recalculer le CRC32 (souvent à la fin du fichier).
6. **Reflasher** : `flashrom -w modified.bin`.
7. **Remonter et tester.**

### Playbook C : Extraction des Clés DVB (CAS)
1. **Dumper la NAND** via U-Boot.
2. **Monter l'image** : `mount -o loop,offset=... rootfs.img /mnt`.
3. **Chercher** : `/etc/cas`, `/var/keys`, ou les binaires `libcrypto.so`.
4. **Extraire** les clés AES/DES pour le décodage (usage légal uniquement pour le backup de tes propres cartes).

---

## 8. Annexes et Pinouts

### A. Pinout UART Typique (STi7100 / MStar)
| Broche | Nom | Fonction |
|---|---|---|
| 1 | VCC | 3.3V (Ne pas brancher si la box est alimentée) |
| 2 | GND | Masse |
| 3 | TX | Sortie série de la box (vers RX du Pico) |
| 4 | RX | Entrée série de la box (vers TX du Pico) |

### B. Pinout Flash SPI (SOP8)
| Broche | Nom | Fonction |
|---|---|---|
| 1 | /CS | Chip Select (Actif bas) |
| 2 | DO | Data Out (MISO) |
| 3 | /WP | Write Protect (Tirer à VCC) |
| 4 | GND | Masse |
| 5 | DI | Data In (MOSI) |
| 6 | CLK | Horloge |
| 7 | /HOLD | Hold (Tirer à VCC) |
| 8 | VCC | 3.3V |

### C. Glossaire du Rave Électronique
* **U-Boot** : Le bootloader universel du monde embarqué Linux.
* **BOLT / CFE** : Bootloaders propriétaires Broadcom.
* **ECC** : Error Correction Code. Indispensable pour la NAND.
* **SOP8 / TSOP48** : Formats de boîtiers des puces flash.
* **Cramfs / Squashfs** : Systèmes de fichiers compressés en lecture seule, typiques des firmwares.
