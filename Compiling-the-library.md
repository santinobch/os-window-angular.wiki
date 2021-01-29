I have made a custom npm script that compiles the library automatically, **This will delete `./dist` so any previus compilation will be lost**: 

```npm run compile```

After deleting `./dist` it builds `os-window-angular`, runs `ngcc`, and uses `npm link` to link the product build with `testing-app`. After that you can tun `ng serve` to initialize `testing-app`.