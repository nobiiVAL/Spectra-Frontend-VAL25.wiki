# Installation using Yarn

## Prerequisites

Before proceeding, please install the following:

* [Node.js](https://nodejs.org/en/download)
* [Git for Windows](https://git-scm.com/downloads/win)
* [The Spectra Client](https://valospectra.com/download)

## Installation

Once these have been installed, go ahead and follow these steps:
1. Open your Windows Explorer and find the place you'd like to install the frontend. This can be anywhere (your Desktop, Documents, etc.). Once you've got the location, copy it as a path.

2. Open up an **administrator** PowerShell or Command Prompt window by going to your Windows Search (Win + S) and typing "cmd", then right clicking on the result and clicking "Open as administrator." You'll want to type the following:

```
cd [YOUR FILE PATH]
```

then,

```
git clone https://github.com/itsnobii/Spectra-Frontend-VCT25.git
```

and lastly,

```
cd Spectra-Frontend-VCT25
```

3. Your next step is to install Yarn, and you can do so by typing:
```
npm install -g yarn
```

4. Enable Corepack by typing:
```
corepack enable
```

5. Install the necessary dependencies by typing:
```
yarn install
```

6. Lastly, start the frontend by typing
```
yarn start
```

## Adjusting the config

If you'd like to adjust certain settings in the frontend, locate the config file in `public\assets\config\config.json`. This is where you can tweak things to make them look how you want.

_Note: It's important to change the serverEndpoint if you're hosting the Spectra server locally! To do this, change the serverEndpoint to `http://localhost:5200`. If you aren't running the server locally, you can skip this and leave that value as-is._