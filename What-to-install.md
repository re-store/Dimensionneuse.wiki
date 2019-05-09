## WHAT TO INSTALL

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

Then, using the console (whether you are on Raspberry Pi or Windows/ Mac), you may verify if Node.js and NPM are correctly installed doing a node -v and npm -v. it sould prompt Node and NPM versions; if not, you've not correctly install Node.

After having installed Node and NPM, you must install these packages : [Readline-sync](https://www.npmjs.com/package/readline-sync), [Johnny-Five](https://www.npmjs.com/package/johnny-five), and depending of the database you'll want to use, [PostgreSQL](https://www.npmjs.com/package/pg)
or [MySQL](https://www.npmjs.com/package/mysql). As far as the databases are concerned, we'll see below how to install and setup them. 

Here are a couple of links to install [MySQL](https://websiteforstudents.com/getting-apache2-mysql-php-windows-10/), [PostgreSQL](https://www.guru99.com/download-install-postgresql.html) on Windows. However, it's better to use a Raspberry Pi as server; to that end, you should install your database on it **PUT LINKS TO INSTALL POSTGRESQL OR MYSQL ON RASPBERRY PI 3B+**