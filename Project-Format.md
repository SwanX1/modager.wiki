## Directory layout
```
project
|-- overrides
|   |-- any overrides go here
|-- mods *
|   |-- mod jars go here
|-- icon.png * **
|-- pack.json

* - Optional
** - Filename may change
```

## pack.json

The pack.json file in project directories must follow the following format (written as a TypeScript interface):
```typescript
interface PackFormat {
  name: string;
  author: string;
  icon?: string;
  minecraft: {
    version: string;
    modloader: {
      name: 'forge';
      version: string;
    }
  }
  mods: Mod[];
}

interface Mod {
  id: number;
  name: string;
  authors: Author[];
  websiteUrl: string;
  categories: Category[];
  primaryCategoryId: number;
  slug: string;
  iconUrl: string;
  installedFileId: number;
  summary: string;
}

interface Author {
  name: string;
  url: string;
  id: number;
}

interface Category {
  categoryId: number;
  name: string;
  url: string;
  avatarUrl: string;
  parentId: number;
}
```