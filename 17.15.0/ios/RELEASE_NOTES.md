## rusda 17.15.0-ios.1（iOS `arm64e` + `arm64` + Universal Gadget）

基于官方 Frida `17.15.0`（严格对齐宿主机 `frida==17.15.0` / `frida-tools==14.11.0`），在 `zhizhuodemao/rusda` `17.15.0` 通用补丁上叠加 `frida-core-ios.patch` + `topatch-macho.py`（于 `codesign` 之前完成 Mach-O 特征字符串、`__LINKEDIT` 符号与 `_rusda_agent_main` 入口等长替换），于 Apple Silicon Mac（macOS 26.3.1 / Xcode 26.2）本地构建。

### 产物清单
- `rusda-server-17.15.0-ios-arm64e.xz`：`arm64e` 服务端（推荐 iPhone XS / 11 及以上 Dopamine Rootless 越狱使用；内嵌 `arm64 + arm64e` 通用 Agent）
- `rusda-server-17.15.0-ios-arm64.xz`：`arm64` 服务端（适配 iPhone 6s–X palera1n / checkra1n 越狱；内嵌 `arm64 + arm64e` 通用 Agent）
- `rusda-inject-17.15.0-ios-arm64e.xz`：`arm64e` 独立注入器
- `rusda-inject-17.15.0-ios-arm64.xz`：`arm64` 独立注入器
- `rusda-gadget-17.15.0-ios-universal.dylib.xz`：`arm64 + arm64e` 通用动态库（适配非越狱重签注入）
- `SHA256SUMS`：以上 5 个压缩包的 SHA-256 校验值

### 宿主机版本对齐
- `frida==17.15.0`
- `frida-tools==14.11.0`（iOS ObjC / Swift Bridge 已内置在 `frida_tools/bridges/{objc,swift}.js`）

### 静态校验状态
- 全部产物及内嵌 `arm64` / `arm64e` Agent 均通过 `codesign --verify --strict`、`xcrun lipo -info`、`xcrun dyld_info -exports`（确认导出 `_rusda_agent_main`）、关键 entitlements 检查（`task_for_pid-allow`、`platform-application`、`get-task-allow`、`run-unsigned-code`、`com.apple.private.skip-library-validation`）以及零未替换 Frida 特征字符串校验；全部 `.xz` 包均通过 `xz -t` 与 SHA-256 校验。
- 产物采用 ad-hoc 签名：非越狱重签注入 `rusda-gadget.dylib` 时需随目标 App 证书一并重签。完整复现步骤见 `17.15.0/ios/README.md`。
