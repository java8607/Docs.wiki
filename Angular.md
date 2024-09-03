## Install Typescript Windows
Install node.js first
npm install -g typescript

## Install Angular CLI Windows
npm install -g @angular/cli

## Install Ionic
npm install -g ionic

## View versions
node -v
npm -v
tsc --version (Typescript)

## Convert file ts to js
tsc filename.ts

## Automatic Compilation
tsc -w
tsc --watch

## import and start project typescript
npm install
npm start

## Solution of  this error " this[kHandle] = new _Hash(algorithm, xofLen); "
in terminal:
export NODE_OPTIONS=--openssl-legacy-provider

## Run project
ng serve

## To use custom ports
npm start -- --port 81 --https_port 443