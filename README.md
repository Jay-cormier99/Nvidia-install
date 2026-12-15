# Nvidia-install
#Install Nvidia driver post format 2026-12-05
sudo pacman -S nvidia-open nvidia-utils-dinit
sudo sed -i 's/^MODULES=(\(.*\))/MODULES=(nvidia nvidia_modeset nvidia_uvm nvidia_drm \1)/' /etc/mkinitcpio.conf
sudo mkinitcpio -P


#test
pacman -Q nvidia-open nvidia-utils; nvidia-smi          # driver really installed and bound
cat /sys/module/nvidia_drm/parameters/modeset           # must print Y
for c in /sys/class/drm/card*-*; do echo "$c $(cat $c/status 2>/dev/null)"; done
cat /sys/class/drm/card*/device/boot_vga
