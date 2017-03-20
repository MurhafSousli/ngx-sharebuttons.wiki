Customization is very easy, disable the default style with `[defaultStyle]="false"` and override the following classes with your css.

```scss
share-buttons{
    //ShareButtons Element
    .sb-buttons {
      //ShareButtons Container
      share-button{
        //ShareButton Element
        button{
          .sb-template{
            //ShareButton Template
          }
          .sb-count{
            //ShareButton Count
          }
        }
      }
    }
 }
```
To change buttons orders, use the css rule `order`
```scss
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