### Example for fw1
* sudo curl -s https://deb.frrouting.org/frr/keys.asc | sudo apt-key add -
* sudo FRRVER="frr-stable"
* sudo echo deb https://deb.frrouting.org/frr $(lsb_release -s -c) $FRRVER | sudo tee -a /etc/apt/sources.list.d/frr.list
* sudo apt update && sudo apt install frr frr-pythontools