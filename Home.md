<p ><img src="https://camo.githubusercontent.com/27616547b01ca8d5695bb33ebe5c889e9fe681cb/68747470733a2f2f63646e2e7261776769742e636f6d2f4d7572686166536f75736c692f6e67322d7368617265627574746f6e732f6d61737465722f6173736574732f627574746f6e732e706e67" data-canonical-src="https://cdn.rawgit.com/MurhafSousli/ngx-sharebuttons/master/assets/logo.svg" style="max-width:100%;"></a>
  </p>



___

[![npm](https://img.shields.io/badge/demo-online-ed1c46.svg)](https://murhafsousli.github.io/ngx-sharebuttons/)
[![npm](https://img.shields.io/npm/v/ngx-sharebuttons.svg?maxAge=2592000?style=plastic)](https://www.npmjs.com/package/ngx-sharebuttons) 
[![Build Status](https://travis-ci.org/MurhafSousli/ngx-sharebuttons.svg?branch=master)](https://travis-ci.org/MurhafSousli/ngx-sharebuttons) 
[![Coverage Status](https://coveralls.io/repos/github/MurhafSousli/ngx-sharebuttons/badge.svg?branch=master)](https://coveralls.io/github/MurhafSousli/ngx-sharebuttons?branch=master)
[![Join the chat at https://gitter.im/ngx-sharebuttons/Lobby](https://badges.gitter.im/ngx-sharebuttons/Lobby.svg)](https://gitter.im/ngx-sharebuttons/Lobby?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)
[![npm](https://img.shields.io/npm/l/express.svg?maxAge=2592000)](/LICENSE)

**Supported services:**

`Facebook`, `Twitter`, `Pinterest`, `Whatsapp`, `Google`, `Tumbler`, `Reddit`, `StumbleUpOn`, `LinkedIn`

## Installation

Install it with npm

`npm install --save ngx-sharebuttons`

### SystemJS
If you are using SystemJS, you should also adjust your configuration to point to the UMD bundle.

In your systemjs config file, `map` needs to tell the System loader where to look for `ngx-sharebuttons`:
```js
map: {
  'ngx-sharebuttons': 'node_modules/ngx-sharebuttons/bundles/ngx-sharebuttons.umd.js',
}
```

Here is a working [plunker](https://plnkr.co/edit/BpV3UElDgdp0S9NPFRRO?p=preview), based on angular-quickstart.

## Add share buttons module

Import **ShareButtonsModule** in the root module

```ts
import {ShareButtonsModule} from 'ngx-sharebuttons';
@NgModule({
  imports: [
   //...
   HttpModule, 
   ShareButtonsModule.forRoot(),
  // ...
  ]
})
```

## Add share buttons

 - For all/some share buttons use:
```
<share-buttons></share-buttons>
```

 - For a single share button use:
```
<share-button button="facebook"></share-button>
```
Check [share buttons component doc](https://github.com/MurhafSousli/ngx-sharebuttons/wiki/Share-Buttons-Component)

 - or you can convert any element to share button (useful if you are using a css framework like bootstrap or material)
```
<button md-raised-button shareButton="twitter"><i class="fa fa-twitter"></i></button>
```
Check [share button directive doc](https://github.com/MurhafSousli/ngx-sharebuttons/wiki/Share-Button-Directive)