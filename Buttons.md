## Usage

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

This is the normal format of a button component instance:

``` 
<button 
  os-button 
  theme="arc" 
  variant="dark" 
  </button>
```

## os-window

The `<os-window>` tag initializes the window which has this options:

### Theme & Variant

These choose the Theme and the theme Variant. At the moment the available Themes & Variants are:

- arc (Variants: light & dark)
- win98 (Variants: classic & vaporwave)

Check [Theming](https://github.com/santinobch/os-window-angular/wiki/Theming) on how to set one theme to multiple windows.

### minHeight & minWidth

The window will not resize under the inputed value. In the example the window can't  get smaller than 300px * 300px.

### Height & Width

Sets the initial Height & Width of the window.

### Maximizable

Will stop the window from maximizing if set to false, and also will hide the maximize button.

### Resizable

Disables resizing for the user, if set to false.

### Position

Initial position of the window, first string determines X coordinates and the second one Y coordinates. It does not accept numbers at the moment.

- X Coordinates: `left center right`
- Y Coordinated: `top center bottom`

## window-title

Anything you put here will be put in the title.

## window-content

Content goes here! Fill it with anything your heart desires!