# revenant-ios

Modern apps for old iPhones, iPads and iPod touches: iPhone 3GS to 4S, iPad 1 and 2, and the iPod touch of the same years.

An app is written as for the latest iOS and built with its own build system. What the old system lacks comes from the platform as system libraries, so the app does not know how old the device is.

## Repositories

| Repository | What it is |
| --- | --- |
| [revenant](https://github.com/revenant-ios/revenant) | The platform and its toolchain: backports of today's frameworks, SwiftUI, Combine and WebKit as system frameworks, the Swift runtime as a system library, and the build tools that compile for old devices |
| [llvm-project](https://github.com/revenant-ios/llvm-project) | LLVM and clang of the Swift release, with the changes that compile for iOS releases older than Apple's minimum |
| [swift](https://github.com/revenant-ios/swift) | The Swift compiler and standard library, with the changes that build for those releases |
| [swift-driver](https://github.com/revenant-ios/swift-driver) | The Swift compiler driver, without the minimum iOS deployment target |

Each fork keeps its changes as commits on a `patched/<release tag>` branch, on top of the upstream release tag.
