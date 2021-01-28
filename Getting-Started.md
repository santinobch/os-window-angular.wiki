## Installation

Run this to add the library to your project:

```
 ng add @santinobch/os-window-angular ngx-scrollbar @angular/flex-layout @angular/cdk
```

Then add the component to your `app.module.ts`

```
  import { OsWindowModule, OsConfigModule } from './os-window/os-window.module';

  ...

  imports: [
    OsWindowModule,
    OsConfigModule
  ]

```

**Check [Usage](https://github.com/santinobch/os-window-angular/wiki/Usage-&-Options) on how the window options work.**