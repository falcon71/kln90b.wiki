This page describes how to build the KLN-90B project from the source code.

> [!NOTE]  
> This process is not required if you just want to use the KLN-90B as a pilot or if you wish to integrate it into your aircraft. In those cases, you can simple download a precompiled package from the [release page](https://github.com/falcon71/kln90b/releases/latest) and drop it into your community folder.

1. [NodeJS](https://nodejs.org/) must be installed.
2. Clone this project
3. The [current version of the KLN 90B](https://github.com/falcon71/kln90b/releases/latest) needs to be installed in your community folder
4. Run npm build in the project folder. Set the environment variable `buildTargetDir` to the KLN package in the community folder. An example run configuration for PHPStorm looks like this:

![image](https://github.com/user-attachments/assets/fbe0c07a-4169-44ea-ab06-e7a44d83fa71)

npm build will generate the following files:
* manifest.json
* KLN90B.css
* KLN90B.js
* KLN90B.js.map

All other files are edited manually in the package in the community folder. I should probably add them into the git project...

