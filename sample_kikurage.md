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

//@TODO オプションは構造体のほうが良いのでは？
odFS.rm('./folder', recursive=true, force=true);
```

```TypeScript
let dbFS = new FileSystem<DropBox>();

// ls<T> : (path: (string|FileSystem<T>.File)) -> FileSystem<T>.File[]

let items = odFS.ls('./');
```

### Chain

```TypeScript
let odFS = new FileSystem<OneDrive>();

// mkdir<T> : (path:(string|FileSystem<T>.File)) -> FileSystem<T>
// cd<T> : (path:(string|FileSystem<T>.File)) -> FileSystem<T>

odFS
  .mkdir('./folder')
  .cd('./folder')
  .mkdir('./sub_folder');
```

### ストレージ間の移動

```TypeScript
let gdFS = new FileSystem<GoogleDrive>();

// mv<T, U> : ( src:(string|FileSystem<T>), dest:(string|FileSystem<U>) ) -> FileSystem<T>

odFS.mv('./folder', gsFS('./workspace'));

// @TODO: ここはクライアント自信が仲介?
//  OneDrive --(Download)--> クライアント --(Upload)--> GoogleDrive
```