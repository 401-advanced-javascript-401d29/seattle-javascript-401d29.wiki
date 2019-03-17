Today I learned from Eloquent Javascript that Node was initially conceived for the purpose of making asynchronous programming easy and convenient.

Node allows you to run a file in the terminal simply by typing node 'file-name'. See example below from Eloquent Javascript.

let message = "Hello world"; console.log(message);

$ node hello.js Hello world

npm install [name of package] will allow you to install modules into your dev environment and will add them as a dependency in package.json.

When you run npm install without naming a package to install, NPM will install the dependencies listed in package.json.

The http module provides functionality for running HTTP servers and making HTTP requests.