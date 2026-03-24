# SCAFF - 提示词简易生成器

## 项目简介

**SCAFF** 是一款基于 SCAFF 框架的提示词（Prompt）简易生成器，采用了 **Qt6** 构建的 Windows 桌面应用程序。帮助用户快速生成、编辑和管理 AI 提示词，提升提示词工程效率。

## 运行环境

- 操作系统：Windows 10 / Windows 11（64位）
- 架构：x86-64
- 依赖框架：Qt 6.x（已随程序一同打包）

## 目录结构

```
SCAFF/
├── word.exe                        # 主程序
├── Qt6Core.dll                     # Qt6 核心库
├── Qt6Gui.dll                      # Qt6 图形界面库
├── Qt6Widgets.dll                  # Qt6 控件库
├── Qt6Network.dll                  # Qt6 网络库
├── Qt6Svg.dll                      # Qt6 SVG 支持库
├── D3Dcompiler_47.dll              # DirectX 着色器编译器
├── opengl32sw.dll                  # OpenGL 软件渲染库
├── platforms/
│   └── qwindows.dll                # Windows 平台插件
├── imageformats/                   # 图片格式支持插件
│   ├── qgif.dll
│   ├── qico.dll
│   ├── qjpeg.dll
│   └── qsvg.dll
├── iconengines/
│   └── qsvgicon.dll                # SVG 图标引擎
├── styles/
│   └── qmodernwindowsstyle.dll     # Windows 现代风格插件
├── networkinformation/
│   └── qnetworklistmanager.dll     # 网络信息插件
├── tls/                            # TLS/SSL 支持插件
│   ├── qcertonlybackend.dll
│   ├── qopensslbackend.dll
│   └── qschannelbackend.dll
├── generic/
│   └── qtuiotouchplugin.dll        # 触控输入插件
└── translations/                   # 多语言翻译文件（支持中文、英文等20余种语言）
```

## 快速开始

1. 直接双击 `word.exe` 运行程序，无需额外安装。
2. 所有依赖库已包含在本目录中，请勿移动或删除任何 `.dll` 文件。

## 注意事项

- 请勿将 `word.exe` 单独复制到其他目录运行，必须保持与所有依赖文件在同一目录下。
- 若程序无法启动，请检查系统是否安装了 [Microsoft Visual C++ 运行时库](https://aka.ms/vs/17/release/vc_redist.x64.exe)。
- 本程序支持多语言显示，翻译文件位于 `translations/` 目录，包含简体中文（`qt_zh_CN.qm`）和繁体中文（`qt_zh_TW.qm`）等。

## 技术栈

| 组件 | 版本/说明 |
|------|-----------|
| 框架 | SCAFF |
| UI 库 | Qt 6.x |
| 编译目标 | Windows PE32+（64位） |
| 图形后端 | OpenGL / Direct3D（软件渲染备用） |
| 网络支持 | Qt6Network + TLS/SSL |
| 图片格式 | GIF、ICO、JPEG、SVG |


