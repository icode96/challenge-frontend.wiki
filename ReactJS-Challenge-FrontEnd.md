### Task
***
>  This challenge is designed to test your familiarity with ReactJS, RESTful APIs, ES5, ES6 and overall coding standards and good practices. You will be required to create a single page application on ReactJS to manage a user profile.

### Deployed URL at Heroku
***
    > https://naveen-challenge-frontend.herokuapp.com/
 [Live Preview](https://naveen-challenge-frontend.herokuapp.com/)

### Deployment Instructions
***
**Development Environment**
* node.js version : v6.12.3
* npm version : v3.10.10
* webpack version : v3.11.0
* yarn version : v1.3.2

**Run Scripts**
##### Install node_modules
    yarn install --ignore-engines --no-bin-links
##### Start webpack-dev-server
    yarn start
* Running this command will start webpack-dev-server and be running at `http://localhost:3000`

##### Start express.js server
    yarn start:prod
* Running this command will build the ReactApp with production configurations and start express.js server which will be running at `http://localhost:5000`

##### Build project
    yarn build
* Running this command will build the ReactApp with production configurations to 'build' directory `rm -rf build/* ` used.