![Leaflet Bomb Logo](http://leafletbomb.io/wp-content/uploads/2017/10/Export_1.png)

***

# Welcome to the Leaflet Bomb Wiki!

## Getting Started

### Installing Dependencies

First, you will need to have nodejs, npm, and meteor installed:

#### On Ubuntu/elementaryOS

Installed node.js:

```
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Install Meteor:

```
curl https://install.meteor.com/ | sh
```

Run the following command to make sure npm (node package manager) installed correctly:

`npm -v`

You should get a version that is displayed such as: 

`3.10.10`

If you didn't run the following command:

`sudo apt install npm`

Next clone the Leaflet Bomb repository:

`git clone git@github.com:LeafletBomb/leafletbomb.git`

Enter the leafletbomb directory that should now be on your machine, and run these two commands:

```
meteor npm install
meteor update
```

The you can run the startup script to run the application:

`./startup.sh`

Then you can head over to http://localhost:3000 to play with Leaflet Bomb!

See video below for demonstration:

[![asciicast](https://asciinema.org/a/142383.png)](https://asciinema.org/a/142383)