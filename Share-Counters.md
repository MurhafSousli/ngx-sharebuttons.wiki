**Share counters in share component**

To display share counters on buttons, enable the input `[count]="true"`

```html
<share-buttons [url]="'https://twitter.com'" [showCount]="true"></share-buttons>
```

**Share counters in share directive**

```ts
<button [shareButton]="'facebook'" [sbShowCount]="true" (sbCount)="fbCount = $event">
   <i class="fa fa-facebook"></i> {{ fbCount | nFormatter }}
</button>
```

  > **Twitter**, **WhatsApp** and **StumbleUpOn** do NOT provide share counts