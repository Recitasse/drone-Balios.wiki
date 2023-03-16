# Mode d'emploi

## Description
### Hardwares
Pour les relevés bathymétrique nous avons opté pour un sonar AJ-SR04M.
Pour relever la position nous avons opté pour un GPS NEO-6M.
Pour communiquer nous avons opté pour un module radio HC-12 d'une porté de 1800m.
Pour le contrôleur nous avons opté pour une manette X-box.
Pour les microcontrôleurs nous avons opté pour 2 cartes Arduino Uno.
Pour mesurer les états du drone nous avons opté pour un GY-521.

Nous n'avons par encore pu établir quels capteurs nous allions choisir pour assurer le pilotage automatique (pour la détection d'obstacle).

### La station de pilotage
Le logiciel du drone est basé sur du shell Linux, PHP, Python et SQL pour le backend et HTML, CSS et Javascript pour le frontend. Nous avons choisie ces langages par familiarité.

**La page d'accueil :**
L'installateur permet _d'installer_ les dépendances nécessaires au fonctionnement du drône, ceux-ci sont énumérés dans le terminal lors de l'installation. Les privilèges de l'utilisateur **www-data** (soit l'utilisateur Apache) se veront mis à jour pour le bon fonctionnement du script, cependant l'accès général à python3 n'est pas gage de sécurité (le 16/03/2023).

`echo "www-data ALL=(ALL) NOPASSWD: /home/${user}/Desktop/Balios/joystick/lecture_event.py" | sudo -S tee -a /etc/sudoers`
`echo www-data ALL=(ALL) NOPASSWD: /usr/bin/screen, ${current_directory}/Initialisation_arduino/bin/arduino-cli" | sudo -S tee -a /etc/sudoers`
`echo "www-data ALL=(ALL) NOPASSWD: /usr/bin/python3" | sudo tee -a /etc/sudoers`

![Terminal lancement](https://user-images.githubusercontent.com/126823957/225601427-027e37da-4243-46a3-8544-281592a7c153.png)

Comme le logiciel à besoin de vérifier certains inputs (du contrôleur notamment), les droits administrateurs sont recquis.

La page d'accueil du site :
![Screenshot from 2023-03-16 12-29-34](https://user-images.githubusercontent.com/126823957/225603835-432ce344-ca16-4236-979c-fec58424ecd6.png)

L'utilisateur sur la page principale peut lire les informations, les tutoriels d'utilisation (non disponnibles pour le moment). Le liseré noir permet à l'utilisateur de connaitre la session en cours d'utilisation.

### Création d'une session
![Screenshot from 2023-03-16 19-05-26](https://user-images.githubusercontent.com/126823957/225712240-d416ee29-a3b3-4b0c-b84c-9f4085fb525f.png)

Les noms des évènements sont mis par défaut (mais visible dans l'onglet _aide-arduino et aide-joystick_. L'utilisateur saisie les informations nécessaires, et peut démarrer la session.
Une fois démarrée, la session permet l'ajout de donner dans la base de donnée créée lors de l'ouverture de la session. On y stocke les valeurs du sonar, gps et ainsi que les métadonnées de la session.
_Le mot de passe root est demandé pour outrepasser certains problème de droit de debugs, mais sera supprimé dans le futur par mesure de sécurité_.

### Chargement d'une session
![Screenshot from 2023-03-16 19-11-59](https://user-images.githubusercontent.com/126823957/225713813-c02edc0a-c8cc-4fee-ad85-125fe8be2ac3.png)

On peut accéder aux métadonnées lors du chargement de la session. Cette action permet de charger les mesures effectuées lors de cette session pour pouvoir les exporter par la suite.

## Initialisation du drone
Dans cette partie on initialise les différents éléments du drone.

![Screenshot from 2023-03-16 19-18-33](https://user-images.githubusercontent.com/126823957/225716051-b0d8bbad-7c09-4f33-bd97-bc30d0bbc9d9.png)

Quand tous les carrés sont verts ou jaunes, on peut démarrer et piloter le drone. On initialise pièce par pièce si l'on veut changer de manette, module etc... (sera utiliser pour le debugage plus tard).