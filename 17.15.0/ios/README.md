# Rusda 17.15.0 iOS 构建

基线为官方 Frida `17.15.0`（对齐宿主机锁定环境 `frida==17.15.0` / `frida-tools==14.11.0`），基于上游 `taisuii/rusda` `17.15.0` 通用补丁叠加 `17.23.1/ios` Mach-O 隐身补丁（0 冲突套用），在 Apple Silicon Mac（macOS 26.3.1、Xcode 26.2 / iPhoneOS 26.2 SDK）上本地构建，使用 ad-hoc 签名：

- `rusda-server-17.15.0-ios-arm64e.xz`：`arm64e`（适配 iPhone XS / 11 及更新机型的 Dopamine Rootless 越狱，内嵌 `arm64 + arm64e` 通用 Agent）
- `rusda-server-17.15.0-ios-arm64.xz`：`arm64`（适配 iPhone 6s–X 的 palera1n / checkra1n 越狱，内嵌 `arm64 + arm64e` 通用 Agent）
- `rusda-inject-17.15.0-ios-arm64e.xz`：`arm64e`
- `rusda-inject-17.15.0-ios-arm64.xz`：`arm64`
- `rusda-gadget-17.15.0-ios-universal.dylib.xz`：`arm64 + arm64e` 通用动态库（适配非越狱重签注入）

## 复现步骤

在 macOS 上准备 Xcode（设置 `DEVELOPER_DIR`）、Node.js 和 Python 3：

```bash
git clone --depth 1 --recurse-submodules --shallow-submodules -b 17.15.0 https://github.com/frida/frida.git frida-17.15.0-ios
cd frida-17.15.0-ios
RUSDA=/path/to/rusda/17.15.0

git apply --exclude=releng "$RUSDA/patches/deliver/superrepo.patch"
( cd subprojects/frida-core && git apply "$RUSDA/patches/deliver/frida-core.patch" )
( cd subprojects/frida-gum && git apply "$RUSDA/patches/deliver/frida-gum.patch" )
( cd subprojects/frida-core && git apply "$RUSDA/ios/frida-core-ios.patch" )

export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
export PATH="/opt/homebrew/bin:$PATH"
export PYTHON="$(command -v python3)"
export IOS_CERTID="-"
export MACOS_CERTID="-"

for ARCH in ios-arm64e ios-arm64; do
  mkdir -p "build-$ARCH"
  (
    cd "build-$ARCH"
    ../configure --prefix="$PWD/../dist-$ARCH" --host="$ARCH" \
      --enable-server --enable-gadget --enable-inject
    make -j"$(sysctl -n hw.ncpu)"
    make install
  )
done

python3 "$RUSDA/ios/verify-ios.py" "$PWD"
```

## 补丁与校验说明

- `frida-core-ios.patch` 在 `tools/post-process.py` 的 `codesign` 步骤之前调用 `src/topatch-macho.py`，对每个 thin 64-bit Mach-O（`rusda-server`、`rusda-inject`、`rusda-gadget` 与 `arm64`/`arm64e` 双架构 `rusda-agent`）执行等长隐身替换：
  - `__cstring` / `__const`：`FridaScriptEngine` / `GLib-GIO` / `GDBusProxy` / `GumScript` / `gum-js-loop` / `gmain` / `gdbus`
  - 入口与原始库名：`frida_agent_main` → `rusda_agent_main`、`libfrida-agent-raw` → `librusda-agent-raw`、`libfrida-gadget-raw` → `librusda-gadget-raw`
  - `__LINKEDIT` 符号表：`frida` → `rusda`、`FRIDA` → `RUSDA`
- 全部 10 份产物（含两套构建树内嵌 `arm64`/`arm64e` Agent）均已通过 `codesign --verify --strict`、`xcrun lipo -info`、`xcrun dyld_info -exports`（Agent 正常导出 `_rusda_agent_main`）、entitlements 检查（含 `task_for_pid-allow` / `platform-application` / `get-task-allow` / `run-unsigned-code` / `com.apple.private.skip-library-validation`）以及零残留特征字符串校验。
- 所有产物采用 ad-hoc 签名：越狱 Rootless（Dopamine）设备可直接部署并按需 `ldid` 重签权限；非越狱设备将 `rusda-gadget.dylib` 注入目标 IPA 时需随目标 App 一起用签名证书重签。
