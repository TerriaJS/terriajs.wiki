# Deploying and building TerriaJS

> If you run into problems, don't forget to check [[Problems and Solutions]].

## Deploying TerriaJS

Instructions are given for Ubuntu. Steps will be slightly different on other platforms.

### Install dependencies

#### Install Git

`sudo apt-get install -y git-core`
 
#### Install NodeJS

* On Ubuntu: `sudo apt-get install -y nodejs-legacy npm `
* On Windows, download and install the MSI from the npm web site.  
* On Mac OS X, install it via Homebrew.

#### Install Gulp
Gulp is the tool that builds TerriaJS. Install it system-wide, as administrator (Windows 8+) or sudu (Ubuntu / Mac OS X). See also: [Install npm packages globally without sudo on OS X and Linux](https://github.com/sindresorhus/guides/blob/master/npm-global-without-sudo.md).


```
sudo npm install -g gulp
npm install
```

### Build TerriaJS

#### Get the TerriaJS code from GitHub

```
git clone https://github.com/TerriaJS/terriajs.git
cd terriajs
```

#### Install TerriaJS's dependencies using npm:

```
npm install
```

#### Build TerriaJS itself

```
gulp watch
```

TerriaJS will be rebuilt automatically as you update source files.  You can monitor the runtime output for errors in the build based on your changes.

To start the TerriaJS node.js server, run:

```
npm start
```

You can access your TerriaJS instance at [[http://localhost:3001]] in a web browser.

The TerriaJS tests are at [[http://localhost:3002/SpecRunner.html]].

## Updating Build

The following commands are what you would normally run to pull changes from GitHub and build them:

```
git pull --rebase
npm install
gulp
npm start
```