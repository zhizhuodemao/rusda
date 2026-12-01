# `frida-java-bridge` v7.1.0 宿主机桥接补丁说明

## 为什么 Frida 17 还需要单独替换宿主机的 `java.js`？

从 **Frida 17** 开始，`frida-java-bridge` 不再内嵌在手机端 `frida-agent.so` / `rusda-server` 中，而是打包在宿主机 Python 包 `frida-tools` 的 `frida_tools/bridges/java.js` 里，由宿主机 CLI 注入目标进程。

截至 `frida-tools 14.11.0`（乃至 `14.13.2`），内置的 `java.js` 仍停留在 **`frida-java-bridge 7.0.x`**，尚未合入上游 **`v7.1.0`**（2026-11-16）针对 Android 14–16 的两个关键修复：

1. **跳过 `DeoptManager::FinishSetup()`（上游 commit `07f10b9`）**：旧版调用 `art::Runtime::EnsurePluginLoaded("libopenjdkjvmti.so")` 会把整个 ART 运行时切换为 `kJavaDebuggable`，清空 JIT 并永久禁用 AOT，导致大型 Multi-DEX App 启动耗时暴涨触发 15s ANR，同时暴露可调试状态。
2. **userfaultfd (CMC) GC 下使用 `LinearAlloc` 克隆 `ArtMethod`（上游 commit `bc76d7e`）**：Android 14–16 默认开启 userfaultfd GC；旧版把 Hook 克隆的 `ArtMethod` 放在 native heap，GC 压缩移动类后 `declaring_class_` 成为野指针，触发 `ExecuteSwitchImplCpp` / `DoCall` `SIGSEGV`。

## 本仓库额外补充的 3 处修复（`frida-java-bridge-v7.1.0.patch`）

在 `frida-java-bridge v7.1.0` 之上，本补丁在 `lib/android.js` 补充了 3 处防御性修复：

1. **`ensurePluginLoaded` 补传 `nativeFunctionOptions`（`{ exceptions: 'propagate' }`）**：避免 `NativeFunction` 默认 `exceptions: 'steal'` 劫持 ART 正常信号导致 `Error: access violation accessing 0x0 at De (/frida/bridges/java.js:1)`。
2. **`errorPtr` 从 `pointerSize`（8B）改为 `3 * pointerSize`（24B）**：匹配 arm64 libc++ `std::__1::basic_string<char>` 尺寸，防止 `EnsurePluginLoaded` 写错误字符串时堆溢出 16 字节。
3. **`withoutDebuggableTransition` 的 `dlsym` Hook 判空与符号兜底**：对 `args[1]`、`Process.findModuleByName('libopenjdkjvmti.so')` 判空，并对 `FinishSetup` 增加 `findSymbolByName` 兜底。

## 产物与复现

- **GitHub Actions 工作流**：`.github/workflows/build-java-bridge.yml`（全自动拉取 `frida/frida-java-bridge@v7.1.0` → 应用本补丁 → 按官方 `frida-tools/bridges/rollup.config.ts` 规范打包并校验）
- **Release 产物名**：`frida-java-bridge-7.1.0-fix.1.js`（及 `.sha256`）
- **宿主机替换路径**：`<venv>/lib/python*/site-packages/frida_tools/bridges/java.js`（替换前备份为 `java.js.orig`）
