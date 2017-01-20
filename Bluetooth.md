<p align="center">
  <img src="https://www.shareicon.net/data/128x128/2015/07/26/75164_bluetooth_512x512.png">
  <br />
  <br />
  <b>Cette page décrit le module bluetooth de l'application de configuration.</b>
</p>

### Introduction

Le protocole bluetooth a été choisie pour la phase de prototypage de ce projet. Il permet de connecter l'application de configuration avec les bracelets _Light And Seek_ sans recourir à du matériel, du type branchement micro usb ...
Ce protocole nous permet aussi d'établir un "dialogue" avec le bracelet. Le bracelet reçoit donc des messages spécifiques venant de l'application, il interprète ensuite ses messages et exécute tel ou tel instruction en fonction du message.

Pour visualiser la documentation technique sur le module bluetooth du bracelet de configuration visiter le lien suivant : [https://github.com/pfaivre/light-and-seek-embedded/wiki/Communication](Documentation bluetooth du bracelet).

### Architecture du module

