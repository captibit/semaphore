# semaphore

Install Dependecies
Packages:

```

sudo apt-get update && sudo apt-get upgrade -y

sudo apt install curl screen iptables build-essential git wget lz4 jq make gcc nano automake autoconf tmux htop nvme-cli libgbm1 pkg-config libssl-dev libleveldb-dev tar clang bsdmainutils ncdu unzip libleveldb-dev ca-certificates  -y

```

Install NVM
```

curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source .bashrc

```

Install Node.js 18

```
nvm install 18 
nvm use 18
source ~/.bashrc
```

Install Ceremony

Step 1. Create a directory in your home folder to run the ceremony from:
```
mkdir ~/trusted-setup && cd ~/trusted-setup
```
Step 2: Install CLI:
```
npm install -g @p0tion/phase2cli
```
Step 3: Authenticate with GitHub:
To contribute to the ceremony, you’ll need a legit GitHub account.

Run this command in your terminal:
```
phase2cli auth
```

This will prompt you to open a browser and visit https://github.com/login/device
Copy the provided auth code in terminal and paste in the auth page . Click "Authorize" to continue.
Contribute Ceremony
Open a screen
Open a screen so the ceremony keeps going in the background—might take hours before it’s your turn.

Screen is useful for VPS, not WSL. If you close the terminal in WSL, your screen session is killed

```
screen -S semaphore
```

Contribute to the ceremony
```
phase2cli contribute -c semaphore-binary-merkle-root-fix
```

