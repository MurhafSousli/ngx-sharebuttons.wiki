First, you need to know that there are two types of buttons in this plugin.

* A button that executes a link click.
* A button that executes a function.

### A button that executes a link click

```ts
constructor(private share: ShareService) {
}

ngOnInit() {
  this.share.addButton('linkButton', {
    type: 'linkButton',
    text: 'My Portfolio Link',
    color: '#FF4040',
    icon: ['far', 'grin-stars'],
    share: {
      desktop: 'https://murhaf-portfolio-c9f10.web.app/'
    },
  });
}
```

### A button that executes a function


```ts
constructor(private share: ShareService) {
}

ngOnInit() {
  this.share.addButton('functionButton', {
    type: 'functionButton',
    text: 'My Function Button',
    color: '#008080',
    icon: ['fas', 'grin-stars'],
    func: () => of({}).pipe(tap(() => alert('Custom button works!'))),
  });
}
```

Here is an [example stackblitz](https://stackblitz.com/edit/ngx-sharebuttons-qija9z?file=src%2Fapp%2Fhome%2Fhome.component.ts)

For further reference, have a look [here](https://github.com/MurhafSousli/ngx-sharebuttons/blob/master/projects/ngx-sharebuttons/src/lib/share.defaults.ts) where the default share buttons properties are defined