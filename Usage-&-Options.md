## Structure

This is the normal format of a os-window component instance:

``` 
<os-window 
    theme="arc"
    variant="dark"
    [minHeight]=300 
    [minWidth]=300
    [height]=400 
    [width]=600 
    [maximizable]="true"
    [resizable]="true"
    position="right bottom">

    <window-title>
        <span> <!-- Fill me with a title --> </span>
  
        <!-- You can put stuff here too! -->
    </window-title>

    <window-content>
        <!-- Fill me with content -->
    </window-content>
</os-window>
```

## os-window

The `<os-window>` tag initializes the window which has this options:

### Theme & Variant

These choose the Theme and the theme Variant. At the moment the available Themes & Variants are:

- arc (Variants: light, lighter, dark, darker)
- win98 (Variants: classic, vaporwave)

Check [Global Themes](https://github.com/santinobch/os-window-angular/wiki/Global-Themes) on how to set one theme to multiple windows.

### minHeight & minWidth

The window will not resize under the inputed value. In the example the window cann't  get smaller than 300px * 300px.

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

Anything you put inside the span tag will be treated as the title. You can put things outside the span tag if you want, it's just the easist way i found to hack themes into the title.

## window-content

Content goes here! Fill it with anything your heart desires!