# PicPress 轻压

PicPress 轻压是跨平台图片压缩工具，英文名 PicPress。图片只在本机处理：压缩、转格式和加水印都不需要联网，也不上传图片。

拖入图片或整个文件夹，可以按质量或目标体积批量压缩；支持 JPG、PNG、WebP、AVIF、TIFF 之间的格式转换、尺寸调整、命名模板和重名策略。还支持文字与图片水印，包括多行文字、九宫格位置和斜向平铺。

支持 Windows、macOS 和 Linux。界面可以跟随系统语言，也可以选简体中文或 English。另有不打开窗口的命令行版 `picpress-cli`，压缩规则与桌面版一致，适合写进脚本批量处理。

- 官网：<https://picpress.cn>
- 使用说明：<https://picpress.cn/guide.html>
- 常见问题：<https://picpress.cn/faq.html>
- 命令行说明：<https://picpress.cn/guide.html#cli>
- 作者：obaby · <https://zhongxiaojie.cn>

## 相关工具：图览（PicView）

需要在本地管理和查看照片时，可以用同作者的 [图览（PicView）](https://photoview.cn)。它是跨平台桌面看图工具，可以缩放、平移、裁剪旋转和打分；照片留在本机，查看不需要联网。

- 官网：<https://photoview.cn>

## 这个仓库里有什么

这个仓库只保存发版文件，源代码不在这里。

安装包、绿色版和命令行版在 [Releases](https://github.com/obaby/picpress/releases)。各系统的下载地址写在 [packages](packages/README.md)。

| 系统 | 安装包 | 绿色版 | 命令行版 |
| --- | --- | --- | --- |
| macOS | `.dmg`，打开后把 PicPress 拖到“应用程序” | `.zip`，解压后打开 PicPress.app | `picpress-cli-…-macos-…`，`chmod +x` 后运行 |
| Windows | 文件名以 `-setup.exe` 结尾 | `-portable.exe`，免安装直接运行 | `picpress-cli-…-windows-….exe` |
| Linux | `.deb` | `.AppImage`，加可执行权限后运行 | `picpress-cli-…-linux-…`，`chmod +x` 后运行 |

当前登记的最新版本是 2.0.3。

## 更新说明

以下说明对应 2.0.3。

- 文件列表支持拖动表头分割线调整「文件」「尺寸」「原始」「压缩后」「节省」「状态」列宽，比例会记住
- 设置里可以重置文件列表视图，恢复默认列宽比例和大小

## 当前文件

| 类型 | 架构 | 版本 | 大小 | 下载 |
| --- | --- | --- | --- | --- |
| 安装包 | arm64 | 2.0.3 | 8.7 MB | [PicPress_2.0.3_aarch64.dmg](https://github.com/obaby/picpress/releases/download/v2.0.3/PicPress_2.0.3_aarch64.dmg) |
| 绿色版 | arm64 | 2.0.3 | 8.6 MB | [PicPress-2.0.3-arm64.zip](https://github.com/obaby/picpress/releases/download/v2.0.3/PicPress-2.0.3-arm64.zip) |
| 安装包 | x64 | 2.0.3 | 6.9 MB | [PicPress_2.0.3_x64-setup.exe](https://github.com/obaby/picpress/releases/download/v2.0.3/PicPress_2.0.3_x64-setup.exe) |
| 绿色版 | x64 | 2.0.3 | 23.4 MB | [PicPress_2.0.3_x64-portable.exe](https://github.com/obaby/picpress/releases/download/v2.0.3/PicPress_2.0.3_x64-portable.exe) |
| 安装包 | x64 | 2.0.2 | 11.0 MB | [PicPress_2.0.2_amd64.deb](https://github.com/obaby/picpress/releases/download/v2.0.2/PicPress_2.0.2_amd64.deb) |
| 绿色版 | x64 | 2.0.2 | 87.1 MB | [PicPress_2.0.2_amd64.AppImage](https://github.com/obaby/picpress/releases/download/v2.0.2/PicPress_2.0.2_amd64.AppImage) |

校验值在 [latest.json](packages/latest.json) 的 `sha256` 字段。
