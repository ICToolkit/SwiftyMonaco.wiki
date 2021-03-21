# Welcome to the SwiftyMonaco wiki!
`SwiftyMonaco` is a wrapper for [Monaco Editor](https://microsoft.github.io/monaco-editor/) from Microsoft.

## Supported platforms
| Platform | State |
| --- | --- |
| macOS 11+ | seems to run relatively stable |
| iPadOS 14+ | instable, not tested |

## Features
- [x] Syntax highlighting
- [x] Automatic interface theme detection

## Basic example
```swift
struct EditorView: View {
    @State var text: String
    
    var body: some View {
        SwiftyMonaco(text: $text)
    }
}
```