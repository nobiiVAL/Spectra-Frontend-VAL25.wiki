# Installation using Docker Desktop

## Prerequisites

Before proceeding, please install the following:

* [Docker Desktop](https://www.docker.com/products/docker-desktop/)
* [Git for Windows](https://git-scm.com/downloads/win)
* [The Spectra Client](https://valospectra.com/download)

_Note: A Docker account is **not** required, but can help you as far as saving your projects._

## Installation

Once these have been installed, go ahead and follow these steps:
1. Open your Windows Explorer and find the place you'd like to install the frontend. This can be anywhere (your Desktop, Documents, etc.). Once you've got the location, copy it as a path.
2. Open up a PowerShell or Command Prompt window by going to your Windows Search (Win + S) and typing "cmd". You'll want to type the following:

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

3. Make a directory inside this folder titled "config", and within that directory, create a new text file. Rename this file "config.json" (remove the .txt).

4. Fill the .json file with the following:

```
{
  "serverEndpoint": "https://na.valospectra.com:5200",
  "redirectUrl": "https://valospectra.com",
  "sponsorImageUrls": ["/assets/misc/logo.webp"],
  "sponsorImageRotateSpeed": 5000,
  "attackerColorPrimary": "#b82e3c",
  "attackerColorSecondary": "#ff4557",
  "attackerColorShieldCurrency": "#ff838f",
  "defenderColorPrimary": "#25ac79",
  "defenderColorSecondary": "#61eab6",
  "defenderColorShieldCurrency": "#61eab6",
  "showEventName: true,
  "eventName": "Spectra Invitational 2025"
}
```

_Note: The serverEndpoint is actually important to change depending on what you're doing! If you're hosting a server locally, you'll have to change it to say_ `http://localhost:5200`. _Otherwise, you can leave it as-is._

Make sure to save the file!

5. Go ahead and open Docker Desktop. You can skip signing in if you want, but whatever you choose, just get to the dashboard. Open the PowerShell/Command Prompt that you had open earlier and type
```
docker-compose up -d
```

You should now see that the frontend has been started! The default port is most likely `3000`, but you can choose whatever port you want.