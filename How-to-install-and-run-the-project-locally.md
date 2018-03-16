First make sure you have [set up the environment](https://github.com/chingu-voyage4/Bears-Team-19/wiki/How-to-set-up-the-development-environment), especially Node.

Everything else (libraries, etc...) is set up in the `package.json` of each app. They are installed by calling `npm install` as described below.

# How to install the repo
## 1. Clone the repo
In the folder where you want to create the repo folder, type:
```
git clone https://github.com/chingu-voyage4/Bears-Team-19.git
```
##  2. Move inside new directory `Bears-Team-19`
```
cd Bears-Team-19
```
By default you are on the `development` branch. 

# How to update the repo
If you have already downloaded the repo in the past, before starting work on a new branch you should pull the latest version from GitHub so you start from the latest version of `development`.

## 1. Check out the development branch
```
git checkout development
```
## 2. Pull the latest version
```
git pull
```
# How to create a working branch
If you only intend to run the code without editing it, you can ignore this step and do the rest of the set up in the `development` branch.

If you are starting any kind of work, you need to create and check out a new branch:
```
git checkout -b <branch>
```
# How to set up the apps
## 1. Install server dependencies
In directory `Bears-Team-19`:
```
npm install
```
This step downloads all the node modules listed in `package.json` under `dependencies` into folder `node_nodules`.

## 2. Go inside `client` directory
```
cd client
```
## 3. Install client dependencies
```
npm install
```
Similarly this step installs all the client dependencies into its own `node_modules` folder.

# How to run the apps
Strictly speaking, to run the app, you only need two programs, the client and the server. However we also have development utilities that also need to be running: the linter, the CSS builder and the test runner.

## 1. Run the checks
### 1.1. Run ESLint for the server
The linter needs to be run manually when you save files from the Express app.
```
npm run lint
```
It checks the javascript syntax and the style rules from the Airbnb standard. Errors should be fixed (or at least discussed with the team) before doing a PR.

### 1.2. Run Tests
The tests also need to be run manually when test files for the Express app are changed.
```
npm test
```

## 2. Run the server
In a separate terminal, in `Bears-Team-19`:
```
npm start

```
This command now watches the server files and automatically restarts the server when the files are saved.

It runs the Express app on port 3001. You can check what it does on your browser:

http://localhost:3001 for the root of the app. Currently it just displays "Welcome to Express".

The URL for a particular endpoint is `http://localhost:3001/api/<route>`, e.g. http://localhost:3001/api/projects for the projects API. You should see JSON code representing an array of objects representing individual projects.


### To run the app in debug mode:
Until issue #25 is implemented we need to use a modified version of `npm start`  to run the app in debug mode:

- On Mac or Linux:
```
DEBUG=bears-team-19:* npm start
```
- On Windows:
```
set DEBUG=bears-team-19:* & npm start
```

## 3. Run the CSS builder
In another terminal, in `Bears-Team-19/client`:
```
npm run watch-css
```
This builds the `css` files when the corresponding `scss` files change. Even if you are not developing and just checking someone's code, this needs to run at least once to generate the `css` files as they are not included in the repo.

## 4. Run the test runner for the client
In another terminal, in `Bears-Team-19/client`:
```
npm test
```
This runs the tests automatically when a file changes.

## 5. Run the client
In another terminal, in `Bears-Team-19/client`:
```
npm start
```
This starts the React server and loads the React app in your browser on port 3000 (http://localhost:3000/). When a client source file is modified, it automatically reloads the page. 

The client app is configured (in `client/package.json`) to access the Express app on port 3001 and therefore can use its API locally.

Server source files are not the responsibility of the React server, so if you edit server files (e.g. routes), you need to restart the Express app before you can see the effect of any API change in the client.

# How to stop running any of the above programs
Ctrl-C is the standard way of stopping a program in the terminal. Press Ctrl and C together.

## Note
You can also run the servers in the background, without blocking a terminal. We might want to look into this in the future.