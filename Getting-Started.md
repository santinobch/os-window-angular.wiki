## Installation

***HEADS UP 0.2 BROKE COMPATIBILITY WITH FIREFOX AND I DON'T KNOW WHY***


Run this to add the library to your project:

```
 npm i @santinobch/os-window-angular ngx-scrollbar@8.0.0 @angular/flex-layout@12.0.0-beta.35 @angular/cdk@12.2.12
```

*Note that the dependencies are kinda old at this point, on release 0.3 i will update them also get rid of flex-layout for something else*


Then add the component to your `app.module.ts`

```
  import { OsWindowModule, OsConfigModule } from './os-window/os-window.module';

  ...

  imports: [
    OsWindowModule,
    OsConfigModule
  ]

```

## Usage

**Check [Usage](https://github.com/santinobch/os-window-angular/wiki/Usage-&-Options) on how the window options work.**