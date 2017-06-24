# Getting Started

This repo uses webpack and babel to create a UMD module that is consumable across browsers that support the ES5 spec. In order to get up and running, clone the repo and run `npm start`. 

At this point, webpack will be watching for changes in your javascript and mustache files. 

# Notes on the webpack build

jQuery is a PEER DEPENDENCY of this library. For those unfamiliar, this means that the library will be used by someone that has jQuery installed as an npm dependency. jQuery is NOT included in the bundled output

In order to get feedback on your changes, you will also need to use the bundle that is now sitting in your dist folder. While I was developing this library I used the code inside of the `example` folder as a testing ground for the emoji picker. Unfortunately, doing so requires installing jquery via npm, and changing the webpack config entry point to `examples/src/demo.js` and setting the output to `examples/build/demo.js`. This can be a bit tedious as a testing process, and I'm open to better alternatives.