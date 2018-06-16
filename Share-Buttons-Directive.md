
## Share button directive

Convert any element to a share button using `[shareButton]` directive.

### Installation

**NPM**

```bash
$ npm i -S @ngx-share/core
$ npm i -S @fortawesome/{free-solid-svg-icons,free-brands-svg-icons}
```

**YARN**

```bash
$ yarn add @ngx-share/core
$ yarn add @fortawesome/{free-solid-svg-icons,free-brands-svg-icons}
```

### Usage

Import `ShareModule` in your module

```ts
import { ShareModule } from '@ngx-share/core';

@NgModule({
  imports: [
    HttpClientModule,      // (Required) for share counts
    HttpClientJsonpModule, // (Optional) for Tumblr counts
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

To use the default icons and colors, Inject **ShareButtons** service in your component then access the properties from the template

Component:

```ts
import { ShareButtons } from '@ngx-share/core';

@Component({
  // ...
})
export class MyComponent {
  constructor(public share: ShareButtons) {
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
