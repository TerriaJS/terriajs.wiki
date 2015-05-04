## Cannot find module 'terriajs-cesium/wwwroot'

> My app depends on a custom build of TerriaJS via a GitHub URL, but when I `npm install` it fails with something like:
> 
> `Error: Cannot find module 'terriajs-cesium/wwwroot' from '/home/kevin/github/nationalmap/node_modules/terriajs'`

This is caused by an npm bug / quirk where it doesn't necessarily finish installing all of a package's dependencies before invoking the package's `postinstall` script.  See [npm/npm#6926](https://github.com/npm/npm/issues/6926).  The workaround is easy: run `npm install` again.

