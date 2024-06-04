<p align="center">
  <p align="center"><img src="https://user-images.githubusercontent.com/8130692/41494667-2eca7382-711f-11e8-944a-b2b943464ef3.png" alt="Capture" border="0"></p>
</p>

`<share-button>` is a component that adds a single share button component.

### Installation

**NPM**

```bash
npm i ngx-sharebuttons@13 @angular/cdk
npm i @fortawesome/fontawesome-svg-core @fortawesome/angular-fontawesome @fortawesome/free-solid-svg-icons @fortawesome/free-brands-svg-icons
```

### Usage

Import `ShareButtonModule` in your module

```ts
import { ShareButtonModule } from 'ngx-sharebuttons/button';

@NgModule({
  imports: [
    ShareButtonModule
  ]
})
```

Import the theme in the global style `src/styles.scss`

```scss
@import '~ngx-sharebuttons/themes/default';
```

_Check all themes [here](https://murhafsousli.github.io/ngx-sharebuttons/#/themes)_

Now you can use the component in your template

```html
<share-button button="facebook"></share-button>
<share-button button="twitter"></share-button>
```

Check [ShareButton Component Demo](https://ngx-sharebuttons.netlify.app/#/themes).

### Available Inputs / Outputs

| Name           | Default value | Description                                                     |
| -------------- | ------------- | --------------------------------------------------------------- |
| [button]       | null          | Button name, e.g. 'facebook', 'twitter' ...etc.                 |
| [theme]        | null          | Set button theme.                                               |
| [text]         | null          | Custom button text.                                             |
| [icon]         | null          | Custom button icon.                                             |
| [url]          | current URL   | Sharing link.                                                   |
| [title]        | null          | Override title meta tag for LinkedIn, Reddit and Email.         |
| [description]  | null          | Override description meta tag for LinkedIn, WhatsApp, Messenger, Telegram, Pinterest and Email|
| [image]        | null          | Override image meta tag for Pinterest only.                     |
| [tags]         | null          | Override tags for Tumblr and Twitter.                           |
| [autoSetMeta]  | true          | Initializes meta tags inputs from the SEO meta tags.            |
| [showIcon]     | true          | Show button icon.                                               |
| [showText]     | false         | Show button text.                                               |
| (opened)       | button name   | Stream that emits when share dialog has opened.                 |
| (closed)       | button name   | Stream that emits when share dialog has closed.                 |
