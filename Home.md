Welcome to the whatsapp-crazy-eights-with-python wiki!

Qu'est-ce donc ?
Un petit test afin de jouer au 8 américain (en plus simple) entre 4 personnes sur whatsapp avec un ordinateur connecté à un téléphone Android comme croupier. Chaque joueur est dans les contacts whatsapp du téléphone connecté à l'ordinateur, il ne s'agit pas d'un groupe, chaque personne reçoit ses cartes individuellement et est invité à jouer quand c'est son tour.

L'idée était de découvrir un peu python, ses modules et différents outils. Pour cela, j'utilise l'outil scrcpy (https://github.com/Genymobile/scrcpy) afin de cloner le téléphone sur l'écran du pc et la librairie pynput/autopy pour déplacer la souris, cliquer et écrire dans whatsapp. J'utilise mtpdrive (https://www.mtpdrive.com/)pour mapper le téléphone qui servira de croupier et accéder au répertoire des images de whatsapp.

Afin de reconnaitre les écrans du téléphone, j'utilise dans python opencv (cv2) pour détecter des icônes ou des images type et tesseract pour reconnaitre la lettre qui identifie la carte à jouer.

Le projet se compose de 2 fichiers python, c8-engine.py qui est le moteur du jeu lui-même et find.py pour gérer les contrôles sur le téléphone. J'utilise également les images du boardgamePack_v2 afin de représenter les cartes. 

Évidemment ce serait plus simple avec une api whatsapp mais le but était de tester simplement différents modules de python sur la reconnaissance d'images, de caractères et le contrôle clavier/souris.

screenshot et video à suivre...