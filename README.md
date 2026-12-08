# **Claude OS**

Un système Linux prêt à l'emploi, basé sur Ubuntu 24.04 LTS. On branche la clé, on démarre, et tout fonctionne : Internet, pavé tactile, installeur.

Télécharger Claude OS 1.2 sur le site officiel : **(https://claude-os-78em.zai-ai.site)* (1,2 Go)
## Qui a créé ce système :
C'est l'IA **Claude**. Certaines choses peuvent ne **pas** fonctionner. Nous vous conseillons de d'abord tester le système sur une machine virtuelle, ou sur un vieux PC don vous ne vous servez plus.



## Ce que contient la version 1.2

- **Internet dès le premier démarrage.** Pilotes et firmwares Wi-Fi, Ethernet et Bluetooth (Intel, Realtek, Broadcom, MediaTek, Qualcomm, Marvell). Le réseau se choisit depuis la barre des tâches.
- **Pavé tactile de portable.** Les pavés tactiles modernes (I2C-HID, multitouch) sont pris en charge. Toucher pour cliquer, glisser par tapotement et défilement naturel sont activés.
- **Démarrage silencieux.** Un C blanc sur fond orange avec une barre de chargement. Pas de lignes de texte, pas de terminal de connexion, pas de menu GRUB.
- **Session live et installeur.** On peut essayer le système depuis la clé sans toucher au disque, puis l'installer avec Calamares.
- **BIOS legacy et UEFI.** Une seule image pour les deux.

Le bureau, le navigateur, le gestionnaire de fichiers, le terminal et la logithèque sont inclus. Les logiciels supplémentaires viennent des dépôts d'Ubuntu 24.04.

## Informations

| | |
|---|---|
| Version | 1.2 |
| Base | Ubuntu 24.04 LTS |
| Noyau | 6.8.0-147 |
| Architecture | x86_64 (64 bits) |
| Taille | 1 203 666 944 octets |
| Mémoire conseillée | 2 Go minimum, 4 Go ou plus recommandés |
| Clé USB | 4 Go ou plus |

**SHA-256 :**

```
fbf5d8add36a925f5a004ce093bbf140ad7d72ba6c974b9cf47853c1b7db61ff
```

Pour vérifier le fichier téléchargé :

```bash
# Linux / macOS
sha256sum Claude-OS-1.2.iso

# Windows (PowerShell)
Get-FileHash Claude-OS-1.2.iso -Algorithm SHA256
```

## Installation

1. **Écrire l'image sur une clé USB.** **Toutes** les données de la clé seront effacées.
   - Rufus (Windows) : à la fin du choix de l'image, sélectionnez le mode **Image DD**, pas « Image ISO ».
   - balenaEtcher (Windows, macOS, Linux) : sélectionnez l'ISO et la clé, c'est tout.
   - Linux : `sudo dd if=Claude-OS-1.2.iso of=/dev/sdX bs=4M status=progress conv=fsync` (remplacez `sdX` par votre clé, vérifiez-la avec `lsblk`).
2. **Démarrer sur la clé.** Redémarrez l'ordinateur et ouvrez le menu de démarrage (souvent F12, F9, Échap ou F8 selon la marque), puis choisissez la clé.
3. **Attendre le bureau.** Le logo reste affiché pendant le chargement.
4. **Installer (facultatif).** Lancez l'installeur depuis le bureau. Si vous éteignez sans l'avoir lancé, le disque n'a pas été modifié.

## Problèmes courants

**« Welcome to GRUB! » puis l'ordinateur redémarre sur le système principal.**
La clé a été écrite en mode ISO. Recommencez avec Rufus en mode **Image DD**, ou utilisez balenaEtcher.

**L'écran reste noir ou le logo n'apparaît pas.**
Maintenez la touche **Maj** (Shift) au démarrage pour afficher le menu GRUB, puis choisissez l'entrée `nomodeset`. Une entrée en mode texte de diagnostic (sans `quiet`) affiche les messages du noyau et permet de comprendre où ça bloque.

**La touche Maj ne fait pas apparaître le menu.**
Certains BIOS ne transmettent pas cette touche depuis une clé USB. Dans ce cas, ouvrez un ticket avec le modèle de l'ordinateur et ce que vous voyez à l'écran.

**Pas de Wi-Fi.**
Vérifiez que le Wi-Fi n'est pas désactivé par une touche du portable (interrupteur ou touche Fn). Si la carte n'est pas reconnue, ouvrez un ticket avec la sortie de `lspci -nnk | grep -A3 -i network` ou `lsusb`.

## Signaler un problème

Ouvrez un ticket dans l'onglet *Issues* (ou allez sur le site officiel, lien ci dessus dans l'onglet **Commentaires**) en indiquant :

- le modèle de l'ordinateur et le type de démarrage (BIOS legacy ou UEFI) ;
- la manière dont la clé a été écrite (Rufus en mode DD, Etcher, `dd`…) ;
- ce qui s'affiche à l'écran, avec une photo si possible.

## Comment l'image est construite

Claude OS est une image « live » d'Ubuntu 24.04 (casper) avec l'installeur Calamares. Cette version 1.2 repart de l'image précédente et change :

- le noyau et ses modules complets (`linux-modules` et `linux-modules-extra` 6.8.0-147) et les paquets `linux-firmware-*` d'Ubuntu, pour le réseau et le tactile ;
- un thème de démarrage Plymouth (`claude-os`) : fond orange `#F4A261`, logo C blanc, barre de chargement ;
- une configuration de démarrage silencieuse (`quiet splash loglevel=0`), les consoles texte tty1 à tty6 désactivées, et un menu GRUB masqué ;
- une règle Xorg pour le pavé tactile (`/etc/X11/xorg.conf.d/40-claude-os-touchpad.conf`).

Le système de fichiers est compressé en squashfs (zstd), et l'image est hybride pour démarrer en BIOS et en UEFI.
