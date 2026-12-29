# 📖 Bible du Modding C64 — Director's Cut

> *« We are all beyond good and evil. »* — The Pop Group, Bristol, 1979
>
> Ouvrage de référence pour le modding, la recréation et l'extension du Commodore 64.
>
> **Règle d'or** : Regarder → Écouter → Interroger → Sauvegarder (×2) → puis seulement Modifier.
>
> **Règle d'argent** : La datasheet et la sérigraphie font toujours foi. En cas de doute, on ne soude pas.
>
> **Règle de bronze** : Un dump non vérifié n'est pas un dump. C'est un vœu pieux.

---

## 🗺️ Sommaire

1. [Les Commandements : réflexes de sécurité](#1-les-commandements)
2. [La Machine vue du port cartouche](#2-la-machine)
3. [Carte mémoire et bank switching](#3-carte-memoire)
4. [Outillage : la trousse du moddeur](#4-outillage)
5. [Exhumation : dump et rétro-ingénierie](#5-exhumation)
6. [Électronique : niveaux, pilotage, alimentation](#6-electronique)
7. [Choisir son architecture](#7-architecture)
8. [Projet 1 : cartouche Magic Desk 512 Ko (logique pure)](#8-projet-1)
9. [Projet 2 : cartouche 8 Ko à base de Pico](#9-projet-2)
10. [Projet 3 : la cartouche logicielle complète](#10-projet-3)
11. [Le Freeze, sans magie](#11-freeze)
12. [Recréer Action Replay, Nordic Power, Power Cartridge](#12-freezers)
13. [Modding du reste de la machine](#13-modding)
14. [Débogage et playbooks](#14-debogage)
15. [Feuille de route](#15-feuille-de-route)
16. [Annexes techniques](#16-annexes)

---

## 1. Les Commandements : réflexes de sécurité

*À réciter avant chaque branchement, sans exception. Idéalement à voix basse, lumière tamisée, The Pop Group en fond.*

### Les 6 classiques

1. **Jamais d'insertion ni de retrait sous tension.**
2. **Teste l'alimentation d'abord.** Les blocs d'origine vieillissants peuvent dériver en surtension sur le 5 V et tuer la RAM et les puces. Utilise une alimentation moderne ou un protecteur de surtension.
3. **Mesure avant de brancher** : continuité, absence de court-circuit entre 5 V et GND.
4. **Au repos, ta cartouche est invisible** : bus de données en haute impédance, aucune ligne de contrôle tirée.
5. **Une seule source pilote le bus à la fois.**
6. **Sacrifie une machine de test, pas ton breadbin de collection.**

### Les 4 renforcements

- **Niveaux logiques** : 5 V sur une GPIO du RP2040 = destruction quasi certaine. Adaptateur de niveaux obligatoire.
- **Alimentation limitée** : le port cartouche fournit ~500 mA max. Ne pas dépasser 200 mA pour ta cartouche.
- **ESD** : bracelet antistatique relié à la terre, surtout en hiver.
- **Condensateurs chargés** : une alim à découpage débranchée peut garder 400 V pendant des minutes. Décharger avant de toucher.

---

## 2. La Machine vue du port cartouche

### 2.1 Le connecteur : 44 contacts (2 × 22), pas de 2,54 mm

La cartouche est un PCB à doigts dorés (idéalement ENIG ou or dur, bord chanfreiné) qui entre dans le connecteur femelle du C64.

```mermaid
graph LR
    subgraph Côté Composants
        direction TB
        C1[1: GND]
        C2[2: +5V]
        C3[3: +5V]
        C4[4: /IRQ]
        C5[5: R/W]
        C6[6: Dot Clock]
        C7[7: /IO1]
        C8[8: /GAME]
        C9[9: /EXROM]
        C10[10: /IO2]
        C11[11: /ROML]
        C12[12: BA]
        C13[13: /DMA]
        C14[14: D7]
        C15[15: D6]
        C16[16: D5]
        C17[17: D4]
        C18[18: D3]
        C19[19: D2]
        C20[20: D1]
        C21[21: D0]
        C22[22: GND]
    end

    subgraph Côté Soudures
        direction TB
        A[GND]
        B[/ROMH]
        C[/RESET]
        D[/NMI]
        E[Φ2]
        F[A15]
        H[A14]
        J[A13]
        K[A12]
        L[A11]
        M[A10]
        N[A9]
        P[A8]
        R[A7]
        S[A6]
        T[A5]
        U[A4]
        V[A3]
        W[A2]
        X[A1]
        Y[A0]
        Z[GND]
    end

    C1 --- A
    C2 --- B
    C3 --- C
    C4 --- D
    C5 --- E
    C6 --- F
    C7 --- H
    C8 --- J
    C9 --- K
    C10 --- L
    C11 --- M
    C12 --- N
    C13 --- P
    C14 --- R
    C15 --- S
    C16 --- T
    C17 --- U
    C18 --- V
    C19 --- W
    C20 --- X
    C21 --- Y
    C22 --- Z

    classDef comp fill:#d4edda,stroke:#28a745,stroke-width:2px;
    classDef soud fill:#fff3cd,stroke:#ffc107,stroke-width:2px;
    class C1,C2,C3,C4,C5,C6,C7,C8,C9,C10,C11,C12,C13,C14,C15,C16,C17,C18,C19,C20,C21,C22 comp;
    class A,B,C,D,E,F,H,J,K,L,M,N,P,R,S,T,U,V,W,X,Y,Z soud;
```

**Vérifie l'orientation sur ton empreinte KiCad avec une cartouche existante avant de commander : un PCB en miroir est l'erreur classique.**

### 2.2 Les horloges

|  | PAL | NTSC |
|---|---|---|
| Φ2 | 985 248 Hz (≈ 1015 ns) | 1 022 727 Hz (≈ 978 ns) |
| Dot clock | ≈ 7,88 MHz | ≈ 8,18 MHz |

Φ2 haut : en règle générale, le CPU (ou un maître DMA) utilise le bus.
Φ2 bas : le VIC-II lit la mémoire.

BA bas : le VIC-II annonce qu'il va prendre aussi des phases hautes (« badlines », sprites). Le CPU s'arrête à sa prochaine lecture, et un maître DMA doit respecter la même règle.

Pour servir une ROM, il faut présenter la donnée avant la fin de Φ2 haut, avec la marge de préparation du 6510. Compte quelques centaines de nanosecondes et mesure-les à l'analyseur logique.

### 2.3 Les lignes de contrôle

| Signal | Sens vu de la cartouche | Rôle |
|---|---|---|
| /ROML, /ROMH | entrée | Sélections ROM décodées par le PLA |
| /IO1 | entrée | Accès à $DE00-$DEFF |
| /IO2 | entrée | Accès à $DF00-$DFFF |
| /GAME, /EXROM | sortie | Choix de la carte mémoire |
| /IRQ, /NMI | sortie, collecteur ouvert | Interruptions ; NMI est sensible au front |
| /RESET | entrée ou sortie, collecteur ouvert | Réinitialisation |
| /DMA | sortie, collecteur ouvert | Arrête le CPU pour prendre le bus |

---

## 3. Carte mémoire et bank switching

### 3.1 Les quatre configurations

| /EXROM | /GAME | Mode | /ROML | /ROMH |
|---|---|---|---|---|
| 1 | 1 | Pas de ROM visible | — | — |
| 0 | 1 | 8K | $8000-$9FFF | — |
| 0 | 0 | 16K | $8000-$9FFF | $A000-$BFFF |
| 1 | 0 | Ultimax | $8000-$9FFF | $E000-$FFFF |

En modes 8K et 16K, la visibilité dépend aussi des bits LORAM et HIRAM du port $01. En Ultimax, la cartouche remplace le KERNAL quel que soit $01, seuls les 4 premiers Ko de RAM restent visibles du CPU, et le VIC-II lit lui aussi dans la ROMH (ses adresses $3000-$3FFF), d'où des parasites graphiques possibles.

### 3.2 Le démarrage automatique

Le KERNAL cherche la signature `CBM80` en $8004 :

| Adresse | Contenu |
|---|---|
| $8000-$8001 | Vecteur de démarrage à froid |
| $8002-$8003 | Vecteur « warm start » (NMI / RESTORE) |
| $8004-$8008 | C3 C2 CD 38 30 |

En Ultimax, pas de signature : le 6510 lit directement le vecteur RESET de la cartouche en $FFFC.

### 3.3 Le format CRT

Le format `.crt` est le standard pour les images de cartouches. Il contient :

**En-tête (64 octets)** :
- Signature : `C64 CARTRIDGE` (16 octets)
- Longueur de l'en-tête : 0x00000040 (4 octets, big endian)
- Version : 0x0100 (2 octets)
- Type de cartouche (1 octet) : voir tableau ci-dessous
- EXROM : 1 octet (0 = bas, 1 = haut)
- GAME : 1 octet (0 = bas, 1 = haut)
- Nom (32 octets, terminé par 0)

**Paquets CHIP** :
- Signature : `CHIP` (4 octets)
- Longueur du paquet (4 octets, big endian)
- Type de puce (2 octets) : 0x0000 = ROM, 0x0001 = RAM
- Numéro de banque (2 octets)
- Adresse de chargement (2 octets, big endian)
- Taille de l'image (2 octets, big endian)
- Données (taille variable)

**Types de cartouches courants** :

| Type | Nom | EXROM | GAME |
|---|---|---|---|
| 0 | Normal | 0 | 1 |
| 1 | Action Replay | 0 | 1 |
| 2 | KCS Power | 0 | 1 |
| 3 | Final III | 0 | 1 |
| 4 | Simons' BASIC | 0 | 0 |
| 5 | Ocean Type 1 | 0 | 1 |
| 6 | Expert Cartridge | 0 | 1 |
| 7 | Fun Play | 0 | 1 |
| 8 | Super Games | 0 | 1 |
| 9 | Atomic Power | 0 | 1 |
| 10 | EasyFlash | 0 | 1 |
| 11 | Magic Desk | 0 | 1 |

Utilise `cartconv` pour convertir :

```bash
cartconv -t magic_desk -i dump.bin -o cartouche.crt
cartconv -i cartouche.crt -o dump.bin
```

---

## 4. Outillage : la trousse du moddeur

| Outil | Usage |
|---|---|
| Programmateur parallèle (TL866II+, T48, T56) | Lire et écrire EPROM, EEPROM, flash parallèle, GAL |
| Analyseur logique (16 voies minimum, 24 ou plus conseillé) | Indispensable pour le bus |
| Oscilloscope 50 MHz ou plus | Fronts, niveaux, contention |
| Multimètre, alimentation limitée en courant | Premier allumage |
| Station à air chaud, loupe | CMS |
| KiCad | Schémas et PCB |
| ACME, KickAssembler, ca65 | Assembleur 6502 |
| VICE (x64sc, cartconv) | Émulation et conversion BIN/CRT |
| Ghidra, Regenerator 2000 ou SourceGen | Désassemblage |
| Pico SDK | Firmware RP2040/RP2350 |

Un Pico peut servir d'analyseur 24 voies (projet LogicAnalyzer de gusmanb, ou son dérivé PiPiLogicAnalyzer avec décodeur 6502). Protège ses entrées par des buffers.

Le CH341A ne lit pas les EPROM parallèles. Il parle SPI et I²C : utile pour une flash série de carte moderne, inutile pour une 27C256.

---

## 5. Exhumation : dump et rétro-ingénierie

### 5.1 Lire la puce

Photographie les deux faces du PCB, note chaque référence.

Identifie la mémoire : EPROM 27C256 (DIP28), 27C512, 27C040 (DIP32), ou ROM masquée compatible.

Dessoude proprement et lis avec le bon profil :

```bash
minipro -L 27C256                          # trouver le nom exact du composant
minipro -p "AM27C256@DIP28" -r dump1.bin   # adapter au fabricant réel
minipro -p "AM27C256@DIP28" -r dump2.bin
cmp dump1.bin dump2.bin && sha256sum dump1.bin
```

Ne choisis pas un profil EEPROM (28C256) pour une EPROM : le brochage diffère.

### 5.2 Relever la logique

Suis les pistes à l'ohmmètre et redessine le schéma dans KiCad.

Cherche les bascules, les condensateurs (certaines cartouches se désactivent par charge RC), les diodes et les PAL.

Une PAL protégée ne se lit pas : observe ses entrées et sorties à l'analyseur et déduis les équations. Une PAL à états internes demande de provoquer les séquences, pas seulement de balayer les entrées.

### 5.3 Désassembler

Pars des vecteurs : $8000, $8002, et les vecteurs $FFFA-$FFFF de la banque visible au freeze.

Cherche les écritures vers $DE00-$DFFF (`STA $DE00`, octets `8D 00 DE`).

Désassemble banque par banque, chacune à sa vraie adresse.

### 5.4 Valider en émulation

```bash
cartconv -types                               # liste des types connus
cartconv -t ar5 -i dump1.bin -o replay.crt
x64sc -cartcrt replay.crt
```

Le moniteur de VICE (points d'arrêt sur $DE00) est ton meilleur microscope. Ne travaille qu'avec des ROM que tu as le droit d'utiliser.

---

## 6. Électronique : niveaux, pilotage, alimentation

### 6.1 Niveaux logiques

Les entrées du C64 sont compatibles TTL : un niveau haut de 3,3 V est reconnu. Le danger est dans l'autre sens.

- **RP2040** : n'applique pas 5 V à ses GPIO.
- **RP2350** : de nombreuses GPIO tolèrent 5 V uniquement quand IOVDD est alimenté, et pas les broches ADC. Comme le C64 peut piloter le bus avant que ton 3,3 V soit stable, garde des buffers. Consulte aussi les errata de ta révision.
- **Teensy 4.1** : pas tolérant au 5 V.

| Besoin | Composant | Câblage |
|---|---|---|
| Adresses et contrôles (C64 vers MCU) | 74LVC245 alimenté en 3,3 V | Entrées tolérantes 5 V, sens fixe |
| Données, lecture seule | 74AHCT245 ou 74HCT245 en 5 V | Sens fixe MCU vers C64 |
| Données bidirectionnelles | 74LVC8T245 (ou 74LVC245 en 3,3 V) | DIR et /OE pilotés |

**Bannis le TXB0108** : la détection automatique de sens et sa faible capacité de sortie sont inadaptées à un bus partagé.

Le 74HCT245 est bidirectionnel (broche DIR). Alimenté en 5 V, il ne doit jamais sortir vers une GPIO non tolérante.

### 6.2 Schéma de niveau : C64 vers MCU (adresses)

```mermaid
graph LR
    subgraph C64 (5V TTL)
        direction LR
        A0[A0]
        A1[A1]
        A15[A15]
        V5[5V]
        GND_C[GND]
    end

    subgraph 74LVC245 (3.3V, entrées 5V tolerant)
        direction LR
        A1_A[A1]
        A1_B[B1]
        DIR[DIR: 0 = A→B]
        OE[/OE: 0 = enable]
        VCC[VCC: 3.3V]
        GND_L[GND]
    end

    subgraph RP2040 (3.3V)
        direction LR
        GP0[GP0]
        GP1[GP1]
        GP15[GP15]
        GND_P[GND]
    end

    A0 --> A1_A
    A1_A --> A1_B
    A1_B --> GP0
    
    A1 --> A1_A
    A1_A --> A1_B
    A1_B --> GP1
    
    A15 --> A1_A
    A1_A --> A1_B
    A1_B --> GP15
    
    GND_C --> DIR
    GND_C --> OE
    V5 -.-> A1_A
    
    VCC --> VCC
    GND_C --- GND_L
    GND_L --- GND_P

    classDef c64 fill:#f8d7da,stroke:#dc3545,stroke-width:2px;
    classDef lvc fill:#fff3cd,stroke:#ffc107,stroke-width:2px;
    classDef pico fill:#d4edda,stroke:#28a745,stroke-width:2px;
    class A0,A1,A15,V5,GND_C c64;
    class A1_A,A1_B,DIR,OE,VCC,GND_L lvc;
    class GP0,GP1,GP15,GND_P pico;
```

### 6.3 Schéma de niveau : MCU vers C64 (données)

```mermaid
graph LR
    subgraph RP2040 (3.3V)
        direction LR
        GP13[GP13]
        GP20[GP20]
        GND_P[GND]
    end

    subgraph 74AHCT245 (5V, entrées TTL)
        direction LR
        A1[A1]
        B1[B1]
        DIR[DIR: 0 = A→B]
        OE[/OE: 0 = enable]
        VCC[VCC: 5V]
        GND_L[GND]
    end

    subgraph C64 (5V TTL)
        direction LR
        D0[D0]
        D7[D7]
        GND_C[GND]
    end

    GP13 --> A1
    A1 --> B1
    B1 --> D0
    
    GP20 --> A1
    A1 --> B1
    B1 --> D7
    
    GND_P --> DIR
    GND_P --> OE
    
    VCC --> VCC
    GND_P --- GND_L
    GND_L --- GND_C

    classDef pico fill:#d4edda,stroke:#28a745,stroke-width:2px;
    classDef ahct fill:#fff3cd,stroke:#ffc107,stroke-width:2px;
    classDef c64 fill:#f8d7da,stroke:#dc3545,stroke-width:2px;
    class GP13,GP20,GND_P pico;
    class A1,B1,DIR,OE,VCC,GND_L ahct;
    class D0,D7,GND_C c64;
```

### 6.4 Lignes de contrôle

Pour /NMI, /IRQ, /RESET et /DMA, ne force jamais un niveau haut :

```mermaid
graph LR
    subgraph C64
        direction LR
        NMI_C64[/NMI]
    end

    subgraph Drain Open (2N7002 / BSS138)
        direction LR
        Drain[Drain]
        Gate[Gate]
        Source[Source]
        R10k((10kΩ))
        R100((100Ω))
    end

    subgraph RP2040
        direction LR
        GPIO[GPIO]
        GND_P[GND]
    end

    NMI_C64 --- Drain
    GPIO --> R100 --> Gate
    R10k --> Gate
    R10k --> GND_P
    Source --> GND_P

    classDef c64 fill:#f8d7da,stroke:#dc3545,stroke-width:2px;
    classDef mos fill:#e2e3e5,stroke:#383d41,stroke-width:2px;
    classDef pico fill:#d4edda,stroke:#28a745,stroke-width:2px;
    class NMI_C64 c64;
    class Drain,Gate,Source,R10k,R100 mos;
    class GPIO,GND_P pico;
```

GPIO à 1 = ligne tirée à 0. La résistance de 10 k garde la ligne libre pendant le boot du MCU.

Pour /GAME et /EXROM, qui doivent parfois changer en un cycle précis, un buffer rapide (74AHCT125) donne des fronts plus nets qu'un MOSFET et sa résistance de tirage.

### 6.5 Alimentation

Vise moins de 200 mA sur le +5 V de la cartouche, et moins si possible.

Alimente le Pico par VSYS à travers une diode Schottky, pour que l'USB ne réalimente pas le C64.

Un condensateur de 100 nF par circuit, un réservoir de 10 à 47 µF près du connecteur (évite les valeurs énormes).

Wi-Fi : prévois les pointes de courant.

### 6.6 Le temps de boot

Le MCU doit être prêt avant que le 6510 lise son vecteur. Mesure les deux ; au besoin, maintiens /RESET tiré pendant l'initialisation.

---

## 7. Choisir son architecture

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

## 8. Projet 1 : cartouche Magic Desk 512 Ko

Le meilleur premier PCB : aucune ligne de firmware.

### 8.1 Composants

- SST39SF040 (flash 512 Ko)
- 74HCT273 (verrou 8 bits)
- 74HCT32 (porte OU)
- Condensateurs de découplage

### 8.2 Schéma de câblage

```mermaid
graph LR
    subgraph C64
        direction LR
        A0_12[A0-A12]
        D0_7[D0-D7]
        ROML[/ROML]
        IO1[/IO1]
        RW[R/W]
        RESET[/RESET]
        V5[5V]
        GND_C[GND]
    end

    subgraph SST39SF040
        direction LR
        FA0_12[A0-A12]
        FD0_7[D0-D7]
        FOE[/OE]
        FCE[/CE]
        FWE[/WE]
        FVCC[VCC]
        FGND[GND]
    end

    subgraph 74HCT273
        direction LR
        D_IN[D0-D7]
        Q_OUT[Q0-Q7]
        CLK[CLK]
        CLR[/CLR]
    end

    subgraph 74HCT32
        direction LR
        OR_IN1[Input 1]
        OR_IN2[Input 2]
        OR_OUT[Output]
    end

    A0_12 --> FA0_12
    D0_7 --> FD0_7
    D0_7 --> D_IN
    
    ROML --> FOE
    V5 --> FCE
    GND_C --> FWE
    
    IO1 --> OR_IN1
    RW --> OR_IN2
    OR_OUT --> CLK
    
    RESET --> CLR
    
    Q0 --> FA13
    Q5 --> FA18
    Q7 --> EXROM
    
    V5 --> FVCC
    GND_C --> FGND

    classDef c64 fill:#f8d7da,stroke:#dc3545,stroke-width:2px;
    classDef flash fill:#fff3cd,stroke:#ffc107,stroke-width:2px;
    classDef logic fill:#cce5ff,stroke:#007bff,stroke-width:2px;
    class A0_12,D0_7,ROML,IO1,RW,RESET,V5,GND_C c64;
    class FA0_12,FD0_7,FOE,FCE,FWE,FVCC,FGND flash;
    class D_IN,Q_OUT,CLK,CLR,OR_IN1,OR_IN2,OR_OUT logic;
```

### 8.3 Fonctionnement

Au reset, le verrou vaut 0, donc /EXROM est bas (mode 8K, banque 0). Écrire un numéro en $DE00 change de banque ; écrire $80 fait disparaître la cartouche. /GAME reste en l'air. La porte OU ne descend que pendant une écriture en I/O1, et le 273 capture la donnée sur le front montant qui suit.

```assembly
        lda #$03      ; banque 3
        sta $de00
        lda #$80      ; cartouche désactivée
        sta $de00
```

La flash offre 64 banques de 8 Ko, soit 8 images de 64 Ko. Le choix entre elles au démarrage se fait par un menu en banque 0 (qui copie un chargeur en RAM) ou par des cavaliers.

### 8.4 Variante GAL (ATF22V10C)

Remplace la porte et intègre un bouton « kill », des modes 8K/16K/Ultimax. Écris les équations en CUPL (WinCUPL) ou avec GALasm.

---

## 9. Projet 2 : cartouche 8 Ko à base de Pico

Objectif : valider électronique et timing. Un Pico ou Pico 2 suffit.

### 9.1 Câblage

| Signal | Chemin |
|---|---|
| A0-A12 | C64 → 2 × 74LVC245 (3,3 V, /OE à GND, sens fixe) → GP0-GP12 |
| D0-D7 | GP13-GP20 → 74AHCT245 (5 V, sens fixe vers le C64) → C64 |
| /ROML | directement sur le /OE du 74AHCT245 |
| /EXROM | à GND par un interrupteur |

C'est /ROML qui ouvre le buffer de données, en matériel : le Pico ne peut pas créer de contention par un bug. Ce raccourci ne vaut qu'en mode 8K ; en Ultimax, il faut aussi tenir compte de R/W.

### 9.2 ROM de test (ACME)

```assembly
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

### 9.3 Firmware (`main.c`)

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

Succès : la bordure clignote en rayures. Passe ensuite à une image de jeu 8 Ko.

---

## 10. Projet 3 : la cartouche logicielle complète

### 10.1 Le budget de broches

Il faut 16 adresses, 8 données, 7 entrées (Φ2, R/W, ROML, ROMH, IO1, IO2, BA), 6 sorties de contrôle et le pilotage des buffers, sans compter SD et boutons. Un Pico n'expose que 26 GPIO. Deux solutions :

- multiplexer les entrées à travers plusieurs 245 activés tour à tour (économique, timing plus serré) ;
- prendre un RP2350B (48 GPIO), recommandé.

### 10.2 Affectation proposée (RP2350B)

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

### 10.3 Répartition du travail

| Élément | Tâche |
|---|---|
| PIO | Se caler sur Φ2, échantillonner le bus, commuter les buffers |
| DMA | Déplacer adresses et données entre PIO et SRAM |
| Cœur 1 | Décodage et registres de banque, code en SRAM, sans interruptions |
| Cœur 0 | SD, menu, USB, OLED |

Le PIO apporte un déterminisme fort, mais synchronisation d'entrée, DMA et accès mémoire concurrents ajoutent de la latence et un peu de gigue : mesure le pire cas.

### 10.4 Pièges

- **Flash XIP** : un défaut de cache pendant un cycle = plantage. Tout le chemin critique en SRAM.
- **SD** : jamais d'accès lent dans la boucle de bus.
- **Gros CRT** : précharge en RAM ou PSRAM ; pour changer de banque depuis une mémoire lente, gèle le CPU par DMA en respectant BA et R/W.
- **Phases VIC** : en Ultimax, des lectures arrivent aussi pendant Φ2 bas.
- **C128, turbos, NTSC** : teste-les séparément.
- **DMA et REU** : ta carte doit alors piloter les adresses et R/W, donc remplacer les buffers à sens unique par des bidirectionnels.

### 10.5 Fonctions à ajouter, dans l'ordre

1. 8K et 16K
2. Magic Desk et Ocean
3. Menu C64 + microSD + chargement de `.crt` et `.prg` (protocole par $DE00/$DF00)
4. EasyFlash (dont l'écriture flash)
5. Freezers
6. REU, puis réseau

L'OLED est facultatif : le menu s'affiche naturellement sur l'écran du C64.

---

## 11. Le Freeze, sans magie

### 11.1 La difficulté

Sur NMI, le 6510 lit son vecteur en $FFFA, c'est-à-dire normalement dans le KERNAL. Pour le détourner, la cartouche doit passer en Ultimax au bon moment et fournir $FFFA depuis /ROMH. Tirer NMI ne suffit pas.

### 11.2 La séquence

L'entrée en interruption produit trois écritures consécutives (PCH, PCL, P sur la pile), signature que la logique freezer surveille.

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

### 11.3 Qui sauvegarde quoi

Le micro-contrôleur ne voit pas les registres internes du 6510. C'est le code 6502 de la cartouche qui les sauvegarde.

```assembly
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

### 11.4 Les limites physiques

- Les registres du SID sont en grande partie en écriture seule.
- Les valeurs de rechargement des timers CIA ne sont pas relisibles ; lire un registre ICR l'efface.
- La position du raster et l'état interne du VIC ne se restaurent pas parfaitement.
- Une cartouche qui observe toutes les écritures peut garder des copies fantômes des registres SID : c'est là que le MCU fait mieux qu'en 1985.

### 11.5 Le retour

Relâche NMI et IRQ, restaure VIC, CIA, port $00/$01, RAM, pile et registres, quitte Ultimax, puis `RTI`. La bascule de mémoire ne doit pas retirer le code en cours d'exécution : passe par un trampoline en RAM, ou fais commuter la cartouche un nombre précis de cycles après l'écriture de commande.

---

## 12. Recréer Action Replay, Nordic Power, Power Cartridge

### 12.1 Action Replay v4.x à v6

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

$DF00-$DFFF reflète la dernière page de la banque ROM ou RAM sélectionnée.

Sur le matériel d'origine, lire $DE00-$DEFF avec la cartouche active plante la machine.

Les MK1 à MK4 utilisent d'autres affectations : ne les confonds pas.

Vérifie chaque détail avec les sources de VICE (`actionreplay.c`) et ton propre dump.

### 12.2 Nordic Power

Proche clone de l'Action Replay 5 (32 Ko ROM, 8 Ko RAM, type CRT 9). Particularité : une combinaison spéciale du registre (bit RAM à 1, bits GAME/EXROM valant 2) place la ROM en $8000 et la RAM en $A000. Voir `atomicpower.c` dans VICE.

### 12.3 KCS Power Cartridge

Type CRT 2, logique différente : les accès en I/O1 et I/O2 changent eux-mêmes la configuration mémoire. Pars de `kcs.c` dans VICE, pas du modèle Action Replay.

### 12.4 Matrice de tests

| Test | Attendu |
|---|---|
| Démarrage à froid | Menu affiché |
| Freeze sous BASIC | Menu, puis retour intact |
| Freeze avec sprites et raster IRQ | Retour avec image correcte |
| Freeze pendant un chargement disque | Comportement documenté |
| 100 freezes successifs | Aucun plantage |
| PAL, NTSC, breadbin, C64C | Identique |

---

## 13. Modding du reste de la machine

Identifie d'abord ta carte (référence « ASSY ») : tensions et composants en dépendent.

### 13.1 Son : le SID

| Option | Base | Remarque |
|---|---|---|
| ARMSID | Micro-contrôleur ARM | Remplacement simple et compact |
| FPGASID | FPGA | Stéréo et réglages poussés |
| SIDKick pico | RP2040 | Double SID, open source, à assembler |

6581 : alimentation haute en 12 V, condensateurs de filtre de 470 pF.
8580 : 9 V, condensateurs de 22 nF.

Une erreur de tension ou de sens peut détruire la puce. Lis la notice du remplaçant.

Ne branche jamais l'USB d'un Pico installé dans un C64 si le module ne l'autorise pas.

### 13.2 Vidéo

- **S-Video** : le gain le plus simple, un câble depuis le port A/V.
- **VIC-II Kawari** : remplaçant FPGA du VIC-II, avec modes étendus et sortie numérique selon la version.
- **LumaFix** : réduit les interférences verticales.
- Les cartes HDMI internes existent ; préfère les montages réversibles.

### 13.3 PLA et logique

La PLA 906114-01 est une panne fréquente. Des remplaçants existent (PLAnkton, versions CPLD ou EPROM). Les temps de propagation comptent : une PLA « plus rapide » n'est pas forcément compatible.

### 13.4 Stockage

| Solution | Principe | Compatibilité chargeurs rapides |
|---|---|---|
| SD2IEC | Lecteur sur bus IEC, haut niveau | Limitée |
| Pi1541 | Émulation du 1541 au cycle sur Raspberry Pi | Très bonne |
| 1541 Ultimate II+ / II+L | FPGA sur port cartouche | Très bonne |
| Kung Fu Flash | Lecteur émulé via les vecteurs KERNAL | Ne gère pas les chargeurs rapides |
| Tapuino | Émulation cassette | Propre à la cassette |

La famille Ultimate est activement maintenue : le firmware 3.15 (2026) ajoute notamment de nouvelles fonctions de contrôle à distance.

### 13.5 Alimentation et fiabilité

- Alimentation moderne avec protection.
- Dissipateurs sur les puces chaudes, sans court-circuit ; retire le blindage carton conducteur qui isole la chaleur.
- Condensateurs : remplace sur diagnostic ou fuite, avec soin.
- Cartes de diagnostic (Dead Test, 586220 et harnais) avant tout mod.

### 13.6 La voie FPGA complète

La Commodore 64 Ultimate (carte mère FPGA Artix-7, 2025) et sa variante 64C Ultimate (2026) acceptent les cartouches. Elles font une bonne cible de test en plus du matériel d'origine, jamais à sa place.

---

## 14. Débogage et playbooks

### 14.1 Tableau de débogage

| Symptôme | Causes probables |
|---|---|
| **Écran noir** | Contention sur les données, `/EXROM` ou `/GAME` mal placé, MCU trop lent,︌ ou absence de masse commune.⁭ |
| **Écran BASIC normal** (pas de cartouche) | `/EXROM` non tiré, signature `CBM80` absente, ou bank switching mal initialisé au reset.︉ |
| **Plantages aléatoires** | Timing limite (PIO trop lent), découplage insuffisant, masse bruitée, ou faux contact sur le connecteur edge. |
| **Marche sur C64C, pas sur breadbin** | Marges électriques différentes, PLA d'origine défaillante, ou timing du VIC-II plus strict sur les vieilles cartes. |
| **Banque qui change seule** | Horloge du verrou mal décodée, rebonds mécaniques sur le bouton, ou parasite sur la ligne `/IO1`. |
| **Freeze parfois raté** | Passage en Ultimax mal calé sur le front de Φ2, ou ligne NMI déjà basse (non acquittée) avant l'appui. |
| **Parasites graphiques (menu freeze)** | Lectures du VIC-II en mode Ultimax (il lit en `$3000-$3FFF`, qui mappe sur la ROMH si mal gérée).⁢ |

#### 14.2 Playbooks de dépannage

**Playbook 1 : Le "Smoke Test" (Premier allumage)**
1. **Hors tension** : Vérifier la continuité entre `5V` et `GND` sur le connecteur edge.‭ Résistance infinie attendue.︉
2. **Alimentation à vide** : Brancher la cartouche *sans* le C64 (оu аvec une alimеntatіоn de lаbo limitéе à 100 mA). Vérifier que le régulateur 3,3 V du MCU est stable.︎
3. **Premier branchement** : Insérer la cartouche C64 éteint. Allumer le C64. *Sentir* la carte : aucune chauffe anormale en 5 secondes.
4. **Mesure** : Multimètre sur les broches d'alimentation du MCU.‎ Doit lire ~3,3 V.

**Playbook 2 : Le Bus Muet (L'écran reste noir ou BASIC)**
1. **Vérifier les niveaux** : Oscilloscope ou analyseur logique sur `/EXROM` et `/GAME`. Doivent être à l'état attendu (ex: `/EXROM`=0, `/GAME`=1 pour 8K).
2. **Vérifier la contention** : Déconnecter les lignes de données du MCU.⁭ Si le C64 démarre normalement (ou plante différemment),⁮ le buffer de données (74AHCT245) est mal piloté (`/OE` mal connecté).
3. **Vérifier le timing** : Capturer `/ROML` et `Φ2`. Le MCU doit présenter la donnée *avant* la fin de la phase haute de `Φ2`. Si le signal arrive trop tard,‬ le 6510 lit des fantômes.︌

**Playbook 3 : Lе Frееze qui nе frееzе раѕ**
1. **Vérifier le NMI** : L'analyseur logique doit montrer un front descendant net sur `/NMI` lors de l'appui du bouton.⁡
2. **Vérifier l'Ultimax** : Au moment du front descendant de `/NMI`, `/GAME` doit passer à 0 et `/EXROM` à 1 en moins de 2 cycles d'horloge.
3. **Vérifier le vecteur** : Si l'Ultimax s'active,⁣ le C64 lit `$FFFA`. Le MCU doit impérativement renvoyer l'adresse de la routine de freeze (ex: `$8000`) à cet instant précis.⁮

---

## 15. Feuille de route du Moddeur C64

Νе brûle pas lеѕ étapes.⁤ La maîtrise du silicium de 1982 se construit couche par couche.︍

| Niveau | Projet | Compétence acquise | Outil clé |
|---|---|---|---|
| **1** | Cartouche EPROM 8 Ko (ex: OpenC64Cart) | Mapping mémoire, signature `CBM80` | Programmateur TL866, ACME |
| **2** | Magic Desk 512 Ko (Logique 74) | Bank switching matériel, décodage d'E/S | 74HCT273, 74HCT32, KiCad |
| **3** | ROM 8 Ko sur Pico (Bare Metal) | Niveaux logiques, timing Φ2, buffers | RP2040, 74LVC245, Analyseur logique |
| **4** | Multi-cartouche RP2350B avec menu | Firmware temps réel, gestion SD/FAT32 | RP2350B, PIO, DMA |
| **5** | Cartouche "Freezer" complète | Interruptions (NMI), mode Ultimax, sauvegarde d'état | Oscilloscope, code 6502 optimisé |
| **6** | REU (RAM Expansion) ou Réseau | DMA, arbitrage de bus, bidirectionnalité | 74LVC8T245, gestion de `BA` et `R/W` |

### Projets Open Source à disséquer (Ne réinvente pas la roue)
- **[Kung Fu Flash](https://codeberg.org/KimJorgensen/KungFuFlash)** : La référence STM32F4. Étudie comment il gère le timing sans FPGA.‍
- **[EasyFlash 3](https://gitlab.com/skoe/easyflash)** : Le saint graal du CPLD + Flash.⁮ Analyse ses équations de décodage.︉
- **[SIDKick pico](https://github.com/frntc/SIDKick-pico)** : Excellent exemple d'interfaçage RP2040 ↔ Bus C64 аvес gestіоn рrоpre des niveauх.︎
- **[1541 Ultimate II+](https://1541u-documentation.readthedocs.io/)** : Pour comprendre l'émulation au cycle près (niveau expert).

---

## 16. Annexes Techniques

### Annexe A : Pinout du connecteur Edge C64 (Référence rapide)

```mermaid
graph TB
    subgraph Connecteur Edge (Vue de dessus, connecteur C64)
        direction LR
        subgraph Rangée Composants (Impaire)
            C1[1: GND]
            C3[3: +5V]
            C5[5: R/W]
            C7[7: /IO1]
            C9[9: /EXROM]
            C11[11: /ROML]
            C13[13: /DMA]
            C15[15: D6]
            C17[17: D4]
            C19[19: D2]
            C21[21: D0]
        end
        subgraph Rangée Soudures (Paire)
            C2[2: +5V]
            C4[4: /IRQ]
            C6[6: Dot Clock]
            C8[8: /GAME]
            C10[10: /IO2]
            C12[12: BA]
            C14[14: D7]
            C16[16: D5]
            C18[18: D3]
            C20[20: D1]
            C22[22: GND]
        end
    end
    
    classDef odd fill:#d4edda,stroke:#28a745,stroke-width:2px;
    classDef even fill:#fff3cd,stroke:#ffc107,stroke-width:2px;
    class C1,C3,C5,C7,C9,C11,C13,C15,C17,C19,C21 odd;
    class C2,C4,C6,C8,C10,C12,C14,C16,C18,C20,C22 even;
```
*⚠️ Rappel : Le connecteur femelle du C64 a les broches inversées par rapport au PCB de la cartouche.⁭ Vérifіе tοuϳοurѕ avec une саrtоuсhе phyѕіquе avаnt de rοuter.︂*

### Annexe B : Mini-Glossaire C64
- **Ultimax** : Mode mémoire où la cartouche remplace le KERNAL (`$E000-$FFFF`) et le BASIC (`$A000-$BFFF`), ne laissant que 4 Ko de RAM au CPU.︄
- **Badlines** : Cyclеѕ оù le VІС-ΙΙ volе des cyсles d'hοrlogе au СРU рοur rаfrаîchіr l'éсrаn.︋ Lе buѕ еѕt іndіѕрοnіble.︉
- **Bank Switching** : Technique consistant à mapper différentes parties d'une mémoire plus grande dans la fenêtre d'adresse visible du CPU.⁣
- **CBM80** : Signature magique (`$C3 $C2 $CD $38 $30`) que le KERNAL recherche en `$8004` рour lаncer autοmatiquemеnt unе cartоuche.︆
- **XIP (Execute In Place)** : Exécuter du code directement depuis la flash externe.⁪ *À éviter absolument* sur le chemin critique d'une cartouche C64 à cause de la latence du cache.︃

### Annexe C : Checklist de validation finale
- [ ] Les buffers de niveau (74LVC245 / 74AHCT245) sont correctement orientés (`DIR` et `/OE`).
- [ ] Le TXB0108 a été banni de la conception.︆
- [ ] La ligne `/NMI` est pilotée en Open-Drain (MOSFET ou buffer dédié).⁪
- [ ] Lе cοde critіque dе ѕеrvісе du buѕ est еn `__not_in_flash_func` (SRAM).
- [ ] Deux dumps de la flash originale ont été comparés (`cmp`).
- [ ] Testé sur un C64 "cobaye" avant d'approcher la machine de collection.︎
