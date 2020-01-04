### Example for fw1
1. curl -s https://deb.frrouting.org/frr/keys.asc | sudo apt-key add -
2. FRRVER="frr-stable"
3. echo deb https://deb.frrouting.org/frr $(lsb_release -s -c) $FRRVER | sudo tee -a /etc/apt/sources.list.d/frr.list
4. sudo apt update && sudo apt install frr frr-pythontools