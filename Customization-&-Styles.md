### Styling share buttons

Disable the default style with `[defaultStyle]="false"` then use the following classes to override share buttons style

```css
share-buttons {
    /** ShareButtons Element */
    .sb-buttons {
      /** share buttons' container */
      .sb-button {
        /** button's container */
        button {
          .sb-template {
            /** icon's container */
          }
          .sb-count {
            /** share count */
          }
        }
      }
    }
 }
```
Here is a [modified plunkr](https://plnkr.co/edit/cpCn6mFpY60Eh4leRYsY?p=preview) 

### Change buttons order

Override `order` in the global style

```css
.sb-buttons {
   .facebook {
     order: 6;
   }
   .twitter {
     order: 1;
   }
   .whatsapp {
     order: 2;
   }
}
```

 > Add your custom css in the global style not in the component stylesheet*

### Custom button template (icon)

To add a custom button template, Use the input of the social media service you want, e.g. give facebook a custom template `[facebook]="fbTemp"`.

To exclude a button, set it to false. e.g. `[reddit]="false"`

```html
<share-buttons
   [defaultStyle]="false"

   [facebook]="fbTemp"
   [twitter]="twitterTemp"
   [pinterest]="pintTemp"
   [linkedIn]="inTemp"
   [google]="googleTemp"
   [tumblr]="tumblrTemp"

   [reddit]="false"
   [stumbleUpOn]="false"
></share-buttons>
```
```javascript
export class SomeComponent {
  fbTemp = "<img src='../assets/img/custom/facebook.svg'>";
  twitterTemp = "<img src='../assets/img/custom/twitter.svg'>";
  pintTemp = "<img src='../assets/img/custom/pinterest.svg'>";
  inTemp = "<img src='../assets/img/custom/linkedin.svg'>";
  googleTemp = "<img src='../assets/img/custom/google-plus.svg'>";
  tumblrTemp = "<img src='../assets/img/custom/tumblr.svg'>";
}
```
If you don't like to have such variables in your code, I recommend you to use the [share directive](https://github.com/MurhafSousli/ngx-sharebuttons/wiki/Share-Button-Directive) instead where you can define the buttons/images in the template and convert them to sharing buttons