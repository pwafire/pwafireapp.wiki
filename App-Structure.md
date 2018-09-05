### ![PWA Fire App](https://github.com/mayeedwin/pwafireapp/blob/master/app/src/images/others/pwafireapp.png) [App Structure]()

Here is the basic skeleton for **PWA Fire App**  that each of the two starter PWA Kits will conform to:

   - [ ] **For node-module or build process** 
   
For **node modules,**  follow the setup guide as curated in [the doc folder here](https://github.com/mayeedwin/pwafireapp/tree/master/docs) to get started building a scalable progressive web app with **PWA Fire App.** 

```bash
├── app
│   ├── build
│   ├── node_modules
│   ├── src
│       ├── assets
|          ├── css
|          ├── js
|          ├── scss
│       ├── images
|          ├── icons
|          ├── others
|       ├── pages
│       ├── index.html
│       ├── manifest.json
│       ├── service-worker.js
│   ├── package-lock.json
│   ├── package.json
│   ├── server.js
│   └── sw-config.js

```

 - [ ] **For without any build process like npm** 

If you do not have or do not want to use any build process such as ** npm**, make sure to 
remove all other files and that your app structure looks as below. Configure your **service-worker.js** 
file as in [this codelab here](https://pwafire.org/developer/pwa/started/#sw-config)

```bash
├── app
│   ├── src
│       ├── assets
|          ├── css
|          ├── js
|          ├── scss
│       ├── images
|          ├── icons
|          ├── others
|       ├── pages
│       ├── index.html
│       ├── manifest.json
│       ├── service-worker.js

```
