
<p align="center">
  <p align="center"><img src="https://user-images.githubusercontent.com/8130692/41494837-af708ce4-7122-11e8-8167-4c75d413707b.png" alt="Capture" border="0"></p>
</p>

Convert any element to a share button using `[shareButton]` directive.

### Installation

**NPM**

```bash
npm i -S @ngx-share/core @angular/cdk
```

**YARN**

```bash
yarn add @ngx-share/core @angular/cdk
```

### Usage

Import `ShareModule` in your module

```ts
import { ShareModule } from '@ngx-share/core';

@NgModule({
  imports: [
    HttpClientModule,      // (Required) for share counts
    HttpClientJsonpModule, // (Optional) Add if you want Tumblr share counts
    ShareModule.forRoot()
  ]
})
```

The most basic usage to create a share button is `shareButton={{buttonName}}` on a button

```html
<button shareButton="facebook">Share</button>
<button shareButton="twitter">Tweet</button>
<button shareButton="pinterest">Pin</button>
```

To get the default icons and colors, you can inject **ShareService** in your component and access the properties from the template

Component:

```ts
import { ShareService } from '@ngx-share/core';

@Component({
  // ...
})
export class MyComponent {
  constructor(public share: ShareService) {
  }
}
```

Template:

```html
<!--Set color and icon-->
<button shareButton="twitter" [style.backgroundColor]="share.prop.twitter.color">
  <fa-icon [icon]="share.prop.twitter.icon" size="lg"></fa-icon>
</button>

<!--Material example-->
<button md-icon-button shareButton="telegram" [style.color]="share.prop.telegram.color">
  <fa-icon [icon]="share.prop.telegram.icon" size="lg"></fa-icon>
</button>
```

Check [ShareButton Directive Demo](https://murhafsousli.github.io/ngx-sharebuttons/#/share-button-directive).

### Available Inputs / Outputs

| Name            | Default value | Description                                                     |
| --------------- | ------------- | --------------------------------------------------------------- |
| [shareButton]   | null          | Button name, e.g. 'facebook', 'twitter' ...etc.                 |
| [url]           | current URL   | Sharing link.                                                   |
| [title]         | null          | Override title meta tag for LinkedIn, Reddit and Email.         |
| [description]   | null          | Override description meta tag for LinkedIn, WhatsApp, Messenger, Telegram, Pinterest and Email|
| [image]         | null          | Override image meta tag for Pinterest only.                     |
| [tags]          | null          | Override tags for Tumblr and Twitter.                           |
| [autoSetMeta]   | true          | Auto set meta tags inputs from the SEO meta tags.               |
| [getCount]      | false         | Gets and emits share counts.                                    |
| (opened)        | button name   | Stream that emits when share window has opened.                 |
| (closed)        | button name   | Stream that emits when share dialog has closed.                 |
| (count)         | share count   | Stream that emits share count of the share URL.                 |
