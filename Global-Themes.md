Sometimes you just want to declare a lot of windows and don't write the Theme & Variant option for each one. You can use **os-config** for that:

```html
<os-config theme="win98" variant="classic">

    <os-window>

        <window-title>
            Window 1
        </window-title>
        <window-content>
            ...
        </window-content>

    </os-window>


    <os-window>

        <window-title>
            Window 2
        </window-title>
        <window-content>
            ...
        </window-content>

    </os-window>

</os-config>
```

This will set both windows with the Win98 Classic theme. 

In the case you want to have a specific theme for one of the windows, you can set it as you would do it normally, this will override the global theme for that window:

```html
<os-config theme="win98" variant="classic">
    
    <!-- Sets window to Arc Dark theme -->
    <os-window theme="arc" variant="dark">

        <window-title>
            Window 1
        </window-title>
        <window-content>
            ...
        </window-content>

    </os-window>

    <!-- Uses global theme -->
    <os-window>

        <window-title>
            Window 2
        </window-title>
        <window-content>
            ...
        </window-content>

    </os-window>

    <!-- Uses global theme -->
    <os-window>

        <window-title>
            Window 3
        </window-title>
        <window-content>
            ...
        </window-content>

    </os-window>

</os-config>
```

Using `os-config` will set all windows to the choosen theme (except the ones configured like above) that means that the folling code works: 

```html

<os-config theme="win98" variant="classic"></os-config>

<!-- Uses global theme, even if it's outside of the os-config tag -->
<os-window>

   <window-title>
      Window 3
   </window-title>
   <window-content>
      ...
   </window-content>
</os-window>
```