bootWin:
  * aufräumen Manuell
  * Datenträger bereinigen
  * scandisk mit Sectorprüfung
  * reboot Win
  * reboot Win
bootLiveLubuntu
  * check Network
  * gparted : shrink Win to FullHDD - 19GB
  * install Lubuntu
    - Parted_manual : sda2=18GB ext4 ; sda3=1GB swap
    - incl. Updates
    - incl 3.Party
    - User: administrator
    - System: Station-[1..20]
    - Pass: l********n
boot Lubuntu
  * Software aktualisierungen
  * synaptic -> neu laden -> alle updates installieren
  * synaptic install:
    - openvpn
    - libreoffice
      > myspell-de
    - virtualbox
      >
    - openvpn
    - mc
    - openssh-server
    - openssk-client


  * #cd /etc/openvpn
  * #scp -p 60022 root@*.*.*.*:/etc/easy-rsa/keys/ca.crt .
  * #scp -P 60022 root@*.*.*.*:/etc/easy-rsa/keys/Station-[0..20].* .
  * #cp /usr/share/doc/openvpn/examples/sample-config-files/client.conf Station-[0..20].conf
  * #vi /etc/openvpn/Station-[0..20].conf
    + tap
    - tun
    + tcp
    - udp
    > key /etc/openvpn/Station-[0..20].key
    > cert /etc/openvpn/Station-[0..20].crt
  * #vi /etc/default/openvpn
    > Autostart="All"
  * /etc/init.d/openvpn restart; tail -f /var/log/syslog