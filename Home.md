Welcome to the CART wiki!
This page will include important details as I go with the project.
Toolkit Essentials:
* node -v  `12.16.2`
* npm - v `6.14.4`
* ` @angular/cli@9.1.2`
* nvm is used to maintain different node versions in the system.
* To work with multiple angular versions already existing in the system for work (that doesn't use cli), and to run ng commands without installing angular-cli globally so that personal project does not affect work projects - We will use npx before all usual ng commands eg npx ng --version instead of usual ng --version

To generate a new project: `npx -p @angular/cli@8.0.0 ng new CART`

* `npx ng serve --port 5000`
_open your browser on http://localhost:5000/_

* install bootstrap:> `bootstrap@4.4.1` 
 `npm install --save bootstrap`
go the angular.json file and add the paths of Bootstrap CSS and JS files to the styles and scripts arrays under the build target as follows:
`...`
`"build": {`
          `"builder": "@angular-devkit/build-angular:browser",`
          `"options": {`
            `"outputPath": "dist/CART",`
            `"index": "src/index.html",`
            `"main": "src/main.ts",`
            `"polyfills": "src/polyfills.ts",`
            `"tsConfig": "tsconfig.app.json",`
            `"aot": true,`
            `"assets": [`
              `"src/favicon.ico",`
              `"src/assets"`
            `],`
            `"styles": [`
              `"src/styles.scss",`
              `"node_modules/bootstrap/dist/css/bootstrap.min.css"`
            `],`
            `"scripts": [`
              `"node_modules/bootstrap/dist/js/bootstrap.min.js"`
            `]`
          `}...`
