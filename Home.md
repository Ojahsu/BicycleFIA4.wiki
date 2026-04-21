# Home trainer

## Introduction

Dans ce wiki, nous allons explorer la mise en œuvre d'un système de home trainer. Ce projet combine plusieurs composants électroniques pour créer une solution complète avec un gestion d'accès avec feedback visuel et sonore, un jeu qui donne un objectif pour l'utilisateur, des capteurs de santé et d'autres équipements.

Le système fonctionne de la manière suivante : lorsqu'un utilisateur présente sa carte RFID au lecteur, celui-ci identifie automatiquement la carte. Si la carte est reconnue et enregistrée dans le système, une LED verte s'allume pour confirmer l'accès autorisé, accompagnée d'un signal sonore du buzzer. Dans le cas contraire, une LED rouge s'illumine pour signaler un accès refusé, et le buzzer reste silencieux. Une fois la connexion initialisé, l'utilisateur peut monter sur le vélo et commencer à pédaler afin d'utiliser le système et de jouer.

Nous avons également intégrons également un capteur de fréquence cardiaque qui permet de monitorer l'état physique de l'utilisateur en temps réel. Toutes ces informations sont centralisées et visualisées via une interface web développée avec Node-RED ainsi que sur l'interface du jeu directement, offrant ainsi le choix pour suivre ces informations, soir sue un tableau de bord interactif et facile à utiliser, soit sur l'interface du jeu.

## Contenue des composants génériques: introduction

Dans ce TP, nous avons utilisé une RaspberryPI et plusieurs arduino. Afin de rendre ce projet plus interactif et intéressent, nous avant utilisé des brocker MQTT privé que nous avons hébergé directement sur notre Raspberry. Notre objectif était de faire que toute notre installation soir le plus autonome possible. C'est pourquoi installer Node-RED et MQTT sur la RaspberryPI était incontournable. A l'aide de Node-RED et de MQTT nous avons pu créer un dashboard qui nous permet de mieux visualiser les résultats obtenus de ces capteurs.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d9ee92e4-f360-41a7-9c7d-17208d40a57d"/>
</p>

## Aperçu: 

Grâce à l'application Node-RED, il est possible de contrôler les sorties des LED et de recevoir les lectures des capteurs cardiaques en communiquant avec un broker MQTT. Sur ce broker nous pouvons retrouver plusieurs topics.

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
  <img src="" alt="Image centrée">
</p>

* L’application Node-RED publie des messages («..........») dans le sujet : 
```` html
*mqtt_led = "homeTrainerCastres........." 
````
Comme nous avons l'abonnement au topic suivant : 
````html
mqtt_client.subscribe(.............);
````
 Ainsi, il reçoit le message ...................... pour ....................

* L’........... publient les données sur deux topics distinct :
````html
*mqtt_heartbeat = "homeTrainerCastres.............";
*mqtt_ecg = "homeTrainerCastres...................";
```` 
L’application Node-RED est abonnée à ces sujets. Ainsi, il reçoit des relevés de ......... qui sont affichés sur un tableau et ..............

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
* leds x ................ 
* Breadboard x ................
* Fils de démarrage
* Carte arduino Uno x ...............
* Raspberry Pi
* ............

<p align="center">
  <img src="........" alt="Image centrée">
</p>

Nous avons fait le choix d'ajouter des leds pour un suivi des informations de connection plus simples, pédagogique et parlant......................;
Ci-dessous, nous pouvons voir les montages intermédiaires des branchements des leds/bouton sur l'arduino : 

<div style="display: flex; gap: 10px;">
  <img src=".............................." alt="Image 1" width="420">
  <img src=".............................." alt="Image 2" width="460">
</div>

Le schéma regroupé de ces deux derniers est le suivant :

<p align="center">
  <img src=".................................;" alt="Image centrée">
</p>

## Présentation du capteur de SPO2-BPM (Gravity Heart rate and Oximeter Sensor V1.0.0 DFROBOT)

Ce capteur nous fournit une donnée sur la SPO2, c'est-à-dire la saturation du sang en oxygène ainsi que le rythme cardiaque.
Le composant sans les branchements est le suivant :

<p align="center">
  <img src="https://www.podconsultsbutik.dk/cache/3/4/5/0/6/6/6/gravity-max30102-ppg-heart-rate-and-oximeter-sensor-i2cuart-fit-500x500x75.webp" alt="Image centrée">
</p>

### Schéma

Les branchements nécessaires entre le composant et l'Arduino sont les suivants : 
<p align="center">
  <img src="https://dfimg.dfrobot.com/enshop/image/data/SEN0518/Connection-Diagram-w-Arduino_0x0.png.webp" alt="Image centrée">
</p>

Les correspondances sont les suivantes :

* Board Label | Arduino Connection
* D/T         | SDA
* C/R         | SCL
* GRD         | GND
* VCC         | 5V

<p align="center">
  <img src="https://github.com/user-attachments/assets/7c37ff15-ebe7-4b77-8540-8479379d56d1" alt="Image centrée">
</p>

[La documentation du capteur présenté ci-dessus](https://www.dfrobot.com/product-2529.html)

## Présentation du capteur Joy-it RFID-RC522 :

Le capteur Joy-it RFID-RC522 permet la lecture des cartes et badges RFID à 13.56 MHz. Il transmet les UID (identifiant de la carte) à l'Arduino. Par la suite node red vérifie le fichier user.json de la rasberi PI afin de pouvoir accéder au jeu. Si l'utilisateur est inscrit et que personne ne joue, la led verte s'allume et le joueur peu lacer la parti. Si l'utilisateur n'est pas inscrit le node red demande une creation de compte afin de pouvoir jouer et la led rouge s'allume. Si un joueur est déjà entrain de jouer. L'accer est refuser à l'utilisateur, la led rouge s'allume.

<p align="center">
  <img src="..............................." alt="Image centrée">
</p>

### Schéma

Les branchements nécessaires entre le composant et l'Arduino sont les suivants : 

<p align="center">
  <img src="..............................." alt="Image centrée">
</p>

Pin du module | Pin arduino
VCC | 3.3v
RST | Pin D9
GND | GND
MISO | Pin D12
MOSI | Pin D11
SCK | Pin D13
NSS | Pin D10
IRQ | -

Les branchements avec l'arduino :
<div style="display: flex; gap: 10px;">
  <img src="....................................." alt="Image 1" width="420">
  <img src="....................................." alt="Image 2" width="420">
</div>

[La documentation du capteur présenté ci-dessus](https://joy-it.net/en/products/sbc-rfid-rc522)

## Les branchements des composants de santé

<div style="display: flex; gap: 10px;">
  <img src="................................." alt="Image 1" width="500">
  <img src="................................." alt="Image 2" width="320">
</div>

## Schéma récapitulatif

<div style="display: flex; gap: 10px;">
  <img src="..........................." alt="Image 1" width="390">
  <img src="..........................." alt="Image 2" width="485">
</div>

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
...

    mqtt_client.publish(mqtt_heartbeat, message.c_str());

...
````

En effet, grâce aux lignes suivantes, nous pouvons récupérer un signal envoyé sur un sujet.

````html
...
    MAX30102.getHeartbeatSPO2();
    String message;
    Serial.print("heart rate is : ");
    Serial.print(MAX30102._sHeartbeatSPO2.Heartbeat);
    Serial.println("Times/min");
    message = String(MAX30102._sHeartbeatSPO2.Heartbeat);
...
````

## Node-Red et c'est fonctionnalité

### Les diverses transformation et filtres du signal

Dans node-red, nous récupérons les données du capteur ......................... et du capteur SPO2-BPM. Grâce à ces données, nous pouvons faire différentes actions. 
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

De plus, pour le capteur SPO2-BPM, nous avons fait le choix de filtrer les valeurs reçues. Quand les valeurs sont entre 50 et 1, nous ne les prenons pas. Quand la valeur est 0 ou -1 en fonction du capteur, cela signifie que le capteur ne capte rien. Dans, c'est cas la nous renvoyons 0.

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
....................... Autre fonction du node-red

Sur le dashboard nous obtenons l'affichage suivant : 

<p align="center">
  <img src="................" alt="Image centrée">
</p>

Autre affichage

<p align="center">
  <img src="..........." alt="Image centrée">
</p>

Il a été mis en place un bouton dans le circuit électrique qui permet d'envoyer un signal à node-RED. Ce dernier sert à envoyer la réinitialisation du guidon.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9050591f-8d37-41e0-b225-d9c0d05c62d9" alt="Image centrée">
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
        "id": "57a3c3f5c98dbf58",
        "type": "tab",
        "label": "Flux 1",
        "disabled": false,
        "info": "",
        "env": []
    ..................................
    }
]
</code>
</pre>

</details>


Ensuite, dans la fenêtre Node-RED, en haut à droite, nous sélectionons le menu, puis allons dans Importer > presse-papiers.

<img width="523" height="291" alt="image" src="https://github.com/user-attachments/assets/24d7d0ab-5032-4442-a20b-9f5955b345d9" />

Ensuite, nous collons le code fourni et cliquons sur Importer.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9203fa06-8302-4a43-8ab1-414e1ba99906" alt="Image centrée">
</p>

Les nœuds suivants se chargent :

<p align="center">
  <img src="......................" alt="Image centrée">
</p>

Après avoir effectué des modifications, nous cliquons sur le bouton Déployer pour enregistrer toutes les modifications.

<img width="138" height="40" alt="image" src="https://github.com/user-attachments/assets/1ec76040-f5c7-4abe-b44f-3e49f9865466" />
Notre application Node-RED est prête. 
````html
http://Your_RPi_IP_address:1880/ui
````

Dans la fenêtre qui s'ouvre, vous pouvez voir le graphe ainsi que les 2 jauges comme suit :

<p align="center">
  <img src="https://github.com/user-attachments/assets/a55258f2-800a-49ac-9037-e46a72ef2831" alt="Image centrée">
</p>

## Explication de portion de code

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


````
On a, 60 000 ms = 1 minute
Donc : BPM = 60 000 / période (ms)
Grâce à ça, nous faisons la conversion fréquence → BPM. Ensuite, calculateAverageBPM() stabilise la valeur en faisant la moyenne.

### Gestion des leds

Node-red envoie un signal afin que le code allume des leds. Dans notre code, nous gérons cela grâce à la fonction "mqttCallback(...)" que nous pouvons retrouver ci-dessous : 
<details>
<summary>Afficher le code</summary>

<pre style="max-height:200px; overflow:auto;">
<code>
void mqttCallback(char *topic, byte *payload, unsigned int length)
{
  
  
}

</code>
</pre>

</details>

.....................




