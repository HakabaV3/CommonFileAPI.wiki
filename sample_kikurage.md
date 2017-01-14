`FileSystem`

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
let odFS = new FileSystem<GoogleDrive>();

gdFS.mkdir('./folder');

let items: FileSystem<OneDrive>.File = odFS.ls('./');

odFS.rm('./folder', recursive=true, force=true);
```
