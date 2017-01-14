`FileSystem`

## TODO

- OAuth・初期化どうする？どう統一化する？
- 各エンティティが持つべきプロパティ

## 構造体・エンティティ

### `FileSystem<T>`

ストレージTのファイルシステム

- `FileSystem<Local>`
- `FileSystem<GoogleDrive>`
- `FileSystem<DropBox>`
- `FileSystem<OneDrive>`
- ...

### `FileSystem<T>.File`

ストレージTのノード（ファイル、フォルダを含む）

## 例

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

- `ls`
- `mv`
- `cd`
- `rm`
- `mkdir`
- `find`

```TypeScript
let odFS = new FileSystem<OneDrive>();

odFS.mkdir('./folder');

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

// @TODO: ここはクライアント自身が仲介?
//  OneDrive --(Download)--> クライアント --(Upload)--> GoogleDrive
```