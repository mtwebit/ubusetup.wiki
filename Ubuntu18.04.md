After a minimal install...

# Basic stuff
```sh
apt update && apt upgrade
apt install synaptic atop
apt install putty p7zip p7zip-rar lftp
apt install clamtk-gnome # virus scanner
apt install thunderbird thunderbird-gnome-support xul-ext-lightning
apt install thunderbird-locale-hu hunspell-hu # only for HU locale
apt install chromium-browser
apt install zim # Note taking app

# nextcloud or owncloud
apt install owncloud-client
add-apt-repository ppa:nextcloud-devs/client && apt update
apt install nextcloud-client-nautilus # will also install nextcloud-client
 
# driver support
apt install exfat-fuse # for some sd cards
apt install intel-gpu-tools gpointing-device-settings

# power tweaking for laptops
apt install acpi-call-dkms tp-smapi-dkms tlp-rdw thinkfan # lenovo stuff
# add-apt-repository ppa:linrunner/tlp && apt-get update
apt install tlp tlp-rdw powertop gnome-power-manager
tlp-stat

# encrypted folder support with gui
apt-add-repository ppa:gencfsm/ppa && apt update
apt install gnome-encfs-manager
# Use cryptonite on Android to decrypt encrypted files

# Networking (VPN, wifi hotspot, etc.)
apt install network-manager-openvpn network-manager-vpnc network-manager-vpnc-gnome
apt install hostapd # if you want to create a wifi access point

# Gnome shell extensions and appindicators
apt install gnome-shell-pomodoro gnome-shell-extension-suspend-button

# Office stuff

# Additional fonts
apt install ubuntu-restricted-extras
# TODO: these are not supported on 16.04 / need to download the fonts manually
# apt-add-repository ppa:pmjdebruijn/font-release && apt-get update
# apt-get install fonts-linuxlibertine-graphite

# Libreoffice upgrade if you need it
apt-add-repository ppa:libreoffice/ppa && apt update && apt upgrade
apt install libreoffice 

# Inkscape is a powerful drawing and editing tool
# apt-add-repository ppa:inkscape.dev/stable && apt update
apt install inkscape

# qpdfview can annotate PDF files.
apt install qpdfview

# Zotero research tool
add-apt-repository ppa:smathot/cogscinl && apt update
apt install zotero-standalone

# Docker
apt install docker.io
# Add the desktop user to the docker group: sudo usermod -a --groups docker <user>

#
# Multimedia
#
apt install youtube-dl # Youtube multi-format downloader and audio+video merger

#
# Software development
#
# apt-add-repository ppa:geany-dev/ppa && apt-get update
apt-get install geany geany-plugin-\*
# Version management
apt-get install rapidsvn bzr git mercurial
apt-get install diodon-plugins  # A lightweight clipboard manager
# Java stuff
apt-get install default-jre default-jdk
# GNU R, R Studio et.al
apt-add-repository ppa:opencpu/rstudio && apt-get update
apt-get install rstudio
# Newer R packages from CRAN
apt-add-repository ppa:marutter/rrutter && apt-get update
# Additional R packages
apt-add-repository ppa:marutter/c2d4u && apt-get update

#
# Sysadmin
#
apt install xca nagstamon

#
# Virtualization
#
# Virtualbox > 5.0 is required for Windows 10 guests to work
wget -q -O - http://download.virtualbox.org/virtualbox/debian/oracle_vbox_2016.asc | apt-key add -
echo "deb http://download.virtualbox.org/virtualbox/debian bionic non-free contrib" >> /etc/apt/sources.list.d/virtualbox.org.list
apt install virtualbox-5.2
usermod -a --groups vboxusers user
wget http://download.virtualbox.org/virtualbox/5.2.0/Oracle_VM_VirtualBox_Extension_Pack-5.2.0-118431.vbox-extpack
VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-5.2.0-118431.vbox-extpack 

#
# Below: not checked ... TODO
#



#
# Multimedia
#
add-apt-repository ppa:me-davidsansome/clementine && apt-get update 
apt-get install clementine ripperx radiotray easytag flac faac faad sox vorbis-tools id3v2 lame libflac++6
apt-get install mpeg3-utils mpegdemux mpeg2dec mpg321 mpg123 libmpeg2-4 libmpeg3-1
add-apt-repository ppa:stebbins/handbrake-snapshots && apt-get update   # or -releases
apt-get install winff handbrake vlc mencoder ffmpeg2theora ffmpeg 
apt-get install ubuntu-restricted-extras libavcodec-extra libavformat-extra-54 libavcodec-extra-54 liba52-dev
apt-get install libmad0 libjpeg-progs libavutil-extra-52 libswscale-extra-2
apt-get install libdvdnav4 libdvdread4  && /usr/share/doc/libdvdread4/install-css.sh
apt-get install rygel rygel-preferences # very simple UPnP mediaserver
apt-get install calibre # A must-have app for your books
add-apt-repository ppa:yorba/ppa && apt-get update # Shotwell updates
apt-get install gimp gimp-plugin-registry gimp-data-extras
apt-get install phatch nautilus-image-converter
# Tomahawk "social" music player
apt-add-repository ppa:tomahawk/ppa && apt-get update
apt-get install tomahawk
apt-get install solfege

# Games and fun
apt-get install gcompris gcompris-sound-hu gnome-chess eboard gnome-mines scratch tuxmath tuxpaint tuxpaint-config
apt-get install playonlinux steam
apt-add-repository ppa:stellarium/stellarium-releases && apt-get update
apt-get install stellarium

# ubuntu-tweak 
# Be warned, that this installs compiz components and other stuff you might not want
add-apt-repository ppa:tualatrix/ppa && apt-get update
apt-get install ubuntu-tweak

# The latest gnome apps (if you really need them)
add-apt-repository ppa:gnome3-team/gnome3 && apt-get update
apt-get upgrade

# Other stuff
apt-get install chromium-browser filezilla gnome-clocks
apt-get install gkrellm* unetbootin qbittorrent

#
# Only-if-necessary packages below
#

# Latest video drivers from Oibaf repo
apt-add-repository ppa:oibaf/graphics-drivers && sudo apt-get update && sudo apt-get dist-upgrade

# Firefox H264 bugfix
add-apt-repository ppa:mc3man/trusty-media && apt-get update
apt-get install gstreamer0.10-ffmpeg


Get rid of some unwanted apps and clean up the mess

apt-get purge evolution rhythmbox totem myspell-en-au myspell-en-za
apt-get -f install
apt-get -y autoclean
apt-get autoremove
apt-get -y clean
