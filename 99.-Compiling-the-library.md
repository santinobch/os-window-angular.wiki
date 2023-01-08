I have made a custom npm script that compiles the library automatically, **This will delete `./dist` so any previus compilation will be lost**: 

```npm run compile```

After deleting `./dist` it builds `os-window-angular`, and uses `npm link` to link the build with `testing-app`. You can then check if the build is working by editing the `app.module.ts` file on the `testing-app`, you must comment:

```typescript
import { OsWindowModule, OsConfigModule, OsButtonModule } from '../../../os-window-angular/src/public-api';
```

and uncomment:

```typescript
//import { OsWindowModule, OsConfigModule, OsButtonModule } from "@santinobch/os-window-angular";
```

**After that run `ng serve` to initialize `testing-app`.**