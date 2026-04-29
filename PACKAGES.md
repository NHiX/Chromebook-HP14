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

## 6 bis. Mise en veille (suspend) sur HP Chromebook 14 x86

Sur la version x86 du HP Chromebook 14 (Haswell, Celeron 2955U / Falco), la
mise en veille S3 ne fonctionne pas d'origine sous Linux : le système se
fige, l'écran reste noir au réveil, ou la machine redémarre. Le coreboot/
Depthcharge livré par Google n'expose pas un ACPI S3 standard et le noyau
choisit par défaut le mode `s2idle` (veille moderne) qui souffre lui aussi
de wakeups parasites (clavier EC, contrôleur USB xHCI, module `cyapa`).

### Paquets nécessaires

```bash
# .deb
sudo apt install -y pm-utils systemd console-setup grub2-common

# .rpm
sudo dnf install -y systemd grub2-tools
```

### a) Forcer le mode de veille

Vérifier les modes supportés par le noyau :

```bash
cat /sys/power/mem_sleep
# sortie typique : [s2idle] deep   ou   s2idle [deep]
```

Si `deep` (S3) est disponible mais non sélectionné, il est plus stable sur
ce modèle. Forcer `deep` au boot via les paramètres du noyau dans
`/etc/default/grub` :

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash mem_sleep_default=deep intel_idle.max_cstate=1"
```

Puis :

```bash
# .deb
sudo update-grub

# .rpm
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

`intel_idle.max_cstate=1` empêche le SoC Haswell de plonger dans des
C-states profonds dont le réveil est cassé sur ce firmware.

### b) Décharger les modules problématiques avant la veille

Les modules `cyapa` (trackpad), `ehci_pci` et parfois `iwlwifi` empêchent
un réveil propre. Créer `/etc/systemd/system/chromebook-suspend.service` :

```ini
[Unit]
Description=Workaround suspend HP Chromebook 14 x86
Before=sleep.target
StopWhenUnneeded=yes

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/sbin/modprobe -r cyapa
ExecStart=/usr/bin/sh -c 'echo 0 > /sys/module/iwlwifi/parameters/power_save || true'
ExecStop=/usr/sbin/modprobe cyapa

[Install]
WantedBy=sleep.target
```

Activer :

```bash
sudo systemctl enable chromebook-suspend.service
```

### c) Désactiver les wakeups parasites de l'EC

L'Embedded Controller (clavier/lid) génère des interruptions qui réveillent
immédiatement la machine. Lister les sources :

```bash
cat /proc/acpi/wakeup
```

Les sources notées `enabled` à éviter sont typiquement `LID0`, `EHC1`,
`XHC1`, `GLAN`. Les désactiver dynamiquement :

```bash
for src in EHC1 XHC1 GLAN; do
    grep -q "^$src.*enabled" /proc/acpi/wakeup && \
        echo "$src" | sudo tee /proc/acpi/wakeup
done
```

Pour rendre cela persistant, créer
`/etc/systemd/system/chromebook-wakeups.service` :

```ini
[Unit]
Description=Disable spurious wakeups on HP Chromebook 14
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/bin/sh -c 'for s in EHC1 XHC1 GLAN; do grep -q "^$s.*enabled" /proc/acpi/wakeup && echo $s > /proc/acpi/wakeup; done'

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now chromebook-wakeups.service
```

> Garder `LID0` activé : c'est lui qui réveille la machine à l'ouverture
> du capot.

### d) Comportement à la fermeture du capot

Configurer `systemd-logind` dans `/etc/systemd/logind.conf` :

```ini
HandleLidSwitch=suspend
HandleLidSwitchExternalPower=suspend
HandleLidSwitchDocked=ignore
IdleAction=suspend
IdleActionSec=15min
```

Recharger :

```bash
sudo systemctl restart systemd-logind
```

### e) Bind i3 pour la mise en veille manuelle

Ajouter dans le `config` i3 :

```text
bindsym $mod+Shift+s exec systemctl suspend
```

### f) Diagnostic en cas d'échec de réveil

```bash
journalctl -b -1 -k | grep -iE 'suspend|resume|pm:'
sudo dmesg | grep -iE 'PM:|ACPI|wakeup'
sudo cat /sys/kernel/debug/wakeup_sources | sort -k6 -n -r | head
```

Si le noyau journalise `ACPI: Waking up from system sleep state S3` mais
que l'écran reste noir, ajouter `i915.enable_psr=0` aux paramètres GRUB
de l'étape (a) — la fonction « Panel Self Refresh » du GPU Haswell
intégré est bogguée sur le panneau du HP14.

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
| Veille (S3/S2idle) | `pm-utils systemd grub2-common` + GRUB tweaks   | `systemd grub2-tools` + GRUB tweaks          |
| Bluetooth          | `bluez blueman`                                 | `bluez blueman`                              |
| Diagnostic         | `inxi lshw lm-sensors`                          | `inxi lshw lm_sensors`                       |
