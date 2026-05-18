# Home trainer

## Introduction

### Vers l'infini et l'au delà 
<p align="center">
<img width="40%" alt="IMG_20260403_140231" src="https://github.com/user-attachments/assets/638bf712-aed0-4844-ae4c-c0268705779e" />
<img width="40%" alt="IMG_20260403_145020" src="https://github.com/user-attachments/assets/204380cc-3f7d-477e-87b7-87a2177e1620" />
</p>

Dans ce wiki, nous allons explorer la mise en œuvre d'un système de home trainer. Ce projet combine plusieurs composants électroniques pour créer une solution complète avec un gestion d'accès avec feedback visuel et sonore, un jeu qui donne un objectif pour l'utilisateur, des capteurs de santé et d'autres équipements.

Le système fonctionne de la manière suivante : lorsqu'un utilisateur présente sa carte RFID au lecteur, celui-ci identifie automatiquement la carte. Si la carte est reconnue et enregistrée dans le système, une LED verte s'allume pour confirmer l'accès autorisé, accompagnée d'un signal sonore du buzzer. Dans le cas contraire, une LED rouge s'illumine pour signaler un accès refusé, et le buzzer reste silencieux. Une fois la connexion initialisé, l'utilisateur peut monter sur le vélo et commencer à pédaler afin d'utiliser le système et de jouer.

Nous avons également intégré un capteur de fréquence cardiaque qui permet de monitorer l'état physique de l'utilisateur en temps réel. Toutes ces informations sont centralisées et visualisées via une interface web développée avec Node-RED ainsi que sur l'interface du jeu directement, offrant ainsi le choix pour suivre ces informations, soir sur un tableau de bord interactif et facile à utiliser, soit sur l'interface du jeu.
La vitesse, elle, est calculée par le home-trainer et transmise via l'application associée : BeFree

### Le home-trainer
<p align="center">
<img width="40%" alt="IMG_20260402_104454" src="https://github.com/user-attachments/assets/14d05064-d4a8-4038-8f31-70020bb645d8" />
</p>

## Powerpoint de présentation

[https://canva.link/hldbonxsc4ukmqm](https://canva.link/hldbonxsc4ukmqm)

## Vidéo de présentation du système

1. Vidéo d'utilisation classique 
[https://youtube.com/shorts/Q20kaS90UBo?feature=share](https://youtube.com/shorts/Q20kaS90UBo?feature=share)

2. Vidéo avec tentative de connexion
[https://www.youtube.com/shorts/6PXw_ldNhm0](https://www.youtube.com/shorts/6PXw_ldNhm0)
## Installation du système : procédure 

Il vous faut : 
* Un home trainer 
* Un vélo 
* Deux PC (NODE-RED + BEFREE vs JEU)
* Deux Arduinos (RFID vs SPO2)
* Un Raspberry PI

Une fois que tout est paramétré : 
1. Lancez le Raspberry PI qui héberge l'application NODE-RED.
2. Branchez le home-trainer, et connectez vous-y en bluetooth via l'application BEFREE sur un PC. 
3. Sur ce même PC, connectez vous au Dashboard 2.0 afin d'avoir l'interface de connexion NODE-RED
4. Sur le second PC, affichez le jeu vidéal et branchez l'arduino avec le capteur RFID.
5. Mettez le second Arduino sur le vélo (celui avec le SPO2) et branchez-le sur une prise secteur. 

* Si tout fonctionne, et que les connexions entre les différentes applications se font, une led verte sur l'arduino RFID devrait s'allumer.

Une fois la mise en place faite, vous pouvez scanner n'importe quelle carte ou puce RFID, vous inscrire sur l'application et commencer à pédaler.


## Contenu des composants génériques

Dans ce TP, nous avons utilisé une RaspberryPI et plusieurs arduinos ainsi qu'un Home Trainer. Afin de rendre ce projet plus interactif et intéressant, nous avant utilisé des brocker MQTT privé que nous avons hébergé directement sur notre Raspberry. Notre objectif : faire en sorte que toute notre installation soit le plus autonome possible. C'est pourquoi, installer Node-RED et MQTT sur la RaspberryPI était incontournable. A l'aide de Node-RED et de MQTT nous avons pu créer un dashboard qui nous permet de mieux visualiser les résultats obtenus de ces capteurs.



## Aperçu: 

Grâce à l'application Node-RED, il est possible de contrôler les sorties des LED et de recevoir les lectures des capteurs cardiaques en communiquant avec un broker MQTT. Sur ce broker, nous pouvons retrouver plusieurs topics.

### Topics utilisés

Le projet utilise **3 topics** distincts pour organiser la communication. Chaque topic a un rôle spécifique dans l'architecture du système :

| Topic | Description | Type | Format des données | Fréquence d'envoi |
|-------|-------------|------|-------------------|-------------------|
| `homeTrainerCastres/Groupe1-C/RFID` | Transmet l'UID complet de la carte RFID scannée pour identification de l'utilisateur | Publisher | JSON : `{"uid": "04856715369885"}` | À chaque scan |
| `homeTrainerCastres/Groupe1-C/TONE` | Commande le déclenchement du buzzer avec différentes tonalités possibles (succès, erreur) | Subscriber | JSON : `{"LOW"}` | Sur événement |
| `homeTrainerCastres/Group1-B/Heartbeat` | Envoie la fréquence cardiaque mesurée en temps réel pour le monitoring de l'utilisateur | Publisher | JSON : `{"bpm": 75, "timestamp": 1234567890}` | Toutes les 2 secondes |
| `CamLucieJoshua/direction` | Transmet l'UID complet de la carte RFID scannée pour identification de l'utilisateur | Publisher | JSON : `{"uid": "04856715369885"}` | Toutes les 200ms |

Ci-dessous, nous pouvons retrouver un schéma nous montrant le montage descriptif de ce projet :

<p align="center">
<img width="40%" alt="montageDescriptif" src="https://github.com/user-attachments/assets/860ec737-28bd-4ae9-9d09-2822d85f20eb" />
</p>

L’application Node-RED est abonnée à différents topic MQTT. Ainsi, il reçoit des relevés de la vitesse, de l'angle et des capteurs santé qui sont affichés sur un tableau, une jauge et l'application de jeu.

## Prérequis

Afin de réaliser ce projet, il est nécessaire d'installer node-RED, mqqt broker ... Pour cela vous pouvez retrouver ci-dessous les liens affin de procéder a leurs installations.

* Vous devriez connaître le Raspberry Pi – [lisez Commencer avec le Raspberry Pi](https://randomnerdtutorials.com/getting-started-with-raspberry-pi/).
* Vous devriez avoir le système d’exploitation Raspbian installé dans votre Raspberry Pi – [lisez Installer Raspbian Lite, Activer et se connecter avec SSH](https://randomnerdtutorials.com/installing-raspbian-lite-enabling-and-connecting-with-ssh/).
* Vous devez [installer Node-RED sur votre Pi](https://randomnerdtutorials.com/getting-started-with-node-red-on-raspberry-pi/) et le [tableau de bord Node-RED](https://randomnerdtutorials.com/getting-started-with-node-red-dashboard/).
* [Apprenez ce qu’est MQTT et comment il fonctionne](https://randomnerdtutorials.com/what-is-mqtt-and-how-it-works/).

Si vous aimez la domotique et souhaitez en savoir plus sur Node-RED, Raspberry Pi et Arduino, nous vous recommandons d’essayer le cours : [Construire un système d’automatisation domestique avec Node-RED, ESP8266 et Arduino](https://randomnerdtutorials.com/build-a-home-automation-system-for-100/).

## Composants nécessaires :

### Liste des composants basique:

* Bouton x 1
* Résistances x 3
* Leds x 5
* Breadboard x 2
* Fils de démarrage
* Carte arduino Uno x 2
* Raspberry Pi


<p align="center">
<img width="40%" alt="IMG_20260402_114436" src="https://github.com/user-attachments/assets/9ea25303-c635-4b4d-81f3-7c812f207b73" />
</p>

<p align="center">
<img width="40%" alt="IMG_20260402_110654" src="https://github.com/user-attachments/assets/0a07e6de-7681-428b-be32-7c1658b2328f" />
</p>


Nous avons fait le choix d'ajouter des leds pour un suivi des informations de connexion plus simples, pédagogique et parlant.

## Présentation du capteur de SPO2-BPM (Gravity Heart rate and Oximeter Sensor V1.0.0 DFROBOT)

Ce capteur nous fournit une donnée sur la SPO2, c'est-à-dire la saturation du sang en oxygène ainsi que le rythme cardiaque.
Le composant sans les branchements est le suivant :

<p align="center">
  <img width="40%" src="https://www.podconsultsbutik.dk/cache/3/4/5/0/6/6/6/gravity-max30102-ppg-heart-rate-and-oximeter-sensor-i2cuart-fit-500x500x75.webp" alt="Image centrée">
</p>

### Schéma

Les branchements nécessaires entre le composant et l'Arduino sont les suivants : 
<p align="center">
  <img width="40%" src="https://dfimg.dfrobot.com/enshop/image/data/SEN0518/Connection-Diagram-w-Arduino_0x0.png.webp" alt="Image centrée">
</p>

Les correspondances sont les suivantes :

| Pin du module | Pin arduino |
| ------------- | ----------- |
| D/T | SDA
| C/R | SCL
| GRD | GND
| VCC | 5V

<p align="center">
  <img width="40%" src="https://github.com/user-attachments/assets/7c37ff15-ebe7-4b77-8540-8479379d56d1" alt="Image centrée">
</p>

[La documentation du capteur présenté ci-dessus](https://www.dfrobot.com/product-2529.html)

## Présentation du capteur Joy-it RFID-RC522 (et du buzzer Keyes 8002):

Le capteur Joy-it RFID-RC522 permet la lecture des cartes et badges RFID à 13.56 MHz. Il transmet les UID (identifiant de la carte) à l'Arduino. Par la suite, node red vérifie le fichier user.json de la raspberry PI afin de pouvoir accéder au jeu. Si l'utilisateur est inscrit et que personne ne joue, la led verte s'allume et le joueur peut lancer la partie. Si l'utilisateur n'est pas inscrit, le node red demande une création de compte afin de pouvoir jouer. Si un joueur est déjà entrain de jouer, l'accès est refusé à l'utilisateur, la led rouge s'allume.
Le buzzer permet lui de faire du bruit et de jouer de la musique. Il est utilisé dans le projet pour envoyer des signaux sonores en fonction des différentes intéraction entre une personne et le système

### Schéma

Les branchements nécessaires entre le composant et l'Arduino sont les suivants : 

<p align="center">
<img width="40%" alt="image" src="https://github.com/user-attachments/assets/e33a1af7-31ed-44de-94ce-f88e233918a4" />
</p>


| Pin du module | Pin arduino |
| ------------- | ----------- |
| VCC           | 3.3v |
|RST | Pin D9
|GND | GND
|MISO | Pin D12
|MOSI | Pin D11
|SCK | Pin D13
|NSS | Pin D10 |
|IRQ | - |

[La documentation du capteur présenté ci-dessus](https://joy-it.net/en/products/sbc-rfid-rc522)

## Module MPU6050

Le MPU6050 est un capteur de mouvement que l'on retrouve fréquemment dans les projets Arduino. Il embarque à la fois un accéléromètre et un gyroscope, chacun sur 3 axes, ce qui lui permet de mesurer aussi bien les déplacements linéaires que les rotations dans l'espace. L'accéléromètre détecte les forces appliquées sur le capteur (comme la gravité), tandis que le gyroscope mesure la vitesse de rotation autour de chaque axe. Il dispose également d'un capteur de température intégré. Dans notre cas, nous avons utilisé ce capteur pour détecter les changements d'orientation du guidon de notre home trainer et les retranscrire dans le jeu.

Pour le brancher à un Arduino Uno, seulement 4 fils sont nécessaires car le module communique via le protocole I2C, un protocole série qui permet de faire dialoguer plusieurs composants avec seulement deux fils de données. On connecte le VCC au 5V de l'Arduino, le GND au GND, la broche SCL à la broche A5 et la broche SDA à la broche A4. Côté logiciel, il suffit d'installer la bibliothèque `Adafruit MPU6050` depuis le gestionnaire de bibliothèques de l'IDE Arduino.

| MPU6050 | Arduino Uno |
|---------|-------------|
| VCC     | 5V          |
| GND     | GND         |
| SCL     | A5          |
| SDA     | A4          |


## MQTT

### Abonnement aux sujets MQTT

Tout d'abord, nous créons un sujet :

````html
const char *mqtt_heartbeat = "homeTrainerCastres/Group1-B/Heartbeat";
````

Grâce à la commande suivante, nous pouvons nous abonner à un sujet. C'est essentiel afin de communiquer avec node-red.

````html
mqtt_client.subscribe(mqtt_heartbeat);
````
### Publication des messages MQTT

Grâce à la ligne suivante, le message est envoyé a node-red qui permets à son tour d'envoyer un signal.

````html

    mqtt_client.publish(mqtt_heartbeat, message.c_str());

````

En effet, grâce aux lignes suivantes, nous pouvons récupérer un signal envoyé sur un sujet.

````html
    MAX30102.getHeartbeatSPO2();
    String message;
    Serial.print("heart rate is : ");
    Serial.print(MAX30102._sHeartbeatSPO2.Heartbeat);
    Serial.println("Times/min");
    message = String(MAX30102._sHeartbeatSPO2.Heartbeat);
````

## Node-Red et ses fonctionnalités

### Les diverses transformations et filtres du signal

Dans node-red, nous récupérons les données du capteur RFID, du capteur de vitesse (via BeFree), capteur d'angle (gyroscope) et du capteur SPO2-BPM. 
Grâce à ces données, nous pouvons faire différentes actions.
* Le capteur RFID permet l'inscription et la connexion pour le suivi des scores du jeu. Une série d'instruction dans node-red est nécessaire pour enregistrer la liste des users associés à leurs numéros RFID.
* Le gyroscope permet d'obtenir l'angle du guidon, et de se diriger dans le jeu.
* La vitesse étant déjà traitée par BeFree, il n'est pas nécessaire d'appliquer des filtres supplémentaires. Bien que nous restions sur un rythme relativement lent, une vitesse trop élevée rend le jeu injouable.

Afin de pouvoir exploiter les données et les comparer, nous avons fait le choix de "lisser" les résultats du capteur BPM. Pour cela, nous avons fait une moyenne des 5 dernières valeurs transmises que nous stockons dans un tableau. Au fur et à mesure du temps, la moyenne se met à jour en remplaçant la dernière valeur de la moyenne par la nouvelle valeur reçue. Le tableau se met alors à jour et la nouvelle moyenne est calculée. Cette moyenne est faite dans le node-RED que pour le capteur de pouls. La fonction dans node-RED est la suivante :

<details>
<summary>Afficher le code</summary>

<pre style="max-height:200px; overflow:auto;">
<code>
console.log("ICI " + msg.payload);

let arrayValues = flow.get("arrayValues");

let value = msg.payload;

arrayValues.push(value);

console.log(arrayValues);

let arrLength = arrayValues.length; // 20
let stop = arrLength - 5; // 15

console.log("Longueur du tableau : " + arrLength);
console.log("Longueur du tableau - 5 : " + stop);

let average = 0;

if(arrLength >= 5)
{
    let sum = 0;
    for (let i = arrLength - 1; i > stop; i--)
    {
        console.log(i);
        console.log(arrayValues[i]);
        sum += arrayValues[i];
    }

    average = sum/5;

    console.log(average);

    // Envoie au chart
    msg.payload = average;

    return msg;
}

flow.set("arrayValues", arrayValues);
</code>
</pre>

</details>

De plus, pour le capteur SPO2-BPM, nous avons fait le choix de filtrer les valeurs reçues. Quand les valeurs sont entre 50 et 1, nous ne les prenons pas. Quand la valeur est -1, cela signifie que le capteur ne capte rien, nous renvoyons donc 0.

````html
if(msg.payload >= 50)
{
    return msg;
}
if (msg.payload == -1){
    msg.payload = 0;
    return msg;
}

````

Il a été mis en place un bouton dans le circuit électrique qui permet d'envoyer un signal à node-RED. Ce dernier sert à envoyer la réinitialisation du guidon.

<p align="center">
  <img width="40%" src="https://github.com/user-attachments/assets/9050591f-8d37-41e0-b225-d9c0d05c62d9" alt="Image centrée">
</p>

### Import de notre node-RED

Avant de créer le flow, nous avons installé dans notre Raspberry Pi :

* [Node-RED](https://randomnerdtutorials.com/getting-started-with-node-red-on-raspberry-pi/)
* [Tableau de bord Node-RED](https://randomnerdtutorials.com/getting-started-with-node-red-dashboard/)
* [Courtier Mosquitto](https://randomnerdtutorials.com/how-to-install-mosquitto-broker-on-raspberry-pi/)

Ensuite, nous avons importé le flux Node-RED fourni. 
<details>
<summary>Afficher le code</summary>

<pre style="max-height:200px; overflow:auto;">
<code>
[
    {
        "id": "d51ecc2370523e59",
        "type": "tab",
        "label": "Flux 1",
        "disabled": false,
        "info": "",
        "env": []
    },
    {
        "id": "5ae5768770346ac3",
        "type": "websocket-listener",
        "path": "ws://localhost:1880/ws/Groupe1B/speed",
        "wholemsg": "false"
    },
    {
        "id": "f2af95560122a322",
        "type": "mqtt-broker",
        "name": "",
        "broker": "broker.emqx.io",
        "port": 1883,
        "clientid": "",
        "autoConnect": true,
        "usetls": false,
        "protocolVersion": 4,
        "keepalive": 60,
        "cleansession": true,
        "autoUnsubscribe": true,
        "birthTopic": "",
        "birthQos": "0",
        "birthRetain": "false",
        "birthPayload": "",
        "birthMsg": {},
        "closeTopic": "",
        "closeQos": "0",
        "closeRetain": "false",
        "closePayload": "",
        "closeMsg": {},
        "willTopic": "",
        "willQos": "0",
        "willRetain": "false",
        "willPayload": "",
        "willMsg": {},
        "userProps": "",
        "sessionExpiry": ""
    },
    {
        "id": "232c71a577fae8cb",
        "type": "mqtt-broker",
        "name": "",
        "broker": "broker.emqx.io",
        "port": 1883,
        "clientid": "",
        "autoConnect": true,
        "usetls": false,
        "protocolVersion": 4,
        "keepalive": 60,
        "cleansession": true,
        "autoUnsubscribe": true,
        "birthTopic": "",
        "birthQos": "0",
        "birthRetain": "false",
        "birthPayload": "",
        "birthMsg": {},
        "closeTopic": "",
        "closeQos": "0",
        "closeRetain": "false",
        "closePayload": "",
        "closeMsg": {},
        "willTopic": "",
        "willQos": "0",
        "willRetain": "false",
        "willPayload": "",
        "willMsg": {},
        "userProps": "",
        "sessionExpiry": ""
    },
    {
        "id": "9e7d9e2741b11cc6",
        "type": "ui-base",
        "name": "My Dashboard",
        "path": "/dashboard",
        "appIcon": "",
        "includeClientData": true,
        "acceptsClientConfig": [
            "ui-notification",
            "ui-control"
        ],
        "showPathInSidebar": false,
        "headerContent": "page",
        "navigationStyle": "default",
        "titleBarStyle": "default",
        "showReconnectNotification": true,
        "notificationDisplayTime": 1,
        "showDisconnectNotification": true,
        "allowInstall": false
    },
    {
        "id": "b362705b8bd710ed",
        "type": "mqtt-broker",
        "name": "",
        "broker": "broker.emqx.io",
        "port": 1883,
        "clientid": "",
        "autoConnect": true,
        "usetls": false,
        "protocolVersion": 4,
        "keepalive": 60,
        "cleansession": true,
        "autoUnsubscribe": true,
        "birthTopic": "",
        "birthQos": "0",
        "birthRetain": "false",
        "birthPayload": "",
        "birthMsg": {},
        "closeTopic": "",
        "closeQos": "0",
        "closeRetain": "false",
        "closePayload": "",
        "closeMsg": {},
        "willTopic": "",
        "willQos": "0",
        "willRetain": "false",
        "willPayload": "",
        "willMsg": {},
        "userProps": "",
        "sessionExpiry": ""
    },
    {
        "id": "c960733c992c4482",
        "type": "ui-theme",
        "name": "Default Theme",
        "colors": {
            "surface": "#ffffff",
            "primary": "#0094CE",
            "bgPage": "#eeeeee",
            "groupBg": "#ffffff",
            "groupOutline": "#cccccc"
        },
        "sizes": {
            "density": "default",
            "pagePadding": "12px",
            "groupGap": "12px",
            "groupBorderRadius": "4px",
            "widgetGap": "12px"
        }
    },
    {
        "id": "a85bda95901a45b7",
        "type": "ui-page",
        "name": "Accueil",
        "ui": "9e7d9e2741b11cc6",
        "path": "/page1",
        "icon": "home",
        "layout": "grid",
        "theme": "c960733c992c4482",
        "breakpoints": [
            {
                "name": "Default",
                "px": "0",
                "cols": "3"
            },
            {
                "name": "Tablet",
                "px": "576",
                "cols": "6"
            },
            {
                "name": "Small Desktop",
                "px": "768",
                "cols": "9"
            },
            {
                "name": "Desktop",
                "px": "1024",
                "cols": "12"
            }
        ],
        "order": 1,
        "className": "",
        "visible": true,
        "disabled": false
    },
    {
        "id": "ba5a6555e087eb69",
        "type": "ui-group",
        "name": "Inscription",
        "page": "a85bda95901a45b7",
        "width": "4",
        "height": 1,
        "order": 1,
        "showTitle": false,
        "className": "",
        "visible": "true",
        "disabled": "false",
        "groupType": "default"
    },
    {
        "id": "58617f5ac1d5e3bd",
        "type": "ui-group",
        "name": "Hide",
        "page": "a85bda95901a45b7",
        "width": 6,
        "height": 1,
        "order": 5,
        "showTitle": true,
        "className": "",
        "visible": false,
        "disabled": "false",
        "groupType": "default"
    },
    {
        "id": "226042c13261c1d2",
        "type": "ui-group",
        "name": "Bienvenue",
        "page": "a85bda95901a45b7",
        "width": "4",
        "height": 1,
        "order": 2,
        "showTitle": false,
        "className": "",
        "visible": "true",
        "disabled": "false",
        "groupType": "default"
    },
    {
        "id": "e80c56817f43dc76",
        "type": "ui-group",
        "name": "En attente",
        "page": "a85bda95901a45b7",
        "width": "12",
        "height": 1,
        "order": 3,
        "showTitle": false,
        "className": "",
        "visible": "true",
        "disabled": "false",
        "groupType": "default"
    },
    {
        "id": "04d530d9eda5f4cf",
        "type": "ui-group",
        "name": "Deconnexion",
        "page": "a85bda95901a45b7",
        "width": "5",
        "height": 1,
        "order": 4,
        "showTitle": false,
        "className": "",
        "visible": "true",
        "disabled": "false",
        "groupType": "default"
    },
    {
        "id": "94c5eb5cd1696a21",
        "type": "mqtt-broker",
        "name": "",
        "broker": "192.168.0.214",
        "port": 1883,
        "clientid": "",
        "autoConnect": true,
        "usetls": false,
        "protocolVersion": 4,
        "keepalive": 60,
        "cleansession": true,
        "autoUnsubscribe": true,
        "birthTopic": "",
        "birthQos": "0",
        "birthRetain": "false",
        "birthPayload": "",
        "birthMsg": {},
        "closeTopic": "",
        "closeQos": "0",
        "closeRetain": "false",
        "closePayload": "",
        "closeMsg": {},
        "willTopic": "",
        "willQos": "0",
        "willRetain": "false",
        "willPayload": "",
        "willMsg": {},
        "userProps": "",
        "sessionExpiry": ""
    },
    {
        "id": "79cabc64c31b3eb6",
        "type": "ui-text-input",
        "z": "d51ecc2370523e59",
        "group": "ba5a6555e087eb69",
        "name": "",
        "label": "Entrer votre nom",
        "order": 2,
        "width": "6",
        "height": "1",
        "topic": "nom",
        "topicType": "msg",
        "mode": "text",
        "tooltip": "",
        "delay": 300,
        "passthru": true,
        "sendOnDelay": false,
        "sendOnBlur": true,
        "sendOnEnter": true,
        "className": "",
        "clearable": false,
        "sendOnClear": false,
        "icon": "",
        "iconPosition": "left",
        "iconInnerPosition": "inside",
        "x": 890,
        "y": 200,
        "wires": [
            [
                "d8990c35d72945e6"
            ]
        ]
    },
    {
        "id": "6e6114723844ee03",
        "type": "ui-text-input",
        "z": "d51ecc2370523e59",
        "group": "ba5a6555e087eb69",
        "name": "",
        "label": "Entrer votre prénom",
        "order": 3,
        "width": "6",
        "height": "1",
        "topic": "prenom",
        "topicType": "msg",
        "mode": "text",
        "tooltip": "",
        "delay": 300,
        "passthru": true,
        "sendOnDelay": false,
        "sendOnBlur": true,
        "sendOnEnter": true,
        "className": "",
        "clearable": false,
        "sendOnClear": false,
        "icon": "",
        "iconPosition": "left",
        "iconInnerPosition": "inside",
        "x": 900,
        "y": 280,
        "wires": [
            [
                "cfa0b361bc0e03b8"
            ]
        ]
    },
    {
        "id": "38ea355388584311",
        "type": "file in",
        "z": "d51ecc2370523e59",
        "name": "LectureListeUtilisateur",
        "filename": "user.json",
        "filenameType": "str",
        "format": "utf8",
        "chunk": false,
        "sendError": false,
        "encoding": "utf8",
        "allProps": false,
        "x": 1200,
        "y": 420,
        "wires": [
            [
                "c268f5274e72a143"
            ]
        ]
    },
    {
        "id": "a64029c407677cf6",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "setUIDGénéralVariable",
        "func": "var uid;\n\nif(msg.payload && msg.payload.uid){\n    uid = msg.payload.uid;\n} else if(msg.uid) {\n    uid = msg.uid;\n} else {\n    node.error(\"Aucun UID trouvé dans le message!\");\n    return null;\n}\n\nvar actualUser = flow.get('uid');\nif (!actualUser || actualUser == uid){\n    flow.set('uid', uid);    \n    msg.autoriseConnexion = true\n} else {\n    msg.autoriseConnexion = false\n}\n\nnode.warn(actualUser + \" \" + msg.autoriseConnexion);\n\n//node.warn(\"UID sauvegardé : \" + uid); // Pour debug\n\nreturn msg;\n",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 740,
        "y": 460,
        "wires": [
            [
                "1f3d4c33cefc5f45"
            ]
        ]
    },
    {
        "id": "6b05fd9490f8151c",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "setTempPayload",
        "func": "const UIDMessage = {\n    \"uid\": \"04858212657680\"\n};\n\nreturn UIDMessage",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 310,
        "y": 340,
        "wires": [
            [
                "a64029c407677cf6",
                "de4f37222af648a7",
                "79dd1de323d11b2d"
            ]
        ]
    },
    {
        "id": "f07d34b23b63a72a",
        "type": "inject",
        "z": "d51ecc2370523e59",
        "name": "User connu",
        "props": [
            {
                "p": "payload"
            },
            {
                "p": "topic",
                "vt": "str"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "x": 110,
        "y": 340,
        "wires": [
            [
                "6b05fd9490f8151c"
            ]
        ]
    },
    {
        "id": "c268f5274e72a143",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "checkUserExist",
        "func": "var uid = flow.get('uid');\n\n// Lire le contenu du fichier\nlet data;\ntry {\n    // Si msg.payload est déjà une string JSON\n    if (typeof msg.payload === 'string') {\n        data = JSON.parse(msg.payload);\n    } else {\n        data = msg.payload;\n    }\n} catch (e) {\n    data = { \"users\": [] };\n}\n\n// Chercher l'utilisateur\nconst utilisateur = data.users.find(u => u.UID === uid);\n\nif (utilisateur && utilisateur.nom && utilisateur.prenom) {\n    // Utilisateur existe avec nom/prénom\n    msg.userExists = true;\n    msg.userName = utilisateur.nom + \" \" + utilisateur.prenom;\n    node.warn(\"✅ Utilisateur trouvé : \" + msg.userName);\n} else {\n    // Nouvel utilisateur OU utilisateur sans nom/prénom\n    msg.userExists = false;\n    node.warn(\"❌ Nouvel utilisateur, UID : \" + uid);\n}\n\nreturn msg;\n",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 1420,
        "y": 420,
        "wires": [
            [
                "b95fdd1358c37114"
            ]
        ]
    },
    {
        "id": "b95fdd1358c37114",
        "type": "switch",
        "z": "d51ecc2370523e59",
        "name": "userExist",
        "property": "userExists",
        "propertyType": "msg",
        "rules": [
            {
                "t": "true"
            },
            {
                "t": "false"
            }
        ],
        "checkall": "true",
        "repair": false,
        "outputs": 2,
        "x": 1600,
        "y": 460,
        "wires": [
            [
                "0d31a72e9288ee24"
            ],
            [
                "8dad1e3d50f50448",
                "b3aaae1b2c8aac15"
            ]
        ]
    },
    {
        "id": "4f44b156304d10a3",
        "type": "ui-button",
        "z": "d51ecc2370523e59",
        "group": "ba5a6555e087eb69",
        "name": "Valider inscription",
        "label": "Valider",
        "order": 5,
        "width": "2",
        "height": "1",
        "emulateClick": false,
        "tooltip": "",
        "color": "",
        "bgcolor": "",
        "className": "",
        "icon": "",
        "iconPosition": "left",
        "payload": "",
        "payloadType": "str",
        "topic": "topic",
        "topicType": "msg",
        "buttonColor": "",
        "textColor": "",
        "iconColor": "",
        "enableClick": true,
        "enablePointerdown": false,
        "pointerdownPayload": "",
        "pointerdownPayloadType": "str",
        "enablePointerup": false,
        "pointerupPayload": "",
        "pointerupPayloadType": "str",
        "x": 1970,
        "y": 640,
        "wires": [
            [
                "d6930bcdfc23fb77"
            ]
        ]
    },
    {
        "id": "d8990c35d72945e6",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "Save nom",
        "func": "// Sauvegarder le nom dans le flow\nif (msg.payload != \"\"){\n    flow.set('inputNom', msg.payload);\n    node.warn(\"Nom saisi : \" + msg.payload);    \n}\nreturn msg;\n",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 1140,
        "y": 200,
        "wires": [
            []
        ]
    },
    {
        "id": "cfa0b361bc0e03b8",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "Save prenom",
        "func": "// Sauvegarder le nom dans le flow\nif (msg.payload != \"\") {\n    flow.set('inputPrenom', msg.payload);\n    node.warn(\"Prenom saisi : \" + msg.payload);\n}\nreturn msg;\n",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 1130,
        "y": 280,
        "wires": [
            []
        ]
    },
    {
        "id": "8dad1e3d50f50448",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "function 2",
        "func": "msg.payload = \"Nouveau joueur détecté ! Veuillez remplir vos informations.\";\nreturn msg;\n",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 1780,
        "y": 680,
        "wires": [
            [
                "4f44b156304d10a3",
                "e812fca111440366"
            ]
        ]
    },
    {
        "id": "ebca154ce64fcfa7",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "SaveNewJoueur",
        "func": "// Récupérer les données saisies\nconst nom = flow.get('inputNom');\nconst prenom = flow.get('inputPrenom');\nconst uid = flow.get('uid');\n\n// Vérifier que tout est rempli\nif (!nom || !prenom) {\n    node.error(\"Nom ou prénom manquant !\");\n    return null;\n}\n\n// Lire le fichier JSON\nlet data;\ntry {\n    data = JSON.parse(msg.payload);\n} catch (e) {\n    data = { \"users\": [] };\n}\n\n// Vérifier si l'UID existe déjà\nconst index = data.users.findIndex(u => u.UID === uid);\n\nif (index !== -1) {\n    // Mettre à jour l'utilisateur existant\n    data.users[index].nom = nom;\n    data.users[index].prenom = prenom;\n    node.warn(\"✏️ Utilisateur mis à jour : \" + nom + \" \" + prenom);\n} else {\n    // Ajouter un nouvel utilisateur\n    const nouvelUtilisateur = {\n        \"nom\": nom,\n        \"prenom\": prenom,\n        \"UID\": uid\n    };\n    data.users.push(nouvelUtilisateur);\n    node.warn(\"✅ Nouvel utilisateur ajouté : \" + nom + \" \" + prenom);\n}\n\n// Préparer pour l'écriture\nmsg.payload = JSON.stringify(data, null, 2);\nmsg.filename = \"user.json\";\n\n// Nettoyer\nflow.set('inputNom', null);\nflow.set('inputPrenom', null);\n\nreturn msg;\n",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 2420,
        "y": 640,
        "wires": [
            [
                "abe4e49e3b2417b2"
            ]
        ]
    },
    {
        "id": "d6930bcdfc23fb77",
        "type": "file in",
        "z": "d51ecc2370523e59",
        "name": "LectureListeUtilisateur",
        "filename": "user.json",
        "filenameType": "str",
        "format": "utf8",
        "chunk": false,
        "sendError": false,
        "encoding": "utf8",
        "allProps": false,
        "x": 2200,
        "y": 640,
        "wires": [
            [
                "ebca154ce64fcfa7"
            ]
        ]
    },
    {
        "id": "abe4e49e3b2417b2",
        "type": "file",
        "z": "d51ecc2370523e59",
        "name": "EcritureListeUtilisateurs",
        "filename": "user.json",
        "filenameType": "str",
        "appendNewline": false,
        "createDir": true,
        "overwriteFile": "true",
        "encoding": "utf8",
        "x": 2650,
        "y": 640,
        "wires": [
            [
                "38ea355388584311"
            ]
        ]
    },
    {
        "id": "de4f37222af648a7",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "resetInput",
        "func": "msg.payload = \"\"\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 700,
        "y": 240,
        "wires": [
            [
                "79cabc64c31b3eb6",
                "6e6114723844ee03"
            ]
        ]
    },
    {
        "id": "7bea814ac9c58774",
        "type": "debug",
        "z": "d51ecc2370523e59",
        "name": "log UID 1",
        "active": false,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "uid",
        "targetType": "msg",
        "statusVal": "",
        "statusType": "auto",
        "x": 860,
        "y": 620,
        "wires": []
    },
    {
        "id": "79dd1de323d11b2d",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "function 4",
        "func": "\nnode.log(msg)\nif (msg.payload) {\n    msg.payload = \"Scan d'une carte d'ID : \" + msg.payload.uid;\n} else {\n    msg.payload = \"Scan d'une carte d'ID : \" + msg.uid;\n}\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 700,
        "y": 660,
        "wires": [
            [
                "7bea814ac9c58774",
                "98cfb3f141310d44",
                "15381b49e6d661af"
            ]
        ]
    },
    {
        "id": "4d62a6b593c144a4",
        "type": "mqtt in",
        "z": "d51ecc2370523e59",
        "name": "",
        "topic": "homeTrainerCastres/Group1-C/RFID",
        "qos": "2",
        "datatype": "auto-detect",
        "broker": "94c5eb5cd1696a21",
        "nl": false,
        "rap": true,
        "rh": 0,
        "inputs": 0,
        "x": 260,
        "y": 520,
        "wires": [
            [
                "79dd1de323d11b2d",
                "a64029c407677cf6",
                "de4f37222af648a7"
            ]
        ]
    },
    {
        "id": "98cfb3f141310d44",
        "type": "ui-text",
        "z": "d51ecc2370523e59",
        "group": "58617f5ac1d5e3bd",
        "order": 2,
        "width": 0,
        "height": 0,
        "name": "Carte inscription",
        "label": "Carte",
        "format": "{{msg.payload}}",
        "layout": "col-center",
        "style": false,
        "font": "",
        "fontSize": 16,
        "color": "#717171",
        "wrapText": false,
        "className": "",
        "value": "uid",
        "valueType": "msg",
        "x": 880,
        "y": 660,
        "wires": []
    },
    {
        "id": "e4f3018882d6ea07",
        "type": "ui-text",
        "z": "d51ecc2370523e59",
        "group": "226042c13261c1d2",
        "order": 1,
        "width": 0,
        "height": 0,
        "name": "Bienvenue",
        "label": "",
        "format": "{{msg.payload}}",
        "layout": "row-center",
        "style": false,
        "font": "",
        "fontSize": 16,
        "color": "#717171",
        "wrapText": false,
        "className": "",
        "value": "payload",
        "valueType": "msg",
        "x": 2010,
        "y": 300,
        "wires": []
    },
    {
        "id": "15381b49e6d661af",
        "type": "ui-text",
        "z": "d51ecc2370523e59",
        "group": "58617f5ac1d5e3bd",
        "order": 1,
        "width": 0,
        "height": 0,
        "name": "Carte bienvenue",
        "label": "Carte",
        "format": "{{msg.payload}}",
        "layout": "col-center",
        "style": false,
        "font": "",
        "fontSize": 16,
        "color": "#717171",
        "wrapText": false,
        "className": "",
        "value": "uid",
        "valueType": "msg",
        "x": 880,
        "y": 700,
        "wires": []
    },
    {
        "id": "0d31a72e9288ee24",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "AfficherBienvenue",
        "func": "const uid = flow.get('uid');\n\n// Message centré avec HTML/CSS\nmsg.payload = `\n<div style=\"\n    display: flex;\n    justify-content: center;\n    align-items: center;\n    min-height: 40vh;\n    width: 100%;\n\">\n    <div style=\"\n        text-align: center;\n        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);\n        padding: 20px 60px 40px 60px;\n        border-radius: 15px;\n        box-shadow: 0 10px 30px rgba(0,0,0,0.2);\n        color: white;\n    \">\n        <h1 style=\"\n            margin: 0 0 20px 0;\n            font-size: 32px;\n            font-weight: 600;\n        \">\n            <div style=\"animation: hello 1s infinite; margin-bottom: 10px;\">\n                👋\n            </div>\n            <div>\n                Bienvenue ${msg.userName} !\n            </div>            \n        </h1>\n        \n        <div style=\"\n            background: rgba(255,255,255,0.2);\n            padding: 20px;\n            border-radius: 10px;\n            margin-top: 20px;\n        \">\n            <p style=\"\n                margin: 0 0 10px 0;\n                font-size: 14px;\n                opacity: 0.9;\n                text-transform: uppercase;\n                letter-spacing: 1px;\n            \">Carte</p>\n            \n            <p style=\"\n                margin: 0;\n                font-size: 28px;\n                font-weight: bold;\n                letter-spacing: 3px;\n                font-family: 'Courier New', monospace;\n            \">${uid}</p>\n        </div>\n    </div>\n</div>\n\n<style>\n@keyframes hello {\n    0%, 100% { transform: rotate(-5deg); }\n    50% { transform: rotate(15deg); }\n}\n</style>\n`;\n\n// Log pour debug\nnode.warn(\"Affichage bienvenue pour : \" + msg.userName);\n\n// Commande pour afficher/masquer les groupes\nconst controleUI = {\n    payload: {\n        group: {\n            show: [\"226042c13261c1d2\"],\n            hide: [\"ba5a6555e087eb69\", \"e80c56817f43dc76\",\"04d530d9eda5f4cf\"]\n        }\n    }\n};\n\nreturn [msg, controleUI];\n",
        "outputs": 2,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 1810,
        "y": 340,
        "wires": [
            [
                "e4f3018882d6ea07"
            ],
            [
                "91f9afc507634c34"
            ]
        ]
    },
    {
        "id": "b3aaae1b2c8aac15",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "AfficherInscription",
        "func": "// // Message de bienvenue personnalisé\n// msg.payload = \"🆕 Nouveau joueur détecté !\\n📝 Merci de remplir le formulaire.\";\n\n\n// // Commande pour afficher/masquer les groupes\n// const controleUI = {\n//     payload: {\n//         group: {\n//             show: [\"ba5a6555e087eb69\"],\n//             hide: [\"226042c13261c1d2\"]\n//         }\n//     }\n// };\n\n// return [msg, controleUI];\n\nconst uid = flow.get('uid');\n\nmsg.payload = `\n<div style=\"\n    display: flex;\n    justify-content: center;\n    align-items: center;\n    min-height: 40vh;\n    width: 100%;\n\">\n    <div style=\"\n        text-align: center;\n        background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);\n        padding: 40px 60px;\n        border-radius: 15px;\n        box-shadow: 0 10px 30px rgba(0,0,0,0.2);\n        color: white;\n    \">\n        <div style=\"\n            font-size: 80px;\n            margin-bottom: 20px;\n            animation: pedal 1s infinite;\n        \">🚴‍♂️</div>\n        \n        <h1 style=\"\n            margin: 0 0 20px 0;\n            font-size: 32px;\n            font-weight: 600;\n        \">\n            💨 Bienvenue à toi nouveau joueur !\n        </h1>\n\n        <div style=\"\n            background: rgba(255,255,255,0.2);\n            padding: 20px;\n            border-radius: 10px;\n            margin-top: 20px;\n        \">\n            <p style=\"\n                margin: 0 0 10px 0;\n                font-size: 14px;\n                opacity: 0.9;\n                text-transform: uppercase;\n                letter-spacing: 1px;\n            \">🎫 Carte</p>\n\n            <p style=\"\n                margin: 0;\n                font-size: 28px;\n                font-weight: bold;\n                letter-spacing: 3px;\n                font-family: 'Courier New', monospace;\n            \">${uid}</p>\n        </div>\n        \n        <p style=\"\n            margin: 20px 0 0 0;\n            font-size: 16px;\n            opacity: 0.9;\n        \">\n            🏁 Prêt à pédaler ? Let's go! ⚡\n        </p>\n\n        <div style=\"\n            margin-top: 30px;\n            padding-top: 30px;\n            border-top: 1px solid rgba(255,255,255,0.3);\n        \">\n            <p style=\"\n                margin: 0;\n                font-size: 14px;\n                opacity: 0.8;\n            \">\n                👇 Remplis le formulaire ci-dessous\n            </p>\n        </div>\n    </div>\n</div>\n\n<style>\n@keyframes pedal {\n    0%, 100% { transform: rotate(-5deg); }\n    50% { transform: rotate(5deg); }\n}\n</style>\n`;\n\n// Log pour debug\nnode.warn(\"Affichage formulaire d'inscription pour carte : \" + uid);\n\n// Commande pour afficher/masquer les groupes\nconst controleUI = {\n    payload: {\n        group: {\n            show: [\"ba5a6555e087eb69\"],\n            hide: [\"226042c13261c1d2\",\"e80c56817f43dc76\",\"04d530d9eda5f4cf\"]\n        }\n    }\n};\n\nreturn [msg, controleUI];\n",
        "outputs": 2,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 1830,
        "y": 540,
        "wires": [
            [
                "88a7906d712be327"
            ],
            [
                "fe1a30b60e2ca786"
            ]
        ]
    },
    {
        "id": "79272284489bac84",
        "type": "ui-control",
        "z": "d51ecc2370523e59",
        "name": "",
        "ui": "9e7d9e2741b11cc6",
        "events": "all",
        "x": 3040,
        "y": 540,
        "wires": [
            []
        ]
    },
    {
        "id": "88a7906d712be327",
        "type": "ui-text",
        "z": "d51ecc2370523e59",
        "group": "ba5a6555e087eb69",
        "order": 1,
        "width": 0,
        "height": 0,
        "name": "Inscription",
        "label": "",
        "format": "{{msg.payload}}",
        "layout": "row-center",
        "style": false,
        "font": "",
        "fontSize": 16,
        "color": "#717171",
        "wrapText": false,
        "className": "",
        "value": "payload",
        "valueType": "msg",
        "x": 2030,
        "y": 500,
        "wires": []
    },
    {
        "id": "0fdbded60c74037f",
        "type": "inject",
        "z": "d51ecc2370523e59",
        "name": "No user",
        "props": [
            {
                "p": "payload"
            },
            {
                "p": "topic",
                "vt": "str"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "x": 90,
        "y": 400,
        "wires": [
            [
                "49573c9e2193746b"
            ]
        ]
    },
    {
        "id": "49573c9e2193746b",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "setTempPayload",
        "func": "const UIDMessage = {\n    \"uid\": msg.payload\n    // \"uid\": 1763891862084\n};\n\nreturn UIDMessage",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 310,
        "y": 400,
        "wires": [
            [
                "a64029c407677cf6",
                "79dd1de323d11b2d",
                "de4f37222af648a7"
            ]
        ]
    },
    {
        "id": "1aec92a8efde157c",
        "type": "inject",
        "z": "d51ecc2370523e59",
        "name": "Initial input",
        "props": [],
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "x": 2680,
        "y": 540,
        "wires": [
            [
                "065c930f67e2cbfd"
            ]
        ]
    },
    {
        "id": "065c930f67e2cbfd",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "AfficherAttente",
        "func": "msg.payload = `\n<div style=\"\n    display: flex;\n    justify-content: center;\n    align-items: center;\n    min-height: 60vh;\n    width: 100%;\n\">\n    <div style=\"\n        text-align: center;\n        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);\n        padding: 50px 70px;\n        border-radius: 20px;\n        box-shadow: 0 15px 40px rgba(0,0,0,0.3);\n        color: white;\n        max-width: 600px;\n        width: 100%;\n    \">\n        <div style=\"\n            font-size: 100px;\n            margin-bottom: 30px;\n            animation: pulse 2s infinite;\n        \">🎴</div>\n        \n        <h1 style=\"\n            margin: 0 0 20px 0;\n            font-size: 36px;\n            font-weight: 600;\n        \">\n            En attente...\n        </h1>\n        \n        <p style=\"\n            margin: 0 0 40px 0;\n            font-size: 18px;\n            opacity: 0.9;\n            line-height: 1.6;\n        \">\n            🚴‍♂️ Scannez votre carte<br>\n            pour commencer votre session\n        </p>\n        \n        <div style=\"\n            background: rgba(255,255,255,0.15);\n            padding: 30px;\n            border-radius: 15px;\n            border: 2px dashed rgba(255,255,255,0.4);\n            animation: blink 2s infinite;\n        \">\n            <div style=\"\n                font-size: 60px;\n                margin-bottom: 15px;\n            \">📡</div>\n            \n            <p style=\"\n                margin: 0;\n                font-size: 16px;\n                font-weight: 500;\n                text-transform: uppercase;\n                letter-spacing: 2px;\n            \">\n                Approchez votre carte\n            </p>\n        </div>\n        \n        <div style=\"\n            margin-top: 40px;\n            padding-top: 30px;\n            border-top: 1px solid rgba(255,255,255,0.3);\n        \">\n            <p style=\"\n                margin: 0;\n                font-size: 14px;\n                opacity: 0.7;\n            \">\n                💡 Pas encore de carte ? Demandez-en une !\n            </p>\n        </div>\n    </div>\n</div>\n\n<style>\n@keyframes pulse {\n    0%, 100% {\n        transform: scale(1);\n        opacity: 1;\n    }\n    50% {\n        transform: scale(1.1);\n        opacity: 0.8;\n    }\n}\n\n@keyframes blink {\n    0%, 100% {\n        opacity: 1;\n    }\n    50% {\n        opacity: 0.6;\n    }\n}\n</style>\n`;\n\n// Log pour debug\nnode.warn(\"Affichage attente de carte\");\n\n// Commande pour afficher/masquer les groupes\nconst controleUI = {\n    payload: {\n        group: {\n            show: [\"e80c56817f43dc76\"],\n            hide: [\"226042c13261c1d2\",\"ba5a6555e087eb69\",\"04d530d9eda5f4cf\"]\n        }\n    }\n};\n\nflow.set('uid', null)\n\nreturn [msg, controleUI];\n",
        "outputs": 2,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 2860,
        "y": 500,
        "wires": [
            [
                "8f2d988206b1b1b9"
            ],
            [
                "79272284489bac84"
            ]
        ]
    },
    {
        "id": "8f2d988206b1b1b9",
        "type": "ui-text",
        "z": "d51ecc2370523e59",
        "group": "e80c56817f43dc76",
        "order": 1,
        "width": 0,
        "height": 0,
        "name": "En attente de carte",
        "label": "",
        "format": "{{msg.payload}}",
        "layout": "row-center",
        "style": false,
        "font": "",
        "fontSize": 16,
        "color": "#717171",
        "wrapText": false,
        "className": "",
        "value": "payload",
        "valueType": "msg",
        "x": 3070,
        "y": 460,
        "wires": []
    },
    {
        "id": "fe1a30b60e2ca786",
        "type": "ui-control",
        "z": "d51ecc2370523e59",
        "name": "",
        "ui": "9e7d9e2741b11cc6",
        "events": "all",
        "x": 2020,
        "y": 580,
        "wires": [
            []
        ]
    },
    {
        "id": "91f9afc507634c34",
        "type": "ui-control",
        "z": "d51ecc2370523e59",
        "name": "",
        "ui": "9e7d9e2741b11cc6",
        "events": "all",
        "x": 2000,
        "y": 380,
        "wires": [
            [
                "44967b60ef7f970b"
            ]
        ]
    },
    {
        "id": "861980eea79802cb",
        "type": "mqtt in",
        "z": "d51ecc2370523e59",
        "name": "",
        "topic": "homeTrainerCastres/Group1-C/HEARTBEAT",
        "qos": "2",
        "datatype": "auto-detect",
        "broker": "94c5eb5cd1696a21",
        "nl": false,
        "rap": true,
        "rh": 0,
        "inputs": 0,
        "x": 330,
        "y": 800,
        "wires": [
            [
                "c8854e2dde469612",
                "1e82f2d2c5dc40b2"
            ]
        ]
    },
    {
        "id": "c8854e2dde469612",
        "type": "debug",
        "z": "d51ecc2370523e59",
        "name": "log UID 1",
        "active": false,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "payload",
        "targetType": "msg",
        "statusVal": "",
        "statusType": "auto",
        "x": 600,
        "y": 760,
        "wires": []
    },
    {
        "id": "1e82f2d2c5dc40b2",
        "type": "ui-gauge",
        "z": "d51ecc2370523e59",
        "name": "",
        "group": "226042c13261c1d2",
        "order": 2,
        "value": "payload.bpm",
        "valueType": "msg",
        "width": "12",
        "height": 3,
        "gtype": "gauge-half",
        "gstyle": "rounded",
        "title": "Battements cardiaques",
        "alwaysShowTitle": false,
        "floatingTitlePosition": "top-left",
        "units": "units",
        "icon": "",
        "prefix": "",
        "suffix": "",
        "segments": [
            {
                "from": "0",
                "color": "#5cd65c",
                "text": "",
                "textType": "label"
            },
            {
                "from": "100",
                "color": "#ffc800",
                "text": "",
                "textType": "label"
            },
            {
                "from": "200",
                "color": "#ea5353",
                "text": "",
                "textType": "label"
            }
        ],
        "min": 0,
        "max": "250",
        "sizeThickness": 16,
        "sizeGap": 4,
        "sizeKeyThickness": 8,
        "styleRounded": true,
        "styleGlow": false,
        "className": "",
        "x": 640,
        "y": 840,
        "wires": [
            []
        ]
    },
    {
        "id": "a5658ec64cb4a244",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "AfficherDeco",
        "func": "const userName = flow.get('userName') || \"\";\nconst userPrenom = flow.get('userPrenom') || \"\";\nconst fullName = userPrenom ? `${userPrenom} ${userName}` : userName;\n\nmsg.payload = `\n<div style=\"\n    min-height: 80vh;\n    border-radius: 20px;\n    display: flex;\n    align-items: center;\n    justify-content: center;\n    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);\n    padding: 40px;\n    box-shadow: 0 20px 60px rgba(0,0,0,0.3);\n\">\n    <div style=\"\n        text-align: center;\n        color: white;\n        max-width: 600px;\n        border-radius: 15px;\n        animation: fadeIn 0.5s ease-in;\n    \">\n        \n        <!-- Icône animée -->\n        <div style=\"\n            font-size: 90px;\n            margin-bottom: 30px;\n            animation: bounce 2s infinite;\n        \">\n            ⏱️\n        </div>\n        \n        <!-- Titre principal -->\n        <h1 style=\"\n            font-size: 48px;\n            font-weight: 700;\n            margin: 0 0 20px 0;\n            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);\n            letter-spacing: -1px;\n        \">Session terminée</h1>\n        \n        <!-- Séparateur -->\n        <div style=\"\n            width: 100px;\n            height: 4px;\n            background: white;\n            margin: 30px auto;\n            border-radius: 2px;\n            opacity: 0.8;\n        \"></div>\n        \n        <!-- Message personnalisé -->\n        <h2 style=\"\n            font-size: 32px;\n            font-weight: 400;\n            margin: 30px 0;\n            opacity: 0.95;\n        \">Au revoir <strong>${fullName}</strong> ! 👋</h2>\n        \n        <!-- Carte d'info -->\n        <div style=\"\n            background: rgba(255,255,255,0.15);\n            backdrop-filter: blur(10px);\n            border-radius: 20px;\n            padding: 30px;\n            margin: 40px 0;\n            border: 1px solid rgba(255,255,255,0.2);\n        \">\n            <p style=\"\n                font-size: 20px;\n                margin: 0 0 20px 0;\n                line-height: 1.6;\n            \">\n                ⚠️ <strong>Déconnexion automatique</strong>\n            </p>\n            <p style=\"\n                font-size: 16px;\n                margin: 0;\n                opacity: 0.9;\n                line-height: 1.8;\n            \">\n                Votre session a été fermée après<br>\n                <strong>30 secondes d'inactivité</strong>\n            </p>\n        </div>\n        \n        <!-- Message de remerciement -->\n        <div style=\"\n            background: rgba(255,255,255,0.1);\n            border-radius: 15px;\n            padding: 25px;\n            margin: 30px 0;\n        \">\n            <p style=\"\n                font-size: 18px;\n                margin: 0;\n                line-height: 1.6;\n            \">\n                🚴‍♂️ Merci d'avoir utilisé le service<br>\n                <span style=\"opacity: 0.8;\">Scannez à nouveau votre carte pour continuer</span>\n            </p>\n        </div>\n        \n        <!-- Compteur de retour -->\n        <div style=\"\n            margin-top: 40px;\n            padding-top: 30px;\n            border-top: 1px solid rgba(255,255,255,0.3);\n        \">\n            <div style=\"\n                display: inline-block;\n                background: rgba(255,255,255,0.2);\n                padding: 15px 40px;\n                border-radius: 50px;\n                backdrop-filter: blur(5px);\n            \">\n                <p style=\"\n                    margin: 0;\n                    font-size: 16px;\n                    opacity: 0.9;\n                \">\n                    🔄 Retour automatique dans <strong>3 secondes</strong>...\n                </p>\n            </div>\n        </div>\n    </div>\n</div>\n\n<style>\n    @keyframes fadeIn {\n        from {\n            opacity: 0;\n            transform: translateY(20px);\n        }\n        to {\n            opacity: 1;\n            transform: translateY(0);\n        }\n    }\n    \n    @keyframes bounce {\n        0%, 100% {\n            transform: translateY(0);\n        }\n        50% {\n            transform: translateY(-20px);\n        }\n    }\n</style>\n`;\n\n// Log pour debug\nnode.warn(\"Affichage attente déconnexion\");\n\n// Commande pour afficher/masquer les groupes\nconst controleUI = {\n    payload: {\n        group: {\n            show: [\"04d530d9eda5f4cf\"],\n            hide: [\"226042c13261c1d2\",\"ba5a6555e087eb69\",\"e80c56817f43dc76\"]\n        }\n    }\n};\n\nreturn [msg, controleUI];",
        "outputs": 2,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 2330,
        "y": 420,
        "wires": [
            [
                "5a064e9e70f32547"
            ],
            [
                "aa0bc52517faa580"
            ]
        ]
    },
    {
        "id": "5a064e9e70f32547",
        "type": "ui-text",
        "z": "d51ecc2370523e59",
        "group": "04d530d9eda5f4cf",
        "order": 1,
        "width": 0,
        "height": 0,
        "name": "Deconnexion",
        "label": "",
        "format": "{{msg.payload}}",
        "layout": "row-center",
        "style": false,
        "font": "",
        "fontSize": 16,
        "color": "#717171",
        "wrapText": false,
        "className": "",
        "value": "payload",
        "valueType": "msg",
        "x": 2530,
        "y": 380,
        "wires": []
    },
    {
        "id": "aa0bc52517faa580",
        "type": "ui-control",
        "z": "d51ecc2370523e59",
        "name": "",
        "ui": "9e7d9e2741b11cc6",
        "events": "all",
        "x": 2520,
        "y": 460,
        "wires": [
            [
                "f63a79c1dbed8b65"
            ]
        ]
    },
    {
        "id": "6070d491766f75dd",
        "type": "inject",
        "z": "d51ecc2370523e59",
        "name": "Initial input",
        "props": [],
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "x": 2180,
        "y": 460,
        "wires": [
            [
                "a5658ec64cb4a244"
            ]
        ]
    },
    {
        "id": "f63a79c1dbed8b65",
        "type": "delay",
        "z": "d51ecc2370523e59",
        "name": "",
        "pauseType": "delay",
        "timeout": "3",
        "timeoutUnits": "seconds",
        "rate": "1",
        "nbRateUnits": "1",
        "rateUnits": "second",
        "randomFirst": "1",
        "randomLast": "5",
        "randomUnits": "seconds",
        "drop": false,
        "allowrate": false,
        "outputs": 1,
        "x": 2680,
        "y": 460,
        "wires": [
            [
                "065c930f67e2cbfd"
            ]
        ]
    },
    {
        "id": "44967b60ef7f970b",
        "type": "ui-button",
        "z": "d51ecc2370523e59",
        "group": "226042c13261c1d2",
        "name": "Déconnexion",
        "label": "Déconnexion",
        "order": 3,
        "width": 0,
        "height": 0,
        "emulateClick": false,
        "tooltip": "",
        "color": "",
        "bgcolor": "",
        "className": "",
        "icon": "",
        "iconPosition": "left",
        "payload": "",
        "payloadType": "str",
        "topic": "topic",
        "topicType": "msg",
        "buttonColor": "",
        "textColor": "",
        "iconColor": "",
        "enableClick": true,
        "enablePointerdown": false,
        "pointerdownPayload": "",
        "pointerdownPayloadType": "str",
        "enablePointerup": false,
        "pointerupPayload": "",
        "pointerupPayloadType": "str",
        "x": 2170,
        "y": 380,
        "wires": [
            [
                "a5658ec64cb4a244"
            ]
        ]
    },
    {
        "id": "1f3d4c33cefc5f45",
        "type": "switch",
        "z": "d51ecc2370523e59",
        "name": "Autorise Connexion",
        "property": "autoriseConnexion",
        "propertyType": "msg",
        "rules": [
            {
                "t": "true"
            },
            {
                "t": "false"
            }
        ],
        "checkall": "true",
        "repair": false,
        "outputs": 2,
        "x": 970,
        "y": 460,
        "wires": [
            [
                "38ea355388584311"
            ],
            [
                "c857dbbc9bdd24e1",
                "f31ccf1b57a46447"
            ]
        ]
    },
    {
        "id": "21b7ae8ed29e7dd1",
        "type": "ui-notification",
        "z": "d51ecc2370523e59",
        "ui": "9e7d9e2741b11cc6",
        "position": "top right",
        "colorDefault": false,
        "color": "#ff0000",
        "displayTime": "3",
        "showCountdown": true,
        "outputs": 1,
        "allowDismiss": true,
        "dismissText": "Close",
        "allowConfirm": false,
        "confirmText": "Confirm",
        "raw": false,
        "className": "",
        "name": "Attention",
        "x": 1260,
        "y": 540,
        "wires": [
            [
                "f572ef1b048fde4e"
            ]
        ]
    },
    {
        "id": "c857dbbc9bdd24e1",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "SetTextNotif",
        "func": "msg.payload = \"Tentative de connexion non autorisée\"\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 1170,
        "y": 500,
        "wires": [
            [
                "21b7ae8ed29e7dd1"
            ]
        ]
    },
    {
        "id": "f31ccf1b57a46447",
        "type": "debug",
        "z": "d51ecc2370523e59",
        "name": "debug 1",
        "active": false,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "false",
        "statusVal": "",
        "statusType": "auto",
        "x": 1120,
        "y": 600,
        "wires": []
    },
    {
        "id": "e812fca111440366",
        "type": "ui-button",
        "z": "d51ecc2370523e59",
        "group": "ba5a6555e087eb69",
        "name": "Annuler inscription",
        "label": "Annuler",
        "order": 4,
        "width": "2",
        "height": "1",
        "emulateClick": false,
        "tooltip": "",
        "color": "",
        "bgcolor": "",
        "className": "",
        "icon": "",
        "iconPosition": "left",
        "payload": "",
        "payloadType": "str",
        "topic": "topic",
        "topicType": "msg",
        "buttonColor": "red",
        "textColor": "",
        "iconColor": "",
        "enableClick": true,
        "enablePointerdown": false,
        "pointerdownPayload": "",
        "pointerdownPayloadType": "str",
        "enablePointerup": false,
        "pointerupPayload": "",
        "pointerupPayloadType": "str",
        "x": 1970,
        "y": 720,
        "wires": [
            [
                "2ac5ded0604ba2b4"
            ]
        ]
    },
    {
        "id": "2ac5ded0604ba2b4",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "Cancel inscription",
        "func": "flow.set('uid', null)\n\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 2690,
        "y": 720,
        "wires": [
            [
                "065c930f67e2cbfd"
            ]
        ]
    },
    {
        "id": "ad7348e3b9b1c7c1",
        "type": "mqtt out",
        "z": "d51ecc2370523e59",
        "name": "",
        "topic": "homeTrainerCastres/Group1-C/TONE",
        "qos": "",
        "retain": "",
        "respTopic": "",
        "contentType": "",
        "userProps": "",
        "correl": "",
        "expiry": "",
        "broker": "b362705b8bd710ed",
        "x": 1450,
        "y": 620,
        "wires": []
    },
    {
        "id": "f572ef1b048fde4e",
        "type": "function",
        "z": "d51ecc2370523e59",
        "name": "LOW",
        "func": "msg.payload = \"LOW\"\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 1310,
        "y": 580,
        "wires": [
            [
                "ad7348e3b9b1c7c1"
            ]
        ]
    },
    {
        "id": "8ce44b369f98b8fc",
        "type": "inject",
        "z": "d51ecc2370523e59",
        "name": "",
        "props": [
            {
                "p": "payload"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": true,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "{\"uid\":122346565}",
        "payloadType": "json",
        "x": 290,
        "y": 600,
        "wires": [
            [
                "a64029c407677cf6"
            ]
        ]
    }
]
</code>
</pre>

</details>


Dans la fenêtre Node-RED, en haut à droite, nous sélectionons le menu, puis allons dans Importer > presse-papiers.

<p align="center">
<img width="40%" alt="image" src="https://github.com/user-attachments/assets/24d7d0ab-5032-4442-a20b-9f5955b345d9" />
</p>
Nous collons le code fourni et cliquons sur Importer.

<p align="center">
  <img width="40%" src="https://github.com/user-attachments/assets/9203fa06-8302-4a43-8ab1-414e1ba99906" alt="Image centrée">
</p>

Les nœuds suivants se chargent :

<p align="center">
<img width="40%" alt="Capture d&#39;écran 2026-04-25 100454" src="https://github.com/user-attachments/assets/a922df8f-9af1-48a0-b5e4-704ebe2485fb" />
<img width="40%" alt="Capture d&#39;écran 2026-04-25 100610" src="https://github.com/user-attachments/assets/7033197d-8d4c-4c0c-8af2-4d1470bd6e20" />
</p>

Après avoir effectué des modifications, nous cliquons sur le bouton Déployer pour enregistrer toutes les modifications.

<p align="center">
<img width="40%" alt="image" src="https://github.com/user-attachments/assets/1ec76040-f5c7-4abe-b44f-3e49f9865466" />
</p>
Notre application Node-RED est prête. 

```html
http://Your_RPi_IP_address:1880/ui
```
Dans la fenêtre qui s'ouvre, vous pouvez voir le message d'accueil qui vous demande de scanner une carte grâce au capteur RFID.

<p align="center">
<img width="40%" alt="Capture d&#39;écran 2026-04-25 101839" src="https://github.com/user-attachments/assets/8f529fcc-2064-4338-9d83-758d77376581" />
</p>

Puis une demande d'inscription

<p align="center">
<img width="40%" alt="Capture d&#39;écran 2026-04-25 102921" src="https://github.com/user-attachments/assets/8c44d3ac-45ce-4a08-882d-6f87e6034c4b" />
<p align="center">

Vous pouvez ensuite visualiser cette interface et commencer à pédaler : 
<p align="center">
<img width="40%" alt="Capture d&#39;écran 2026-04-25 102949" src="https://github.com/user-attachments/assets/71c3a548-44a9-4d23-a4e9-bbb7d05034f7" />
<p />

NB : Le wiki ayant été fait à postériori, certaines fonctionnalités ne sont pas accéssibles sans l'interconnexion de tout l'environnement (Home trainer + BeFree + Raspberry + node-red + cartes Arduino)

Voici un exemple d'une ancienne interface AVEC le graphique : 

<p align="center">
  <img width="40%" src="https://github.com/user-attachments/assets/a55258f2-800a-49ac-9037-e46a72ef2831" alt="Image centrée">
</p>

## Explication de portion de code

### Fonctionnement global du programme

Le programme tourne sur un ESP32 et a pour rôle de collecter les données de deux capteurs — le MPU6050 (gyroscope) et le capteur cardiaque — puis de les envoyer via le protocole MQTT sur un réseau WiFi.

Au démarrage, l'ESP32 se connecte au réseau WiFi, puis au broker MQTT. Il initialise ensuite les deux capteurs via le bus I2C. Un système de LED indique en temps réel l'état de la connexion : clignotement rapide pendant la connexion WiFi, clignotement lent si le MQTT n'est pas encore établi, et LED fixe allumée quand tout fonctionne correctement.

Une fois lancé, le programme tourne en boucle et effectue deux tâches principales. D'abord, toutes les 200 ms, il lit la vitesse de rotation du MPU6050, calcule l'angle du guidon par intégration et publie la valeur (limitée entre -45° et +45°) sur le topic MQTT dédié à la direction. Un bouton physique permet à tout moment de remettre l'angle à zéro. Ensuite, toutes les 2 secondes, il récupère la fréquence cardiaque mesurée par le capteur cardiaque et la publie sur un second topic MQTT. En parallèle, trois LEDs colorées (bleue, jaune, rouge) s'allument selon la zone de fréquence cardiaque détectée, permettant un retour visuel immédiat sur l'effort du cycliste.

### Retraiter des données avant l'envoi
Avant de publier les messages, nous sommes obligés de retraiter certaines données. Pour le capteur SPO2-BPM, il n'y a pas de traitement supplémentaire. 
En effet, le signal BPM provenant du capteur SPO2-BPM est récupéré dans la boucle loop() avec cette ligne :

````html
MAX30102.getHeartbeatSPO2();
````

Cette fonction lit les données du capteur et met à jour la structure interne _sHeartbeatSPO2. Ensuite, le BPM est récupéré avec :

````html
MAX30102._sHeartbeatSPO2.Heartbeat
````


On a, 60 000 ms = 1 minute
Donc : BPM = 60 000 / période (ms)
Grâce à ça, nous faisons la conversion fréquence → BPM. Ensuite, calculateAverageBPM() stabilise la valeur en faisant la moyenne.

## Ouverture

Pour les évolutions à venir, nous avons pensé à faire plusieurs jeux afin de pouvoir sélectionner un jeu en particulier. Ensuite, nous aimerions rajouter un test à l'épreuve afin d'adapter les statistiques et les messages en fonction des profils, et, avoir des messages d'attention pour les personnes asthmatiques.
Enfin, nous avons pensé à investir dans des meilleurs composants et du matériel de meilleur qualité.


## Critiques

Les capteurs ne nous délivraient pas des données très cohérentes. De plus, une meilleure organisation pour la réalisation du rapport final aurait été préférable...