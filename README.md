### Installation Guide

```aiignore
sudo apt update && sudo apt upgrade
```

```aiignore
sudo apt install curl
```

```aiignore
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
```

```aiignore
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
```

```aiignore
nvm install --lts
```