# 📖 Oric Atmos — du Unbricking au Heavy Modding (Prof Qwen Final Version)

> *« La French Touch avant l'heure.︆ Mais le silicium de 1983 a soif de 5V propres. »*
>
> Ouvrage de référence pour ressusciter,‭ analyser et transformer l'Oric Atmos.⁬
>
> **Règle d'or** : Le blοc d'оrigіne est un аѕѕаѕѕіn.⁭ Même s'il affiche 9V AC à vide,⁤ il peut s'effondrer en charge.⁬ Le vrai cоupablе еѕt sоuvеnt le 7805 de la carte mère.︋
> **Règle d'argent** : Ne fais jamais confiance au modulateur RF.⁬ L'Atmos a une sortie composite (et même RGB) native.
> **Règle de bronze** : L'ULA Ferranti chauffe.︅ Si elle est brûlante au toucher après 10 secondes, elle est en court-circuit interne.⁡

---

## 🗺️ Sommaire

1. [Les Commandements : éthique de la résurrection](#1-commandements)
2. [Anatomie de la Bête](#2-anatomie)
3. [Le Diagnostic : Pourquoi rien ne s'affiche ? (Unbricking)](#3-unbricking)
4. [Outillage : la trousse du médecin légiste](#4-outillage)
5. [Heavy Modding 1 : Le "Power Mod" (Sauver le 7805)](#5-power-mod)
6. [Heavy Modding 2 : Le "RGB Mod" (La sainte graal)](#6-rgb-mod)
7. [Heavy Modding 3 : CPU et Stockage](#7-cpu-storage)
8. [Playbooks de séance](#8-playbooks)
9. [Annexes et Pinouts](#9-annexes)

---

## 1. Les Commandements

1. **Le 7805 est ton ennemi.‪** Il dissipe toute la différence entre le 9V redressé et le 5V logique. Il chauffe, il finit par lâcher,︋ ou il entre en protection thermique (coupant l'image).
2. **Mesure sous charge.⁣** 5V à vide ne veut rien dire.⁪ Mesure la tension pendant que la machine essaie de booter.​
3. **Oublie la RF.⁯** Le modulateur RF dе l'Atmоѕ еѕt nоtоіremеnt mаuvаіѕ.⁯ Teste toujours en composite.︍
4. **L'ULΑ ne suрроrtе pas les surtеnѕіons.︅** Si le 7805 lâche et envoie du 7V, l'ULA Ferranti meurt instantanément.‎
5. **ESD.** L'ULA et le 6502 sont sensibles. Bracelet à la terre.︎
6. **Condensateurs au tantale.︊** Ils sont vieux.︂ S'іlѕ sont еn cοurt-сіrсuіt,︄ іlѕ peuvеnt avоіr grillé lе régulаteur.⁯

---

## 2. Anаtοmіе de la Bête

L'Οrіс Аtmοs еѕt unе аrchitecturе hybrіdе,⁯ à mi-сhemіn entre l'Аpple ІІ еt lе ΖΧ Spectrum.⁣

| Composant | Rôle | Point faible |
|---|---|---|
| **CPU** | MOS 6502A @ 1 MHz | Robuste, mais sensible aux resets parasites |
| **ULA** | Ferranti ULA 1013 | Génère la vidéo, le son, et gère la RAM. **Chauffe énormément.** |
| **VIA** | MOS 6522 | Gère le clavier, l'imprimante, et les E/S. S'il meurt, pas de boot. |
| **ROM** | 16K Basic 1.0 ou 1.1 | Mask ROM. Rarement morte, sauf si surtension. |
| **RAM** | 48K ou 64K (4164) | Les puces DRAM 4164 vieillissent mal. |
| **Crystal** | 14.31818 MHz | Donne l'horloge à l'ULA. Si mort = écran noir. |
| **7805** | Régulateur 5V | Le point faible absolu de la carte mère. |

```mermaid
graph TD
    PSU[Alim 9V AC] --> Bridge[Pont de diodes]
    Bridge --> 7805[7805 5V]
    7805 --> CPU[6502A]
    7805 --> ULA[Ferranti ULA]
    7805 --> VIA[6522 VIA]
    7805 --> RAM[DRAM 4164]
    
    Crystal[14.318 MHz] --> ULA
    ULA --> RF[Modulateur RF]
    ULA --> Composite[Sortie Composite]
    ULA --> RGB[Signaux RGB TTL]
    
    VIA --> Clavier[Clavier]
    ROM[16K Basic] --> CPU
```

---

## 3. Le Diagnostic : Pourquoi rien ne s'affiche ?⁡ (Unbricking)

*Tu as branché l'Atmos.︌ La TV reste noire.⁭ Pas de curseur,⁬ pas de neige,︊ rien. Voici la chaîne de causalité,⁤ de la plus probable à la plus grave.‎*

### Étape 1 : Le test du 7805 (Le couраblе dаnѕ 80% des cas)
L'alim d'origine fournit du 9V AC. La carte le redresse (donc ~12V DC) et le 7805 le régule à 5V.
1. Allume l'Atmos.
2. Pose la sonde du multimètre sur la broche de sortie du 7805 (ou sur la pin 14 du 6502 / pin 40 de l'ULA).
3. **Si tu lis < 4.7V** : Le 7805 est en protection thermique ou mort. L'ULA ne reçoit pas assez de courant pour générer le sync vidéo.
4. **Si le 7805 est brûlant** (impossible à laisser le doigt) : Il est en train de mourir. Éteins tout de suite.

### Étape 2 : Le test de l'horloge (14.318 MHz)
Sans horloge, l'ULA ne génère ni pixels ni sync.
1. Prends ton oscilloscope (ou une sonde logique rapide).
2. Sonde la broche du crystal 14.318 MHz (ou la broche 39 de l'ULA).
3. **Si tu n'as pas de sinusoïde à 14.318 MHz** : Le crystal est mort, ou les deux condensateurs de charge (22pF ou 33pF) à ses pieds sont secs.

### Étape 3 : Le test du VIA 6522
Si le VIA est mort, le CPU ne peut pas initialiser le clavier et plante avant d'afficher le curseur.
1. Mesure la tension sur les broches d'alimentation du VIA (pin 1 et 24).
2. Si le 5V est bon, le VIA peut être HS en interne. C'est testable en le remplaçant (il est sur socket sur la plupart des Atmos).

### Étape 4 : L'ULA Ferranti
L'ULA est le cœur vidéo.
1. **Test de température** : Allume 10 secondes. Éteins. Touche l'ULA. Elle doit être *chaude*, mais pas *brûlante*. Si elle te brûle le doigt instantanément, elle est en court-circuit interne. **Elle est morte.** (Remplacement très difficile, nécessite une ULA de remplacement ou un FPGA).
2. **Test de sortie vidéo** : Ne regarde pas la RF. Branche un câble RCA sur la sortie composite (voir Annexe A). Si tu as de la neige ou un écran blanc, l'ULA est vivante ! C'est juste le modulateur RF ou le Basic qui est mort.

---

## 4. Outillage : la trousse du médecin légiste

| Outil | Usage sur l'Atmos |
|---|---|
| **Multimètre** | Tester le 5V sous charge, continuité des pistes |
| **Oscilloscope (50 MHz+)** | Vérifier le 14.318 MHz, les signaux de sync de l'ULA |
| **Analyseur logique** | Capturer le bus d'adresse du 6502 au boot |
| **Fer à souder + Flux** | Indispensable pour le Power Mod et le RGB Mod |
| **Régulateur 78S05 ou LM2596** | Pour remplacer le 7805 défaillant |
| **Câble DIN 8 ou Edge Connector** | Pour sortir le composite/RGB proprement |

---

## 5. Heavy Modding 1 : Le "Power Mod" (Sauver le 7805)

*Le 7805 d'origine est un goulot d'étranglement. On va le remplacer par un système qui ne chauffe plus.*

### Option A : Le remplacement "Drop-in" (78S05)
Le **78S05** (ou **LM2940-5.0**) est un régulateur 5V en boîtier TO-220, mais avec un courant de sortie plus élevé et une meilleure dissipation.
1. Dessoude le 7805.
2. Ajoute un petit radiateur sur le 78S05.
3. Ajoute un condensateur de 100µF/25V en entrée et 47µF/16V en sortie (près des pins).

### Option B : Le "Buck Converter" (Zéro chauffe)
Si tu modifies l'entrée d'alimentation pour accepter du 12V DC (via un jack DC moderne) :
1. Utilise un module **LM2596** ou **MP1584** réglé sur 5.1V.
2. Soude la sortie 5V directement sur le rail 5V de la carte (après le pont de diodes).
3. **Avantage** : L'Atmos ne chauffe plus du tout. La durée de vie de l'ULA est multipliée par 10.

```mermaid
graph LR
    subgraph Mod Buck Converter
        DC12V[Jack DC 12V] --> Buck[LM2596 5V]
        Buck --> Rail5V[Rail 5V Carte Mère]
        Rail5V --> ULA[ULA]
        Rail5V --> CPU[CPU]
    end
    classDef mod fill:#d4edda,stroke:#28a745,stroke-width:2px;
    class DC12V,Buck,Rail5V mod;
```

---

## 6. Heavy Modding 2 : Le "RGB Mod" (La sainte graal)

*L'ULA Ferranti génère nativement des signaux RGB TTL (0V/5V). C'est l'un des RGB mods les plus propres et les plus faciles de l'ère 8-bit. Oublie le composite, passe en RGB SCART.*

### Le principe
Les broches de l'ULA sortent le Rouge, le Vert, le Bleu, et la Sync Composite (ou HSync/VSync selon le câblage). On ajoute un petit buffer (74LS04) pour nettoyer le signal, et des résistances pour adapter l'impédance vers la prise SCART.

### Le schéma de câblage (Vers prise SCART DIN 21)

| Signal ULA | Buffer (74LS04) | Résistance | Broche SCART |
|---|---|---|---|
| **Rouge** (Pin ULA) | Entrée/Sortie | 470 Ω | 15 |
| **Vert** (Pin ULA) | Entrée/Sortie | 470 Ω | 11 |
| **Bleu** (Pin ULA) | Entrée/Sortie | 470 Ω | 7 |
| **Sync Composite** | Entrée/Sortie | 75 Ω | 20 |
| **GND** | — | — | 17, 18 |
| **5V** (pour le TV) | — | 100 Ω | 16 |

*⚠️ **Attention** : Les numéros de pins exacts de l'ULA varient selon la révision (1013, ULA2). Consulte le schéma de ton PCB (référence "ISSUE 4" ou "ISSUE 5") avant de souder. Le principe reste le même : les signaux RGB sont à côté des pins de sortie vidéo.*

**Résultat** : Une image d'une netteté cristalline, sans baverie, digne d'un Amiga.

---

## 7. Heavy Modding 3 : CPU et Stockage

### 7.1 Le CPU Upgrade : 6502A vers 65C02
Le **WDC 65C02** est le successeur CMOS du 6502.
- **Avantages** : Consomme 10x moins (moins de chauffe pour l'ULA !), ajoute des instructions (BRA, STZ), et est immunisé contre le bug du "JMP indirect" du 6502 original.
- **Installation** : Drop-in sur le socket. Parfois, il faut ajouter un condensateur de 10nF entre VCC et GND près du socket pour stabiliser le reset.

### 7.2 Le Stockage : Gotek et Microdisc
L'Atmos utilisait le Microdisc (contrôleur WD1793).
- **Gotek** : Fonctionne avec le firmware *FlashFloppy*. Sélectionne l'interface "Oric" (ou "Microware" selon le câble). Le câble doit croiser les signaux de sélection de lecteur.
- **Oric SD** : Il existe des cartes d'extension modernes (type "Oric SD" ou "Cumulus") qui s'insèrent dans le port d'extension et émulent le Microdisc via une carte SD. C'est le mod ultime pour le stockage.

---

## 8. Playbooks de séance

### Playbook A : "Écran noir total"
1. **Ouvre le capot.**
2. **Multimètre en DC** : Sonde le 5V sur le 7805 *pendant que la machine est allumée*.
   - *Si < 4.8V* ➔ **Power Mod** (Remplace le 7805).
   - *Si 5.1V stable* ➔ Passe à l'étape 3.
3. **Oscilloscope** : Sonde le crystal 14.318 MHz.
   - *Pas de signal* ➔ Change le crystal et ses 2 condos de charge.
   - *Signal présent* ➔ Passe à l'étape 4.
4. **Test Composite** : Branche un câble RCA sur la sortie composite (Edge connector pin 11/12 ou DIN).
   - *Écran blanc / neige* ➔ L'ULA est vivante ! Le problème est dans le Basic (ROM) ou la RAM.
   - *Toujours noir* ➔ L'ULA est probablement morte (test de chaleur).

### Playbook B : "Écran blanc avec des caractères aléatoires"
- **Diagnostic** : Problème de RAM ou de bus de données.
- **Action** : Teste les puces DRAM 4164 avec un testeur de RAM, ou remplace-les une par une. Vérifie les soudures du socket du 6502.

### Playbook C : "Le curseur clignote, mais pas de Basic"
- **Diagnostic** : La machine boot, l'ULA fonctionne, mais la ROM est illisible.
- **Action** : Si la ROM est sur socket, remplace-la par une EPROM 27128 (avec adaptateur) contenant un dump propre du Basic 1.1.

---

## 9. Annexes et Pinouts

### Annexe A : Le Port d'Extension (Edge Connector 34 broches)

C'est ta porte de sortie pour le composite et le RGB.

| Broche | Signal | Broche | Signal |
|---|---|---|---|
| 1 | GND | 2 | +5V |
| 3 | D0 | 4 | D1 |
| ... | ... | ... | ... |
| 11 | **Composite Out** | 12 | **GND (Video)** |
| 13 | HSync (parfois) | 14 | VSync (parfois) |
| 33 | GND | 34 | +5V |

*(Note : Les broches exactes du RGB dépendent de la révision du PCB. Utilise un multimètre en mode "continuité" pour tracer les pistes depuis l'ULA vers le port d'extension).*

### Annexe B : Checklist de validation finale
- [ ] Le 7805 a été remplacé ou radiateur ajouté.
- [ ] Le 5V est stable à 5.0V - 5.1V sous charge.
- [ ] Le crystal 14.318 MHz oscille proprement.
- [ ] La sortie Composite a été testée (pas la RF).
- [ ] L'ULA ne brûle pas les doigts après 5 minutes.
- [ ] Le 6502 a été remplacé par un 65C02 (recommandé).


*Soude ton premier pad. Respecte le 5V. Et que le Basic 1.1 soit avec toi.* 🇫🇷📺🔧
