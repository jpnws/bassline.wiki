# Notes

> Environment: WSL Ubuntu LTS v22

## Install Bun on WSL Ubuntu w/ Bash

1. `sudo apt update`
2. `sudo apt install zip`
3. `curl -fsSL https://bun.sh/install | bash`
4. `source /home/uname/.bashrc`
5. `bun`

## Change WSL user password

1. `wsl -u root` on Windows Terminal.
2. `passwd <username>` - `<username>` = ubuntu username
3. Type in new password.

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

## Set up postgres

1. `sudo apt install postgresql`
2. `sudo service postgresql start`
3. `sudo -u postgres psql`

```
postgres=# ALTER USER postgres PASSWORD '<postgres-password>';
```

## Accessing `psql` prompt from normal terminal session

This command switches to the `postgres` system user on Linux for the duration of the `psql` prompt session.

```
sudo -u postgres psql
```

## Postgres Commands inside `psql` prompt

1. `\q` to quit prompt.
2. `\l` to list all databases.
3. `\c <db-name>` to switch DB to `<db-name>`.
