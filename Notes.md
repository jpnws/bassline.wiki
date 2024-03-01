# Notes

> Environment: WSL Ubuntu

## Install Bun on WSL Ubuntu w/ Bash

1. `sudo apt update`
2. `sudo apt install zip`
3. `curl -fsSL https://bun.sh/install | bash`
4. `source /home/uname/.bashrc`
5. `bun`

## Git checkout and pull from origin

1. `git checkout <branch>`
2. `git pull origin <branch>`

## Create a new git branch

1. `git checkout -b <new-feature>`

## Git status, add, and commit

1. `git status`
2. `git add <some-file>`
3. `git commit`

## Install NVM and Node, then install Node LTS

1. `sudo apt install curl`
2. `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash`
3. `source ~/.bashrc`
4. `nvm install --lts`