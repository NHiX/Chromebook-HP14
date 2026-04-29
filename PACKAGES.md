# Installation des paquets recommandés — HP Chromebook 14

Ce document liste les paquets `.deb` et `.rpm` recommandés pour optimiser la
compatibilité matérielle et logicielle d'un HP Chromebook 14 sous Linux
(typiquement Debian/Ubuntu d'un côté, Fedora/RHEL/openSUSE de l'autre), avec
l'environnement i3 décrit dans le `config` du dépôt.

## 1. Préparation du système

### Debian / Ubuntu (`.deb`)

```bash
sudo apt update
sudo apt full-upgrade
sudo apt install -y software-properties-common apt-transport-https ca-certificates curl gnupg lsb-release
```

### Fedora / RHEL / openSUSE (`.rpm`)

Fedora :

```bash
sudo dnf upgrade --refresh
sudo dnf install -y dnf-plugins-core
sudo dnf install -y https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
sudo dnf install -y https://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
```

openSUSE :

```bash
sudo zypper refresh
sudo zypper update
```

## 2. Pilotes et firmware matériel

Le HP Chromebook 14 (modèles Haswell Celeron 2955U / Tegra K1 / Bay Trail
selon les révisions) nécessite les firmwares Intel/Realtek et le support du
trackpad Cypress APA.

### `.deb`

```bash
sudo apt install -y \
    firmware-linux firmware-linux-nonfree \
    firmware-misc-nonfree \
    firmware-realtek firmware-iwlwifi \
    intel-microcode \
    libinput-tools xserver-xorg-input-libinput \
    xinput
```

### `.rpm`

```bash
sudo dnf install -y \
    linux-firmware iwlwifi-dvm-firmware iwlwifi-mvm-firmware \
    microcode_ctl \
    libinput libinput-utils \
    xorg-x11-drv-libinput \
    xinput
```

## 3. Trackpad Cypress APA (cyapa)

Le trackpad du Chromebook 14 utilise le pilote `cyapa`. L'activation du
« tap-to-click » est déjà gérée par la commande dans `config:33` :

```bash
xinput --set-prop "Cypress APA Trackpad (cyapa)" "libinput Tapping Enabled" 1
```

Pour rendre la configuration persistante au niveau du serveur X, créer
`/etc/X11/xorg.conf.d/40-touchpad.conf` :

```ini
Section "InputClass"
    Identifier "Cypress APA Touchpad"
    MatchIsTouchpad "on"
    MatchProduct "Cypress APA Trackpad"
    Driver "libinput"
    Option "Tapping" "on"
    Option "NaturalScrolling" "true"
    Option "DisableWhileTyping" "true"
EndSection
```

## 4. Environnement i3 et utilitaires associés

### `.deb`

```bash
sudo apt install -y \
    i3 i3status i3lock dmenu \
    compton picom \
    feh \
    rofi \
    gnome-terminal \
    network-manager network-manager-gnome \
    pulseaudio pavucontrol pulseaudio-utils \
    brightnessctl \
    redshift \
    fonts-dejavu fonts-noto fonts-font-awesome
```

### `.rpm`

```bash
sudo dnf install -y \
    i3 i3status i3lock dmenu \
    picom \
    feh \
    rofi \
    gnome-terminal \
    NetworkManager NetworkManager-tui network-manager-applet \
    pulseaudio pavucontrol pulseaudio-utils \
    brightnessctl \
    redshift \
    dejavu-fonts-all google-noto-fonts-common fontawesome-fonts
```

> Le `config` à la ligne 34 charge `compton`. Sur les distributions récentes,
> `compton` n'est plus maintenu : le remplacer par `picom` en éditant la ligne
> `exec --no-startup-id compton` en `exec --no-startup-id picom`.

## 5. Audio (Intel HDA / chtmax98090)

Sur certaines révisions ARM/x86 du Chromebook 14, le codec audio (Realtek
ALC283 ou MAX98090) requiert un paramétrage UCM spécifique.

### `.deb`

```bash
sudo apt install -y alsa-utils alsa-ucm-conf alsa-tools
```

### `.rpm`

```bash
sudo dnf install -y alsa-utils alsa-ucm alsa-tools
```

Si la sortie haut-parleurs reste muette après installation, vérifier les
contrôles ALSA :

```bash
alsamixer
amixer -c 0 sset 'Speaker' unmute
amixer -c 0 sset 'Left Speaker Mixer Left DAC1' on
amixer -c 0 sset 'Right Speaker Mixer Right DAC1' on
```

## 6. Gestion d'énergie et batterie

### `.deb`

```bash
sudo apt install -y tlp tlp-rdw acpi acpid powertop
sudo systemctl enable --now tlp
```

### `.rpm`

```bash
sudo dnf install -y tlp tlp-rdw acpi acpid powertop
sudo systemctl enable --now tlp
```

`tlp` allonge sensiblement l'autonomie sur la batterie d'origine, souvent
fatiguée sur ces machines.

## 7. Touches multimédia et raccourcis Chromebook

Le clavier du Chromebook expose des touches `XF86` (luminosité, volume,
recherche). Ajouter dans le `config` i3 :

```text
bindsym XF86MonBrightnessUp   exec brightnessctl set +10%
bindsym XF86MonBrightnessDown exec brightnessctl set 10%-
bindsym XF86AudioRaiseVolume  exec pactl set-sink-volume @DEFAULT_SINK@ +5%
bindsym XF86AudioLowerVolume  exec pactl set-sink-volume @DEFAULT_SINK@ -5%
bindsym XF86AudioMute         exec pactl set-sink-mute   @DEFAULT_SINK@ toggle
```

Paquets requis : `brightnessctl`, `pulseaudio-utils` (`.deb`) /
`pulseaudio-utils` (`.rpm`), déjà installés à l'étape 4.

## 8. Bluetooth et Wi‑Fi

### `.deb`

```bash
sudo apt install -y bluez bluez-tools blueman rfkill wpasupplicant wireless-tools
sudo systemctl enable --now bluetooth
```

### `.rpm`

```bash
sudo dnf install -y bluez bluez-tools blueman rfkill wpa_supplicant wireless-tools
sudo systemctl enable --now bluetooth
```

## 9. Outils de diagnostic (optionnels mais utiles)

```bash
# .deb
sudo apt install -y inxi lshw lm-sensors htop iotop pciutils usbutils

# .rpm
sudo dnf install -y inxi lshw lm_sensors htop iotop pciutils usbutils
```

Lancer ensuite :

```bash
sudo sensors-detect --auto
inxi -Fxz
```

## 10. Vérification finale

```bash
# Vérifier la détection du trackpad
xinput list | grep -i cypress

# Vérifier le firmware Wi‑Fi chargé
dmesg | grep -iE 'iwlwifi|rtl|brcm'

# Vérifier les codecs audio
aplay -l
```

Si `xinput list` ne retourne rien, redémarrer puis relancer la commande
`xinput` du `config` i3 (ligne 33) ; si l'erreur persiste, vérifier que
le module noyau `cyapa` est bien chargé :

```bash
lsmod | grep cyapa
sudo modprobe cyapa
```

## Récapitulatif rapide

| Domaine            | `.deb`                                          | `.rpm`                                       |
| ------------------ | ----------------------------------------------- | -------------------------------------------- |
| Firmware           | `firmware-linux-nonfree`, `firmware-iwlwifi`    | `linux-firmware`, `iwlwifi-*-firmware`       |
| Trackpad           | `xserver-xorg-input-libinput`, `xinput`         | `xorg-x11-drv-libinput`, `xinput`            |
| i3                 | `i3 i3status i3lock dmenu picom`                | `i3 i3status i3lock dmenu picom`             |
| Audio              | `alsa-utils alsa-ucm-conf`                      | `alsa-utils alsa-ucm`                        |
| Énergie            | `tlp tlp-rdw powertop`                          | `tlp tlp-rdw powertop`                       |
| Bluetooth          | `bluez blueman`                                 | `bluez blueman`                              |
| Diagnostic         | `inxi lshw lm-sensors`                          | `inxi lshw lm_sensors`                       |
