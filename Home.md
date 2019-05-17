Welcome to the itemflow-desktop wiki!


## solve install nodejieba problem
You can install with `npm`:

``` bash
$ npm install -g node-gyp
```

You will also need to install:

### On Windows

#### Option 1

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

參考:
* [Error installing with NPM](https://stackoverflow.com/questions/21365714/nodejs-error-installing-with-npm)
* [node-gyp](https://github.com/nodejs/node-gyp)
* [nodejs 分词模块推荐-nodejieba](https://www.zhubenjie.com/article/5b9e5eca980da455392d6a82)