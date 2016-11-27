## Things You'll Need

There are a few things you will need if you want to develop for Rotonde.

**NOTE:** In the command line examples below, the dollar sign (`$`) at the start of each line is used to indicate the start of a shell command. It should not be entered as part of the command.

### Git

If you do not have it already, you can download and install Git from [here](https://git-scm.com/downloads).

### Node.js

Rotonde is written in JavaScript running on Node.js, so it will need to be installed on your system.

#### macOS & Linux

The best way to install Node.js is to use [nvm](https://github.com/creationix/nvm). Follow the instructions there to install `nvm` on your system. This will allow you to easily install and switch between multiple versions of Node.js.

Once it's installed, you can install the latest version of Node.js by following the instructions below:

```sh
# List the available Node.js versions
$ nvm ls-remote

# Install the latest version of Node.js available (v7.2.0 at time of writing)
$ nvm install 7.2.0

# Alias the version just installed as `default`.
# This will cause `nvm` to remember and use this version by default when opening other command line windows.
$ nvm alias default 7.2.0

# Use the default version
$ nvm use default
```

### Windows

Download and install Node.js [here](https://nodejs.org/en/download/current/).

## Getting the Source Code

### Fork



