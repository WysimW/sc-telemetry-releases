# SC Vecteur

Télémétrie de votre vaisseau Star Citizen dans une fenêtre à côté du jeu : carburant, boucliers, quantum,
énergie, combat, mission… et des commandes du jeu à portée de clic (une commande par clic, jamais d'automatisme).

> **Projet non officiel et indépendant.** SC Vecteur est un outil communautaire gratuit, compatible avec le
> Star Citizen SDK. Il n'est ni approuvé ni soutenu par Roberts Space Industries ou Cloud Imperium Games.

## Installer

1. Téléchargez **[SC-Vecteur-Setup.exe](https://github.com/WysimW/sc-telemetry-releases/releases/latest/download/SC-Vecteur-Setup.exe)**
   (version 1.0.7, Windows 10 ou 11, 64 bits).
2. Lancez-le. L'installeur n'est pas signé : si Windows affiche « Windows a protégé votre ordinateur », cliquez sur
   **Informations complémentaires**, puis **Exécuter quand même**.
3. Lisez la page d'information, choisissez le dossier (pas besoin de droits administrateur), terminez.
4. Dans le jeu : *Options > Comms, FOIP, VR & Head Tracking*, *Game Telemetry* sur « Oui », copiez la passphrase.
5. Au premier lancement, collez la passphrase. C'est tout.

Rien d'autre à installer : ni navigateur, ni Node.js. Les mises à jour se téléchargent seules ; l'application vous
propose de redémarrer quand une nouvelle version est prête.

## Ce que fait l'outil, et ce qu'il ne fait pas

- Il affiche ce que le jeu publie via son interface de télémétrie locale. Le jeu ne publie pas de niveau d'énergie par
  composant, de température ni d'usure : l'outil ne les invente pas.
- Les commandes (portes, feux, énergie…) ne partent que si vous cliquez, et seulement si le jeu les autorise.
- Sans le jeu, un **mode test** simule un vaisseau ; rien n'est alors envoyé au jeu.

## Vos données

- La télémétrie **reste sur votre PC** : l'outil n'écoute que l'adresse locale 127.0.0.1. Pas de compte, pas de
  statistiques d'usage, aucune donnée de jeu envoyée.
- La passphrase du jeu est chiffrée par Windows pour votre compte, dans `%APPDATA%\SC Vecteur`.
- Seule connexion à Internet : la recherche de mises à jour sur GitHub, au démarrage puis toutes les 6 heures
  (GitHub voit votre adresse IP). Désactivable : clic droit sur l'icône près de l'horloge > *Mises à jour automatiques*.
- Désinstallation : *Paramètres Windows > Applications*. Supprimez `%APPDATA%\SC Vecteur` pour effacer vos réglages.

## Support et confidentialité

Un problème, une question sur vos données : [ouvrez un ticket](https://github.com/WysimW/sc-telemetry-releases/issues).
N'y collez jamais votre passphrase.

## Licences

L'application contient les fichiers `.proto` du Star Citizen SDK 5.0.4, **non modifiés**, distribués sous la licence
du SDK (fichiers `LICENSE` et `NOTICE`, joints à chaque version et installés avec l'application). Star Citizen est une
marque de Cloud Imperium Games ; aucun logo ni visuel du jeu n'est utilisé.
