## Set up the Development environment
### a. Install node and npm
**For Linux**
1. Update your package repository: 
* Run `sudo apt update`

2. Install Node.js and npm: 
* Run `sudo apt install nodejs` AND
* Run `sudo apt install npm`

3. Verify the installation: 
* Run `node --version` (Must be **>= 16.8.0**) AND
* Run `npm --version`

**For Mac**
1. Install Homebrew: 
* Run `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

2. Install Node.js and npm: 
* Run `brew install node`

3. Verify the installation: 
* Same as in the Linux case.

**For Windows**

1. Download the Windows Installer: 
* Visit [the Node.js website]( https://nodejs.org/ ) and download the Windows Installer. 
* Run the installer and follow the prompts to install Node.js and npm.

2. Verify the installation: 
* Same as in the Linux case(Run the commands in a command prompt or PowerShell).


### b. Install Yarn
**For Linux**
1. Configure the Yarn repository: 

* Run `curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -` AND 
* Run `echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list`

2. Verify the installation:
* Run `yarn --version`(Must be **>=1.22.11**)

**For Mac**
1. Install Yarn: 
* Via Homebrew: `brew install yarn` OR
* Via npm: `npm install --global yarn`

2. Verify the installation: 
* Same as in the Linux case.

**For Windows**
1. Install Yarn via npm
* Run `npm install --global yarn`

2. Verify the installation: 
* Same as in the Linux case.

### c. 
## Get familier with the Cytoscape Web

## Examples of extending the features
### 