# Abeta KMP Kit — Swift Package Manager Mirror

Direct-URL binary Swift Package Manager distribution for [`Abeta-dev/kmp`](https://github.com/Abeta-dev/kmp) Apple Release XCFrameworks and ready-made SwiftUI renderers (`AbetaSduiSwiftUI` & `AbetaSduiKit` for iOS/iPadOS 15+, `AbetaWatchSwiftUI` & `AbetaWatchKit` for watchOS 9+).

- **Latest Release**: `0.10.1` (`v0.10.1`)
- **Upstream Release Assets**: https://github.com/Abeta-dev/kmp/releases/tag/v0.10.1

## Xcode — Add Package Dependency

1. Open your Xcode project -> **File -> Add Package Dependencies...**
2. Enter the package URL:
   ```
   https://github.com/Abeta-dev/kmp-spm
   ```
3. Select **Up to Next Major Version** starting from `0.10.1` (note: SwiftPM prefers SemVer tags like `0.10.1`, and both `0.10.1` and `v0.10.1` work in Xcode).
4. Link **`AbetaSduiSwiftUI`** (or low-level **`AbetaSduiKit`**) to your iOS/iPadOS 15+ target and/or **`AbetaWatchSwiftUI`** (or low-level **`AbetaWatchKit`**) to your watchOS 9+ target.

## `Package.swift` Dependency

```swift
dependencies: [
    .package(url: "https://github.com/Abeta-dev/kmp-spm.git", from: "0.10.1"),
]
```

```swift
// iOS / iPadOS SwiftUI target
import AbetaSduiSwiftUI
AbetaIosRootAppView(initialScreenId: "store-home", bffBaseUrl: nil)

// watchOS SwiftUI target
import AbetaWatchSwiftUI
AbetaWatchSduiView(bffBaseUrl: nil, initialScreenId: "watch-status")
```
