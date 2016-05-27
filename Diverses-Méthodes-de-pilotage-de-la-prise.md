
J'ai regroupé ici toutes les avancées faites par chacun sur le "forum" :
http://www.dealabs.com/bons-plans/prise-wifi-/85521?page=36

Il faut remplacer l'IP 192.168.0.25 par votre IP.
Le login/Mot de pase par défaut est admin/admin

Intégration à Domoticz
=======================
https://matdomotique.wordpress.com/2016/05/06/domoticz-et-les-prises-wifi-maginon/

Acces aux pages web hebergées par la prise
===========================================
http://admin:admin@192.168.0.25/rd.asp

puis Administration > System Command

Liste des commandes :
---------------------
GpioForCrond 1 : Allumer

GpioForCrond 0 : Eteindre

GetInfo I : Intensite courante

GetInfo V : Tension courante en milli-Volts

GetInfo W : Consommation courante en centi-Watts

GetInfo E : Conso depuis le dernier reset, en mWatts/h

uptime : Durée depuis le demarrage du plug


Utilisation avec wget
======================
Eteindre : 
wget -O - -q --post-data="command=GpioForCrond%200&SystemCommandSubmit=Apply" http://admin:admin@192.168.0.25/goform/SystemCommand

Allumer : 
wget -O - -q --post-data="command=GpioForCrond%201&SystemCommandSubmit=Apply" http://admin:admin@192.168.0.25/goform/SystemCommand

Lire le résultat de la commande :
wget -O - -q http://admin:admin@192.168.0.25/adm/system_command.asp

Utilisation via un formulaire web
==================================
Voir le fichier Command.html

Utilisation telnet
===================
telnet 192.168.0.25
login admin
pwd admin

Allumer : GpioForCrond 1
Eteindre : GpioForCrond 0

Autre méthode, utilisant "gpio" :
Allumer : gpio l 1 4000 1 0 0 4000
Eteindre : gpio l 1 0 4000 1 0 4000

Pour information, "gpio" comporte sa propre aide :<br/>
gpio<br/>
Usage: <br/>
gpio w - writing test (output)<br/>
gpio r - reading test (input)<br/>
gpio i ([gpio]) - interrupt test for gpio number<br/>
gpio l [gpio] [on] [off] [blinks] [rests] [times]<br/>
- set led on [gpio](0~24) on/off interval, no. of blinking/resting cycles, times of blinking<br/>

Cette fonction a été déduite sur base d'un post en anglais concernant le module NEATO : http://www.robotreviews.com/chat/viewtopic.php?f=20&t=17844&start=40 

Toutes les commandes Telnet ci-dessus peuvent être passée dans Administration/System Command...

Accés direct par URL
========================
Pour GetInfo
-------------
http://admin:admin@192.168.0.25/goform/SystemCommand?command=GetInfo+V

Pour Allumer
-------------
http://admin:admin@192.168.0.25/goform/SystemCommand?command=GpioForCrond+1

Pour Eteindre
--------------
http://admin:admin@192.168.0.25/goform/SystemCommand?command=GpioForCrond+0