## SDK側の実装
```swift
enum FileSystemError: Error {
    case notMatch
}

protocol Node: CustomStringConvertible {
    var isDir: Bool { get }
    var fileSystem: FileSystem { get }
    var metaData: MetaData { get }
}

extension Node {
    var description: String {
        return ""
    }
}

protocol FileSystem: class {
    var id: String { get }
    func home() -> Directory
}

extension FileSystem {
    var id: String {
        return String(describing: Mirror(reflecting: self))
    }
}

struct MetaData {
}

struct File: Node {
    var isDir: Bool {
        return false
    }
    var fileSystem: FileSystem
    var metaData: MetaData
}

struct Option {
}

struct Directory: Node {

    var fileSystem: FileSystem
    var metaData: MetaData

    var isDir: Bool {
        return true
    }

    func mkdir(name: CustomStringConvertible) {
    }

    func cd(path: String, option: Option? = nil) throws -> Directory {
        return Directory(fileSystem: self.fileSystem, metaData: self.metaData)
    }

    func cd(path: Node, option: Option? = nil) throws -> Directory {
        if path.fileSystem.id != self.fileSystem.id {
            throw FileSystemError.notMatch
        }
        return Directory(fileSystem: self.fileSystem, metaData: self.metaData)
    }

    func ls() -> [Node] {
        return []
    }

    func mv(src: String, dest: String, option: Option? = nil) throws {
    }

    func mv(src: String, dest: Node, option: Option? = nil) throws {
    }

    func mv(src: Node, dest: String, option: Option? = nil) throws {
    }

    func mv(src: Node, dest: Node, option: Option? = nil) throws {
    }

    func rm(path: String, option: Option? = nil) throws {
    }

    func find(path: String, option: Option? = nil) throws {
    }

}
```


## クライアント側の実装
```swift
final class GoogleDriveFileSystem: FileSystem {
    func home() -> Directory {
        return Directory(fileSystem: self, metaData: MetaData())
    }
}

final class DropBoxFileSystem: FileSystem {
    func home() -> Directory {
        return Directory(fileSystem: self, metaData: MetaData())
    }
}

let gdFs = GoogleDriveFileSystem()

try! gdFs.home().cd(path: gdFs.home())
try! gdFs.home().cd(path: "kikurage")

let dbFs = DropBoxFileSystem()
try! dbFs.home().cd(path: gdFs.home())
```