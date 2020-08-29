Welcome to the whatsapp-crazy-eights-with-python wiki!

Qu'est-ce donc ?
Un petit test afin de jouer au 8 américain (en plus simple) entre 4 personnes sur whatsapp avec un ordinateur connecté à un téléphone android comme croupier. Chaque joueur est dans les contacts whatsapp du téléphone connecté à l'ordinateur, il ne s'agit pas d'un groupe, chaque personne reçoit ses cartes individuellement.

L'idée était de découvrir un peu python et ses modules. Pour cela, j'utilise l'outil scrcpy (https://github.com/Genymobile/scrcpy) afin de cloner le téléphone sur l'écran du pc et la librairie pynput/autopy pour déplacer la souris, cliquer et écrire dans whatsapp. 
Afin de reconnaitre les écrans du téléphone, j'utilise opencv pour reconnaitre des icônes ou des images type et tesseract pour reconnaitre la lettre qui identifie la carte à jouer.

Le projet se compose de 2 fichiers python, c8-engine.py qui est le moteur du jeu lui-même et find.py pour gérer les contrôles sur le téléphone. J'utilise également les images du boardgamePack_v2 afin de représenter les cartes. 

Évidemment ce serait plus simple avec une api whatsapp mais le but était de tester simplement différents modules de python sur la reconnaissance d'images, de caractères et le contrôle clavier/souris.

screenshot et video à suivre...