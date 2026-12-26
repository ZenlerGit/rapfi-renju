# Rapfi（五子棋引擎）源码 + 我们的编译补丁

这个仓库只放 [Rapfi](https://github.com/dhbloo/rapfi) 的源码，以及「群弈五子棋」编译它时用的两份补丁。
没有任何别的代码和内容。

- 上游：https://github.com/dhbloo/rapfi ，tag `250615`，一字未改（第一次提交就是上游原样）。
- 许可：**GNU General Public License v3.0**，正文见 [Copying.txt](Copying.txt)。作者见 [AUTHORS](AUTHORS)。
- 权重（神经网络文件）**不在这里**：它们来自 https://github.com/dhbloo/rapfi-networks ，许可是 CC0 1.0。

## 补丁

| 文件 | 用途 | 改了什么 |
|---|---|---|
| `patches/android-ndk.patch` | 安卓 App 里的引擎（NDK 编译） | 两个头文件补 `#include <vector>`；CMake 里安卓链接 `atomic` |
| `patches/wasm-single-thread.patch` | 网页版引擎（Emscripten，单线程） | `ThreadPool::waitForIdle` 加 `MULTI_THREADING` 宏保护；去掉 closure 压缩和权重打包；补 `FS` 导出 |

补丁是按 `scripts/rapfi-android/build.sh` 和 `scripts/rapfi-wasm/build.sh` 里的改写步骤生成的，
构建脚本在 https://github.com/ZenlerGit/renju-online （私有仓库，也可以去那边看编译脚本本身）。

## 说明

- 本仓库只用来让大家能看到我们改了哪里、拿到对应源码；编译产物不在这里。
- 安卓引擎只在玩家自己的手机上作为独立可执行文件运行；服务器上的引擎（`deploy/install-engine.sh`）是另一份官方发布包，不是这里编的。
