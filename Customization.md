### Styling share buttons

Disable the default style with `[defaultStyle]="false"` then use the following classes to override share buttons style

```css
share-buttons{
    /** ShareButtons Element */
    .sb-buttons {
      /** ShareButtons Container */
      .sb-button {
        /** ShareButton Element */
        button{
          .sb-template{
            /** ShareButton Template */
          }
          .sb-count{
            /** ShareButton Count */
          }
        }
      }
    }
 }
```

### Change buttons order

Override `order` in the global style

```css
.sb-buttons{
   .facebook{
     order: 6;
   }
   .twitter{
     order: 1;
   }
   .whatsapp{
     order: 2;
   }
}
```

### Custom button template

Pass you button template as a variable to the proper input, e.g. give facebook a custom template `[facebook]="facebookTemp"`.

To exclude a button, pass false to the button input. e.g. `[reddit]="false"`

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