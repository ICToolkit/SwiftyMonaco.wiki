# Welcome to the SwiftyMonaco wiki!
`SwiftyMonaco` is a wrapper for [Monaco Editor](https://microsoft.github.io/monaco-editor/) from Microsoft.

<img width="1012" alt="image" src="https://user-images.githubusercontent.com/17158860/111897521-60620800-8a31-11eb-9250-ec45b40e56cf.png">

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

## Theming
<img width="1012" alt="image" src="https://user-images.githubusercontent.com/17158860/111897521-60620800-8a31-11eb-9250-ec45b40e56cf.png">
<img width="1012" alt="image" src="https://user-images.githubusercontent.com/17158860/111897745-b7b4a800-8a32-11eb-8783-d21d96b4cc10.png">