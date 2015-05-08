# TerriaJS Developers' Handbook

> If you run into problems, don't forget to check [[Problems and Solutions]].

## Building

To build TerriaJS, first pull it from GitHub, if you haven't already.  These steps only need to be done once, while the rest of the steps in this section can be repeated every time you pull.  If you want to contribute to National Map and do not yet have commit access to the main repo, you may want to [fork the repo](https://help.github.com/articles/fork-a-repo) using the GitHub UI, and then clone your fork instead of cloning the main repo.  

```
git clone https://github.com/TerriaJS/terriajs.git
cd terriajs
```

Install NodeJS. On Ubuntu:

```
sudo apt-get install -y nodejs
# The binary executable changed name from "node" to "nodejs", but some packages still expect "node"
sudo ln -s /usr/bin/nodejs /usr/bin/node
```

On Windows, download and install the MSI from the npm web site.  On Mac OS X, install it via Homebrew.

Install `gulp` system-wide, as administrator (Windows 8+) or sudo (Ubuntu / Mac OS X).  See also: [Install npm packages globally without sudo on OS X and Linux](https://github.com/sindresorhus/guides/blob/master/npm-global-without-sudo.md).

```
sudo npm install -g gulp
npm install
```

Then, install TerriaJS's dependencies using npm:

```
npm install
```

And finally, build TerriaJS itself:

```
gulp
```

If you want to have the build automatically run as you update source files, run the following command in a terminal.  You can monitor the runtime output for errors in the build based on your changes.

```
gulp watch
```

If you get an `EMFILE` error while running gulp, you may need to increase the number of files that your system allows to be open simultaneously:

```
ulimit -n 2048
```

If you get an ENOSPC error running gulp watch then enter the following command to increase the number of files that can be watched.

```
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p
```


To start the TerriaJS node.js server, run:

```
npm start
```

You can then run the TerriaJS tests by opening [[http://localhost:3002/SpecRunner.html]] in a web browser.

## Updating Build

The following commands are what you would normally run to pull changes from GitHub and build them:

```
git pull --rebase
npm install
gulp
npm start
```

## Building TerriaJS against a modified Cesium

What if you need to make changes to [Cesium](https://github.com/AnalyticalGraphicsInc/cesium) while working on TerriaJS?

In the process above, the [terriajs-cesium package](https://www.npmjs.com/package/terriajs-cesium) is installed to the `node_modules` directory by `npm install`.  Please do not edit Cesium directly in the `node_modules` directory, because changes will be clobbered the next time you run `npm install`.  Instead, follow these instructions.

First, set up a Cesium dev environment on your system by following the [instructions](https://github.com/AnalyticalGraphicsInc/cesium/wiki/Contributor%27s-Guide).  Consider checking out TerriaJS/cesium instead of the official Cesium repository on GitHub.  Then, checkout an appropriate version of Cesium.  To use the exact version that Cesium is expecting (assuming you're working in the TerriaJS fork), do:

```bash
cd terriajs
grep terriajs-cesium package.json
# will print something like: "terriajs-cesium": "0.0.6"
cd ../Cesium
git checkout 0.0.6 # version from above

# Create a new branch to hold your changes.
git checkout -b someBranchName
```

If you're planning to upgrade TerriaJS's version of Cesium, you may choose to use the `terriajs` branch and merge in master from the official Cesium repository, instead of the precise version listed in `package.json`.

Next, link your local version of Cesium into the global npm package repository:

```
cd cesium
npm link
```

Then, link the now global `terriajs-cesium` package into National Map:

```
cd terriajs
npm link terriajs-cesium
```

This process essentially makes National Map's `node_modules/terriajs-cesium` into a symlink to your `cesium` directory cloned from git.  Any changes you make to Cesium will be automatically picked up by TerriaJS.  Don't forget to run `npm install` in Cesium after pulling new changes or modifying `package.json`.  You will also need to build Cesium (by running `gulp`) if you modify any Cesium shaders or make changes to Cesium code that could affect Cesium's WebWorkers.

To switch TerriaJS back to using the npm version of Cesium, do:

```
npm unlink terriajs-cesium
npm install
```

## Committing modifications

If you make changes to Cesium and TerriaJS together, here's the process for getting them to production.

First, commit your Cesium changes to a branch and open a pull request to merge that branch to master in the official Cesium repo. Simultaneously, you may want to make a branch of TerriaJS that uses your modified version of Cesium.  To do that, modify TerriaJS's `package.json`.  Where it has a line like:

```
"terriajs-cesium": "^0.0.6",
```

Change it to:

```
"terriajs-cesium": "git://github.com/TerriaJS/cesium.git#branchName",
```

Replace `branchName` with the name of the Cesium branch you want to use.  You may even use a repository other than `TerriaJS/cesium` if your branch is in a fork of Cesium instead of in the official repository.

Once your Cesium pull request has been merged and a new version of the `terriajs-cesium` npm module has been published, please remember to update `package.json` to point to an official `terriajs-cesium` version instead of a branch in a GitHub repo.

When at all possible, the `package.json` in the `master` branch should point to official releases of `terriajs-cesium` on npm, NOT GitHub branches.