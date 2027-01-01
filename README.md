# Qt Image Formats 定制版

本仓库的 `main` 分支供 [Qt SDK](https://github.com/wangwenx190/qt-sdk) 使用。`upstream` 跟踪 [Qt Image Formats 的 dev 分支](https://github.com/qt/qtimageformats/tree/dev)。定制版解决了图像插件和性能测试对系统 zlib 配置的依赖。

## 让 TIFF 插件使用 Qt 自带的 zlib

[定制版 Qt Base](https://github.com/wangwenx190/qtbase/tree/custom3) 固定内置 zlib，已经移除系统 zlib 的选择开关。上游的构建逻辑仍按这个开关查找压缩库，导致配置阶段可能失败。

使用随模块提供的 libtiff 时，CMake 直接要求并链接 Qt 的私有压缩库 `Qt::ZlibPrivate`。qmake 的 zlib 依赖规则也统一使用 Qt 内置版本。这样，TIFF 的 Deflate 压缩和解压使用与 Qt Base 同源的实现。选择系统 libtiff 时，仍由系统库管理自身的压缩依赖。

## 让性能测试跟随实际启用的图像格式

CMake 和 qmake 分别根据 MNG、TIFF 功能是否启用来决定是否构建对应的性能测试。系统 zlib 的存在无法说明这两种编解码器是否可用。按格式判断后，使用内置 zlib 的构建也能运行已启用格式的测试，未启用的格式不会引入额外依赖。

[查看相对上游的完整差异](https://github.com/wangwenx190/qtimageformats/compare/upstream...main) · [许可声明](LICENSES/)
