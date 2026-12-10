# Teleinfo Universal Library
This is a fork of Teleinfo Universal Library for the ESP8266 MCU  
This is a generic Teleinfo French Meter Measure Library  
- Initial Github source : <https://github.com/hallard/LibTeleinfo>
- Modified Github source : <https://github.com/Doume/LibTeleinfo>

# Fork Robokazou : Wifinfo corrigé (2026)

Firmware Wifinfo (ESP8266, téléinformation des compteurs Linky/électroniques en mode historique, envoi vers Jeedom) issu de la branche `syslog` de theGressier, corrigé et porté vers le core ESP8266 3.1.2.

## Branches

| Branche | Contenu | Core ESP8266 |
|---|---|---|
| `syslog` | version 1.0.7 de theGressier + corrections de stabilité | 2.6.3 |
| `delestage` | + relais de délestage sur GPIO12 (version 1.0.9) | 2.6.3 |
| `core3` (par défaut) | + portage vers le core 3.1.2 (version 1.1.0) | 3.1.2 |

## Corrections

- **Redémarrages en boucle quand le syslog est actif** : débordement du tampon `waitbuffer[255]` (la ligne JSON envoyée à Jeedom fait environ 300 caractères) → reset « Hardware Watchdog » toutes les ~35 s. Copie bornée, et tous les `sprintf` passés en `snprintf`.
- **Boucle infinie sur `/json`** quand aucune trame n'a encore été reçue → reset « Soft WDT ».
- **Wi-Fi** : modem-sleep désactivé (`WIFI_NONE_SLEEP`). Avant : ping jusqu'à 2 s et ~30 % de paquets perdus ; après : ~3 ms, 0 %.
- **Envoi HTTP** : délai d'attente explicite (5 s en 1.1.0), un serveur muet ne bloque plus la boucle.
- **Secrets** : mots de passe Wi-Fi/AP/OTA et clés API masqués dans `/config.json` et dans les logs. Un champ laissé à `********` dans le formulaire garde la valeur enregistrée.
- **Diagnostic** : cause du dernier redémarrage et RAM libre écrites dans le log au démarrage.
- **Mise à jour des pages web sans USB** : un fichier `Wifinfo.spiffs.bin` envoyé par la page de mise à jour est maintenant écrit dans la partition SPIFFS (avant, il était écrit comme un firmware et la mise à jour échouait toujours).
- **Interface web** : version du firmware affichée dans la barre d'onglets et le titre de la page.
- **1.1.0 uniquement** : portage core 3.1.2 (`HTTPClient::begin(WiFiClient, …)`, NeoPixelBus 2.8.4, Syslog 2.0.0 d'arcao) et trois fonctions sans `return` corrigées dans LibTeleinfo.

## Délestage (branches `delestage` et `core3`)

Le relais sur **GPIO12** s'enclenche quand la puissance apparente (`PAPP`) atteint 5000 VA et se relâche sous 1000 VA. L'état est publié dans l'étiquette `DELESTAGE` (0/1) de `/json` et envoyé à Jeedom. À ne pas installer si GPIO12 est câblé à autre chose.

## Installation

Les [releases](../../releases) contiennent `Wifinfo.ino.bin` (firmware) et `Wifinfo.spiffs.bin` (pages web), pour un ESP8266 4 Mo en découpage **4M1M** (SPIFFS 1000 Ko à 0x300000), flash mode `dio`.

- **Depuis un Wifinfo en service** : onglet *Fichiers* → *Mise à jour*, envoyer d'abord `Wifinfo.ino.bin`, puis `Wifinfo.spiffs.bin`. La configuration (EEPROM) est conservée. La mise à jour depuis une 1.0.x d'origine fonctionne pour le firmware ; les pages web ne peuvent être envoyées qu'une fois le nouveau firmware installé.
- **Par USB** : `esptool.py --baud 460800 write_flash -fm dio -fs 4MB 0x0 Wifinfo.ino.bin 0x300000 Wifinfo.spiffs.bin`

Compilation : `arduino-cli compile --fqbn esp8266:esp8266:generic:eesz=4M1M,xtal=80,baud=115200,FlashMode=dio --library . examples/Wifinfo`
Image SPIFFS : `mkspiffs -c examples/Wifinfo/data -b 8192 -p 256 -s 0xFA000 Wifinfo.spiffs.bin`

# Modifications par theGressier (version 1.0.7)
- Modification de l'envoi des données à Jeedom suite à la mise à jour du plugin Teleinfo en v4 (changement API, POST JSON)

# Modifications par Doume (version 1.0.6) branche 'syslog' :

- Permettre l'envoi des messages de debugging à un serveur rsyslog du réseau local

   les paramètres peuvent être configurés via l'interface Web, onglet 'Configuration'
   panel 'Avancée'
   
   Il suffit de laisser le paramètre 'Syslog host' vide, pour désactiver cette fonction.
   Les envois sur le réseau utilisent le protocole UDP pour alimenter le serveur
   distant
   
   Pour compiler avec l'option SYSLOG, vous devrez installer la librairie Syslog-master.zip
   qui se trouve dans le répertoire 'librairie', dans votre environnement Arduino IDE
			
# Modifications par Doume (version 1.0.5a) branche 'static' :

- Ajout de la gestion d'un contact sec, dont l'état peut être remonté vers Domoticz
     exemple : le compteur EDF est souvent près du portail, donc on peut notifier
     			l'état ouvert/fermé du portail en utilisant Wifinfo
			
# Modifications par Doume (version 1.0.5) branche 'static' :

- Add support for request /emoncms.json

        return a json list formated to interface emoncms server from a 3rd party 
        That allow to don't activate emoncms http client inside Wifinfo module
	
- Add possibility to compile a version of sketch for module not connected to EDF counter

        Activate #define SIMU into Wifinfo.h, to obtain a version which will create
         2 variables and update one of them each second, to verify package
	 
- Add a check on variable names, and force a reinit of LibTeleinfo interface if an
  alteration is detected (each restart is counted, and displayed in 'system' page )
  
- Change library LibTeleinfo.cpp, to don't use anymore malloc/free system APIs

		Variables are now stored in static table, allocated on start
		
			50 entries max, name length 16 bytes max, value length 16 bytes max
			
		To use this library version :
		
			First, backup your old version of LibTeleinfo....
			
			copy files src/LibTeleinfo.cpp and src/LibTeleinfo.h into your Arduino
			environment (generally ~/Arduino/libraries/LibTeleinfo-master/src )
			before to compile sketch

# Added features :
- Add possibility to configure HttpRequest to send parameters/values to Domoticz
- Add all possible variable as listed below : 
- Add some informations to 'System' page, like Wifi link quality, Wifi network name, and MAC address

Ces différents messages donnent les indications suivantes en fonction de l’abonnement souscrit :
- N° d’identification du compteur : ADCO (12 caractères)
- Option tarifaire (type d’abonnement) : OPTARIF (4 car.)
- Intensité souscrite : ISOUSC ( 2 car. unité = ampères)
- Index si option = base : BASE ( 9 car. unité = Wh)
- Index heures creuses si option = heures creuses : HCHC ( 9 car. unité = Wh)
- Index heures pleines si option = heures creuses : HCHP ( 9 car. unité = Wh)
- Index heures normales si option = EJP : EJP HN ( 9 car. unité = Wh)
- Index heures de pointe mobile si option = EJP : EJP HPM ( 9 car. unité = Wh)
- Index heures creuses jours bleus si option = tempo : BBR HC JB ( 9 car. unité = Wh)
- Index heures pleines jours bleus si option = tempo : BBR HP JB ( 9 car. unité = Wh)
- Index heures creuses jours blancs si option = tempo : BBR HC JW ( 9 car. unité = Wh)
- Index heures pleines jours blancs si option = tempo : BBR HP JW ( 9 car. unité = Wh)
- Index heures creuses jours rouges si option = tempo : BBR HC JR ( 9 car. unité = Wh)
- Index heures pleines jours rouges si option = tempo : BBR HP JR ( 9 car. unité = Wh)
- Préavis EJP si option = EJP : PEJP ( 2 car.) 30mn avant période EJP
- Période tarifaire en cours : PTEC ( 4 car.)
- Couleur du lendemain si option = tempo : DEMAIN
- Intensité instantanée : IINST ( 3 car. unité = ampères)
- Avertissement de dépassement de puissance souscrite : ADPS ( 3 car. unité = ampères) (message émis uniquement en cas de dépassement effectif, dans ce cas il est immédiat)
- Intensité maximale : IMAX ( 3 car. unité = ampères)
- Puissance apparente : PAPP ( 5 car. unité = Volt.ampères)
- Groupe horaire si option = heures creuses ou tempo : HHPHC (1 car.)
- Mot d’état (autocontrôle) : MOTDETAT (6 car.)


