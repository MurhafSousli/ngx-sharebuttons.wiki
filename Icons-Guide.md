By default, **FontAwesome** icons' aliases are configured in the share buttons packages

Import the `ShareIconsModule` in the root module

```ts
import { ShareIconsModule } from 'ngx-sharebuttons/icons';

@NgModule({
  imports: [
    ShareIconsModule
  ]
})
export class AppModule { }
```