## Structure

This is the normal format of a os-window component instance:

```html
<os-window 
    theme="arc"
    variant="dark"
    [height]=400 
    [width]=600 
    position="right bottom">

    <window-title>
        <!-- Fill me with a title -->
    </window-title>

    <window-content>
        <!-- Fill me with content -->
    </window-content>
</os-window>
```

## os-window

The `<os-window>` tag initializes the window which has this options:

### Theme & Variant

```html
<os-window 
  theme="arc"
  variant="dark">
</os-window>
```

These choose the Theme and the theme Variant. At the moment the available Themes & Variants are:

- arc (Variants: light & dark)
- win98 (Variants: classic & vaporwave)

Check [Theming](https://github.com/santinobch/os-window-angular/wiki/Theming) on how to set one theme to multiple windows.

### minHeight & minWidth

```html
<os-window 
  [minHeight]=300 
  [minWidth]=300>
</os-window>
```

The window will not resize under the inputed value. In the example the window can't  get smaller than 300px * 300px.

### Height & Width

```html
<os-window 
  [height]=400 
  [width]=600 >
</os-window>
```

Sets the initial Height & Width of the window.

### Maximizable

```html
<os-window 
  [maximizable]="true">
</os-window>
```

Will stop the window from maximizing if set to false, and also will hide the maximize button.

### Resizable

```html
<os-window 
  [resizable]="true">
</os-window>
```

Disables resizing for the user, if set to false.

### Position

```html
<os-window 
  position="right bottom">
</os-window>
```

Initial position of the window, first string determines X coordinates and the second one Y coordinates. It does not accept numbers at the moment.

- X Coordinates: `left center right`
- Y Coordinated: `top center bottom`

## window-title


```html
<os-window>
  <window-title>
    <!-- Fill me with a title -->
  </window-title>
</os-window>
```

Anything you put here will be put in the title.

## window-content

```html
<os-window>
  <window-content>
    <!-- Fill me with content -->
  </window-content>
</os-window>
```

Content goes here! Fill it with anything your heart desires!