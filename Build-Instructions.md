# Getting Started

This repo uses webpack and babel to create a UMD module that is consumable across browsers that support the ES5 spec. In order to get up and running first clone the repo. Second, in your terminal window in the project directory run `npm run build-lib`. Third, open a new terminal tab and run `npm run build-example` in order to be able to see the results of your work in the examples/index.html web page. Finally, open another terminal tab and run `npm run styles` to see changes to your scss take effect.

At this point, webpack will be watching for changes in your javascript and mustache files. 

# Notes on the webpack build

jQuery is a PEER DEPENDENCY of this library. For those unfamiliar, this means that the library will be used by someone that has jQuery installed as an npm dependency. jQuery is NOT included in the bundled output