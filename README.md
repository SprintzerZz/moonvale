<img src="icons/icon128.png" width="84" height="84" alt="Moonvale 月亮谷">

# Moonvale · 月亮谷

为 [ChatGPT Navigator](https://chromewebstore.google.com/detail/chatgpt-navigator-jump-be/gcddjafbjlpjgbgokockefpkincjimjb) 打造的非官方 Chrome 主题。像素山谷、月亮星空和玻璃质感按钮，保留原插件的布局、快捷键和交互。

![Moonvale 日景与夜景预览](preview.png)

左侧为日景，右侧为默认夜景。即使 ChatGPT 使用浅色模式，侧栏也会保留月亮和星空。

## 安装

1. 安装并启用上方链接中的 ChatGPT Navigator 商店版。
2. [下载 Moonvale ZIP](https://github.com/SprintzerZz/moonvale/archive/refs/heads/main.zip) 并解压。
3. 打开 Chrome 的 `chrome://extensions`，启用开发者模式，点击「加载已解压的扩展程序」，选择包含 `manifest.json` 的文件夹。
4. 刷新 ChatGPT 页面。要恢复原插件外观，停用 Moonvale 即可。

## 自定义

编辑 [theme.css](theme.css)，在扩展管理页重新加载 Moonvale，然后刷新 ChatGPT。

| CSS 变量 | 用途 |
| --- | --- |
| `--px-paper` 和 `--px-card` | 侧栏和问题卡片背景 |
| `--px-text` 和 `--px-muted` | 正文和辅助文字颜色 |
| `--px-glass` 和 `--px-blue` | 玻璃按钮和主按钮渐变 |

默认夜景使用 `Moon by default` 注释下方的配色。按该注释调整选择器，可让侧栏跟随原插件切换昼夜。

## 兼容性与隐私

按 ChatGPT Navigator 1.2.4 的界面结构适配。原插件更新后，部分样式可能需要调整。

Moonvale 只在 `https://chatgpt.com/*` 加载 CSS。两幅像素风景均内嵌于样式表，主题不运行 JavaScript，不读取或存储聊天记录。目录、搜索、跳转和折叠由原插件提供。
