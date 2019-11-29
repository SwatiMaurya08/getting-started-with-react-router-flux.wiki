# Environment Setup

#### Intro
These days, there's a wonderful variety of free tools available to do rapid client-side development. In the previous chapter, we discussed a few of these tools. In this chapter, we'll set up our environment so that we receive rapid feedback as we build our React app. In this chapter, we'll install Node. We'll install VS Code as our editor, although you're free to use the editor that you like best. We'll configure Prettier to autoformat our code. Then we'll run `create-react-app` to generate our app. We'll run the app and review what's inside. We'll also add a few other packages that we're going to use throughout this project, including React Router for routing, Flux for state management, and Bootstrap for styling. We'll close out the chapter by configuring a mock API that will host our project and author data that we're going to use to build our project management application.

#### Install Node
To get started with our environment setup, install Node. We'll use Node to run our development environment. Make sure you're running at least Node 8. To see what version of Node you're currently running, you can open the command line and type `node -v`. If you already have node installed and you're concerned about upgrading and breaking existing projects, you have two options. You can install Node 8 or newer now to follow along and then reinstall your old version when you're done with the project, or you can run multiple versions of Node using in `nvm` on Mac or `nvm-windows` on Windows.

### Install VS Code
In this project, I'm going to use Visual Studio Code. VS Code has quickly become extremely popular for JavaScript developers. You don't need to use VS Code to follow along, but it's a free download if you want to try it, and I'll show some handy ways to customize it for React development. I enjoy VS Code because it's fast, it has a huge extension ecosystem, and it has a built-in terminal, which is handy for running our React app via npm.

#### Configure VS Code Extensions: [Prettier](https://prettier.io/) and [ESLint](https://eslint.org/)
In this project, I'm going to use Prettier. Prettier is a code formatter. With Prettier, you don't have to mess with indentation or long lines. You don't have to think about tabs versus spaces. In fact, you don't have to think about formatting your code at all because Prettier formats your code for you. Throughout the project, I'm going to use the Prettier extension so when I save code it will reformat automatically. I'd suggest that you do the same so that your code formatting matches mine. So click on Extensions, and search for Prettier like I just did, and click Install. After you've installed it, go to your preferences, and look up your settings. Within Settings, search for formatOnSave, and make sure that that is enabled. This way, every time you hit Save, Prettier will autoformat your code. 

Linting is important so that you're quickly notified of potential issues in your code. ESLint is an extremely popular way to lint JavaScript. ESLint is built into create-react-app, and it will alert us when we make mistakes, so we'll put it to use throughout the project. I'm running the ESLint extension in VS Code. This gives me feedback in the editor. When linting issues are found, the code will be underlined with a squiggly line, and the warning or error will be displayed in the editor when I hover over that line. I suggest installing this extension so that your editor works the same as mine. Without this extension, you'll need to watch the terminal to see the output from ESLint.

#### Run `npm create-react-app`
Let's get rolling. In this section, let's use create-react-app to create our React application. To begin, open a command line in the directory where you'd like to start building your app. Then run this command to generate your app via `create-react-app`. Note that I'm installing a specific version of create-react-app. Normally, you'd omit the version, but to be sure that you can follow along with me, I'm going to specify the exact version for you to install. So hit Enter to execute this command. The npx command executes create-react-app and automatically downloads create-react-app if you haven't run this before. This command tells create-react-app to generate a new application called ps-flux. 
```terminal
(base) Adarshs-MacBook-Pro:getting-started-with-react-router-flux adarsh$ npx create-react-app ps-flux

Creating a new React app in /Users/adarsh/Documents/Playground/getting-started-with-react/getting-started-with-react-router-flux/ps-flux.

Installing packages. This might take a couple of minutes.
Installing react, react-dom, and react-scripts...


> fsevents@1.2.9 install /Users/adarsh/Documents/Playground/getting-started-with-react/getting-started-with-react-router-flux/ps-flux/node_modules/chokidar/node_modules/fsevents
> node install

[fsevents] Success: "/Users/adarsh/Documents/Playground/getting-started-with-react/getting-started-with-react-router-flux/ps-flux/node_modules/chokidar/node_modules/fsevents/lib/binding/Release/node-v67-darwin-x64/fse.node" is installed via remote

> fsevents@1.2.9 install /Users/adarsh/Documents/Playground/getting-started-with-react/getting-started-with-react-router-flux/ps-flux/node_modules/jest-haste-map/node_modules/fsevents
> node install

[fsevents] Success: "/Users/adarsh/Documents/Playground/getting-started-with-react/getting-started-with-react-router-flux/ps-flux/node_modules/jest-haste-map/node_modules/fsevents/lib/binding/Release/node-v67-darwin-x64/fse.node" is installed via remote

> core-js@2.6.10 postinstall /Users/adarsh/Documents/Playground/getting-started-with-react/getting-started-with-react-router-flux/ps-flux/node_modules/babel-runtime/node_modules/core-js
> node postinstall || echo "ignore"


> core-js@3.2.1 postinstall /Users/adarsh/Documents/Playground/getting-started-with-react/getting-started-with-react-router-flux/ps-flux/node_modules/core-js
> node scripts/postinstall || echo "ignore"

+ react@16.12.0
+ react-dom@16.12.0
+ react-scripts@3.2.0
added 1616 packages from 714 contributors and audited 904937 packages in 60.657s

14 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities


Success! Created ps-flux at /Users/adarsh/Documents/Playground/getting-started-with-react/getting-started-with-react-router-flux/ps-flux
Inside that directory, you can run several commands:

  npm start
    Starts the development server.

  npm run build
    Bundles the app into static files for production.

  npm test
    Starts the test runner.

  npm run eject
    Removes this tool and copies build dependencies, configuration files
    and scripts into the app directory. If you do this, you can’t go back!

We suggest that you begin by typing:

  cd ps-flux
  npm start

Happy hacking!
(base) Adarshs-MacBook-Pro:getting-started-with-react-router-flux adarsh$ 
```
You can give it a different name if you'd like by changing that last parameter. The install process might take a couple minutes. If you see this output, then the install is complete. `Create-react-app` places our application in folder that matches the app name that we chose. Let's open the app folder in VS Code. I've opened the project's route directory in VS Code. If you've opened the correct folder, you should see a directory structure. VS Code has a built-in terminal. Let's open the terminal so that we can start our application. Go up to View and then down to Terminal. You can also see the keyboard shortcut listed here for your operating system. 

Down here, type `npm start` in the terminal, and note that one nice thing about the VS Code terminal is it opens to the directory for your project. If you run `npm start` and see this screen, then your application is running successfully. 
```terminal
Compiled successfully!

You can now view ps-flux in the browser.

  Local:            http://localhost:3000/
  On Your Network:  http://192.168.1.102:3000/

Note that the development build is not optimized.
To create a production build, use npm run build.
```
#### Let's review the project structure. 

- Package.json is the configuration file. It lists our project's name and version, and it marks our project as private so that we don't accidentally publish this to npm. 
```json
{
  "name": "ps-flux",
  "version": "0.1.0",
  "private": true,
  "dependencies": {
    "react": "^16.12.0",
    "react-dom": "^16.12.0",
    "react-scripts": "3.2.0"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "eslintConfig": {
    "extends": "react-app"
  },
  "browserslist": {
    "production": [
      ">0.2%",
      "not dead",
      "not op_mini all"
    ],
    "development": [
      "last 1 chrome version",
      "last 1 firefox version",
      "last 1 safari version"
    ]
  }
}
```
Our project depends on three packages: 
  - react, which is the react package. 
  - react-dom, which will allow us to render react to the browser.
  - react-scripts, which contains build scripts and configuration files.react-scripts contains configurations for the various tools that create-react-app includes such as Babel, webpack, ESLint, and Jest. It's handy because with create-react-app we don't have to configure any of this. 
  - scripts, these are called npm scripts. npm scripts are useful for automating tasks. When we type npm start, the start script will run, which runs our application locally for development, as we just saw. The build script generates a minified production build. You can run this via npm run build. The test script runs automated tests via Jest. And we can see this run by coming down to our terminal, hitting Ctrl+C to stop our process, and then saying `npm test`.

```terminal
 PASS  src/App.test.js
  ✓ renders without crashing (19ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        1.433s
Ran all test suites related to changed files.

Watch Usage
 › Press a to run all tests.
 › Press f to run only failed tests.
 › Press q to quit watch mode.
 › Press p to filter by a filename regex pattern.
 › Press t to filter by a test name regex pattern.
 › Press Enter to trigger a test run.
```
Notice that we can omit the run keyword for this command, but `npm run test` works as well. Since we haven't changed any code, Jest is smart enough not to rerun the tests, but if we hit the letter a, then it will rerun the tests, and we can see the one built-in automated test passes. 
```terminal
 PASS  src/App.test.js
  ✓ renders without crashing (4ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        0.11s, estimated 1s
Ran all test suites.

Watch Usage: Press w to show more.
```

  - The final npm script is eject. If you want to have complete control for configuring Babel, webpack, and the other tools that create-react-app uses, then you can run the eject script. This command exposes the configuration files to you, but there's a downside. Once you do, you can't easily upgrade to future versions of create-react-app. So we're not going to eject in this project, and you typically don't need to eject since create-react-app offers a number of configuration options that don't require ejecting, including CSS module, Sass, and ESLint configuration changes. 

  - Moving down the file, the esLintConfig references create-react-app's default ESLint configuration. So this will give us some basic checks for code quality. And finally, the browserslist section specifies what browsers we're supporting. Create-react-app uses these settings to determine how to build the app. The `src` directory contains the application source code. `index.js` is the application's entry point, and it references the App component, which is the one React component that is included with this project.
```js
import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import App from './App';
import * as serviceWorker from './serviceWorker';

ReactDOM.render(<App />, document.getElementById('root'));

// If you want your app to work offline and load faster, you can change
// unregister() to register() below. Note this comes with some pitfalls.
// Learn more about service workers: https://bit.ly/CRA-PWA
serviceWorker.unregister();
```

```js
import React from 'react';
import logo from './logo.svg';
import './App.css';

function App() {
  return (
    <div className="App">
      <header className="App-header">
        <img src={logo} className="App-logo" alt="logo" />
        <p>
          Edit <code>src/App.js</code> and save to reload.
        </p>
        <a
          className="App-link"
          href="https://reactjs.org"
          target="_blank"
          rel="noopener noreferrer"
        >
          Learn React
        </a>
      </header>
    </div>
  );
}

export default App;

```
This is the React component that we are seeing rendered when we run npm start in the browser. Some CSS is also included, as is a `serviceWorker.js` file, which may be useful if you'd like to build a progressive web app. 
```js
// This optional code is used to register a service worker.
// register() is not called by default.

// This lets the app load faster on subsequent visits in production, and gives
// it offline capabilities. However, it also means that developers (and users)
// will only see deployed updates on subsequent visits to a page, after all the
// existing tabs open on the page have been closed, since previously cached
// resources are updated in the background.

// To learn more about the benefits of this model and instructions on how to
// opt-in, read https://bit.ly/CRA-PWA

const isLocalhost = Boolean(
  window.location.hostname === 'localhost' ||
    // [::1] is the IPv6 localhost address.
    window.location.hostname === '[::1]' ||
    // 127.0.0.1/8 is considered localhost for IPv4.
    window.location.hostname.match(
      /^127(?:\.(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)){3}$/
    )
);

export function register(config) {
  if (process.env.NODE_ENV === 'production' && 'serviceWorker' in navigator) {
    // The URL constructor is available in all browsers that support SW.
    const publicUrl = new URL(process.env.PUBLIC_URL, window.location.href);
    if (publicUrl.origin !== window.location.origin) {
      // Our service worker won't work if PUBLIC_URL is on a different origin
      // from what our page is served on. This might happen if a CDN is used to
      // serve assets; see https://github.com/facebook/create-react-app/issues/2374
      return;
    }

    window.addEventListener('load', () => {
      const swUrl = `${process.env.PUBLIC_URL}/service-worker.js`;

      if (isLocalhost) {
        // This is running on localhost. Let's check if a service worker still exists or not.
        checkValidServiceWorker(swUrl, config);

        // Add some additional logging to localhost, pointing developers to the
        // service worker/PWA documentation.
        navigator.serviceWorker.ready.then(() => {
          console.log(
            'This web app is being served cache-first by a service ' +
              'worker. To learn more, visit https://bit.ly/CRA-PWA'
          );
        });
      } else {
        // Is not localhost. Just register service worker
        registerValidSW(swUrl, config);
      }
    });
  }
}

function registerValidSW(swUrl, config) {
  navigator.serviceWorker
    .register(swUrl)
    .then(registration => {
      registration.onupdatefound = () => {
        const installingWorker = registration.installing;
        if (installingWorker == null) {
          return;
        }
        installingWorker.onstatechange = () => {
          if (installingWorker.state === 'installed') {
            if (navigator.serviceWorker.controller) {
              // At this point, the updated precached content has been fetched,
              // but the previous service worker will still serve the older
              // content until all client tabs are closed.
              console.log(
                'New content is available and will be used when all ' +
                  'tabs for this page are closed. See https://bit.ly/CRA-PWA.'
              );

              // Execute callback
              if (config && config.onUpdate) {
                config.onUpdate(registration);
              }
            } else {
              // At this point, everything has been precached.
              // It's the perfect time to display a
              // "Content is cached for offline use." message.
              console.log('Content is cached for offline use.');

              // Execute callback
              if (config && config.onSuccess) {
                config.onSuccess(registration);
              }
            }
          }
        };
      };
    })
    .catch(error => {
      console.error('Error during service worker registration:', error);
    });
}

function checkValidServiceWorker(swUrl, config) {
  // Check if the service worker can be found. If it can't reload the page.
  fetch(swUrl)
    .then(response => {
      // Ensure service worker exists, and that we really are getting a JS file.
      const contentType = response.headers.get('content-type');
      if (
        response.status === 404 ||
        (contentType != null && contentType.indexOf('javascript') === -1)
      ) {
        // No service worker found. Probably a different app. Reload the page.
        navigator.serviceWorker.ready.then(registration => {
          registration.unregister().then(() => {
            window.location.reload();
          });
        });
      } else {
        // Service worker found. Proceed as normal.
        registerValidSW(swUrl, config);
      }
    })
    .catch(() => {
      console.log(
        'No internet connection found. App is running in offline mode.'
      );
    });
}

export function unregister() {
  if ('serviceWorker' in navigator) {
    navigator.serviceWorker.ready.then(registration => {
      registration.unregister();
    });
  }
}

```
We won't cover this aspect in the project. The public folder contains static assets like index.html, a favicon, and a manifest.json file, which can be useful if you create a progressive web app. Next up, let's install a few other dependencies.

Install Flux, React Router, and Bootstrap
Create-react-app includes a lot of useful tooling, but there's a few other dependencies that we'll need throughout the project, so let's install them now. 
I'm going to paste in the command.
```terminal
(base) Adarshs-MacBook-Pro:ps-flux adarsh$ npm install flux react-router-dom bbootstrap
npm WARN deprecated core-js@1.2.7: core-js@<3.0 is no longer maintained and not recommended for usage due to the number of issues. Please, upgrade your dependencies to the actual version of core-js@3.
npm WARN tsutils@3.17.1 requires a peer of typescript@>=2.8.0 || >= 3.2.0-dev || >= 3.3.0-dev || >= 3.4.0-dev || >= 3.5.0-dev || >= 3.6.0-dev || >= 3.6.0-beta || >= 3.7.0-dev || >= 3.7.0-beta but none is installed. You must install peer dependencies yourself.

+ react-router-dom@5.1.2
+ flux@3.1.3
+ bbootstrap@1.0.0
added 27 packages from 106 contributors and audited 905029 packages in 27.567s

15 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities

(base) Adarshs-MacBook-Pro:ps-flux adarsh$ 
```


- Flux is a state management library. 
- We'll use React Router to handle client-side routing, and 
- Bootstrap is a popular CSS framework. We'll use Bootstrap to style our app. 
- [Source code here](https://github.com/SwatiMaurya08/getting-started-with-react-router-flux/tree/c9ee14e9a3e9c5bc9e0c8b5f084ebb745cd58819)

To begin, let's remove some files that we don't need so that we can start from scratch. To do so, delete all the files in the src directory, except for `index.js`. Then open up index.js and delete everything inside. Now we have a clean starting point. [Source Code here](https://github.com/SwatiMaurya08/getting-started-with-react-router-flux/tree/59e21f6875e29162b1caaec402852e519d5d97e2)

```javascript
import "bootstrap/dist/css/bootstrap.min.css";
```
Let's import Bootstrap so that our application is styled via Bootstrap. Now you might find it weird that I'm importing CSS just like JavaScript, but create-react-app supports this because behind the scenes it uses webpack to handle CSS. So create-react-app will inject the CSS into our application. Quite handy. So now Bootstrap styles will be applied as we add Bootstrap-related CSS classes to our app. To finish setting up our development environment, let's close out this chapter by setting up a mock API.

#### Why a Mock API?
Instead of hitting a real API, we'll host a mock API that simulates making async calls to a server. I'm using a mock API for convenience in this project so that we don't all end up hitting the same API and wiping out each other's data, but I actually recommend using a mock API any time that you're building a client-side app. Here's some reasons I'm a big fan of mock APIs. This pattern allows you to start development immediately even if the APIs that you need to consume haven't been created yet. As long as you can agree with the API team on the shape of the data that the final API is returned, then you can create a mock API and begin development. A mock API helps me move **independently** when a separate team is handling the APIs. We don't have to move at the same pace. I'm not directly reliant on other developers delivering code in order to build the UI. If I'm also building the APIs, then I get to decide when to do so. It's no longer a blocking issue for building the user interface. This makes life much easier for both teams. It's effectively the rule of coding to an interface rather than an implementation. A mock API gives me an easy **backup plan** if the API happens to be down or broken at any time. I don't have to stop development. I can just point to the mock API and keep working. Hitting mock data is the **fastest way to handle rapid development** because you can count on all responses being instantaneous. This means you're not hampered by slow or unreliable API calls in the early stages of development. Now you might be thinking, yeah, but that could also mask potential performance problems. Of project, you'll want to test against the actual API before deploying, but you don't have to wait until the real APIs are complete before **testing how the app feels with slow APIs**. Because unlike a real API call, with a mock API, you can control the speed of the responses. You can get a feel for how your app performs when the API calls are slow by using a set timeout in the mock API to delay the responses. A mock API gives me a **handy tool for automated testing**. Since the data is local, it's both fast and reliable, and you don't have to mock calls since your mock API is already a mock. And since the data is both local and deterministic, you can even write tests that utilize the data, and they won't be slow or flakey since these are local calls. **Finally, you can easily point to the real API later** using an environment variable. For all these reasons, I prefer to code against a mock API for all my projects. In this project, we're going to use **JSON Server** as our mock API.

### Create Mock API with JSON Server

#### Setting up JSON Sever & JSON DB
All right, let's get started and set up our mock API using JSON Server. Next, let's set up a local mock API. This will give us an endpoint for requesting and changing project and author data. 
To get started, we need to install a few more packages for the mock API. 

Since these packages are all development tools, I'm adding the -D flag so that they're listed under dev dependencies when they're written to package.json. 

```terminal
The default interactive shell is now zsh.
To update your account to use zsh, please run `chsh -s /bin/zsh`.
For more details, please visit https://support.apple.com/kb/HT208050.
(base) Adarshs-MacBook-Pro:getting-started-with-react-router-flux adarsh$ npm install -D cross-env npm-run-all json-servernpm WARN tsutils@3.17.1 requires a peer of typescript@>=2.8.0 || >= 3.2.0-dev || >= 3.3.0-dev || >= 3.4.0-dev || >= 3.5.0-dev || >= 3.6.0-dev || >= 3.6.0-beta || >= 3.7.0-dev || >= 3.7.0-beta but none is installed. You must install peer dependencies yourself.

+ npm-run-all@4.1.5
+ json-server@0.15.1
+ cross-env@6.0.3
added 103 packages from 45 contributors and audited 905577 packages in 31.452s

15 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities

(base) Adarshs-MacBook-Pro:getting-started-with-react-router-flux adarsh$ 
```
- `cross-env` is a handy library for setting environment variables. 
- `npm-run-all` will allow us to run multiple scripts at the same time. And 
- `json-server` will serve our mock data.

```json
"devDependencies": {
    "cross-env": "^6.0.3",
    "json-server": "^0.15.1",
    "npm-run-all": "^4.1.5"
  }
```
Next I've copied and placed, a tools directory in the root of the project, so you should see it's at the same level as the src directory. Let's take a look at the files inside. [source code here](https://github.com/SwatiMaurya08/getting-started-with-react-router-flux/tree/a7638aca976b60211bb24f2c00bdc046a417eeff)

`apiServer.js` will serve the API that we use in this project. This file uses Express with JSON Server to host a mock API and simulated database using a JSON file. JSON Server provides a command line interface, but I'm using the more advanced module config to add custom server-side validation down here at the bottom. 
```javascript
function validateCourse(course) {
  if (!course.title) return "Title is required.";
  if (!course.authorId) return "Author is required.";
  if (!course.category) return "Category is required.";
  return "";
}
```
You don't need to understand this since it's unrelated to React and Flux, but if you're curious how this works, I've provided comments throughout, and you can also check out the JSON Server docs. If you happen to know Express, then most of this code will look quite familiar to you, but you don't need to understand this since it has nothing to do with React itself. 

Second file is `createMockDb.js`. This script will read our mock data and write it to a separate file called db.json. The db.json file will be read and manipulated by our API server. Finally, `mockData.js` contains the mock data. This data will populate our mock database. This mock data contains an array of Pluralsight courses, and down at the bottom, also an array of authors, as well as the data structure for creating a new course. 

To put these scripts to use, let's open up `package.json`, and we'll create a new script called start:api. This script will use node to call tools/apiServer.js. [Source code here.](https://github.com/SwatiMaurya08/getting-started-with-react-router-flux/tree/792b393b0616fe7a64a588b3214f41acd844a352)

```javascript
  "scripts": {
    "start": "react-scripts start",
    "start:api": "node tools/apiServer.js",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
```
We want to recreate the mock database each time that we start our API, so let's create another script called `prestart:api`, and this script will run node `tools/createMockDb.js`. By convention, this script will run before the start:api script because it has the same name, but it's prefixed with the word pre. So if you accidentally corrupt the data or get an odd data-related error at any point in the project, hit Ctrl+C to kill the process and restart the application. The mock database will be recreated.[Source code here](https://github.com/SwatiMaurya08/getting-started-with-react-router-flux/tree/415749ef5c3afbda8fa31d36aa22d6a89e16107a)

Now let's open the command line and run the start:api script to see if it works. Say `npm run start:api`. 
```terminal
(base) Adarshs-MacBook-Pro:getting-started-with-react-router-flux adarsh$ npm run start:api

> ps-flux@0.1.0 prestart:api /Users/adarsh/Documents/Playground/getting-started-with-react-router-flux
> node tools/createMockDb

Mock DB created.

> ps-flux@0.1.0 start:api /Users/adarsh/Documents/Playground/getting-started-with-react-router-flux
> node tools/apiServer.js

JSON Server is running on port 3001
```
Great, it looks like it's running on port 3001, so let's check the browser. If you open up localhost 3001, then you should see this landing page from JSON Server. We can see that it created two endpoints for us, one for projects, which returns the project data, and another one for authors, which returns a list of authors. And here's what makes JSON Server so awesome. It automatically supports changing data too. So we can make POST, PUT, and DELETE calls to manipulate the data, and it will write to `db.json` behind the scenes. So this `db.json` file that was generated here simulates a database, and as we make calls to our mock API, you'll see this `db.json` file change over time. And also, to avoid us accidentally deleting all the data and having to start over, remember that each time that you start the application this db.json file will be regenerated. So this will protect us in case we write a bug and accidentally corrupt the data or delete it all. Each time that we start the app, the data structures and mock data will be copied over into db.json. And since I have Prettier installed, I can also hit Save, and then the `db.json` file will be nicely formatted so that I can read it. 

Through the rest of this project, we're going to work with this mock API, so let's go back to our `package.json` and set it up to start the mock API each time that we start the app. Let's rename the start script to `start:dev`, and then we can create a new start script right above it. In here, we're going to use the npm-run-all package, which provides a command called `run-p`. This will allow us to run both our app and our API at the same time. `run-p` stands for run parallel. We provide this command with a list of scripts that we'd like to run at the same time. We want to run start:dev and start:api.

```javascript
  "scripts": {
    "start": "run-p start:dev start:api",
    "start:dev": "react-scripts start",
    "prestart:api": "node tools/createMockDb",
    "start:api": "node tools/apiServer.js",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  }
```

Now, if we jump down to our terminal, we should be able to hit Ctrl+C to stop JSON Server. And now if we run `npm start`, it should start up both the application and our mock API. 

Create-react-app clears the terminal, so we can only see the output from create-react-app. But if I come over here and refresh 3001, we can see that our API is still returning data. And if I come over here to 3000, we can see that our app is running as well. Although, remember we cleaned out index.js, so it's a completely empty white screen.[Source code here](https://github.com/SwatiMaurya08/getting-started-with-react-router-flux/tree/1f3a606e690a3f626137252823deade19cce298a)
 
#### Setting up Mock API
While we're setting up our mock API, it's also useful to create a few JavaScript files that will make it easy to make calls to our mock API. I've already copied these files over under the src directory in a file called api.


- courseApi contains functions that will get projects, save projects, and delete projects. 
- authorApi contains functions that will get authors, save authors, and delete authors. And 
- apiUtils centralizes the handling of our API responses.

[Source code here](https://github.com/SwatiMaurya08/getting-started-with-react-router-flux/tree/4c43697f91883ccd933f365d3cef0b77bde03541)
```js
export async function handleResponse(response) {
  if (response.ok) return response.json();
  if (response.status === 400) {
    // So, a server-side validation error occurred.
    // Server side validation returns a string error message, so parse as text instead of json.
    const error = await response.text();
    throw new Error(error);
  }
  throw new Error("Network response was not ok.");
}

// In a real app, would likely call an error logging service.
export function handleError(error) {
  // eslint-disable-next-line no-console
  console.error("API call failed. " + error);
  throw error;
}
```
```js
import { handleResponse, handleError } from "./apiUtils";
const baseUrl = process.env.REACT_APP_API_URL + "/authors/";

export function getAuthors() {
  return fetch(baseUrl)
    .then(handleResponse)
    .catch(handleError);
}

export function saveAuthor(author) {
  return fetch(baseUrl + (author.id || ""), {
    method: author.id ? "PUT" : "POST", // POST for create, PUT to update when id already exists.
    headers: { "content-type": "application/json" },
    body: JSON.stringify(author)
  })
    .then(handleResponse)
    .catch(handleError);
}

export function deleteAuthor(authorId) {
  return fetch(baseUrl + authorId, { method: "DELETE" })
    .then(handleResponse)
    .catch(handleError);
}
```
```js
import { handleResponse, handleError } from "./apiUtils";
const baseUrl = process.env.REACT_APP_API_URL + "/courses/";

export function getCourses() {
  return fetch(baseUrl)
    .then(handleResponse)
    .catch(handleError);
}

export function getCourseBySlug(slug) {
  return fetch(baseUrl + "?slug=" + slug)
    .then(response => {
      if (!response.ok) throw new Error("Network response was not ok.");
      return response.json().then(courses => {
        if (courses.length !== 1) throw new Error("Course not found: " + slug);
        return courses[0]; // should only find one course for a given slug, so return it.
      });
    })
    .catch(handleError);
}

export function saveCourse(course) {
  return fetch(baseUrl + (course.id || ""), {
    method: course.id ? "PUT" : "POST", // POST for create, PUT to update when id already exists.
    headers: { "content-type": "application/json" },
    body: JSON.stringify({
      ...course,
      // Parse authorId to a number (in case it was sent as a string).
      authorId: parseInt(course.authorId, 10)
    })
  })
    .then(handleResponse)
    .catch(handleError);
}

export function deleteCourse(courseId) {
  return fetch(baseUrl + courseId, { method: "DELETE" })
    .then(handleResponse)
    .catch(handleError);
}

```

Notice that I'm using `fetch` to make API calls. `fetch` is built into modern browsers, so we can make API calls without installing an extra library. `fetch` has a promise-based API. `then` function is called when the asynchronous call is complete. And if an error occurs, the `catch` function is called. 

Notice that I'm specifying different HTTP verbs for each call. fetch defaults to passing GET, so I don't have to specify in HTTP verb here. If we're saving changes to an existing project, that's a PUT, and if we're adding a new project, that's a POST. Finally, if I scroll down, you can see the call to delete a project. For that, we pass the DELETE verb. These are common standards for RESTful APIs, and JSON Server honors these conventions.

 Finally, notice how I'm referencing an environment variable for the `base URL`. To configure this, let's jump over into `package.json`. Inside, we can set the start:dev script to run cross-env. This is a package from npm that we installed that allows us to set environment variables in a cross- platform friendly way. The environment variable we want to set is REACT_APP_API_URL, and we'll set it to the URL for our mock API, which is localhost 3001. 

```js
"scripts": {
    "start": "run-p start:dev start:api",
    "start:dev": "cross-env REACT_APP_API=http://localhost:3001 react-scripts start",
    "prestart:api": "node tools/createMockDb",
    "start:api": "node tools/apiServer.js",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  }
```

- `create-react-app` looks for any environment variables that start with REACT_APP and allows us to replace those in code. So our reference here to `process.env.REACT_APP_API_URL` will be replaced by create-react-app with the value of the environment variable that we just declared. 

Finally, remember that you can only run one instance of the app at a time; otherwise, you'll get this warning: EADDRINUSE. That's because the mock API runs on port 3001, so if you accidentally have two instances of the app open at the same time, you'll see this warning. The solution is to find the other instance, which is likely running in another VS Code window or another terminal if you're using a separate terminal. When you find that other instance that's running, hit Ctrl+C to kill it. If for some reason you can't find that other instance, you can always reboot to make sure that you clear the use of whatever's running on 3001. Our development environment is all set now. Let's summarize what we've covered so far next.
[source code](https://github.com/SwatiMaurya08/getting-started-with-react-router-flux/tree/1fb216cd9290d9234c47d50723f017007a6f8dd5)

#### Summary
Our initial app structure is now complete. We installed a variety of technologies. We're using Node to run our development environment, I'm using VS Code as my editor, Prettier for code formatting, React Router for routing, Flux for state management, and Bootstrap for styling. We generated our app via create-react-app, and we configured a mock API that uses JSON Server behind the scenes. In the next chapter, let's explore some of React's core concepts.