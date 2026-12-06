# qt-build

GitHub Actions 编译 Qt 6.8.4（MSVC 2022，32 位）。shared 和 static 是两个独立工作流，可在 Actions 页面手动触发（`workflow_dispatch`）：

| 构建类型 | 工作流 | 配置参数 | 产物 | Release 标签 |
| --- | --- | --- | --- | --- |
| shared（动态库） | [`qt6-build.yml`](.github/workflows/qt6-build.yml) | `-shared` | `Qt_6.8.4-shared-Release_msvc2022_32.7z` | `temp_Qt_6.8.4-shared-Release_msvc2022_32` |
| static（静态库，/MD） | [`qt6-build-static.yml`](.github/workflows/qt6-build-static.yml) | `-static` | `Qt_6.8.4-static-Release_msvc2022_32.7z` | `temp_Qt_6.8.4-static-Release_msvc2022_32` |

两个产物分别上传到 Actions Artifacts 并发布到各自的临时 Release，互不干扰。

## Windows 7 兼容补丁

构建前会用 `Apply Windows 7 backport` 步骤下载 [crystalidea/qt6windows7](https://github.com/crystalidea/qt6windows7) 的 `v${QT_VERSION}` 标签补丁包（当前为 `v6.8.4`），并把其中的 `qtbase`、`qtmultimedia` 直接覆盖进解压后的 Qt 源码树：

- `qtbase`：必需，包含 Win7 下动态解析 Win8/10 API 的核心回移植（mutex、timer、DPI、字体、DNS、平台插件、UI Automation 等）。
- `qtmultimedia`：FFmpeg 插件与 WASAPI 音频后端在 Win7 上的修复，保证视频/声音可用。
- `qtwebengine`：当前配置 `-skip qtwebengine`，该目录的补丁（仅覆盖 Qt PDF）不会应用。

切换 Qt 版本时，补丁标签由 `QT_VERSION` 自动推导，需确保上游仓库存在同名 `vX.Y.Z` 标签。Win7 上运行还需 SP1 与 KB2670838；D3D12 后端不可用，Qt Quick 建议使用 `QSG_RHI_BACKEND=opengl` 或 `QT_QUICK_BACKEND=software`。

## 静态版本使用注意

- 静态版本使用 `-static`，但不带 `-static-runtime`：Qt 库静态链接，MSVC 运行库保持动态链接（`/MD`），使用方工程可沿用 Visual Studio 默认运行库设置，目标机器需要对应版本的 VC++ 运行库。
- 静态 Qt 不会自动加载插件，使用 `qwindows` 平台插件以及图片格式等插件时，需要在 `.pro` 中用 `QTPLUGIN += qwindows qjpeg ...`，或在 CMake 中用 `qt_import_plugins(...)` 显式链接。
- 静态构建不包含 examples / tests，`qtwebengine` 被跳过，OpenGL 使用 desktop 模式（不支持动态 OpenGL）。

## 修改构建参数

两个 yml 顶部的 `QT_VERSION` / `QT_VERSION2` 控制 Qt 版本，需要同时修改；`FILE_NAME` 控制产物与 Release 命名，静态库特有参数在 `qt6-build-static.yml` 的 `configure.bat` 行。
