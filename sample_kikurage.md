`FileSystem`

## 構造体・エンティティ

`FileSystem`

`File`

### フォルダを作る

```TypeScript
let odFS = new FileSystem<OneDrive>();

odFS.mkdir('./folderA');
```

```TypeScript
let gdFS = new FileSystem<GoogleDrive>();

gdFS.mkdir('./folderB');
```

### 基本的にUnixコマンド準拠

```TypeScript
let odFS = new FileSystem<OneDrive>();

odFS.mkdir('./folder');

let items: FileSystem<OneDrive>.File = odFS.ls('./');

odFS.rm('./folder', recursive=true, force=true);
```

### Chain

```TypeScript
let odFS = new FileSystem<OneDrive>();

// mkdir<T> : (path:string) -> FileSystem<T>
// mv<T> : (path:string) -> FileSystem<T>

odFS
  .mkdir('./folder')
  .mv('./folder)
  .mkdir('./sub_folder);
```
