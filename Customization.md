Customization is very easy, disable the default style with `[defaultStyle]="false"` and override the following classes with your css.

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
To change buttons orders, use the css rule `order`
```css
.facebook{
  order: 6;
}
.twitter{
  order: 1;
}
.whatsapp{
  order: 2;
}
```

To add a custom button template, create a variable that holds the template as string and then pass it to the proper input, e.g. give facebook a custom template `[facebook]="facebookTemp"`.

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