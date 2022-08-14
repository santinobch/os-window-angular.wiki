[I love buttons](https://www.youtube.com/watch?v=K4dx42YzQCE) to use them you need to import them and then add them to the NgModule imports:

```typescript
import { OsWindowModule, OsConfigModule } from './os-window/os-window.module';

...

imports: [
  OsWindowModule,
  OsConfigModule
]
```

