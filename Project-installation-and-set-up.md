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

## How to update the repo
Before starting work on a new branch, you should pull the latest version from GitHub.

### 1. Check out the development branch

`git checkout development`

### 2. Pull the latest version

`git pull`

### 3. Update libraries

In case changes have been made to the dependencies or new versions of the libraries have been published.

`npm update`

### 4. Done
Don't forget to create a new working branch before coding.