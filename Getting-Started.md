<h1 align="center">Angular Share Buttons</h1>

<p align="center"><img src="https://camo.githubusercontent.com/27616547b01ca8d5695bb33ebe5c889e9fe681cb/68747470733a2f2f63646e2e7261776769742e636f6d2f4d7572686166536f75736c692f6e67322d7368617265627574746f6e732f6d61737465722f6173736574732f627574746f6e732e706e67" data-canonical-src="https://cdn.rawgit.com/MurhafSousli/ng2-sharebuttons/master/assets/logo.svg" style="max-width:100%;"></a>
  </p>

Simple, lightweight, customizable share buttons with counts | [live demo](https://murhafsousli.github.io/ng2-sharebuttons/) | [vertical demo](https://murhafsousli.github.io/memory/) | [popup demo](https://murhafsousli.github.io/8puzzle/)

**Supported services:**

`Facebook`, `Twitter`, `Pinterest`, `Whatsapp`, `Google`, `Tumbler`, `Reddit`, `StumbleUpOn`, `LinkedIn`

## Installation

Install it with npm

`npm install ng2-sharebuttons --save`

### SystemJS
If you are using SystemJS, you should also adjust your configuration to point to the UMD bundle.

In your systemjs config file, `map` needs to tell the System loader where to look for `ng2-sharebuttons`:
```js
map: {
  'ng2-sharebuttons': 'node_modules/ng2-sharebuttons/bundles/ng2-sharebuttons.umd.js',
}
```

Here is a working [plunker](https://plnkr.co/edit/BpV3UElDgdp0S9NPFRRO?p=preview), based on angular-quickstart.

## Add ShareButtons module

Import **ShareButtonsModule** in your root module

```ts
import {ShareButtonsModule} from "ng2-sharebuttons";
@NgModule({
  imports: [
   //...
   HttpModule, 
   ShareButtonsModule.forRoot(),
  // ...
  ]
})
```

## Add share buttons component in the template

 - For all/some share buttons use:
```
<share-buttons></share-buttons>
```

 - For a single share button use:
```
<share-button button="facebook"></share-button>
```
Check [share buttons component doc](https://github.com/MurhafSousli/ng2-sharebuttons/wiki/Share-Buttons-Component)

 - or you can convert any element to share button (useful if you are using a css framework like bootstrap or material)
```
<button md-raised-button shareButton="twitter"><i class="fa fa-twitter"></i></button>
```
Check [share button directive doc](https://github.com/MurhafSousli/ng2-sharebuttons/wiki/Share-Button-Directive)