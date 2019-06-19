Im folgenden Beispiel wird die Einrichtung an Hand eines Raspberry PI 3 mit bereits installiertem Rasbian beschrieben.

# Basic installationRaspberry
Basis ist eine Standard Rasbian Stretch Lite installation
* Download Rasbian: https://cras.raspberrypi.org/downloads/raspbian/

Nach der Ersteinrichtung folgt die Anpassung:

```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install vim
sudo apt-get install nano
```

## Installation von git
```
sudo apt-get update
sudo apt-get install git
```

## Installation von node.js
```
sudo apt-get update
curl -sL https://deb.nodesource.com/setup_11.x | sudo -E bash -
sudo apt-get install -y nodejs
node -v
```