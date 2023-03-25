If you wish to install the latest version of Node system wide you can follow the steps
given in this [tutorial](https://phoenixnap.com/kb/update-node-js-version); if you want
to proceed with a local installation continue reading.

Install Node's version manager locally:
```
npm install --save n
```

prepend the PATH with the installation directory so that the latest version of Node's
version manager gets executed when you invoke it on the terminal:
```
export PATH="$PWD/node_modules/n/bin":"$PATH"
```

create an installation directory for the latest version of Node at the same level as
the `node_modules` directory:
```
mkdir -p node/latest
```

and export `N_PREFIX`:
```
export N_PREFIX="$PWD/node/latest"
```

and install the latest version of Node by executing:
```
n latest
```

prepend the PATH so that the locally installed version of Node gets executed when you
invoke it on the terminal:
```
export PATH="$PWD/node/latest/bin":"$PATH"
```

at the time of writing the latest version of node was
```
node --version
v19.8.1
```

Cheers!
