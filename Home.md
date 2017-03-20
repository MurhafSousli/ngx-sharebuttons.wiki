<p align="center">
  <img height="300px" width="300px" src="https://camo.githubusercontent.com/f951a173154106d0f9488caa7cbd4407c7a4a41d/68747470733a2f2f63646e2e7261776769742e636f6d2f4d7572686166536f75736c692f6e67322d7368617265627574746f6e732f6d61737465722f6173736574732f6c6f676f2e737667" data-canonical-src="https://cdn.rawgit.com/MurhafSousli/ng2-sharebuttons/master/assets/logo.svg" style="max-width:100%;">
  </p>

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

Here is a working [plunker](https://plnkr.co/edit/c9A6xzGQ8iSuKo3NMYLz), based on angular-quickstart.

## Basic usage:

Import **ShareButtonsModule** in your module

```ts
import {ShareButtonsModule} from "ng2-sharebuttons";
@NgModule({
  imports: [
    ShareButtonsModule.forRoot()
  ]
})
```

## Issues


If you identify any errors in this component, or have an idea for an improvement, please open an [issue](https://github.com/MurhafSousli/ng2-sharebuttons/issues). I am excited to see what the community thinks of this project, and I would love your input!

## Author

 **Murhaf Sousli**

 - [github/murhafsousli](https://github.com/MurhafSousli)
 - [twitter/murhafsousli](https://twitter.com/MurhafSousli)

## License

[![npm](https://img.shields.io/npm/l/express.svg?maxAge=2592000)](/LICENSE)