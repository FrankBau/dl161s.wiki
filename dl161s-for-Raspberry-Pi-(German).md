Raspian Jessie image installiert (Nov. 2016 "with Pixel release 1.1"
einmalig über HDMI Monitor und USB Maus+Tastatur: 
Preferences > Raspi Configuration > Interfaces > SSH enable
(Bei der Gelegenheit evtl. dort gleich deutsche Tastatur... einstellen)

Evtl. ist noch der Raspi Jessie Bug "rsyslogd flutet Log Datei mit 
sinnlosen Meldungen" present, dann fixen:
https://www.raspberrypi.org/forums/viewtopic.php?f=91&t=122601

IP Adresse des Raspi ermitteln:
in shell aufrufen:

	$ ifconfig

unter eth0 steht die IPv4 Adresse, z.b.: inet addr:192.168.2.107

Musste den ssh Zugang erst reparieren:

	$ sudo rm /etc/ssh/ssh_host_* && sudo dpkg-reconfigure openssh-server

Zugang über Netzwerkkabel mit ssh (Linux PC) oder PuTTY (Windows PC):
LinuxPC$ ssh pi@192.168.2.107

Ab jetzt alles in dieser shell auf dem Raspi. 
Der Prompt ($) wird nicht mit eingegeben:

System aktualisieren
--------------------

	$ sudo apt-get update
	$ sudo apt-get upgrade


Sound Level Datalogger Auslesesoftware bauen und installieren
-------------------------------------------------------------

	$ sudo apt-get install git
	$ sudo apt-get install libusb-dev
	$ git clone https://github.com/FrankBau/dl161s.git
	$ cd dl161s/dl161s/src/
	$ gcc -o dl161s dl161s.c -lusb
	$ sudo mv dl161s /usr/local/bin

Test 1 (Sound level data logger nicht angeschlossen):
-----------------------------------------------------

	$ sudo dl161s

Nach rund 5 Sekunden beeendet sich das Programm wieder.

check log:
----------

	$ tail /var/log/syslog 

Es erscheint eine Ausgabe, das die Hardware nicht gefunden wurde:

	Dec 23 15:19:08 raspberrypi dl161s: started
	Dec 23 15:19:12 raspberrypi dl161s: device 10c4:ea61 not found
	Dec 23 15:19:12 raspberrypi dl161s: open_vid_pid failed, exit

Automatisches Laden eines falschen Treibers für den Datenlogger abschalten:
---------------------------------------------------------------------------
siehe https://github.com/FrankBau/dl161s/wiki/FAQ

	$ echo "blacklist cp210x" | sudo tee /etc/modprobe.d/blacklist_cp210x.conf


Test 2 (Sound level data logger angeschlossen):
-----------------------------------------------

Verzeichnis für Logging Daten erstellen:
----------------------------------------

	$ sudo mkdir -p /var/www/html/logs/

und Logger Programm neu erneut starten und in den Hintergrund schicken (&):

	$ sudo dl161s &

Das Programm sollte jetzt dauerhaft laufen, 
erzeugt aber keine sichtbare (stdout) Ausgabe.

Im Systemlog nachschauen, dass das Program gestartet ist:

	$ tail /var/log/syslog
	Dec 23 15:26:11 raspberrypi dl161s: started
	Dec 23 15:26:12 raspberrypi kernel: [   78.290095] usb 1-1.3: reset full-speed USB device number 4 using dwc_otg
	Dec 23 15:26:17 raspberrypi dl161s: send_calibration(0)
	Dec 23 15:26:17 raspberrypi dl161s: send_calibration returns: 0
	Dec 23 15:26:17 raspberrypi dl161s: found stored calibration value: 0*0.1 dB
	
Nach nach ein paar Minuten sollten auch Logdaten zu sehen sein.
Der Dateiname richtet sich nach dem aktuellen Datum:

	$ ls -l /var/www/html/logs/
	total 4
	-rw-r--r-- 1 root root 4096 Dec 23 15:28 2016-12-23.csv

	$ more /var/www/html/logs/2016-12-23.csv
	...
	2016-12-23 15:26:47;       35.7

Test2 beenden (Aufzeichnungsprogramm abbrechen):
------------------------------------------------

	$ sudo killall dl161s


Webserver installieren und einrichten
------------------------------------

	$ sudo apt-get install lighttpd
	$ sudo apt-get install php5-common php5-cgi php5


	sudo nano /etc/lighttpd/lighttpd.conf

Am Ende die folgenden Zeilen anfügen und Änderungen speichern:

	dir-listing.activate = "enable"
	dir-listing.hide-dotfiles = "enable"
	dir-listing.encoding = "utf-8"

Webserver neu starten.

	$ sudo /etc/init.d/lighttpd restart

Auf PC im Webbrowser jetzt die IP Adresse des Raspi eingeben.
Zum Beispiel: http://192.168.2.107
Es erscheint eine Platzhalter Seite. 
Hängt man hinten /logs an (http://192.168.2.107/logs/),
erscheint ein Verzeichnislisting mit den Messadaten,
die heruntergeladen werden kann.

Web GUI einrichten
------------------

	$ sudo cp /home/pi/dl161s/dl161s/wwwpages/* /var/www/html/
	$ sudo lighty-enable-mod fastcgi-php
	$ sudo lighty-enable-mod fastcgi
	$ sudo /etc/init.d/lighttpd restart

Geht man jetzt auf die Webseite, erscheint das 
zoombare Diagramm der Messwerte. Webseite fertig!

ab hier wieder auf dem Raspi:

Service einrichten (Vorbereitung eines automatischen Programmstarts):
---------------------------------------------------------------------

Falls das Messprogramm noch läuft, 
muss es jetzt abgebrochen werden:

	$ sudo killall dl161s

Neue Servide Datei anlegen:
(vgl. auch https://github.com/FrankBau/dl161s/wiki):

	$ sudo vi /etc/systemd/system/dl161s.service

Inhalt einfügen, speichern und beenden:

	[Unit]
	Description=dl161s sound level recorder

	[Service]
	Type=simple
	User=root
	ExecStart=/usr/local/bin/dl161s
	Restart=always
	RestartSec=5
	StartLimitBurst=5
	StartLimitInterval=1m
	StartLimitAction=reboot

Systemd neu laden um die Änderungen wirksam zu machen:

	$ sudo systemctl daemon-reload

Ab jetzt kann das Programm per Service Befehl gestartet und beendet werden:

	$ sudo systemctl start dl161s.service
	...
	$ sudo systemctl stop dl161s.service

ob der Service läuft, zeigt das folgende Kommando an:

	$ sudo systemctl status dl161s.service


Automatischer Programmstart
---------------------------

Service automatisch starten, wenn der Datenlogger eingesteckt ist 
und automatisch beenden, wenn der Datenlogger entfernt wird:

Neue udev rule Datei editieren:

Die folgenden Zeilen einfügen, speichern, beeenden:

	ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="10c4", ATTR{idProduct}=="ea61", RUN+="/bin/systemctl start dl161s.service"
	ACTION=="remove", SUBSYSTEM=="usb", ATTR{idVendor}=="10c4", ATTR{idProduct}=="ea61", RUN+="/bin/systemctl stop dl161s.service"

Udev rules Regelwerk aktualisiseren:

	$ sudo udevadm control --reload-rules

Insbesondere startet die Aufzeichnung automatisch beim Start des Raspbian
und wird beim (ordentlichen) Beenden von Raspbian auch wieder gestoppt.

Ggf. kontrollieren, dass das Programm läuft:

	$ sudo systemctl status dl161s.service
	● dl161s.service - dl161s sound level recorder
	   Loaded: loaded (/etc/systemd/system/dl161s.service; static)
	   Active: active (running) since Fri 2016-12-23 16:06:14 UTC; 37min ago
	 Main PID: 350 (dl161s)
	   CGroup: /system.slice/dl161s.service
	           └─350 /usr/local/bin/dl161s
	
	Dec 23 16:06:14 raspberrypi systemd[1]: Starting dl161s sound level recorder...
	Dec 23 16:06:14 raspberrypi systemd[1]: Started dl161s sound level recorder.
	Dec 23 16:06:15 raspberrypi dl161s[350]: started
	Dec 23 16:06:20 raspberrypi dl161s[350]: send_calibration(0)
	Dec 23 16:06:20 raspberrypi dl161s[350]: send_calibration returns: 0
	Dec 23 16:06:20 raspberrypi dl161s[350]: found stored calibration value: 0*0.1 dB

Die laufende Aufzeichnung kann auch durch Auffrischen der Webseite (F5) 
beobachtet werden. Um die SD Karte zu schonen, erfogt die Aufzeichnung
der Daten in 4096 großen Blöcken. Daher fehlen die neuesten Messungen
(wenige Minuten) evtl. noch bei der Darstellung. 

Jeden Tag um Mitternacht wird die Aufzeichnung in einer neuen Datei fortgesetzt.

Watchdog aktivieren
-------------------

Datei öffnen:

	$ sudo vi /etc/systemd/system.conf

zwei Zeilen din dieser Datei wie folgt anpassen:

	RuntimeWatchdogSec=10s
	ShutdownWatchdogSec=10min

Datei speichern und beenden, systemd neu starten:

	$ sudo systemctl daemon-reload

Systemd muss jetzt den Hardware Watchdog regelmäig beruhigen, ansonsten rebootet der Raspi.
Systemd kontrolliert auch ständig, ob dl161s noch läuft (wenn es laufen soll) und
startet das Progtramm ggf. neu.

Kontrollieren, ob `logrotate` aktiv ist, damit mehrere Generationen von logs aufghoben werden:

	$  ls -l /var/log/syslog*

und ggf. anpassen:

	$ sudo vi /etc/logrotate.d/rsyslog
