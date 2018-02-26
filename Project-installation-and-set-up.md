First make sure you have [set up the environment](https://github.com/chingu-voyage4/Bears-Team-19/wiki/How-to-set-up-the-development-environment), especially Node.

Everything else (libraries, etc...) is set up in the `package.json` of each app. They are installed by calling `npm install` as described below.

## Initial installation
### 1. Clone the repo
In the folder where you want to create the repo folder, type:

`git clone https://github.com/chingu-voyage4/Bears-Team-19.git`

### 2. Go inside new directory Bears-Team-19

`cd Bears-Team-19`

By default you are on the development branch.

### 3. Install dependencies

`npm install`

This step downloads all the node modules listed in `package.json` under `dependencies` into folder `node_nodules`.

### 4. You're done

Now you can create a new branch and start coding.

## How to run the apps
You need to run two node apps, one for React and one for Express. You will need two terminals for this, each running a node app.

These instructions assume that you have created and checked out a working branch.

### How to run the Express app
Open a terminal on your computer, `cd` to the repository.

To run the app in normal mode:

`npm start`

To run the app in debug mode:
- On Mac or Linux:

`DEBUG=bears-team-19:* npm start`

- On Windows:

`set DEBUG=bears-team-19:* & npm start`

TO DO:
- We should probably set up scripts for the debug options so we don't have to type the whole thing all the time, e.g. `startm` and `startw`.

Either way this runs the Express app on port 3001. You can check what it does on your browser:

http://localhost:3001 for the root of the app. Currently it just displays "Welcome to Express".

http://localhost:3001/api/authors for the demo of the API. You should see JSON code representing an array of objects, one per team member.

### How to run the React app
From the repo folder, cd to the `client` folder.

`npm start`

It starts the server and loads the React app in your browser on port 3000 (http://localhost:3000/).

It is configured (in `client/package.json`) to access the Express app on port 3001 and therefore can use its API locally.

### How to stop running an app server
Ctrl-C is the standard way of stopping a program in the terminal. Press Ctrl and C together.

### Note
You can also run the servers in the background, without blocking a terminal. We might want to look into this in the future.

## How to update the repo
If you have already downloaded the repo in the past, before starting work on a new branch you should pull the latest version from GitHub so you start from the latest version of `development`.

### 1. Check out the development branch

`git checkout development`

### 2. Pull the latest version

`git pull`

### 3. Update libraries

In case changes have been made to the dependencies or new versions of the libraries have been published.

`npm update`

### 4. Done
Don't forget to create a new working branch before coding.