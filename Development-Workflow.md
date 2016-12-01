## Setup Your Development Environment

If you haven't already, read through our guide on [Setting Up Your Development Environment](Setting-Up-Your-Development-Environment).

## Install Dependencies

```sh
# Navigate to your Rotonde directory
cd ~/path/to/Rotonde

# Make sure you have the right npm version installed or everything goes to hell
npm install -g npm@3.10.9   

# Also make sure you install the right lerna package for the very same reason
npm install -g lerna@prerelease  

# Install the development dependencies through npm
npm install

# Run the `bootstrap` script to initialize all of the Rotonde packages
npm run bootstrap
```

## Running a Rotonde Development Server

To run a Rotonde development server locally, you will need to run [`rotonde-core`](https://github.com/merveilles/Rotonde/tree/master/packages/rotonde-core).

```sh
# Navigate to the `rotonde-core` package directory
cd ~/path/to/Rotonde/packages/rotonde-core

# Create the .env file if you want to avoid an annoying crash message (it's mostly harmless, but annoying)
touch .env 

# Start the development server
npm run dev
```

You should now have a Rotonde server running on [localhost:3000](http://localhost:3000).