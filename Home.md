# Home trainer

## Contenue des composants génériques: introduction

Dans ce TP, nous avons utilisé une Rasberie PI et Plusieur arduino. Afin de rendre ce projet plus intéractif et intéréssent, nous avant utilisé ................ A l'aide de Node-RED et de MQTT nous avons pu créer un dashboard qui nous permet de mieux visualiser les résultats obtenus de ces capteurs.

<p align="center">
  <img src=""https://github.com/user-attachments/assets/f511deac-2370-4986-8c0d-dad6b25acfdd" />
</p>

## Aperçu: 

Grâce à l'application Node-RED, il est possible de contrôler les sorties des LED et de recevoir les lectures des capteurs cardiaques, d'ECG et de pression en communiquant avec un broker MQTT. L’application Node-RED fonctionne sur PC et permet principalement la communication avec les adresses de broker MQTT.

Ci-dessous, nous pouvons retrouver un schéma nous montrant le montage descriptif de ce projet :

<p align="center">
  <img src="https://github.com/user-attachments/assets/ee02bdbb-6d6e-40dc-860e-0a163eade913" alt="Image centrée">
</p>

* L’application Node-RED publie des messages (« red », « yellow » ou « green ») dans le sujet : 
```` html
*mqtt_led = "homeTrainerCastres/Group1-B/led" 
````
Comme nous avons l'abonnement au topic suivant : 
````html
mqtt_client.subscribe(mqtt_led);
````
 Ainsi, il reçoit le message « red », « yellow » ou « green » pour allumer ou éteindre les LEDs concerné.

* L’SPO2-BPM et l'ECG-BPM publient les BPM/min sur deux topics distinct :
````html
*mqtt_heartbeat = "homeTrainerCastres/Group1-B/Heartbeat";
*mqtt_ecg = "homeTrainerCastres/Group1-B/ECG"; // BPM
```` 
L’application Node-RED est abonnée à ces sujets. Ainsi, il reçoit des relevés de BPM qui sont affichés sur un tableau et deux jaugeurs.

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
* leds x 3 
* Breadboard
* Fils de démarrage
* Carte arduino Uno

<p align="center">
  <img src="https://github.com/user-attachments/assets/95106f74-9457-4285-b500-13f4884f8348" alt="Image centrée">
</p>

Nous avons fait le choix d'ajouter des leds pour un suivi des informations cardiaque plus simples, pédagogique et parlant. En effet, lorsque les battements de coeur par minutes sont inférieurs à 85, la led vert est allumé. Si le bpm est entre 85 et 120, la led jaune s'allume et si le bpm est supérieur à 120 bpm, la led rouge s'allume.
Ci-dessous, nous pouvons voir les montages intermédiaires des branchements des leds/bouton sur l'arduino : 

<div style="display: flex; gap: 10px;">
  <img src="https://github.com/user-attachments/assets/558ed3d5-94ce-4c3a-ad08-146d26d8c707" alt="Image 1" width="420">
  <img src="https://github.com/user-attachments/assets/0b288bc0-7de9-44a8-8881-a383ae6df3e3" alt="Image 2" width="460">
</div>

Le schéma regroupé de ces deux derniers est le suivant :

<p align="center">
  <img src="https://github.com/user-attachments/assets/0051223d-bdcf-4279-8ab0-3f53d48f3d78" alt="Image centrée">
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

## Présentation du capteur cardiaque (ECG-BPM)

Le capteur ECG transmet ses données captées en Hertz à l'Arduino. L'ECG nous permet plusieurs choses, principalement de tracer une courbe d'électrocardiogramme, mais nous pouvons extraire de ce dernier les bpm/min.

<p align="center">
  <img src="https://www.dhm-online.com/4841737-large_default/sparkfun-single-lead-heart-rate-monitor-ad8232.jpg" alt="Image centrée">
</p>

### Schéma

Les branchements nécessaires entre le composant et l'Arduino sont les suivants : 

<p align="center">
  <img src="https://github.com/user-attachments/assets/2651e635-887e-40f7-8b34-16f8dbff861c" alt="Image centrée">
</p>

* Board Label | Pin Function      | Arduino Connection
* GND         | Ground            | GND
* 3.3v        | 3.3v Power Supply | 3.3v
* OUTPUT      | Output Signal     | A0
* LO-         | Leads-off Detect -| 11
* LO+         | Leads-off Detect +| 10
* SDN         | Shutdown          | Not used

Les branchements avec l'arduino :
<div style="display: flex; gap: 10px;">
  <img src="https://github.com/user-attachments/assets/3860159a-3333-4e5c-bb82-793d07e9ef15" alt="Image 1" width="420">
  <img src="https://github.com/user-attachments/assets/e4d6c142-c93e-4ac1-a8be-9d88e58d854d" alt="Image 2" width="420">
</div>

[La documentation du capteur présenté ci-dessus](https://learn.sparkfun.com/tutorials/ad8232-heart-rate-monitor-hookup-guide/all)

## Les branchements des composants de santé

<div style="display: flex; gap: 10px;">
  <img src="https://github.com/user-attachments/assets/24208ad9-986c-49b1-b39e-ddd62fbd2ed3" alt="Image 1" width="500">
  <img src="https://github.com/user-attachments/assets/c1db3c9b-6ee1-4f72-a305-6169fe17375a" alt="Image 2" width="320">
</div>

## Schéma récapitulatif

<div style="display: flex; gap: 10px;">
  <img src="https://github.com/user-attachments/assets/3f05ac3f-6fd6-4284-a913-fbce483e25b0" alt="Image 1" width="390">
  <img src="https://github.com/user-attachments/assets/fa413bef-18ab-4287-956a-087b1fd7f8d9" alt="Image 2" width="485">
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

Dans node-red, nous récupérons les données du capteur ECG et du capteur SPO2-BPM. Grâce à ces données, nous pouvons faire différentes actions. 
Afin de pouvoir exploiter les données et les comparer, nous avons fait le choix de "lisser" les résultats. Pour cela, nous avons fait une moyenne des 5 dernières valeurs transmises que nous stockons dans un tableau. Au fur et à mesure du temps, la moyenne se met à jour en remplaçant la dernière valeur de la moyenne par la nouvelle valeur reçue. Le tableau se met alors à jour et la nouvelle moyenne est calculée. Cette moyenne est faite dans le node-RED que pour le capteur de pouls. Nous faisons la même moyenne pour le capteur ECG, mais dans le code directement. Nous avons décidé de faire la fonction de part et d'autre afin de comparer la complexité de mise en place des deux solutions, mais aussi afin d'étudier l'efficacité de node-RED dans ces cas-là. La fonction dans node-RED est la suivante :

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
Nous avons fait de même pour le capteur ECG-BPM. En effet, nous avons filtré les donnés reçus. Quand les valeurs sont en dessous de 49, nous ne les prenons pas. Nous renvoyons directement 0. Quand la valeur est supérieure à 50, nous renvoyons la valeur transmise.

````html
if(msg.payload > 50)
{
    return msg;
}


if(msg.payload < 49)
{
    msg.payload = 0;
    return msg;
}
````
Avec ce système, nous avons affiché des jauges (pour chaque capteur) qui nous permettent de suivre le rythme cardiaque mesuré. Nous avons fait le choix de mettre un code couleur afin que la jauge soit plus parlante pour l'utilisateur. Par conséquent, nous avons 4 couleurs, le noir (0-50 bpm), le vert (50-85 bpm), le jaune (85-140 bpm) et le rouge (140 bpm et plus). 
Node-RED gère l'activation de ces leds. En effet, quand la valeur de la moyenne du bpm/min est dans le vert de la jauge du capteur de pouls, nod-RED envoie comme message "vert" à arduino. Il en est de même pour la led jaune et la rouge. Lorsque la jauge indique une valeur se situant dans le jaune, il renvoie "jaune" et lorsqu'elle est dans le rouge, il renvoie "rouge". 

````html
let bpm = msg.payload;

let ledToLight = "";
if(bpm < 40)
{
    ledToLight = "none";
}
else if(bpm < 85)
{
    ledToLight = "green";
}
else if(bpm < 140)
{
    ledToLight = "yellow";
}
else if(bpm > 140)
{
    ledToLight = "red";
}

msg.payload = ledToLight;

return msg;
````
Sur le dashboard nous obtenons l'affichage suivant : 

<p align="center">
  <img src="https://github.com/user-attachments/assets/64b66d22-5ca5-4bea-9dc2-a2b13213449a" alt="Image centrée">
</p>

Une courbe est aussi disponible. Cette dernière nous permet de comparer les donner fournies par les deux capteurs. Grâce à cela, nous avons pu comparer la performance et les différences d'utilisation des deux capteurs.

<p align="center">
  <img src="https://github.com/user-attachments/assets/fa9bf4b6-7ea7-4265-8b06-ae87d78953da" alt="Image centrée">
</p>

Il a été mis en place un bouton dans le circuit électrique qui permet d'envoyer un signal à node-RED. Ce dernier sert à envoyer une liste vide au graphique afin que celui-ci se réinitialise.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9050591f-8d37-41e0-b225-d9c0d05c62d9" alt="Image centrée">
</p>

````html
msg.payload = [];
return msg;
````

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
    },
    {
        "id": "17ae38f505a3a4cb",
        "type": "mqtt in",
        "z": "57a3c3f5c98dbf58",
        "name": "SPO2/bpm",
        "topic": "homeTrainerCastres/Group1-B/Heartbeat",
        "qos": "2",
        "datatype": "auto-detect",
        "broker": "b58861acd4650756",
        "nl": false,
        "rap": true,
        "rh": 0,
        "inputs": 0,
        "x": 300,
        "y": 460,
        "wires": [
            [
                "3f50eae84dd49bb5"
            ]
        ]
    },
    {
        "id": "23256fd0eb75eb26",
        "type": "ui-gauge",
        "z": "57a3c3f5c98dbf58",
        "name": "Jauge pouls SPO2/BPM",
        "group": "bfbb15ba0bfd474b",
        "order": 3,
        "value": "payload",
        "valueType": "msg",
        "width": 3,
        "height": 3,
        "gtype": "gauge-half",
        "gstyle": "needle",
        "title": "Jauge pouls SPO2/BPM",
        "alwaysShowTitle": false,
        "floatingTitlePosition": "top-left",
        "units": "bpm/min",
        "icon": "",
        "prefix": "",
        "suffix": "",
        "segments": [
            {
                "from": "0",
                "color": "#000000",
                "text": "",
                "textType": "label"
            },
            {
                "from": "40",
                "color": "#5cd65c",
                "text": "",
                "textType": "label"
            },
            {
                "from": "85",
                "color": "#ffc800",
                "text": "",
                "textType": "label"
            },
            {
                "from": "120",
                "color": "#ea5353",
                "text": "",
                "textType": "label"
            }
        ],
        "min": 0,
        "max": "160",
        "sizeThickness": 16,
        "sizeGap": 4,
        "sizeKeyThickness": 8,
        "styleRounded": true,
        "styleGlow": false,
        "className": "",
        "x": 930,
        "y": 440,
        "wires": [
            []
        ]
    },
    {
        "id": "4eabad22ca2e3a21",
        "type": "mqtt in",
        "z": "57a3c3f5c98dbf58",
        "name": "ECG bpm",
        "topic": "homeTrainerCastres/Group1-B/ECG",
        "qos": "2",
        "datatype": "auto-detect",
        "broker": "b58861acd4650756",
        "nl": false,
        "rap": true,
        "rh": 0,
        "inputs": 0,
        "x": 320,
        "y": 540,
        "wires": [
            [
                "dc2bca734e64d20b"
            ]
        ]
    },
    {
        "id": "d679b624ca384fc3",
        "type": "mqtt in",
        "z": "57a3c3f5c98dbf58",
        "name": "Reset",
        "topic": "homeTrainerCastres/Group1-B/reset",
        "qos": "2",
        "datatype": "auto-detect",
        "broker": "b58861acd4650756",
        "nl": false,
        "rap": true,
        "rh": 0,
        "inputs": 0,
        "x": 1210,
        "y": 220,
        "wires": [
            [
                "6e3569cb8821fe7a"
            ]
        ]
    },
    {
        "id": "6e3569cb8821fe7a",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "Effacer",
        "func": "msg.payload = [];\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 1460,
        "y": 220,
        "wires": [
            [
                "59293a32f585c102"
            ]
        ]
    },
    {
        "id": "52612bbd408617e0",
        "type": "mqtt out",
        "z": "57a3c3f5c98dbf58",
        "name": "",
        "topic": "homeTrainerCastres/Group1-B/led",
        "qos": "",
        "retain": "",
        "respTopic": "",
        "contentType": "",
        "userProps": "",
        "correl": "",
        "expiry": "",
        "broker": "b58861acd4650756",
        "x": 1580,
        "y": 120,
        "wires": []
    },
    {
        "id": "9d7e06f4c513c3e9",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "Moyenne de 5 points",
        "func": "console.log(\"ICI \" + msg.payload);\n\nlet arrayValues = flow.get(\"arrayValues\");\n\nlet value = msg.payload;\n\narrayValues.push(value);\n\nconsole.log(arrayValues);\n\nlet arrLength = arrayValues.length; // 20\nlet stop = arrLength - 5; // 15\n\nconsole.log(\"Longueur du tableau : \" + arrLength);\nconsole.log(\"Longueur du tableau - 5 : \" + stop);\n\nlet average = 0;\n\nif(arrLength >= 5)\n{\n    let sum = 0;\n    for (let i = arrLength - 1; i > stop; i--)\n    {\n        console.log(i);\n        console.log(arrayValues[i]);\n        sum += arrayValues[i];\n    }\n\n    average = sum/5;\n\n    console.log(average);\n\n    // Envoie au chart\n    msg.payload = average;\n\n    return msg;\n}\n\nflow.set(\"arrayValues\", arrayValues);",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "// Le code ajouté ici sera exécuté une fois\n// à chaque démarrage du noeud.\nflow.set(\"arrayValues\", new Array(0, 0, 0, 0));",
        "finalize": "",
        "libs": [],
        "x": 800,
        "y": 260,
        "wires": [
            [
                "23256fd0eb75eb26",
                "28c6beb802a83341",
                "59293a32f585c102"
            ]
        ]
    },
    {
        "id": "28c6beb802a83341",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "Couleur LED à allumer en fonction du SPO2/BPM",
        "func": "let bpm = msg.payload;\n\nlet ledToLight = \"\";\nif(bpm < 40)\n{\n    ledToLight = \"none\";\n}\nelse if(bpm < 85)\n{\n    ledToLight = \"green\";\n}\nelse if(bpm < 140)\n{\n    ledToLight = \"yellow\";\n}\nelse if(bpm > 140)\n{\n    ledToLight = \"red\";\n}\n\nmsg.payload = ledToLight;\n\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 1150,
        "y": 120,
        "wires": [
            [
                "52612bbd408617e0"
            ]
        ]
    },
    {
        "id": "3f50eae84dd49bb5",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "Filtre SPO2-BPM",
        "func": "\nif(msg.payload >= 50)\n{\n    return msg;\n}\nif (msg.payload == -1){\n    msg.payload = 0;\n    return msg;\n}\n",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 530,
        "y": 460,
        "wires": [
            [
                "9d7e06f4c513c3e9"
            ]
        ]
    },
    {
        "id": "a067650195389c7f",
        "type": "ui-gauge",
        "z": "57a3c3f5c98dbf58",
        "name": "Jauge pouls ECG",
        "group": "bfbb15ba0bfd474b",
        "order": 2,
        "value": "payload",
        "valueType": "msg",
        "width": 3,
        "height": 3,
        "gtype": "gauge-half",
        "gstyle": "needle",
        "title": "Jauge pouls ECG",
        "alwaysShowTitle": false,
        "floatingTitlePosition": "top-left",
        "units": "bpm/min",
        "icon": "",
        "prefix": "",
        "suffix": "",
        "segments": [
            {
                "from": "0",
                "color": "#000000",
                "text": "",
                "textType": "label"
            },
            {
                "from": "40",
                "color": "#5cd65c",
                "text": "",
                "textType": "label"
            },
            {
                "from": "85",
                "color": "#ffc800",
                "text": "",
                "textType": "label"
            },
            {
                "from": "120",
                "color": "#ea5353",
                "text": "",
                "textType": "label"
            }
        ],
        "min": 0,
        "max": "160",
        "sizeThickness": 16,
        "sizeGap": 4,
        "sizeKeyThickness": 8,
        "styleRounded": true,
        "styleGlow": false,
        "className": "",
        "x": 1070,
        "y": 620,
        "wires": [
            []
        ]
    },
    {
        "id": "59293a32f585c102",
        "type": "ui-chart",
        "z": "57a3c3f5c98dbf58",
        "group": "e389dabd1715d00a",
        "name": "",
        "label": "Les Courbes SPO2-BPM et BPM-ECG",
        "order": 1,
        "chartType": "line",
        "category": "topic",
        "categoryType": "msg",
        "xAxisLabel": "",
        "xAxisProperty": "",
        "xAxisPropertyType": "timestamp",
        "xAxisType": "time",
        "xAxisFormat": "",
        "xAxisFormatType": "auto",
        "xmin": "",
        "xmax": "",
        "yAxisLabel": "",
        "yAxisProperty": "payload",
        "yAxisPropertyType": "msg",
        "ymin": "",
        "ymax": "",
        "bins": 10,
        "action": "append",
        "stackSeries": false,
        "pointShape": "circle",
        "pointRadius": 4,
        "showLegend": true,
        "removeOlder": 1,
        "removeOlderUnit": "3600",
        "removeOlderPoints": "",
        "colors": [
            "#0095ff",
            "#ff0000",
            "#ff7f0e",
            "#2ca02c",
            "#a347e1",
            "#d62728",
            "#ff9896",
            "#9467bd",
            "#c5b0d5"
        ],
        "textColor": [
            "#666666"
        ],
        "textColorDefault": true,
        "gridColor": [
            "#e5e5e5"
        ],
        "gridColorDefault": true,
        "width": 6,
        "height": 8,
        "className": "",
        "interpolation": "linear",
        "x": 1470,
        "y": 400,
        "wires": [
            []
        ]
    },
    {
        "id": "dc2bca734e64d20b",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "Filtre ECG-BPM",
        "func": "\nif(msg.payload > 50)\n{\n    return msg;\n}\n\n\nif(msg.payload < 20)\n{\n    msg.payload = 0;\n    return msg;\n}\n\n",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 680,
        "y": 620,
        "wires": [
            [
                "59293a32f585c102",
                "a067650195389c7f"
            ]
        ]
    },
    {
        "id": "b58861acd4650756",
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
        "id": "bfbb15ba0bfd474b",
        "type": "ui-group",
        "name": "SPO2 + BPM / ECG",
        "page": "f8170f25e1a23c4e",
        "width": 6,
        "height": 1,
        "order": 1,
        "showTitle": true,
        "className": "",
        "visible": "true",
        "disabled": "false",
        "groupType": "default"
    },
    {
        "id": "e389dabd1715d00a",
        "type": "ui-group",
        "name": "Graphique",
        "page": "f8170f25e1a23c4e",
        "width": 6,
        "height": 1,
        "order": 2,
        "showTitle": true,
        "className": "",
        "visible": "true",
        "disabled": "false",
        "groupType": "default"
    },
    {
        "id": "f8170f25e1a23c4e",
        "type": "ui-page",
        "name": "Capteurs cardiaque",
        "ui": "b3e415aafd975bbb",
        "path": "/page1",
        "icon": "home",
        "layout": "grid",
        "theme": "5f5f5437f2e99cee",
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
        "visible": "true",
        "disabled": "false"
    },
    {
        "id": "b3e415aafd975bbb",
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
        "id": "5f5f5437f2e99cee",
        "type": "ui-theme",
        "name": "Default Theme",
        "colors": {
            "surface": "#dcc4a5",
            "primary": "#cba25c",
            "bgPage": "#ceaaa8",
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
        "id": "bc72aef9bef3a6c9",
        "type": "global-config",
        "env": [],
        "modules": {
            "@flowfuse/node-red-dashboard": "1.29.0"
        }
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
  <img src="https://github.com/user-attachments/assets/acc19a93-2ba0-4e32-bf4d-439149822273" alt="Image centrée">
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

Pour le capteur ECG-BPM, nous sommes obligés de retraiter les données. En effet, nous recevons des données Hertz de ce capteur et non des BPM/min. Afin de recevoir une valeur que nous pouvons comparer avec le premier capteur, il faut faire une conversion avant d'envoyer la valeur dans node-red. Pour cela, nous avons les fonctions suivantes :


<details>
<summary>Afficher le code</summary>

<pre style="max-height:200px; overflow:auto;">
<code>
// ====================== TRAITEMENT ECG PRINCIPAL ======================
void processECG()
{
  // Temps actuel en millisecondes depuis le démarrage du microcontrôleur
  unsigned long currentTime = millis();

  // ===== ÉCHANTILLONNAGE DU SIGNAL ECG (100 Hz) =====
  // On lit le signal ECG toutes les ecgSampleInterval millisecondes
  if (currentTime - lastECGSampleTime >= ecgSampleInterval)
  {
    // Mise à jour du temps du dernier échantillon
    lastECGSampleTime = currentTime;

    // ===== LECTURE ET FILTRAGE DU SIGNAL =====
    // Lecture brute du signal analogique provenant du capteur ECG
    int ecgRaw = analogRead(ecgPin);

    // Filtrage par moyenne mobile pour réduire le bruit
    ecgFiltered = filterECGSignal(ecgRaw);

    // ===== MISE À JOUR DU SEUIL ADAPTATIF =====
    // Le seuil s’adapte automatiquement à l’amplitude du signal ECG
    updateThreshold(ecgFiltered);

    // ===== CALCUL DU TEMPS DEPUIS LE DERNIER BATTEMENT =====
    // Sert à déterminer la période cardiaque
    unsigned long timeSinceLastBeat = currentTime - lastBeat;

    // ===== DÉTECTION DU DÉBUT D’UN BATTEMENT =====
    // Détection du passage du signal au-dessus du seuil (front montant)
    if (!beatDetected && ecgFiltered > threshold && ecgPrevious <= threshold)
    {
      // Vérifie que l’intervalle minimal entre battements est respecté
      // (évite les faux positifs et le bruit)
      if (timeSinceLastBeat > MIN_BEAT_INTERVAL)
      {
        // Un battement potentiel est détecté
        beatDetected = true;

        // Initialisation de la valeur du pic
        peakValue = ecgFiltered;
      }
    }

    // ===== SUIVI DU PIC ECG =====
    if (beatDetected)
    {
      // Tant que le signal monte, on met à jour la valeur du pic
      if (ecgFiltered > peakValue)
      {
        peakValue = ecgFiltered;
      }
      // ===== FIN DU PIC (DESCENTE SOUS LE SEUIL) =====
      else if (ecgFiltered < threshold)
      {
        // Battement confirmé : un cycle ECG complet est détecté
        if (lastBeat > 0 && timeSinceLastBeat < MAX_BEAT_INTERVAL)
        {
          // Conversion période → BPM
          // 60000 ms = 1 minute
          int instantBPM = 60000 / timeSinceLastBeat;

          // Calcul du BPM moyen (moyenne glissante)
          currentBPM = calculateAverageBPM(instantBPM);

          // Affichage debug
          Serial.print(">>> BATTEMENT! BPM instant: ");
          Serial.print(instantBPM);
          Serial.print(" | BPM moyen: ");
          Serial.println(currentBPM);
        }

        // Mise à jour du temps du dernier battement détecté
        lastBeat = currentTime;

        // Réinitialisation de l’état de détection
        beatDetected = false;
      }
    }

    // Sauvegarde de la valeur filtrée précédente
    // Utile pour détecter le franchissement du seuil
    ecgPrevious = ecgFiltered;
  }

  // ===== PUBLICATION MQTT DU BPM =====
  // Envoi du BPM toutes les ecgPublishInterval millisecondes
  if (currentTime - lastECGPublishTime >= ecgPublishInterval)
  {
    lastECGPublishTime = currentTime;

    if (currentBPM > 0)
    {
      // Conversion du BPM en message MQTT
      String bpmMessage = String(currentBPM);
      mqtt_client.publish(mqtt_ecg, bpmMessage.c_str());

      // Affichage de confirmation
      Serial.print("ECG BPM publié: ");
      Serial.println(currentBPM);
    }
    else
    {
      // Aucun battement valide détecté pour le moment
      Serial.println("ECG: En attente de battements...");
      Serial.println(0 + " bpm/min");
    }
  }
}
</code>
</pre>

</details>

* Cette fonction va lire une valeur analogique du capteur ECG via la broche ecgPin avec :

````html
int ecgRaw = analogRead(ecgPin);
````
C’est un signal brut, valeur entre 0 et 1023, échantillonné à 100 Hz (ecgSampleInterval = 10 ms).

* Ce signal est ensuite filtré par la fonction :

````html
ecgFiltered = filterECGSignal(ecgRaw);
````

* La fréquence cardiaque (BPM) est calculée dans processECG() en détectant les pics du signal filtré et en mesurant le temps entre deux battements :

````html
int instantBPM = 60000 / timeSinceLastBeat;
````

* La ligne précise qui permet la transformation de Hertz en bpm est:

````html
int instantBPM = 60000 / timeSinceLastBeat;
````
En effet:
````html
timeSinceLastBeat = temps entre deux pics ECG (en millisecondes)
````
On a, 60 000 ms = 1 minute
Donc : BPM = 60 000 / période (ms)
Grâce à ça, nous faisons la conversion fréquence → BPM. Ensuite, calculateAverageBPM() stabilise la valeur en faisant la moyenne.

### Faire la moyenne des valeurs transmise par le capteur ECG-BPM

Nous avons fait le choix de faire la moyenne des 5 dernières valeurs pour chaque capteur à un endroit différent. En effet, afin d'observer quelle solution était la plus optimale, nous avons développé ces 2 fonctions à des endroits différents (code arduino / node-red) en fonction d'un capteur. Le capteur SPO2-BPM possède le calcul de ça moyenne dans le node-red, tandis que le calcul de la moyenne du capteur ECG-BPM se situe directement dans le code. Ce calcul est fait grâce au code suivant : 

<details>
<summary>Afficher le code</summary>

<pre style="max-height:200px; overflow:auto;">
<code>
// ====================== CALCUL DU BPM MOYEN ======================
// Cette fonction calcule une moyenne glissante des BPM reçus
// afin de lisser les variations et éliminer le bruit.
int calculateAverageBPM(int newBPM)
{
  // ===== FILTRAGE DES VALEURS ABERRANTES =====
  // Ignore les BPM physiologiquement irréalistes
  // (en dessous de 30 BPM ou au-dessus de 200 BPM)
  if (newBPM < 30 || newBPM > 200)
  {
    // On conserve le dernier BPM valide calculé
    return currentBPM;
  }

  // ===== AJOUT DU BPM DANS LE BUFFER =====
  // Tant que le buffer n’est pas plein, on ajoute les nouvelles valeurs
  if (bpmCount < BPM_BUFFER_SIZE)
  {
    // Ajout à la somme totale pour la moyenne
    bpmSum += newBPM;

    // Stockage du BPM dans le buffer circulaire
    bpmBuffer[bpmBufferIndex] = newBPM;

    // Incrément du nombre de valeurs prises en compte
    bpmCount++;
  }
  else
  {
    // ===== BUFFER PLEIN : MISE À JOUR DE LA MOYENNE =====
    // Retrait de l’ancienne valeur et ajout de la nouvelle
    bpmSum = bpmSum - bpmBuffer[bpmBufferIndex] + newBPM;

    // Remplacement de l’ancienne valeur par la nouvelle
    bpmBuffer[bpmBufferIndex] = newBPM;
  }

  // ===== MISE À JOUR DE L’INDEX DU BUFFER =====
  // Permet de parcourir le buffer de manière circulaire
  bpmBufferIndex = (bpmBufferIndex + 1) % BPM_BUFFER_SIZE;

  // ===== CALCUL DE LA MOYENNE =====
  // Moyenne arithmétique des BPM stockés
  return bpmSum / bpmCount;
}
</code>
</pre>

</details>
Ce code commence par filtrer les valeur abérente grace à c'est deux lignes :

````html
if (newBPM < 30 || newBPM > 200)
{
  return currentBPM;
}
````

Puis la fonction va stocker dans un buffer les 5 dernières valeurs :

````html
const int BPM_BUFFER_SIZE = 5;
int bpmBuffer[BPM_BUFFER_SIZE];
````

Puis va calculer la moyenne glissante grace à cette ligne :

````html
return bpmSum / bpmCount;
````

Pour résumer, la fonction de moyenne pour le capteur ECG "calculateAverageBPM" prend des BPM instantanés, élimine les valeurs aberrantes et calcule une moyenne glissante sur les derniers battements.

### Gestion des leds

Node-red envoie un signal afin que le code allume des leds. Dans notre code, nous gérons cela grâce à la fonction "mqttCallback(...)" que nous pouvons retrouver ci-dessous : 
<details>
<summary>Afficher le code</summary>

<pre style="max-height:200px; overflow:auto;">
<code>
void mqttCallback(char *topic, byte *payload, unsigned int length)
{
  // Affiche le topic sur lequel un message MQTT a été reçu
  Serial.print("Message received on topic: ");
  Serial.println(topic);

  // Conversion du payload (tableau de bytes) en String
  Serial.print("Message:");
  String messageTemp;
  for (int i = 0; i < length; i++)
  {
    messageTemp += (char)payload[i]; // chaque byte du payload est ajouté au message
  }
  Serial.println(messageTemp);
  Serial.println("-----------------------");

  // Vérifie si le topic reçu correspond au topic de contrôle des LEDs
  if (String(topic) == String(mqtt_led))
  {
    // Commande pour allumer la LED verte et éteindre les autres
    if (messageTemp == "green")
    {
      digitalWrite(greenLedPin, HIGH);
      digitalWrite(yellowLedPin, LOW);
      digitalWrite(redLedPin, LOW);
    }
    // Commande pour allumer la LED jaune et éteindre les autres
    else if (messageTemp == "yellow")
    {
      digitalWrite(yellowLedPin, HIGH);
      digitalWrite(greenLedPin, LOW);
      digitalWrite(redLedPin, LOW);
    }
    // Commande pour allumer la LED rouge et éteindre les autres
    else if (messageTemp == "red")
    {
      digitalWrite(redLedPin, HIGH);
      digitalWrite(greenLedPin, LOW);
      digitalWrite(yellowLedPin, LOW);
    }
    // Commande pour éteindre toutes les LEDs
    else if (messageTemp == "none")
    {
      digitalWrite(yellowLedPin, LOW);
      digitalWrite(greenLedPin, LOW);
      digitalWrite(redLedPin, LOW);
    }
  }
}

</code>
</pre>

</details>

Nous pouvons voir que tous les blocs de condition des leds fonctionnent sur le même principe. En effet, si on prend un bpm à 75, node-red envoie le message "green". Nous retrouvons ce message stocké dans la variable "messageTemp". Dans ce cas là, la led verte s'allume est les deux autres sont éteintes. Si la valeur de "messageTemp" change, alors la couleur de la led sera celle de la led appelée et les autre seront éteintes. 

````html
if (messageTemp == "green")
    {
      digitalWrite(greenLedPin, HIGH);
      digitalWrite(yellowLedPin, LOW);
      digitalWrite(redLedPin, LOW);
    }
````

Si la valeur des bpm est 0, aucune leds n'est allumée car le message transmis par node-red est "none".

## Démo en vidéo

Une démonstration en vidéo est disponible si besoin. Dessus, nous pouvons voir l'utilisation des capteurs qui interagissent avec Node-red et inversement. Nous voyons aussi le fonctionnement du bouton et son utilité dans ce montage.



