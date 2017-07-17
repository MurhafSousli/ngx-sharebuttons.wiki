 - You can add `Via @yourTwitterAccount` to any tweet button you have on your application.
 - Set popup share window's dimension.

**Usage:**

```javascript
import {ShareButtonsService} from 'ngx-sharebuttons';
.
.
  constructor(sbService:ShareButtonsService){

    //Add `Via @yourTwitterAccount` to tweet button. 
    sbService.twitterAccount = "yourTwitterAccount";

    //Set the height and width of the popup share window.
    sbService.windowheight = 600; //default: 400
    sbService.windowWidth = 800;  //default: 500
  }
```

 > Some social networks resizes the popup window automatically like `fb` and `pinterest`