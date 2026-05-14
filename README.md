# Kami 紙 · Typora Theme

基于 [Kami 设计系统](https://kami.tw93.fun/index-zh.html) 的 Typora 主题，呈现暖米纸底、油墨蓝点缀、serif 承担层级的书写体验。

## 预览

### 浅色模式 (kami.css)

- 暖米纸底画布 `#f5f4ed`
- 油墨蓝品牌色 `#1B365D`
- Serif 字体承担标题层级
- 短横线无序列表，更书卷气

### 深色模式 (kami-dark.css)

- 深暖底色 `#141413`，保留橄榄底色
- 品牌色亮变体 `#2D5A8A`
- 完整的暗色 UI 覆盖（侧边栏、大纲、状态栏等）

## 安装

1. 下载或克隆本项目
2. 将 `kami.css`、`kami-dark.css` 和 `kami/` 文件夹复制到 Typora 主题目录
   - **Windows:** `%APPDATA%\Typora\themes\`
   - **macOS:** `~/Library/Application Support/Typora/themes/`
   - **Linux:** `~/.config/Typora/themes/`
3. 重启 Typora，在菜单中选择 **主题 → Kami** 或 **主题 → Kami Dark**

## 字体

主题使用以下字体，均已内置在 `kami/fonts/` 目录中，无需额外安装：

| 字体 | 用途 | 格式 |
|------|------|------|
| TsangerJinKai02 | 中文标题与正文 | woff2 |
| Charter | 英文标题与正文 | woff2 |
| JetBrains Mono | 代码块与行内代码 | woff2 |

## 设计规范

主题严格遵循 Kami 设计系统 v1.1.0 的排版规范：

- **Display / 封面标题:** 36–48pt，serif 500
- **H1:** 26px，serif 500，品牌色 + 暖灰底线
- **H2:** 20px，serif 500，暖灰底线
- **H3:** 17px，serif 500
- **正文:** 14px，serif 400，行高 1.55
- **代码块:** JetBrains Mono，ivory 背景，暖调语法高亮
- **圆角体系:** 4 / 6 / 8 / 12 / 16 / 24 / 32px
- **间距刻度:** 基于 4pt 基础单位

## 文件结构

```
kami-style/
├── kami.css          # 浅色主题
├── kami-dark.css     # 深色主题（通过 @import 引用 kami.css）
├── README.md         # 说明文档
└── kami/
    └── fonts/
        ├── TsangerJinKai02-W04.woff2
        ├── TsangerJinKai02-W05.woff2
        ├── charter.woff2
        └── JetBrainsMono.woff2
```

## 致谢

- [Kami](https://github.com/tw93/Kami) — 由 [tw93](https://github.com/tw93) 设计的文档设计系统，本主题基于其设计规范开发

## 许可

MIT License
