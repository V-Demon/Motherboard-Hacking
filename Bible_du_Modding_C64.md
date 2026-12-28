# La Bible du Modding C64
### Micro-contrôleurs, logique programmable et silicium de 1982

*Le bourdonnement du 6581 remplace la Cold Wave de Bristol. Recréer une Action Replay, une Nordic Power ou une Power Cartridge, c'est un défi de timing, de décodage d'adresses et de niveaux logiques.*

**Édition étendue, décembre 2026.** Les schémas et le code sont des points de départ non testés sur banc par l'auteur de cette édition : vérifie chaque signal avant de brancher une machine à laquelle tu tiens.

## Sommaire

0. Les commandements
1. La machine vue du port cartouche
2. Carte mémoire et bank switching
3. Outillage
4. Exhumation : dump et rétro-ingénierie
5. Électronique : niveaux, pilotage, alimentation
6. Choisir son architecture
7. Projet 1 : cartouche Magic Desk 512 Ko (logique pure)
8. Projet 2 : cartouche 8 Ko à base de Pico
9. Projet 3 : la cartouche logicielle complète
10. Le Freeze, sans magie
11. Recréer Action Replay, Nordic Power, Power Cartridge
12. Modding du reste de la machine
13. Débogage
14. Feuille de route
15. Errata du brouillon et sources

---

## 0. Les commandements

1. **Jamais d'insertion ni de retrait sous tension.**
2. **Teste l'alimentation d'abord.** Les blocs d'origine vieillissants peuvent dériver en surtension sur le 5 V et tuer la RAM et les puces. Utilise une alimentation moderne ou un protecteur de surtension.
3. **Mesure avant de brancher** : continuité, absence de court-circuit entre 5 V et GND.
4. **Au repos, ta cartouche est invisible** : bus de données en haute impédance, aucune ligne de contrôle tirée.
5. **Une seule source pilote le bus à la fois.**
6. **Ni 5 V sur une broche qui ne le tolère pas, ni courant réinjecté** du C64 vers un circuit non alimenté.
7. **Sacrifie une machine de test**, pas ton breadbin de collection.

---

## 1. La machine vue du port cartouche

### 1.1 Le connecteur : 44 contacts (2 × 22), pas de 2,54 mm

La cartouche est un PCB à doigts dorés (idéalement ENIG ou or dur, bord chanfreiné) qui entre dans le connecteur femelle du C64.

| Côté composants | Signal | Côté soudures | Signal |
|---|---|---|---|
| 1 | GND | A | GND |
| 2 | +5 V | B | /ROMH |
| 3 | +5 V | C | /RESET |
| 4 | /IRQ | D | /NMI |
| 5 | R/W | E | Φ2 |
| 6 | Dot Clock | F | A15 |
| 7 | /IO1 | H | A14 |
| 8 | /GAME | J | A13 |
| 9 | /EXROM | K | A12 |
| 10 | /IO2 | L | A11 |
| 11 | /ROML | M | A10 |
| 12 | BA | N | A9 |
| 13 | /DMA | P | A8 |
| 14 | D7 | R | A7 |
| 15 | D6 | S | A6 |
| 16 | D5 | T | A5 |
| 17 | D4 | U | A4 |
| 18 | D3 | V | A3 |
| 19 | D2 | W | A2 |
| 20 | D1 | X | A1 |
| 21 | D0 | Y | A0 |
| 22 | GND | Z | GND |

Vérifie l'orientation sur ton empreinte KiCad avec une cartouche existante avant de commander : un PCB en miroir est l'erreur classique.

### 1.2 Les horloges

| | PAL | NTSC |
|---|---|---|
| Φ2 | 985 248 Hz (≈ 1015 ns) | 1 022 727 Hz (≈ 978 ns) |
| Dot clock | ≈ 7,88 MHz | ≈ 8,18 MHz |

- **Φ2 haut** : en règle générale, le CPU (ou un maître DMA) utilise le bus.
- **Φ2 bas** : le VIC-II lit la mémoire.
- **BA bas** : le VIC-II annonce qu'il va prendre aussi des phases hautes (« badlines », sprites). Le CPU s'arrête à sa prochaine lecture, et un maître DMA doit respecter la même règle.

Pour servir une ROM, il faut présenter la donnée avant la fin de Φ2 haut, avec la marge de préparation du 6510. Compte quelques centaines de nanosecondes et **mesure-les** à l'analyseur logique.

### 1.3 Les lignes de contrôle

| Signal | Sens vu de la cartouche | Rôle |
|---|---|---|
| /ROML, /ROMH | entrée | Sélections ROM décodées par le PLA |
| /IO1 | entrée | Accès à $DE00-$DEFF |
| /IO2 | entrée | Accès à $DF00-$DFFF |
| /GAME, /EXROM | sortie | Choix de la carte mémoire |
| /IRQ, /NMI | sortie, collecteur ouvert | Interruptions ; NMI est sensible au **front** |
| /RESET | entrée ou sortie, collecteur ouvert | Réinitialisation |
| /DMA | sortie, collecteur ouvert | Arrête le CPU pour prendre le bus |

---

## 2. Carte mémoire et bank switching

### 2.1 Les quatre configurations

| /EXROM | /GAME | Mode | /ROML | /ROMH |
|---|---|---|---|---|
| 1 | 1 | Pas de ROM visible | — | — |
| 0 | 1 | 8K | $8000-$9FFF | — |
| 0 | 0 | 16K | $8000-$9FFF | $A000-$BFFF |
| 1 | 0 | **Ultimax** | $8000-$9FFF | **$E000-$FFFF** |

En modes 8K et 16K, la visibilité dépend aussi des bits LORAM et HIRAM du port $01. En Ultimax, la cartouche remplace le KERNAL quel que soit $01, seuls les 4 premiers Ko de RAM restent visibles du CPU, et le VIC-II lit lui aussi dans la ROMH (ses adresses $3000-$3FFF), d'où des parasites graphiques possibles.

### 2.2 Le démarrage automatique

Le KERNAL cherche la signature `CBM80` en $8004 :

| Adresse | Contenu |
|---|---|
| $8000-$8001 | Vecteur de démarrage à froid |
| $8002-$8003 | Vecteur « warm start » (NMI / RESTORE) |
| $8004-$8008 | `C3 C2 CD 38 30` |

En Ultimax, pas de signature : le 6510 lit directement le vecteur RESET de la cartouche en $FFFC.

### 2.3 Les registres de banque

Le bank switching est le plus souvent un verrou écrit en I/O1. Chaque famille de cartouche a ses règles (Ocean, Magic Desk, EasyFlash, Action Replay…). Le format `.crt` les identifie par un numéro de type matériel et contient des paquets `CHIP` (banque, adresse de chargement, taille, données). L'en-tête donne aussi l'état initial de /GAME et /EXROM.

---

## 3. Outillage

| Outil | Usage |
|---|---|
| Programmateur parallèle (TL866II+, T48, T56) | Lire et écrire EPROM, EEPROM, flash parallèle, GAL |
| Analyseur logique (16 voies minimum, 24 ou plus conseillé) | Indispensable pour le bus |
| Oscilloscope 50 MHz ou plus | Fronts, niveaux, contention |
| Multimètre, alimentation limitée en courant | Premier allumage |
| Station à air chaud, loupe | CMS |
| KiCad | Schémas et PCB |
| ACME, KickAssembler, ca65 | Assembleur 6502 |
| VICE (`x64sc`, `cartconv`) | Émulation et conversion BIN/CRT |
| Ghidra, Regenerator 2000 ou SourceGen | Désassemblage |
| Pico SDK | Firmware RP2040/RP2350 |

Un Pico peut servir d'analyseur 24 voies (projet *LogicAnalyzer* de gusmanb, ou son dérivé *PiPiLogicAnalyzer* avec décodeur 6502). Protège ses entrées par des buffers.

**Le CH341A ne lit pas les EPROM parallèles.** Il parle SPI et I²C : utile pour une flash série de carte moderne, inutile pour une 27C256.

---

## 4. Exhumation : dump et rétro-ingénierie

### 4.1 Lire la puce
1. Photographie les deux faces du PCB, note chaque référence.
2. Identifie la mémoire : EPROM 27C256 (DIP28), 27C512, 27C040 (DIP32), ou ROM masquée compatible.
3. Dessoude proprement et lis avec le bon profil :

```bash
minipro -L 27C256                          # trouver le nom exact du composant
minipro -p "AM27C256@DIP28" -r dump1.bin   # adapter au fabricant réel
minipro -p "AM27C256@DIP28" -r dump2.bin
cmp dump1.bin dump2.bin && sha256sum dump1.bin
```

Ne choisis pas un profil EEPROM (28C256) pour une EPROM : le brochage diffère.

### 4.2 Relever la logique
- Suis les pistes à l'ohmmètre et redessine le schéma dans KiCad.
- Cherche les bascules, les condensateurs (certaines cartouches se désactivent par charge RC), les diodes et les PAL.
- Une PAL protégée ne se lit pas : observe ses entrées et sorties à l'analyseur et déduis les équations. Une PAL à états internes demande de provoquer les séquences, pas seulement de balayer les entrées.

### 4.3 Désassembler
- Pars des vecteurs : $8000, $8002, et les vecteurs $FFFA-$FFFF de la banque visible au freeze.
- Cherche les écritures vers $DE00-$DFFF (`STA $DE00`, octets `8D 00 DE`).
- Désassemble **banque par banque**, chacune à sa vraie adresse.

### 4.4 Valider en émulation
```bash
cartconv -types                               # liste des types connus
cartconv -t ar5 -i dump1.bin -o replay.crt
x64sc -cartcrt replay.crt
```
Le moniteur de VICE (points d'arrêt sur $DE00) est ton meilleur microscope. Ne travaille qu'avec des ROM que tu as le droit d'utiliser.

---

## 5. Électronique : niveaux, pilotage, alimentation

### 5.1 Niveaux logiques

Les entrées du C64 sont compatibles TTL : un niveau haut de 3,3 V est reconnu. Le danger est dans l'autre sens.

- **RP2040** : n'applique pas 5 V à ses GPIO.
- **RP2350** : de nombreuses GPIO tolèrent 5 V **uniquement quand IOVDD est alimenté**, et pas les broches ADC. Comme le C64 peut piloter le bus avant que ton 3,3 V soit stable, garde des buffers. Consulte aussi les errata de ta révision.
- **Teensy 4.1** : pas tolérant au 5 V.

| Besoin | Composant | Câblage |
|---|---|---|
| Adresses et contrôles (C64 vers MCU) | 74LVC245 alimenté en 3,3 V | Entrées tolérantes 5 V, sens fixe |
| Données, lecture seule | 74AHCT245 ou 74HCT245 en 5 V | Sens fixe MCU vers C64 |
| Données bidirectionnelles | 74LVC8T245 (ou 74LVC245 en 3,3 V) | DIR et /OE pilotés |

**Bannis le TXB0108** : la détection automatique de sens et sa faible capacité de sortie sont inadaptées à un bus partagé.

Le 74HCT245 est bidirectionnel (broche DIR). Alimenté en 5 V, il ne doit jamais sortir vers une GPIO non tolérante.

### 5.2 Lignes de contrôle

Pour /NMI, /IRQ, /RESET et /DMA, ne force jamais un niveau haut :

```
ligne C64 ----- drain
                |  2N7002 / BSS138
GPIO --[100R]-- grille ----[10k]---- GND
                |
               source ----- GND
```
GPIO à 1 = ligne tirée à 0. La résistance de 10 k garde la ligne libre pendant le boot du MCU.

Pour /GAME et /EXROM, qui doivent parfois changer en un cycle précis, un buffer rapide (74AHCT125) donne des fronts plus nets qu'un MOSFET et sa résistance de tirage.

### 5.3 Alimentation
- Vise moins de 200 mA sur le +5 V de la cartouche, et moins si possible.
- Alimente le Pico par **VSYS à travers une diode Schottky**, pour que l'USB ne réalimente pas le C64.
- Un condensateur de 100 nF par circuit, un réservoir de 10 à 47 µF près du connecteur (évite les valeurs énormes).
- Wi-Fi : prévois les pointes de courant.

### 5.4 Le temps de boot
Le MCU doit être prêt avant que le 6510 lise son vecteur. Mesure les deux ; au besoin, maintiens /RESET tiré pendant l'initialisation.

---

## 6. Choisir son architecture

| Voie | Exemple | Forces | Limites |
|---|---|---|---|
| Logique 74 + flash | Magic Desk maison | Simple, instantané, très fiable | Fonctions figées |
| GAL/CPLD + flash + SRAM | Esprit EasyFlash 3 | Timing matériel, freeze solide | CPLD vieillissants, outils |
| RP2350 | Maison | PIO, peu cher, deux cœurs | Broches et RAM à compter |
| STM32F4 | Kung Fu Flash | Éprouvé sur C64 | Firmware temps réel exigeant |
| Teensy 4.1 (600 MHz) | TeensyROM | Très rapide, USB, Ethernet | Buffers obligatoires |
| Raspberry Pi 3 bare metal | Sidekick64 | Énorme puissance | Carte plus complexe |
| FPGA | 1541 Ultimate II+ | Précision au cycle, émulation de lecteur | Courbe d'apprentissage |
| ESP32 | WiC64 (port utilisateur) | Réseau | Peu adapté à servir le bus seul |

Pour le Wi-Fi sur le port cartouche : laisse le bus au RP2350 ou au CPLD, et confie le réseau à un ESP32 en coprocesseur.

---

## 7. Projet 1 : cartouche Magic Desk 512 Ko

Le meilleur premier PCB : aucune ligne de firmware.

**Composants** : SST39SF040, 74HCT273, 74HCT32, condensateurs.

| De | Vers |
|---|---|
| A0-A12 du C64 | A0-A12 de la flash |
| D0-D7 du C64 | D0-D7 de la flash **et** entrées D du 273 |
| /ROML | /OE de la flash |
| GND / +5 V | /CE / /WE de la flash |
| /IO1 OU R/W (une porte du 74HCT32) | CLK du 273 |
| /RESET | /CLR du 273 |
| Q0-Q5 | A13-A18 de la flash |
| Q7 | /EXROM |

**Fonctionnement** : au reset, le verrou vaut 0, donc /EXROM est bas (mode 8K, banque 0). Écrire un numéro en $DE00 change de banque ; écrire $80 fait disparaître la cartouche. /GAME reste en l'air. La porte OU ne descend que pendant une écriture en I/O1, et le 273 capture la donnée sur le front montant qui suit.

```asm
        lda #$03      ; banque 3
        sta $de00
        lda #$80      ; cartouche désactivée
        sta $de00
```

La flash offre 64 banques de 8 Ko, soit 8 images de 64 Ko. Le choix entre elles au démarrage se fait par un menu en banque 0 (qui copie un chargeur en RAM) ou par des cavaliers.

**Variante GAL (ATF22V10C)** : remplace la porte et intègre un bouton « kill », des modes 8K/16K/Ultimax. Écris les équations en CUPL (WinCUPL) ou avec GALasm.

---

## 8. Projet 2 : cartouche 8 Ko à base de Pico

Objectif : valider électronique et timing. Un Pico ou Pico 2 suffit.

### 8.1 Câblage

| Signal | Chemin |
|---|---|
| A0-A12 | C64 → 2 × 74LVC245 (3,3 V, /OE à GND, sens fixe) → GP0-GP12 |
| D0-D7 | GP13-GP20 → 74AHCT245 (5 V, sens fixe vers le C64) → C64 |
| /ROML | directement sur le /OE du 74AHCT245 |
| /EXROM | à GND par un interrupteur |

C'est /ROML qui ouvre le buffer de données, en matériel : le Pico ne peut pas créer de contention par un bug. **Ce raccourci ne vaut qu'en mode 8K** ; en Ultimax, il faut aussi tenir compte de R/W.

### 8.2 ROM de test (ACME)

```asm
* = $8000
        !word start, start
        !byte $c3,$c2,$cd,$38,$30
start:  sei
        cld
        ldx #$ff
        txs
loop:   inc $d020
        jmp loop
        !fill $a000-*, $ff
```
```bash
acme -f plain -o test8k.bin test.asm
xxd -i -n cart_rom test8k.bin > rom.h
```

### 8.3 Firmware (`main.c`)

```c
#include <string.h>
#include "pico/stdlib.h"
#include "hardware/clocks.h"
#include "hardware/sync.h"
#include "hardware/structs/sio.h"
#include "rom.h"                 /* cart_rom[8192] */

#define ADDR_MASK 0x00001FFFu    /* GP0-GP12  */
#define DATA_MASK (0xFFu << 13)  /* GP13-GP20 */

static uint8_t rom[8192];        /* copie en SRAM */

static void __not_in_flash_func(serve)(void) {
    for (;;) {
        uint32_t a = sio_hw->gpio_in & ADDR_MASK;
        gpio_put_masked(DATA_MASK, (uint32_t)rom[a] << 13);
    }
}

int main(void) {
    set_sys_clock_khz(200000, true);
    memcpy(rom, cart_rom, sizeof rom);
    gpio_init_mask(ADDR_MASK | DATA_MASK);
    gpio_set_dir_out_masked(DATA_MASK);
    save_and_disable_interrupts();
    serve();
}
```

`CMakeLists.txt` :
```cmake
cmake_minimum_required(VERSION 3.13)
include(pico_sdk_import.cmake)
project(c64cart C CXX ASM)
pico_sdk_init()
add_executable(c64cart main.c)
target_link_libraries(c64cart pico_stdlib hardware_clocks hardware_sync)
pico_add_extra_outputs(c64cart)
```

**Succès** : la bordure clignote en rayures. Passe ensuite à une image de jeu 8 Ko.

---

## 9. Projet 3 : la cartouche logicielle complète

### 9.1 Le budget de broches

Il faut 16 adresses, 8 données, 7 entrées (Φ2, R/W, ROML, ROMH, IO1, IO2, BA), 6 sorties de contrôle et le pilotage des buffers, sans compter SD et boutons. **Un Pico n'expose que 26 GPIO.** Deux solutions :

- multiplexer les entrées à travers plusieurs 245 activés tour à tour (économique, timing plus serré) ;
- prendre un **RP2350B (48 GPIO)**, recommandé.

### 9.2 Affectation proposée (RP2350B)

| GPIO | Signal |
|---|---|
| 0-15 | A0-A15 |
| 16-23 | D0-D7 |
| 24-30 | Φ2, R/W, /ROML, /ROMH, /IO1, /IO2, BA |
| 31-32 | DIR et /OE du buffer de données |
| 33-38 | GAME, EXROM, NMI, IRQ, DMA, RESET |
| 39 | Bouton Freeze |
| 40-47 | microSD (SPI), OLED (I²C), LED |

Un bloc PIO ne voit qu'une fenêtre de 32 GPIO : regroupe les signaux rapides dans 0-31.

### 9.3 Répartition du travail

| Élément | Tâche |
|---|---|
| PIO | Se caler sur Φ2, échantillonner le bus, commuter les buffers |
| DMA | Déplacer adresses et données entre PIO et SRAM |
| Cœur 1 | Décodage et registres de banque, code en SRAM, sans interruptions |
| Cœur 0 | SD, menu, USB, OLED |

Le PIO apporte un déterminisme fort, mais synchronisation d'entrée, DMA et accès mémoire concurrents ajoutent de la latence et un peu de gigue : mesure le pire cas.

### 9.4 Pièges
- **Flash XIP** : un défaut de cache pendant un cycle = plantage. Tout le chemin critique en SRAM.
- **SD** : jamais d'accès lent dans la boucle de bus.
- **Gros CRT** : précharge en RAM ou PSRAM ; pour changer de banque depuis une mémoire lente, gèle le CPU par DMA en respectant BA et R/W.
- **Phases VIC** : en Ultimax, des lectures arrivent aussi pendant Φ2 bas.
- **C128, turbos, NTSC** : teste-les séparément.
- **DMA et REU** : ta carte doit alors piloter les adresses et R/W, donc remplacer les buffers à sens unique par des bidirectionnels.

### 9.5 Fonctions à ajouter, dans l'ordre
1. 8K et 16K
2. Magic Desk et Ocean
3. Menu C64 + microSD + chargement de `.crt` et `.prg` (protocole par $DE00/$DF00)
4. EasyFlash (dont l'écriture flash)
5. Freezers
6. REU, puis réseau

L'OLED est facultatif : le menu s'affiche naturellement sur l'écran du C64.

---

## 10. Le Freeze, sans magie

### 10.1 La difficulté
Sur NMI, le 6510 lit son vecteur en $FFFA, c'est-à-dire normalement dans le KERNAL. Pour le détourner, la cartouche doit **passer en Ultimax au bon moment** et fournir $FFFA depuis /ROMH. Tirer NMI ne suffit pas.

### 10.2 La séquence

L'entrée en interruption produit **trois écritures consécutives** (PCH, PCL, P sur la pile), signature que la logique freezer surveille.

```mermaid
sequenceDiagram
    participant B as Bouton
    participant C as Cartouche
    participant CPU as 6510
    B->>C: appui (anti-rebond)
    C->>CPU: tire /NMI et /IRQ
    CPU->>CPU: termine l'instruction en cours
    CPU->>C: 3 écritures pile (R/W bas)
    C->>CPU: /GAME bas, /EXROM haut (Ultimax)
    CPU->>C: lit $FFFA/$FFFB
    C->>CPU: vecteur du moniteur, banque 0
    CPU->>C: exécute la routine de freeze
```

Tirer aussi /IRQ couvre le cas où un programme a laissé une NMI du CIA 2 non acquittée : sans nouveau front, la NMI est ignorée. Le vecteur IRQ doit donc mener à la même entrée.

### 10.3 Qui sauvegarde quoi

Le micro-contrôleur **ne voit pas les registres internes** du 6510. C'est le code 6502 de la cartouche qui les sauvegarde.

```asm
; entrée de freeze (ROM visible en Ultimax)
freeze: sei
        sta $df00     ; hypothèse : IO2 = RAM de la cartouche
        stx $df01
        sty $df02
        tsx
        stx $df03     ; P et PC sont déjà sur la pile
        lda $01
        sta $df04
        lda $00
        sta $df05
        cld
        ; puis : CIA, VIC-II, RAM couleur, zones de RAM réutilisées
```

`STA $DF00` ne modifie pas A : aucune case RAM n'est écrasée avant sauvegarde.

### 10.4 Les limites physiques
- Les registres du SID sont en grande partie **en écriture seule**.
- Les valeurs de rechargement des timers CIA ne sont pas relisibles ; lire un registre ICR l'efface.
- La position du raster et l'état interne du VIC ne se restaurent pas parfaitement.
- Une cartouche qui observe toutes les écritures peut garder des **copies fantômes** des registres SID : c'est là que le MCU fait mieux qu'en 1985.

### 10.5 Le retour
Relâche NMI et IRQ, restaure VIC, CIA, port $00/$01, RAM, pile et registres, quitte Ultimax, puis `RTI`. La bascule de mémoire ne doit pas retirer le code en cours d'exécution : passe par un trampoline en RAM, ou fais commuter la cartouche un nombre précis de cycles après l'écriture de commande.

---

## 11. Recréer Action Replay, Nordic Power, Power Cartridge

### 11.1 Action Replay v4.x à v6
32 Ko de ROM (4 × 8 Ko), 8 Ko de RAM. Registre écrit en $DE00 :

| Bit | Effet à 1 |
|---|---|
| 0 | /GAME bas |
| 1 | /EXROM haut |
| 2 | Cartouche désactivée |
| 3 | Banque, A13 |
| 4 | Banque, A14 |
| 5 | RAM activée |
| 6 | Fin de freeze |

- $DF00-$DFFF reflète la dernière page de la banque ROM ou RAM sélectionnée.
- Sur le matériel d'origine, **lire** $DE00-$DEFF avec la cartouche active plante la machine.
- Les MK1 à MK4 utilisent d'autres affectations : ne les confonds pas.

Vérifie chaque détail avec les sources de VICE (`actionreplay.c`) et ton propre dump.

### 11.2 Nordic Power
Proche clone de l'Action Replay 5 (32 Ko ROM, 8 Ko RAM, type CRT 9). Particularité : une combinaison spéciale du registre (bit RAM à 1, bits GAME/EXROM valant 2) place la ROM en $8000 et la RAM en $A000. Voir `atomicpower.c` dans VICE.

### 11.3 KCS Power Cartridge
Type CRT 2, logique **différente** : les accès en I/O1 et I/O2 changent eux-mêmes la configuration mémoire. Pars de `kcs.c` dans VICE, pas du modèle Action Replay.

### 11.4 Matrice de tests

| Test | Attendu |
|---|---|
| Démarrage à froid | Menu affiché |
| Freeze sous BASIC | Menu, puis retour intact |
| Freeze avec sprites et raster IRQ | Retour avec image correcte |
| Freeze pendant un chargement disque | Comportement documenté |
| 100 freezes successifs | Aucun plantage |
| PAL, NTSC, breadbin, C64C | Identique |

---

## 12. Modding du reste de la machine

Identifie d'abord ta carte (référence « ASSY ») : tensions et composants en dépendent.

### 12.1 Son : le SID

| Option | Base | Remarque |
|---|---|---|
| ARMSID | Micro-contrôleur ARM | Remplacement simple et compact |
| FPGASID | FPGA | Stéréo et réglages poussés |
| SIDKick pico | RP2040 | Double SID, open source, à assembler |

- 6581 : alimentation haute en **12 V**, condensateurs de filtre de 470 pF.
- 8580 : **9 V**, condensateurs de 22 nF.
- Une erreur de tension ou de sens peut détruire la puce. Lis la notice du remplaçant.
- Ne branche jamais l'USB d'un Pico installé dans un C64 si le module ne l'autorise pas.

### 12.2 Vidéo
- **S-Video** : le gain le plus simple, un câble depuis le port A/V.
- **VIC-II Kawari** : remplaçant FPGA du VIC-II, avec modes étendus et sortie numérique selon la version.
- **LumaFix** : réduit les interférences verticales.
- Les cartes HDMI internes existent ; préfère les montages réversibles.

### 12.3 PLA et logique
La PLA 906114-01 est une panne fréquente. Des remplaçants existent (PLAnkton, versions CPLD ou EPROM). Les temps de propagation comptent : une PLA « plus rapide » n'est pas forcément compatible.

### 12.4 Stockage

| Solution | Principe | Compatibilité chargeurs rapides |
|---|---|---|
| SD2IEC | Lecteur sur bus IEC, haut niveau | Limitée |
| Pi1541 | Émulation du 1541 au cycle sur Raspberry Pi | Très bonne |
| 1541 Ultimate II+ / II+L | FPGA sur port cartouche | Très bonne |
| Kung Fu Flash | Lecteur émulé via les vecteurs KERNAL | Ne gère pas les chargeurs rapides |
| Tapuino | Émulation cassette | Propre à la cassette |

La famille Ultimate est activement maintenue : le firmware 3.15 (2026) ajoute notamment de nouvelles fonctions de contrôle à distance.

### 12.5 Alimentation et fiabilité
- Alimentation moderne avec protection.
- Dissipateurs sur les puces chaudes, sans court-circuit ; retire le blindage carton conducteur qui isole la chaleur.
- Condensateurs : remplace sur diagnostic ou fuite, avec soin.
- Cartes de diagnostic (Dead Test, 586220 et harnais) avant tout mod.

### 12.6 La voie FPGA complète
La *Commodore 64 Ultimate* (carte mère FPGA Artix-7, 2025) et sa variante *64C Ultimate* (2026) acceptent les cartouches. Elles font une bonne cible de test **en plus** du matériel d'origine, jamais à sa place.

---

## 13. Débogage

| Symptôme | Causes probables |
|---|---|
| Écran noir | Contention sur les données, /EXROM ou /GAME mal placé, MCU trop lent |
| Écran BASIC normal | /EXROM non tiré, signature `CBM80` absente |
| Plantages aléatoires | Timing limite, découplage, masse, faux contact |
| Marche sur C64C, pas sur breadbin | Marges électriques ou PLA différente |
| Banque qui change seule | Horloge du verrou mal décodée, rebonds |
| Freeze parfois raté | Passage en Ultimax mal calé, NMI déjà basse |
| Parasites pendant le menu freeze | Lectures VIC en Ultimax |

**Protocole** : alimentation seule, puis buffers sans MCU, puis capture passive du bus, puis pilotage des données, enfin les lignes de contrôle. Déclenche l'analyseur sur /ROML, /IO1 ou le troisième cycle d'écriture.

---

## 14. Feuille de route

| Niveau | Projet | Compétence acquise |
|---|---|---|
| 1 | Cartouche EPROM 8 Ko (ex. OpenC64Cart) | Mapping mémoire |
| 2 | Magic Desk 512 Ko | Bank switching |
| 3 | ROM 8 Ko sur Pico | Niveaux et timing |
| 4 | Multi-cartouche RP2350B avec menu | Firmware temps réel |
| 5 | Freezer | Interruptions et Ultimax |
| 6 | REU, réseau | DMA |

### Projets à disséquer

| Projet | À étudier |
|---|---|
| [Kung Fu Flash](https://codeberg.org/KimJorgensen/KungFuFlash) | Émulation logicielle sur STM32F4 |
| [Kung Fu Flash 2](https://github.com/nikvla/KungFuFlash2) | Successeur, encore présenté comme expérimental |
| [TeensyROM](https://github.com/SensoriumEmbedded/TeensyROM) | Teensy 4.1, USB, MIDI, réseau |
| [Sidekick64](https://github.com/frntc/Sidekick64) | Raspberry Pi en bare metal |
| [EasyFlash 3](https://gitlab.com/skoe/easyflash) | CPLD, 8 Mo de flash, 32 Ko de RAM, freezer |
| [OpenC64Cart](https://github.com/SukkoPera/OpenC64Cart) | Cartouche EEPROM à cavaliers |
| [SIDKick pico](https://github.com/frntc/SIDKick-pico) | Interfacer un Pico au bus du C64 |

Vérifie la licence avant de réutiliser code ou PCB.

---

## 15. Errata du brouillon et sources

| Le brouillon disait | Correction |
|---|---|
| Dump des EPROM au CH341A | Impossible ; programmateur parallèle |
| Connecteur 22 broches | 44 contacts (2 × 22) |
| TXB0108 | Inadapté au bus |
| 74HCT245 unidirectionnel | Bidirectionnel avec DIR |
| Tout le bus sur un Pico | Pas assez de GPIO sans multiplexage |
| Moniteur en $8000-$BFFF atteint par NMI | Ultimax requis pour fournir $FFFA |
| Le RP2040 sauvegarde les registres 6510 | C'est le code 6502 |
| EasyFlash 3 basée sur ATmega328P | Architecture à CPLD |
| PicoCart64 comme référence C64 | C'est une flashcart Nintendo 64 |
| OpenC64Cart en FPGA iCE40 | Cartouche à EEPROM et cavaliers |

Les « Section 1 » et « Annexe F » de la *Bible du Hardware Hacking* citées par le brouillon n'étaient pas jointes : leurs règles n'ont pas été reprises.

### Sources
- [Format CRT](https://ist.uwaterloo.ca/~schepers/formats/CRT.TXT)
- [Action Replay, ReplayResources](https://ar.c64.org/wiki/Action_Replay)
- [Nordic Power, ReplayResources](https://ar.c64.org/wiki/Nordic_Power)
- [Retro Replay, wiki iComp](https://wiki.icomp.de/wiki/Retro_Replay)
- [EasyFlash, ReplayResources](https://ar.c64.org/wiki/Easyflash)
- [Firmware 1541 Ultimate 3.15](https://1541u-documentation.readthedocs.io/en/latest/_sources/howto/release_3.15.md.txt)

---

*Le SID joue une note basse et prolongée. Tu as la carte et les pièges. Grave ton premier firmware, et que le vecteur de reset soit avec toi.* 🕹️
