### 🔪 1. Le Couteau Suisse : Alternatives au Bus Pirate

Le Bus Pirate 5 est *déjà* basé sur un RP2040 (et une version RP2350 est en route), mais si tu veux le construire toi-même ou utiliser des alternatives ultra-légères :

- **[Bus Pirate 5 (Open Source)](https://github.com/DangerousPrototypes/Bus_Pirate_5)** : Le projet officiel. Tu peux acheter le kit ou t'en inspirer pour ton propre design. Firmware open source, écran couleur, alimentations programmables.
- **[MapleLink](https://github.com/colinoflynn/maplelink)** : Créé par Colin O'Flynn (le pape du glitching). Un outil d'interface Serial/SPI/eMMC qui ne nécessite **aucun logiciel hôte**. Tu le branches, il apparaît comme un lecteur USB, tu glisses un fichier de configuration, et il exécute le protocole. Parfait pour le terrain.
- **[Pico Pirate](https://github.com/alesnomura/pico-pirate)** (ou forks similaires) : Des implémentations minimalistes du protocole Bus Pirate en MicroPython ou C, transformant un Pico nu en sonde multi-protocoles.

### 🗡️ 2. Le Scalpel : Sondes de Debug ARM / RISC-V

Oublie les ST-Link chinois bridés. Le RP2040/2350 excelle dans le débogage bas niveau.

- **[Picoprobe](https://github.com/raspberrypi/picoprobe)** : La référence officielle. Transforme ton Pico en sonde CMSIS-DAP (SWD/JTAG) + pont UART. Fiable, rapide, et reconnue nativement par OpenOCD et GDB. *Indispensable.*
- **[Black Magic Probe (BMP) sur RP2040](https://github.com/blackmagic-debug/blackmagic)** : Depuis la v1.9+, le firmware BMP supporte nativement le RP2040/RP2350. **Avantage majeur** : le serveur GDB est *dans* la sonde. Pas besoin d'OpenOCD. Tu fais juste `target extended-remote /dev/ttyACM0` dans GDB et tu as la main.
- **[MioLink](https://github.com/Misaka0x2730/MioLink)** : Un portage optimisé de Black Magic Probe spécifiquement conçu pour le RP2040, avec une gestion avancée des alimentations cibles et des niveaux logiques.
- **[Swindle](https://github.com/mean00/swindle)** : Une réécriture moderne en Rust d'un dérivé de Black Magic Probe pour RP2040. Plus sûr, plus rapide, et architecture modulaire.

### 👁️ 3. L'Œil Électronique : Analyseurs Logiques

Le RP2040 peut échantillonner à des vitesses folles grâce à ses blocs PIO (Programmable I/O), qui fonctionnent indépendamment du CPU.

- **[μLA (Micro Logic Analyzer)](https://github.com/dotcypress/ula)** : Firmware ultra-léger compatible SUMP/OLS (donc fonctionnel avec **PulseView / sigrok**). 16 canaux, jusqu'à 100-200 MHz d'échantillonnage selon la configuration. Se flashe en 5 minutes.
- **[gusmanb/logicanalyzer](https://github.com/gusmanb/logicanalyzer)** : Le monstre. 24 canaux, 100 Msps, buffer important. Supporte officiellement le RP2040-Zero et le Pico standard. Interface web intégrée pour visualiser les captures sans logiciel tiers, + export compatible sigrok.
- **[sigrok-pico](https://github.com/pico-coder/sigrok-pico)** : Un driver qui fait parler le Pico directement avec le protocole natif de sigrok via USB CDC, pour une intégration parfaite dans PulseView.

### 🔨 4. Le Marteau-Pilon : Dumpers & Programmeurs SPI

Pour lire/écrire des BIOS, des firmware de routeurs ou des EEPROM sans passer par des outils propriétaires.

- **[pico-serprog](https://codeberg.org/Riku_V/pico-serprog)** : Implémente le protocole `serprog` de `flashrom`. Résultat ? Tu peux utiliser la commande `flashrom -p serprog:dev=/dev/ttyACM0` pour dumper ou flasher des puces SPI NOR/NAND. Lit un BIOS de 8 Mo en ~17 secondes.
- **[pico-flash-programmer](https://github.com/donlon/pico-flash-programmer)** : Un programmeur et débogueur SPI multi-canaux contrôlé via une interface web locale (le Pico héberge un mini serveur web). Idéal pour le reverse de puces inconnues.
- **[pico-spi-utilities](https://github.com/2bn-dev/pico-spi-utilities)** : Plus simple, en ligne de commande via UART/USB. Permet de lire, écrire ou effacer des puces SPI avec des scripts Python côté hôte.

### 🚗 5. Le Système Nerveux : Outils CAN Bus

Le RP2040 n'a pas de contrôleur CAN matériel, mais ses PIO sont si puissants qu'ils peuvent implémenter un CAN logiciel (bitbanging) très fiable. Le RP2350, avec ses PIO supplémentaires, pousse cela encore plus loin.

- **[can2040](https://github.com/KevinOConnor/can2040)** : Développé par l'auteur de Klipper. Implémentation logicielle du CAN bus pour RP2040/RP2350. Se compile en pont USB-CAN (compatible `slcan` et SocketCAN sous Linux). Fonctionne avec un simple transceiver SN65HVD230 ou TJA1050.
- **[PiCCANTE](https://github.com/...)** *(Recherche active sur les forks récents)* : Exploite la puissance du RP2350 pour gérer **jusqu'à 3 bus CAN simultanés**, chacun avec son propre interface USB-CDC SLCAN. L'outil ultime pour le reverse de véhicules modernes ou d'automates industriels.
- **[CANPico](https://www.canpico.com/)** : Une carte dédiée (mais le firmware est open) qui permet d'exécuter du code Python sur le RP2040 pour répondre en temps réel (microsecondes) au trafic CAN. Parfait pour l'injection de trames ou le fuzzing.

### 🧬 6. Le Format "Pico-Geek" (RP2350 USB Stick) : L'Atout Stealth

Tu as mentionné le format "clé USB". C'est là que le RP2350 brille de mille feux par rapport au RP2040 classique :
1. **Furtivité** : Ressemble à une clé USB générique. Aucun boîtier volumineux.
2. **Double Cœur Hétérogène** : Le RP2350 possède un cœur ARM Cortex-M33 **et** un cœur RISC-V Hazard3. Tu peux dédier le cœur RISC-V à la capture haute vitesse (ex: analyseur logique ou glitching) tandis que le cœur ARM gère la communication USB et la logique de haut niveau.
3. **Sécurité** : Le RP2350 intègre un démarrage sécurisé (Secure Boot) et un chiffrement matériel. Tu peux signer ton firmware de hacking pour qu'aucun tiers ne puisse le lire ou le modifier si tu perds la clé.
4. **Projets dédiés** : Cherche les forks de **[Pico Keys](https://github.com/pico-keys/pico-keys)** (qui transforme le Pico en clé de sécurité FIDO2, YubiKey, et outil OpenPGP) ou **[Pico Ducky](https://github.com/whid-injector/WHID)** pour l'injection HID, adaptés au format stick RP2350.

### 💀 7. Le Laboratoire de Failles (Fault Injection)

- **[ChipShouter / Glitching DIY avec Pico](https://github.com/newaetech)** : Bien que le ChipShouter soit un produit commercial, la communauté utilise le RP2040 comme **déclencheur (trigger) de précision** pour des montages de glitching maison. Sa capacité à générer des impulsions de quelques nanosecondes via les PIO en fait un contrôleur de glitch parfait.
- **[RP2350 Hacking Challenge](https://github.com/raspberrypi/rp2350_hacking_challenge)** : Raspberry Pi a officiellement lancé un bug bounty pour attaquer le secure boot du RP2350. Les write-ups des gagnants (disponibles sur GitHub et dans les papiers de recherche comme *"Tales from the RP2350 Hacking Challenge"*) sont une mine d'or pour apprendre le side-channel et le glitching sur silicium moderne.

---

### 🛠️ La Checklist d'Assemblage "Bare Metal"

Pour construire ces outils, tu auras besoin de :
1. **Un Pico ou Pico-Geek (RP2350)** de préférence avec des broches soudées (ou un modèle "castellated" pour l'intégrer dans tes propres PCB).
2. **Un fer à souder à panne fine** et du flux (Amtech ou équivalent).
3. **Des transceivers externes** : SN65HVD230 (pour CAN), MAX3232 (pour RS-232), et des adaptateurs de niveau logique (TXB0108 ou BSS138 discrets) pour le 1,8 V.
4. **Un multimètre** et, si possible, un petit oscilloscope USB (comme un DSO138 ou un scope à base de Pico lui-même).

