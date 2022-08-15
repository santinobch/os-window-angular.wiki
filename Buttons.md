## Usage

***BUTTONS ARE BROKEN ON FIREFOX WILL FIX SOON***

[I love buttons](https://www.youtube.com/watch?v=K4dx42YzQCE) to use them you need to import them and then add them to the NgModule imports:

```typescript
import { OsWindowModule, OsConfigModule } from './os-window/os-window.module';

...

imports: [
  OsWindowModule,
  OsConfigModule
]
```

## Structure

To create a os-button you need to add the `os-button` attribute to the `button` tag. This is the normal format of a button component instance:

```html
<button 
  os-button 
  theme="arc" 
  variant="dark" 
  </button>
```

You also can use the `os-icon-button` attribute which has different styles that better acomodate an image inside the button. I may remove this on release `0.3`

```html
<button 
  os-icon-button 
  theme="arc" 
  variant="dark" 
  src='./path/to/file'
  </button>
```

## Options

### Theme & Variant

These choose the Theme and the theme Variant. At the moment the available Themes & Variants are:

- arc (Variants: light & dark)
- win98 (Variants: classic & vaporwave)

You can use `os-config` to set one theme to multiple components. Check [Theming](https://github.com/santinobch/os-window-angular/wiki/Theming) on how to do it.