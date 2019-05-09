# DIMENSIONNEUSE V1.0.0 _by WAO_

Project under Creative Commons Licence CC-BY


The Dimensionneuse is a device that aims at acquiring an object's dimensions in order to categorize random materials. It is being developped by WAO and WOMA.

## THE BIG PICTURE

### Why to use the Dimensionneuse ?

The idea behind the Dimensionneuse is to create a device that would allow us to reference wasted materials. Our goal is to encourage reusability of materials as far as architecture, design, and Building Information Modeling (BIM) are concerned.  
![The Reuse cycle](https://image.noelshack.com/fichiers/2019/19/2/1557223126-construction-site-udr-scheme-plan-de-travail-1.png)

### How it works

The Dimensionneuse is part of a complex process :
![Referencing objects](https://image.noelshack.com/fichiers/2019/19/2/1557229173-diagramme-re-store-seoul-2019-plan-de-travail-1-plan-de-travail-1.png)

### Step 1:

First, we acquire a stock of random objects of different materials, whether from a construction site or ruins. We first make sure if a material can be reused, before going forward. 

![Step 1](https://image.noelshack.com/fichiers/2019/19/2/1557232987-dimn-01-n.png)

### Step 2:

Then, we create a barcode for each object to be stored in the database.

![Step 2](https://image.noelshack.com/fichiers/2019/19/2/1557231483-eegegeh.png)

### Step 3:

At this point, we can use the Dimensionneuse; it will measure each object and the code will define it's material, type of volume, and location.

![Step 3](https://image.noelshack.com/fichiers/2019/19/2/1557231485-dimn-03-n.png)

### Step 4:

The script will send the object's data (ID, x y z dimensions, material type, type of volume, location...) to a database on a remote server (localhost or local network).  

![Step 4](https://image.noelshack.com/fichiers/2019/19/2/1557231487-dimn-04-n.png)

### Step 5:

Finally, based on the created database, there will be plugins and a market place allowing anyone to create something with reused materials (such as furniture or interriors).

![Step 5](https://image.noelshack.com/fichiers/2019/19/2/1557231489-czcz.png)

## HOW TO SETUP

### What you need to buy and to install

### 1. What you'll need

In order to create your own Dimensionneuse, you'll need to buy a couple things.
First, you'll need a computer to controll your Dimensionneuse. Whether it is a Windows pc or a Raspberry Pi is up to you, both are great ! Nevertheless, I recommend you to use a Raspberry Pi, which could also be used later as a server for your database.
Then, you'll need a board en sensors. As far as the board is concerned, I recommend the [Arduino UNO](https://store.arduino.cc/arduino-uno-rev3). You may buy any sensor you want on [this list](http://johnny-five.io/api/proximity/); which will later be used to measure objects on your analysis surface thanks to [Johnny-Five](http://johnny-five.io/). 
You will also need to buy a [breadboard](https://www.adafruit.com/product/64), a [button ](https://fr.rs-online.com/web/p/products/6820866/?grossPrice=Y&cm_mmc=FR-PLA-DS3A-_-google-_-PLA_FR_FR_Interrupteurs-_-Microrupteurs_Et_Accessoires%7CMicrorupteurs-_-PRODUCT_GROUP&matchtype=&pla-627939412683&gclid=CjwKCAjw2cTmBRAVEiwA8YMgzY3jNNaIFsAWdqFI4oOI0nmJUn8b5fs4FjRPnIOkWigJWFTOddzouhoCFlsQAvD_BwE&gclsrc=aw.ds), some wires and a soldering iron. An ethernet cable is also recommended.

![Prototype](https://image.noelshack.com/fichiers/2019/19/2/1557231075-photo-2019-01-30-16-35-37.jpg)

### 2. What to build for yourself

You'll need to build your own analysis surface. You may create one from scratch, but using an existing surface (for instance like a table) will also do the trick. However, should you want to create a custom analysis surface, here is a litlle blueprint to help you :  
![Exemple of analysis surface for the Dimensionneuse](https://image.noelshack.com/fichiers/2019/19/2/1557223151-dimensionneuse-02-02.png)


![V1.0.0 of the Dimensionneuse](https://image.noelshack.com/fichiers/2019/19/2/1557232505-v-ogrwevp922bukj4przjwdh1oip-1-hwj7kmpzi1kwbwcoo-mrergmzldx5cycue6ly0upczjteu91yh964ntcoqoh82rnbtnhyojv2sfl9trczhrlsvs-nygfwvc7uqrrchib80mqbeabozidgm-6h2i7sjl1e5bdfatmmowda3k9wngfzz8raff5jq32h8vsh7hdknijba7ddyhkj.jpg)

### 3. Node.js and Node Package Manager (NPM)

You will need to install Node, NPM, and a couple Node packages to use the Dimensionneuse. If you are on Raspberry, you will need to do a sudo apt-get install or download the ARM version you need. All links are available [here](https://nodejs.org/en/download/).   
Using the console (whether you are on Raspberry Pi or Windows/ Mac), you may verify if Node.js and NPM are correctly installed doing a node -v and npm -v. it sould prompt Node and NPM versions; if not, you've not correctly install Node.

After having installed Node and NPM, you must install these packages : [Readline-sync](https://www.npmjs.com/package/readline-sync), [Johnny-Five](https://www.npmjs.com/package/johnny-five), and depending of the database you'll want to use, [PostgreSQL](https://www.npmjs.com/package/pg)
or [MySQL](https://www.npmjs.com/package/mysql). As far as the databases are concerned, we'll see below how to install and setup them. 

### 4. PostgreSQL

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec sit amet tortor eu nisl suscipit dictum non at magna. Nam volutpat lacus quis justo ultricies maximus. Nullam non justo quis sapien mollis sodales vel a leo. Duis viverra cursus vestibulum. In tincidunt ullamcorper orci, vel maximus ex suscipit vitae. Vestibulum pretium diam non lectus pretium lobortis. Quisque mollis porta fringilla. Sed finibus laoreet tellus id efficitur. Curabitur id lectus purus. Nunc tincidunt dictum sagittis. Curabitur odio quam, suscipit in lacinia vitae, vestibulum et augue. Aenean et lacinia justo. 

### 5. MySQL

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec sit amet tortor eu nisl suscipit dictum non at magna. Nam volutpat lacus quis justo ultricies maximus. Nullam non justo quis sapien mollis sodales vel a leo. Duis viverra cursus vestibulum. In tincidunt ullamcorper orci, vel maximus ex suscipit vitae. Vestibulum pretium diam non lectus pretium lobortis. Quisque mollis porta fringilla. Sed finibus laoreet tellus id efficitur. Curabitur id lectus purus. Nunc tincidunt dictum sagittis. Curabitur odio quam, suscipit in lacinia vitae, vestibulum et augue. Aenean et lacinia justo. 

### How to set-up everything

### 1. Pluging your sensors

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec sit amet tortor eu nisl suscipit dictum non at magna. Nam volutpat lacus quis justo ultricies maximus. Nullam non justo quis sapien mollis sodales vel a leo. Duis viverra cursus vestibulum. In tincidunt ullamcorper orci, vel maximus ex suscipit vitae. Vestibulum pretium diam non lectus pretium lobortis. Quisque mollis porta fringilla. Sed finibus laoreet tellus id efficitur. Curabitur id lectus purus. Nunc tincidunt dictum sagittis. Curabitur odio quam, suscipit in lacinia vitae, vestibulum et augue. Aenean et lacinia justo. 

### 2. Editing the code for your database

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec sit amet tortor eu nisl suscipit dictum non at magna. Nam volutpat lacus quis justo ultricies maximus. Nullam non justo quis sapien mollis sodales vel a leo. Duis viverra cursus vestibulum. In tincidunt ullamcorper orci, vel maximus ex suscipit vitae. Vestibulum pretium diam non lectus pretium lobortis. Quisque mollis porta fringilla. Sed finibus laoreet tellus id efficitur. Curabitur id lectus purus. Nunc tincidunt dictum sagittis. Curabitur odio quam, suscipit in lacinia vitae, vestibulum et augue. Aenean et lacinia justo. 


