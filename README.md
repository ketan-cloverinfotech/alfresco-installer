# alfresco-installer
### Step 1: install Node.js + Yeoman + generator
```
# Install Node LTS (use any method you prefer). Example with nvm:
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
nvm install --lts

# Required for Node 16+ terminals
export NODE_OPTIONS=--openssl-legacy-provider

npm i -g yo generator-alfresco-docker-installer

```
###
