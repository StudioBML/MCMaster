# 更新日志

## v1.0.0 · Python 桌面版

- 将网页版移植为 Python 桌面程序，提供 Windows x64 便携包，解压后可运行，无需额外安装 Python。
- 统一网格和方块贴图的坐标变换，修正高倍率缩放时的累积错位。平移画布时复用渲染缓冲和纹理缓存。
- 改善高 DPI 显示和图纸缩放清晰度。工具栏按网格、主线、工具、选区、方块和像素画分组，拖动画布时按钮统一变暗，松开后恢复各自状态。
- 恢复骨粉 Logo，启动和鼠标悬停时可播放动画。支持简体中文、日文和英文。
- 保留工程保存、像素画拟合及 .schem 导出，并支持导入本地方块贴图。公开构建使用默认纹理。

## 获取源码和在线构建

- [下载 v1.0.0 Python 源码](../../raw/main/Bone-Meal-MC-Master-v1.0.0-Source.zip)，包含测试、构建脚本和 Go 启动器源码。
- 打开 [GitHub Actions](../../actions)，选择 **Build Windows x64 portable package**。有仓库写入权限的成员可点击 **Run workflow**，运行结束后从 **Artifacts** 下载 Windows x64 便携包。
