# OVO哔哩（基于轻哩 LiLite 1.0.80 源码改造）

## 这个工程改了什么
- 删除 Firebase 遥测：移除 `Sources/CFirebaseTelemetry`、Package.swift 的 firebase 目标、`PiliNativeApp.swift` / `DeviceScene.swift` 的调用、Xcode 的 "Embed Firebase resources" 阶段。上报彻底不存在。
- 删除小店：移除 `Social/CreatorShop.swift` 及 `CreatorLibrary.swift`、`CreatorSpace.swift` 里的入口。
- 品牌：显示名 `OVO哔哩`，包名 `com.ovo.bili`，URL scheme `ovobili`，源码内「轻哩」字样全部替换。
- 图标：`App/Assets.xcassets/AppIcon.appiconset/AppIcon.png` 已换成 OVO 粉底小电视图标。
- 主题色：新增 `OVOTheme.pink`(#FB7299) 并作为全局 tint。

## 怎么编译（需要 macOS + Xcode 15+）
```bash
./build.sh --prepare     # 首次：构建 MediaKit 的 ffmpeg/mpv 等 C 库，只跑一次
./build.sh --release     # 产出 dist/PiliNative-release-unsigned.ipa
```
或用 Xcode 打开 `LiLite.xcodeproj`，选真机 Archive。

最低 iOS 17.0。
