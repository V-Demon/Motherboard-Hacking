*Le sоlеіl ѕе сасhe dеrrière lеѕ сοllinеѕ du Villagе Penguіn.‭ La pluie tambourine sur le toit du laboratoire.⁪ Senbei Norimaki, lunettes de travers et tablier taché de café, pousse trois cartons poussiéreux vers une petite fille aux couettes qui fait des yeux brillants.*

*« Tiens, Arale. Voilà de quoi t'occuper ce week-end. Y'a des vieux machins qui dorment depuis 1985. Fais-en ce que tu veux — mais NE TOUCHE PAS à mon nouveau robot, il est presque fini ! »*

*Arale : « NCHA ! Des jouets qui font BIP BIP ! »*

*Voici donc la lettre que Dr Slump a glissée dans les cartons. À lire avant de brancher quoi que ce soit.*

---

# 📖 Le Carnet de Jeux du Week-End Pluvieux — Édition Arale

> *« Si ça fait du bruit, c'est que ça marche. Si ça fume, c'est que ça marche trop. »* — Senbei Norimaki
>
> Carnet d'expériences pour transformer des périphériques vintage en jouets sonores, visuels et absurdes.
>
> **Règle d'or d'Arale** : Amuse-toi. Si c'est pas drôle, recommence autrement.
> **Règle d'argent de Gatchan** : Nn'nn'nn = "ne branche JAMAIS un moteur directement sur une GPIO".
> **Règle de bronze de Midori** : Un périphérique qui sent le brûlé est un périphérique qui a vécu.

---

## 🗺️ Sommaire

1. [La Lectrice de Cassettes : le son qui gratouille](#1-cassettes)
2. [Le Floppy 3,5" : le percussionniste à 300 tr/min](#2-floppy)
3. [Le Disque Dur IDE : la boule à 8 bits qui chante faux](#3-hdd)
4. [Le Moniteur MDA/CGA : l'écran qui clignote pour la beauté du geste](#4-moniteur)
5. [Annexes : le bazar de Dr Slump](#5-annexes)

---

## 1. La Lectrice de Cassettes 📼

*Le Commodore 1530 Datassette et l'Atari 1010. Deux boîtiers en plastique beige qui ont sauvé des millier de jeux de la mort par magnétisme.*

### 1.1 Anatomie express

| Élément | Rôle | Ce qu'on peut en faire |
|---|---|---|
| Moteur DC (volant) | Entraîne la bande | Oscillateur low-fi, générateur de LFO |
| Tête de lecture/écriture | Transducteur magnétique | Micro ultra-spécial, capteur de champ |
| Solénoïde de recul | Rembobinage mécanique | Percussion, "clac-clac" rythmique |
| Boutons PLAY/REC/REW/FF | Contacts mécaniques | Interrupteurs, déclencheurs |
| Port DIN 5 broches (Commodore) | READ/WRITE/MOTOR/GND/+5V | Interface directe avec un Pico |

### 1.2 Projet A : Le "Pouet-Pouet Magnétique" (LFO lo-fi)

**Le concept** : Le moteur DC d'une cassette, alimenté en tension variable via un Pico (PWM + filtre RC), produit un grondement dont la fréquence dépend de la vitesse de rotation. Ajoute une tête de lecture qui capte le champ magnétique du moteur, et tu as un LFO (Low Frequency Oscillator) analogique parfaitement instable.

**Matériel** :
- 1× Commodore 1530 (ou Atari 1010)
- 1× Raspberry Pi Pico
- 1× MOSFET IRLZ44N (pour piloter le moteur)
- 1× Ampli audio (LM386 ou vieux ampli de PC)
- 1× HP 8 Ω
- Résistances, condo de filtrage

**Schéma** :
```mermaid
graph LR
    Pico[RP2040] -->|PWM GP0| R1[1kΩ]
    R1 --> C1[1µF]
    C1 --> Gate[MOSFET Gate]
    Source[MOSFET Source] --> GND
    Drain[MOSFET Drain] --> Moteur[Moteur DC 1530]
    Moteur --> +12V
    Tete[Tête de lecture] --> Amp[LM386]
    Amp --> HP[Haut-parleur]
```

**Firmware Pico** :
```c
#include "pico/stdlib.h"
#include "hardware/pwm.h"

int main() {
    gpio_set_function(0, GPIO_FUNC_PWM);
    uint slice = pwm_gpio_to_slice_num(0);
    pwm_set_wrap(slice, 255);
    pwm_set_enabled(slice, true);
    
    // LFO : fait varier la vitesse du moteur en triangle
    uint16_t val = 0;
    int8_t dir = 1;
    while (1) {
        pwm_set_gpio_level(0, val);
        val += dir;
        if (val == 255 || val == 0) dir = -dir;
        sleep_ms(10);  // ~100 Hz de LFO
    }
}
```

**Résultat sonore** : Un "vroum-vroum" qui évoque un tracteur en détresse. Parfait pour accompagner un poème de Tengu.

### 1.3 Projet B : Le "Répondeur Magique d'Arale"

**Le concept** : Une cassette qui enregistre ta voix quand tu appuies sur un bouton, puis la rejoue à l'envers quand tu rappuies. Parce que les messages à l'envers, c'est plus drôle.

**Matériel** :
- 1× Datassette Commodore
- 1× Pico
- 1× Microphone électret + préampli (MAX9814)
- 1× ADC externe (MCP3008 en SPI) — le Pico n'a pas d'ADC assez rapide pour l'audio
- 1× Bouton poussoir
- Connexion au port utilisateur du 1530 (READ/WRITE/MOTOR)

**Principe** :
1. Le Pico échantillonne le micro à 8 kHz via le MCP3008
2. Il module la tête d'écriture via un ampli audio (LM386) piloté en PWM filtré
3. En lecture, le Pico active le moteur (via la ligne MOTOR du port DIN) et échantillonne la tête de lecture
4. Les données sont stockées en flash du Pico (2 Mo disponibles — soit ~4 minutes à 8 kHz 8 bits)
5. Un bouton inverse le sens de lecture

**Bonus absurde** : Ajouter un mode "voix de Gatchan" qui accélère la lecture d'un facteur 2.

### 1.4 Projet C : Le "Clavier Percussif Magnétique"

**Le concept** : Les solénoïdes de la cassette font un "CLAC" satisfaisant. Transforme-les en percussions MIDI.

**Matériel** :
- 1× Datassette démontée
- 1× Pico
- 2× MOSFET pour piloter les solénoïdes (recul et éjection)
- 1× Bouton
- Bibliothèque USB MIDI du Pico

**Firmware** :
```c
#include "pico/stdlib.h"
#include "tusb.h"

#define REC_SW  14  // Solénoïde REC
#define EJECT   15  // Solénoïde éjection

void hit(uint pin, uint duration_us) {
    gpio_put(pin, 1);
    sleep_us(duration_us);
    gpio_put(pin, 0);
}

int main() {
    tusb_init();
    gpio_init(REC_SW); gpio_set_dir(REC_SW, GPIO_OUT);
    gpio_init(EJECT); gpio_set_dir(EJECT, GPIO_OUT);
    gpio_init(2); gpio_set_dir(2, GPIO_IN); gpio_pull_up(2);
    
    while (1) {
        tud_task();
        if (!gpio_get(2)) {
            // Alterne entre "clac" grave et "clac" aigu
            static int i = 0;
            if (i++ % 2 == 0) hit(REC_SW, 15000);  // 15 ms
            else hit(EJECT, 8000);                  // 8 ms
            sleep_ms(200);  // anti-rebond
        }
    }
}
```

---

## 2. Le Floppy 3,5" 💾

*Le roi incontesté du son 8-bit involontaire. Son moteur pas à pas est un instrument de musique qui s'ignore.*

### 2.1 Anatomie express

| Élément | Rôle | Ce qu'on peut en faire |
|---|---|---|
| Moteur pas à pas (stepper) | Déplace la tête | Instrument de musique ! |
| Moteur DC (broche) | Fait tourner le disque | Toupie, ventilateur miniature |
| Tête de lecture | Lit les données | Capteur de proximité magnétique |
| LED d'activité | Indique la lecture | Stroboscope, sémaphore |
| Connecteur 34 broches | Interface | Source de signaux de contrôle |

### 2.2 Projet D : Le "Floppy Orchestra" (LE classique)

**Le concept** : Faire jouer des mélodies 8-bit avec le stepper d'un floppy. La fréquence des pas détermine la note.

**Matériel** :
- 1× Floppy 3,5" (n'importe lequel, même mort)
- 1× Pico
- 1× Driver de stepper (L293D ou A4988)
- 1× Alimentation 12V / 2A pour le moteur
- 1× Alimentation 5V pour le Pico

**Schéma** :
```mermaid
graph LR
    Pico[RP2040] -->|STEP GP0| A4988[STEP]
    Pico -->|DIR GP1| A4988[DIR]
    Pico -->|ENABLE GP2| A4988[EN]
    A4988 -->|1A, 1B, 2A, 2B| Stepper[Moteur pas à pas]
    A4988 -->|VMOT| 12V[12V 2A]
    Pico -->|3.3V| A4988[VDD]
    GND --- A4988 --- 12V --- Pico
```

**Firmware (mélodie de Mario)** :
```c
#include "pico/stdlib.h"

#define STEP 0
#define DIR 1
#define EN 2

// Fréquences des notes (Hz) → période en µs pour un demi-pas
// Le stepper fait 200 pas/tr, donc 400 demi-pas/tr
// Fréquence audio = fréquence_pas / 2

void note(uint freq_hz, uint duration_ms) {
    if (freq_hz == 0) { sleep_ms(duration_ms); return; }
    uint period_us = 500000 / freq_hz;  // demi-période
    uint steps = (freq_hz * 2 * duration_ms) / 1000;
    for (uint i = 0; i < steps; i++) {
        gpio_put(STEP, 1); sleep_us(period_us);
        gpio_put(STEP, 0); sleep_us(period_us);
    }
}

int main() {
    gpio_init(STEP); gpio_set_dir(STEP, GPIO_OUT);
    gpio_init(DIR); gpio_set_dir(DIR, GPIO_OUT);
    gpio_init(EN); gpio_set_dir(EN, GPIO_OUT);
    gpio_put(EN, 0);  // active le driver
    gpio_put(DIR, 0);
    
    // Super Mario Bros theme (extrait)
    uint melody[] = {659, 659, 0, 659, 0, 523, 659, 0, 784};
    uint durations[] = {125, 125, 125, 125, 125, 125, 125, 250, 250};
    
    while (1) {
        for (int i = 0; i < 9; i++) {
            note(melody[i], durations[i]);
        }
        sleep_ms(500);
    }
}
```

**Astuce d'Arale** : Pour avoir plusieurs notes en même temps, il faut plusieurs floppies. Une "orchestre" de 4 floppies + un Pico = un jukebox 8-bit.

### 2.3 Projet E : Le "Scanner de Surface Magnétique"

**Le concept** : La tête de lecture d'un floppy, amplifiée, devient un capteur de champ magnétique ultra-sensible. Passe-la près d'un aimant, d'un moteur qui tourne, ou d'un câble secteur, et tu entends le monde invisible.

**Matériel** :
- 1× Floppy démonté (récupère juste la tête + son chariot)
- 1× Préampli micro (MAX9814 ou simple transistor BC547)
- 1× Pico (optionnel, pour enregistrer)
- 1× HP ou casque

**Principe** : La tête de lecture est essentiellement une bobine. Les variations de champ magnétique induisent un courant minuscule. Un préampli à haut gain (×1000) le rend audible.

**Bonus** : Connecte la sortie au Pico via un ADC (MCP3008), enregistre 10 secondes de "paysage magnétique" de ta cuisine, et tu découvriras que ton frigo chante en 50 Hz.

### 2.4 Projet F : Le "Stroboscope Disco"

**Le concept** : La LED d'activité d'un floppy clignote à chaque lecture. Pilote-la en PWM via le Pico, et tu as un stroboscope synchronisé à ta musique.

**Matériel** :
- 1× Floppy
- 1× Pico
- 1× LED haute luminosité (ou récupère celle du floppy)
- 1× Transistor (2N2222)

**Firmware** : Synchronise le clignotement avec la musique du Projet D via une GPIO partagée. Résultat : un floppy qui joue ET qui clignote en rythme. Arale adorerait.

---

## 3. Le Disque Dur IDE 💽

*Un bloc de métal lourd qui fait "grgrgrgrgr" et qui sent la poussière de 1998. Parfait pour des expériences sonores et mécaniques.*

### 3.1 Anatomie express

| Élément | Rôle | Détournement |
|---|---|---|
| Moteur brushless (broche) | Fait tourner les plateaux | Toupie, ventilateur, générateur |
| Actuateur (voix coil) | Déplace les têtes | Percussion ultra-rapide, haut-parleur |
| Têtes de lecture | Capteurs magnétiques | Micro à champ proche |
| Connecteur 40 broches IDE | Interface | Source de signaux de contrôle |
| Connecteur 4 broches Molex | Alimentation 5V/12V | Alimentation |

### 3.2 Projet G : La "Boule à 8 Bits" (Disco Ball)

**Le concept** : Fais tourner le plateau d'un HDD à vitesse variable, colle des miroirs dessus, éclaire avec une LED RGB : tu as une boule à facettes cyberpunk.

**Matériel** :
- 1× HDD IDE (peu importe la capacité, plus il est gros mieux c'est)
- 1× Pico
- 1× Driver de moteur brushless (ESC de drone, ou L6234 fait maison)
- 1× LED RGB WS2812
- Miroirs adhésifs découpés

**Principe** : Les HDD modernes utilisent un moteur brushless 3 phases. L'ESC de drone (20A, ~10€) pilote ça parfaitement via un signal PWM standard.

**Firmware** :
```c
#include "pico/stdlib.h"
#include "hardware/pwm.h"

#define ESC_PWM 0
#define LED_PIN 1

int main() {
    gpio_set_function(ESC_PWM, GPIO_FUNC_PWM);
    uint slice = pwm_gpio_to_slice_num(ESC_PWM);
    pwm_set_clkdiv(slice, 64);  // ~19 kHz
    pwm_set_wrap(slice, 2499);  // 50 Hz
    pwm_set_enabled(slice, true);
    
    // "Armer" l'ESC : pulse mini 1s, puis pulse maxi 1s
    pwm_set_gpio_level(ESC_PWM, 125); sleep_ms(1000);
    pwm_set_gpio_level(ESC_PWM, 250); sleep_ms(1000);
    
    // Accélération progressive
    for (uint16_t i = 125; i < 200; i++) {
        pwm_set_gpio_level(ESC_PWM, i);
        sleep_ms(50);
    }
    
    while (1) {
        // Variation lente de vitesse
        for (uint16_t i = 150; i < 200; i++) {
            pwm_set_gpio_level(ESC_PWM, i);
            sleep_ms(30);
        }
        for (uint16_t i = 200; i > 150; i--) {
            pwm_set_gpio_level(ESC_PWM, i);
            sleep_ms(30);
        }
    }
}
```

### 3.3 Projet H : Le "Voice Coil Speaker"

**Le concept** : L'actuateur d'un HDD est essentiellement un haut-parleur à course très courte. Envoie-lui un signal audio, il reproduit le son... mais dans les ultrasons, parce qu'il ne peut bouger que de 1-2 mm. SAUF si tu le colles contre une surface résonante (une boîte en carton, une table). Là, ça devient un haut-parleur à conduction.

**Matériel** :
- 1× HDD démonté (récupère l'actuateur avec ses têtes)
- 1× Ampli audio (LM386)
- 1× Boîte en carton ou surface fine
- Scotch double face

**Principe** : L'actuateur a une impédance de ~10 Ω et supporte ~1W. Le LM386 peut le piloter directement. Colle-le sous une table, envoie de la musique : la table entière vibre et diffuse le son.

**Variante absurde** : Colle l'actuateur sous une plaque de verre, pose-la sur des bouchons de liège, et tu as un "haut-parleur transparent" qui fait très science-fiction.

### 3.4 Projet I : Le "Générateur de Bruit Blanc Mécanique"

**Le concept** : Fais tourner le plateau à vitesse constante, et frotte délicatement les têtes contre une surface rugueuse (papier de verre fin). Le bruit produit est un bruit blanc parfaitement aléatoire, parce que chaque micro-rayure est différente.

**Matériel** :
- 1× HDD IDE
- 1× ESC de drone
- 1× Petit morceau de papier de verre 600
- 1× Pico (pour contrôler la vitesse)

**Attention** : Ne respire pas les particules. Fais ça dehors ou sous hotte. Et ne le fais pas avec un HDD qui te tient à cœur.

**Usage** : Bruit d'ambiance pour dormir, ou pour faire croire à tes invités que ton appartement est un atelier de menuiserie.

---

## 4. Le Moniteur MDA/CGA 📺

*Un bloc de verre et de métal qui pèse 15 kg et qui affiche 80×25 caractères en vert phosphore. L'élégance à l'état pur.*

### 4.1 Anatomie express

| Élément | Spécificité | Piège |
|---|---|---|
| MDA | 720×350, 18.4 kHz, 50 Hz | Ne supporte QUE du texte mono |
| CGA | 640×200, 15.7 kHz, 60 Hz | 4 couleurs, et encore, mal |
| TTL RGBI | Signaux 0-5V, pas 0-0.7V comme VGA | Détruit une entrée VGA |
| Sync séparées | HSync et VSync distinctes | Pas de composite sans bidouille |

### 4.2 Projet J : Le "Cadre Photo ASCII"

**Le concept** : Un Pico génère du signal MDA et affiche en boucle des poèmes en ASCII art. Le moniteur vert phosphore donne un look "terminal de sous-marin soviétique".

**Matériel** :
- 1× Moniteur MDA (IBM 5151, ou compatible)
- 1× Pico
- Résistances pour adapter les niveaux (le MDA attend du 0-5V TTL)
- Câble DE-9 maison

**Principe** : Le MDA attend :
- R (vidéo) : TTL, 0 ou 5V
- HSync : TTL négatif
- VSync : TTL négatif
- Clock : 16.257 MHz (à diviser depuis le Pico)

Le Pico peut générer tout ça via le PIO, en utilisant un second Pico comme "clock master" ou en divisant l'horloge système (125 MHz / 7.69 ≈ 16.257 MHz... pas exact, mais le MDA tolère).

**Firmware conceptuel** :
```c
// Un seul PIO génère le pixel clock et le HSync
// Le second PIO génère le VSync
// Le CPU envoie les caractères via DMA
// La ROM de caractères 8×14 est en flash

// (Code complet trop long pour ce carnet, mais le principe est :
//  - 720 pixels par ligne
//  - 350 lignes par frame
//  - 50 frames par seconde
//  - 80 colonnes × 25 lignes de texte
//  - Chaque caractère = 8×14 pixels
// )
```

**Astuce** : Stocke 100 poèmes en flash, et le Pico les affiche en boucle. Ajoute un bouton pour changer de poème.

### 4.3 Projet K : Le "Téléscripteur Pirate"

**Le concept** : Un moniteur MDA relié à un Pico qui écoute un port série. Tout ce que tu tapes sur ton PC moderne s'affiche sur le moniteur vintage, en temps réel, avec le son "bip" du curseur.

**Matériel** :
- 1× Moniteur MDA
- 1× Pico
- 1× Module série USB (ou utilise l'USB natif du Pico)
- 1× Petit HP pour le "bip"

**Usage** : Affiche les logs de ton serveur, les tweets d'un compte spécifique, ou les messages d'un salon IRC. Ton bureau ressemble à celui d'un opérateur radio de 1962.

### 4.4 Projet L : Le "CGA Art Generator"

**Le concept** : Un Pico génère du signal CGA 4 couleurs et affiche de l'art génératif (fractales, motifs de Truchet, runes). Les 4 couleurs CGA (noir, cyan, magenta, blanc) sont limitées mais ont un charme fou.

**Matériel** :
- 1× Moniteur CGA (IBM 5153, ou compatible)
- 1× Pico
- Résistances pour les 4 signaux TTL (R, G, B, I)

**Algorithmes possibles** :
- Mandelbrot en 4 couleurs
- Motifs de Truchet aléatoires
- RuneSmith (tu connais le concept !)
- Visualisation de données (météo, bourse, peu importe)

**Bonus** : Ajoute un bouton "GLITCH" qui inverse aléatoirement 10% des pixels. Parce que l'art, c'est aussi savoir casser les choses.

---

## 5. Annexes : Le Bazar de Dr Slump 🧰

### 5.1 Alimentations recommandées

| Projet | Alimentation |
|---|---|
| Cassette (moteur) | 12V / 1A |
| Floppy (stepper) | 12V / 2A |
| HDD (brushless) | 12V / 3A |
| Moniteur MDA | 220V (ne pas toucher !) |
| Pico | 5V USB ou VSYS |

### 5.2 Checklist de sécurité d'Arale

- [ ] **Ne JAMAIS ouvrir un moniteur CRT** : le tube peut garder 20 000V pendant des semaines
- [ ] **Décharger les condensateurs** des alimentations avant de toucher
- [ ] **Ne pas alimenter un moteur directement depuis une GPIO** : utilise un MOSFET ou un driver
- [ ] **Vérifier la polarité** avant de brancher quoi que ce soit
- [ ] **Porter des lunettes de protection** quand on fait tourner un HDD à haute vitesse (les plateaux peuvent exploser)
- [ ] **Ne pas respirer les particules** de papier de verre ou de ferrite

### 5.3 Glossaire du Village Penguin

- **LFO** : Low Frequency Oscillator. Oscillation lente, pour faire "vroum-vroum".
- **PWM** : Pulse Width Modulation. Faire croire à un moteur qu'il reçoit du 6V en lui envoyant du 12V par à-coups.
- **Stepper** : Moteur pas à pas. Tourne par petits coups précis. Parfait pour la musique.
- **Brushless** : Moteur sans balais. Les HDD en ont un. Rapide, silencieux, mais compliqué à piloter.
- **TTL** : Transistor-Transistor Logic. Signaux 0V ou 5V. Les moniteurs MDA/CGA sont en TTL.
- **ESC** : Electronic Speed Controller. Pilote les moteurs brushless. Vient du monde des drones.

### 5.4 Idées pour la semaine prochaine

- **Projet M** : Transformer un modem 56k en synthétiseur (les bruits de connexion sont musicaux)
- **Projet N** : Faire jouer une imprimante matricielle (les steppers aussi)
- **Projet O** : Utiliser un scanner à plat comme table de mixage (le capteur CCD est un micro)
- **Projet P** : Transformer un routeur WiFi en radio FM (le WiFi et la FM sont proches en fréquence)

---

*La pluie continue de tomber. Arale a déjà transformé le floppy en percussion, le HDD en boule à facettes, et le moniteur MDA affiche en boucle "SENBEI EST UN NUL".*

*Senbei, dans son labo, soupire et ajuste une vis sur son nouveau robot.*

*« Au moins, elle s'amuse. »*

*Gatchan : « Nn'nn'nn ! »* (Traduction : "Et moi, je fais quoi ?")

*« Prends le modem 56k, Gatchan. Et NE LE CASSE PAS. »*

---

*Fin du carnet. Si tu as tout lu, tu as le droit de construire UN seul projet ce week-end. Choisis bien. Et n'oublie pas : si ça fume, c'est que ça marche trop.* 🤖🔧