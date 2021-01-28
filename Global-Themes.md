Sometimes you just want to declare a lot of windows and don't write the Theme & Variant option for each one. You can use **os-config** for that:

```
<os-config theme="win98" variant="classic">

    <os-window>

        <window-title>
            <span>Window 1</span>
        </window-title>
        <window-content>
            ...
        </window-content>

    </os-window>


    <os-window>

        <window-title>
            <span>Window 2</span>
        </window-title>
        <window-content>
            ...
        </window-content>

    </os-window>

</os-config>
```

This will set both windows with the Win98 Classic theme. 

In the case you want to have a specific theme for one of the windows, you can set it as you would do it normally, this will override the global theme for that window:

```
<os-config theme="win98" variant="classic">
    
    <!-- Sets window to Arc Dark theme -->
    <os-window theme="arc" variant="dark">

        <window-title>
            <span>Window 1</span>
        </window-title>
        <window-content>
            ...
        </window-content>

    </os-window>

    <!-- Uses global theme -->
    <os-window>

        <window-title>
            <span>Window 2</span>
        </window-title>
        <window-content>
            ...
        </window-content>

    </os-window>

    <!-- Uses global theme -->
    <os-window>

        <window-title>
            <span>Window 3</span>
        </window-title>
        <window-content>
            ...
        </window-content>

    </os-window>

</os-config>
```