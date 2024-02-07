<!----------------------------------------------------- TABLE OF CONTENTS ---------------------------------------------------------->
<details open="open">
  <summary><h2 style="display: inline-block"> Table of Contents </h2></summary>
  <ol>
    <li>
      <a href="#set-up-the-development-environment"> Set up the Development environment </a>
      <ul>
        <li><a href="#install-node-and-npm"> Install node and npm </a></li>
        <li><a href="#install-yarn"> Install Yarn </a></li>
        <li><a href="#run-cytoscape-web-on-your-local-machine">  Run Cytoscape-Web on your local machine </a></li>
      </ul>
    </li>
    <li>
      <a href="#get-familier-with-the-cytoscape-web"> Get familier with the Cytoscape-Web </a>
      <ul>
        <li><a href="#introduction-to-the-code-base"> Introduction to the code base </a></li>
      </ul>
    </li>
  </ol>
</details>

<!--------------------------------------------- Set up the Development environment ------------------------------------------------------>

## Set up the Development environment
### Install node and npm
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


### Install Yarn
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

### Run Cytoscape-Web on your local machine
To get Cytoscape-web up and running locally, please follow these steps:

**1. Prepare Your Workspace:**
* Choose a directory where you want to store the Cytoscape-web codebase. Navigate to this directory in your terminal or command prompt.

**2. Clone the Repository:**
* Run the following command in the terminal: `git clone https://github.com/cytoscape/cytoscape-web`.
* The above command creates a new folder named `cytoscape-web` containing the project files. Now you need to change into the newly cloned repository's directory by running `cd cytoscape-web`.

**3. Install dependencies**
* Install the project's dependencies using Yarn: `yarn install`.

**4. Start the Development Server**
* Once the dependencies are installed, you can start the development server with the command `yarn dev`.

**5. Access the application**
* Open your web browser and navigate to `localhost:5500`. This address connects to the development server running on your machine.

## Get familier with the Cytoscape-Web
### Introduction to the code base
```
├─ 📁data
    ├─ 📄empty-db.json                      # Empty database example
├─ 📁docs
    ├─ 📄testing.md
├─ 📁netlify
    ├─ 📄redirects
├─ 📁node_modules                           # Dependencies and libraries
    ├─ 📄...
├─ 📁src                                    # Main code base
    ├─ 📁assests                            # Static icons, images, color palettes are stored here--------------------
        ├─ 📄...
    ├─ 📁components
        ├─ 📄...
    ├─ 📁features
        ├─ 📄...
    ├─ 📁models
        ├─ 📄...
    ├─ 📁store
        ├─ 📄...
    ├─ 📁utils
        ├─ 📄...
    ├─ 📄...
├─ 📁test
    ├─ 📄...
├─ 📁unittest
    ├─ 📄...
├─ 📄.gitignore
├─ 📄README.md
```


## Examples of extending the features
### Add a new menu item

### Using that new menu item to create a network
