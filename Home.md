Welcome to the itemflow-desktop wiki!


# Solve install nodejieba problem
You can install with `npm`:

``` bash
$ npm install -g node-gyp
```

You will also need to install:

### On Windows

Install all the required tools and configurations using Microsoft's [windows-build-tools](https://github.com/felixrieseberg/windows-build-tools) using `npm install --global --production windows-build-tools` from an elevated PowerShell or CMD.exe (run as Administrator).
### Configuring Python Dependency

If you have multiple Python versions installed, you can identify which Python
version `node-gyp` uses by setting the `--python` variable:

``` bash
$ node-gyp --python /path/to/python2.7
```

If `node-gyp` is called by way of `npm`, *and* you have multiple versions of
Python installed, then you can set `npm`'s 'python' config key to the appropriate
value:

``` bash
$ npm config set python /path/to/executable/python2.7
```

Reference:
* [Error installing with NPM](https://stackoverflow.com/questions/21365714/nodejs-error-installing-with-npm)
* [node-gyp](https://github.com/nodejs/node-gyp)
* [nodejs 分词模块推荐-nodejieba](https://www.zhubenjie.com/article/5b9e5eca980da455392d6a82)

### another problem "A dynamic link library (DLL) initialization routine failed."
I solved this problem by this advise on Electron page: To ensure your native dependencies are always matched electron version, simply add script "postinstall": "electron-builder install-app-deps" to your package.json.

And then I changed: `"postinstall": "electron-builder install-app-deps && npm run lint:fix"`. Then `npm run postinstall`.

Reference:
* [Electron Uncaught Error: A dynamic link library (DLL) initialization routine failed](https://stackoverflow.com/questions/36029955/electron-uncaught-error-a-dynamic-link-library-dll-initialization-routine-fai)
