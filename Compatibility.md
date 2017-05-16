Here is the inputs compatibility with the social networks:

|              |   URL    |    Title   |  Description  |     Image   |   Tags   |
|   :---:      |  :---:   |    :---:   |     :---:     |     :---:   |   :---:  |
|   facebook   |    ✔    |     ✔      |       ✔      |      ✔      |    ✖    |
|   twitter    |    ✔    |     ✔      |       ✖      |      ✖      |    ✔    |
|   google+    |    ✔    |     ✖      |       ✖      |      ✖      |    ✖    |
|   linkedin   |    ✔    |     ✔      |       ✔      |      ✖      |    ✖    |
|  pinterest   |    ✔    |     ✖      |       ✔      |      ✔      |    ✖    |
|   tumblr     |    ✔    |     ✖      |       ✔      |      ✖      |    ✔    |
|   whatsapp   |    ✔    |     ✔      |       ✔      |      ✖      |    ✖    |
|    reddit    |    ✔    |     ✔      |       ✖      |      ✖      |    ✖    |
| stumbleupon  |    ✔    |     ✖      |       ✖      |      ✖      |    ✖    |

The incompatible inputs means either the social network do not have such input or it does not accept it as a link parameter but it looks for them in the meta tags in the head of your app.

In this case you need to make your app SEO friendly and this is done by setting the meta tags in document head.

**Note:** the social networks reads only the static html of your URL (no javascript execution). it means that changing the meta tags using javascript or an angular module like *ngx-meta, ng2-meta, Angular Meta Service ...etc* will not effect without using a server side rendering like **Universal**

*An example of how would the meta tags look like in your app head*
```html
<meta name="title" content="Angular Share Buttons">
<meta name="description" content="Simple, lightweight, customizable share buttons">

<meta property="og:title" content="Angular Share Buttons">
<meta property="og:description" content="Simple, lightweight, customizable share buttons">
<meta property="og:url" content="https://murhafsousli.github.io/ngx-sharebuttons/">
<meta property="og:image" content="https://murhafsousli.github.io/ngx-sharebuttons/assets/img/cover.png">
```