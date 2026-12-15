# revenant-ios

Modern apps for old iPhones, iPads and iPod touches: iPhone 3GS to 4S, iPad 1 and 2, and the iPod touch of the same years.

An app is written as for the latest iOS and built with its own build system. What the old system lacks comes from the platform as system libraries, so the app does not know how old the device is.

## Repositories

| Repository | What it is |
| --- | --- |
| [revenant](https://github.com/revenant-ios/revenant) | The platform: backports of today's frameworks, SwiftUI, Combine and WebKit as system frameworks, and the Swift runtime as a system library |
| [toolchain](https://github.com/revenant-ios/toolchain) | The xmake addon that builds for old devices: the apple-ios toolchain, its rules and checks, and the package repository of the SDK, linker, runtimes and tools |
| [react-native](https://github.com/revenant-ios/react-native) | React Native 0.86 for iOS 6.1.3 on armv7: the host, its packages and tests, built by xmake with revenant |
| [skills](https://github.com/revenant-ios/skills) | Claude Code plugin with the skills for building an app with revenant: `/plugin marketplace add revenant-ios/skills`, then `/plugin install revenant@revenant-ios` |
| [emulator](https://github.com/revenant-ios/emulator) | Emulator of legacy iPhone OS and iOS userlands on macOS arm64, used by `xmake emulate` |
| [recompiler](https://github.com/revenant-ios/recompiler) | Static recompiler: a compiled arm64 iOS app in, an armv7 binary that runs on iOS 6 out |
| [firmware-tools](https://github.com/revenant-ios/firmware-tools) | Decrypts iOS root filesystems, Apple Encrypted Archives and kernelcaches |

## Forks

Each fork keeps revenant's changes as commits on a `patched/<release tag>` branch, on top of the upstream release tag. revenant's package recipes pin those commits. What takes long to build, such as LLVM, is published once as a release of its fork and downloaded.

| Area | Forks |
| --- | --- |
| Compilers and linkers | [llvm-project](https://github.com/revenant-ios/llvm-project), [swift](https://github.com/revenant-ios/swift), [swift-driver](https://github.com/revenant-ios/swift-driver), [cctools-port](https://github.com/revenant-ios/cctools-port), [apple-libtapi](https://github.com/revenant-ios/apple-libtapi), [ldid](https://github.com/revenant-ios/ldid) |
| Bazel rules | [rules_apple](https://github.com/revenant-ios/rules_apple), [rules_swift](https://github.com/revenant-ios/rules_swift), [apple_support](https://github.com/revenant-ios/apple_support) |
| Frameworks | [WebKit](https://github.com/revenant-ios/WebKit), [OpenCombine](https://github.com/revenant-ios/OpenCombine), [swift-crypto](https://github.com/revenant-ios/swift-crypto), [swift-system](https://github.com/revenant-ios/swift-system), [swift-asn1](https://github.com/revenant-ios/swift-asn1) |
| Libraries | [openssl](https://github.com/revenant-ios/openssl), [boringssl](https://github.com/revenant-ios/boringssl), [FFmpeg](https://github.com/revenant-ios/FFmpeg), [tesseract](https://github.com/revenant-ios/tesseract), [SocketRocket](https://github.com/revenant-ios/SocketRocket), [RaTeX](https://github.com/revenant-ios/RaTeX), [hermes](https://github.com/revenant-ios/hermes) |
| Emulator and recompiler | [dynarmic](https://github.com/revenant-ios/dynarmic), [rellume](https://github.com/revenant-ios/rellume), [farmdec](https://github.com/revenant-ios/farmdec), [swiftshader](https://github.com/revenant-ios/swiftshader), [glslang](https://github.com/revenant-ios/glslang) |
