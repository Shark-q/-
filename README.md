# iOS 集成指南

本文档介绍如何在 iOS 项目中集成和使用本模块。

---

## 环境要求

- iOS 13.0+
- Xcode 14+
- Swift 5.7+

---

## 安装方式

### 方式一：Swift Package Manager（推荐）

1. 在 Xcode 中打开你的项目，选择 **File > Add Packages...**
2. 在搜索栏输入仓库地址
3. 选择版本规则（建议选择 `Up to Next Major Version`）
4. 点击 **Add Package**

或者在 `Package.swift` 中手动添加依赖：

```swift
dependencies: [
    .package(url: "https://github.com/shark-q/-", from: "1.0.0")
]
```

然后在 target 中添加：

```swift
.target(
    name: "YourApp",
    dependencies: ["YourModuleName"]
)
```

### 方式二：CocoaPods

在 `Podfile` 中添加：

```ruby
pod 'YourModuleName', '~> 1.0'
```

然后运行：

```bash
pod install
```

### 方式三：手动集成

1. 下载本仓库源码
2. 将源文件拖拽到你的 Xcode 项目中
3. 确保勾选 **Copy items if needed**
4. 在 **Target Membership** 中选择你的 target

---

## 快速开始

### 1. 导入模块

```swift
import YourModuleName
```

### 2. 初始化

```swift
// AppDelegate.swift 或 App.swift 中初始化
let client = YourModule.configure(apiKey: "YOUR_API_KEY")
```

### 3. 基本使用示例

```swift
import UIKit
import YourModuleName

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        
        // 调用模块功能
        YourModule.shared.doSomething { result in
            switch result {
            case .success(let data):
                print("成功：\(data)")
            case .failure(let error):
                print("错误：\(error.localizedDescription)")
            }
        }
    }
}
```

### 4. SwiftUI 使用示例

```swift
import SwiftUI
import YourModuleName

struct ContentView: View {
    @StateObject private var viewModel = YourViewModel()
    
    var body: some View {
        VStack {
            Text(viewModel.result)
                .padding()
            
            Button("执行操作") {
                viewModel.performAction()
            }
        }
        .onAppear {
            viewModel.initialize()
        }
    }
}
```

---

## 配置选项

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `apiKey` | `String` | 必填 | 你的 API 密钥 |
| `timeout` | `TimeInterval` | `30.0` | 请求超时时间（秒） |
| `environment` | `Environment` | `.production` | 运行环境 |

---

## 权限配置

根据功能需要，在 `Info.plist` 中添加相应权限：

```xml
<!-- 网络访问（如需） -->
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <false/>
</dict>

<!-- 相机权限（如需） -->
<key>NSCameraUsageDescription</key>
<string>需要使用相机以完成操作</string>

<!-- 相册权限（如需） -->
<key>NSPhotoLibraryUsageDescription</key>
<string>需要访问相册以完成操作</string>
```

---

## 常见问题

**Q: 编译时提示找不到模块？**
A: 确认已正确添加依赖，并在 target 的 **Frameworks, Libraries, and Embedded Content** 中包含该库。

**Q: 如何切换测试环境？**
A:
```swift
YourModule.configure(apiKey: "TEST_KEY", environment: .sandbox)
```

**Q: 是否支持 Objective-C？**
A: 支持，在 Objective-C 文件中使用：
```objc
@import YourModuleName;
```

---

## 更多资源

- [API 文档](#)
- [示例项目](#)
- [更新日志](#)
- [问题反馈](https://github.com/shark-q/-/issues)
