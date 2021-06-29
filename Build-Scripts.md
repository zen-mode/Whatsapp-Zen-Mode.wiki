# Build Scripts
We use Parcel like best way for build extension. [Source code for scripts below](/zen-mode/Whatsapp-Zen-Mode/blob/main/scripts/build.js).

### Prerequisites
1. Install [Node.js](https://nodejs.org/en/download/) runtime, it comes with npm.
1. Checkout [source code](/zen-mode/Whatsapp-Zen-Mode).
1. Open terminal and navigate to source code root directory.
1. Execute `npm install` to install Parcel, Prettier and other dependencies from [package.json](https://github.com/zen-mode/Whatsapp-Zen-Mode/blob/main/package.json).

### Build for development and testing
1. Open terminal and navigate to the extension source code directory (`/`).
1. Execute `npm run build-beta`. 
    * Built files will appear/update in `.temp-build` directory.
    * Built files will be zipped (`zen-mode-{version}-local-beta.zip`) and moved to `build` directory.

### Build for the [Chrome Web Store](https://chrome.google.com/webstore/detail/zen-mode-whatsapp/dbpmpbfpicojogpodnicpjomaojiiocp?hl=en)
1. Open terminal and navigate to the app source code directory (`/`).
1. Execute `npm run build-ws-release`. 
    * Built files will appear/update in `.temp-build` directory.
    * Also built files will be zipped (`zen-mode-{version}-web-store-release.zip`) and moved to `build` directory.

### Build all packs for a release.
1. Open terminal and navigate to the app source code directory (`/`).
1. Execute `npm run build-all-packs`. This script create 4 archives in `build` directory.
    * [Non-useful] Built files will appear/update in `.temp-build` directory.

***

### Troubleshooting

**Empty yet.**