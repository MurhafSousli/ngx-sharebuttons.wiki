 - You can add `Via @yourTwitterAccount` to any tweet button you have on your application.
 - The popup share window's dimension.

**Usage:**

```javascript
import {ShareButtonsService} from 'ng2-sharebuttons';
.
.
  constructor(sbService:ShareButtonsService){

    //Add `Via @yourTwitterAccount` to tweet button. 
    sbService.twitterAccount = "yourTwitterAccount";

    //Set the height and width of the popup share window.
    sbService.height = 600; //default: 400
    sbService.width = 800;  //default: 500
  }
```

Please note that some share services resizes the popup window automatically like `fb` and `pinterest`