# pack.json

The pack.json file in project directories must follow the following format (written as a TypeScript interface):
```typescript
interface PackFormat {
  name: string;
  author: string;
  minecraft: {
    version: string;
    modloader: {
      name: 'forge';
      version: string;
    }
  }
  mods: any[] // Array type not defined in wiki at the moment
}
```