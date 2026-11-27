# ElegantBook 风格的 Obsidian CSS

参考 ElegantBook 4.5 中文说明书的非官方 CSS 片段，适用于 Obsidian 的阅读视图和实时预览。


[下载 CSS](elegantbook-obsidian.css) · [ElegantBook 原项目](https://github.com/ElegantLaTeX/ElegantBook) · [原项目许可证](https://github.com/ElegantLaTeX/ElegantBook/blob/master/License)


---

实际做了 3 版，字体做了两版。
原版是让 GPT 按照 ElegantBook 做的，但是不知道什么原因字体缩小就有股锯齿感。就改了一下字体。
保留了原版，但是 Obsidian 里面字体好像细了一点，就让 GPT 加粗了一点
大家可按需使用，或者让 GPT 调整

主体由 GPT 直接根据 ElegantBook 生成，我再提要求进行更改：

1. 标题格式、文字格式、尽量和 ElegantBook 保持了一致

2. 添加了 ElegantBook 风格的 Callout 块

3. 我不喜欢 Obsidian 的双链格式——紫色和正文格式不一致。看着不舒服，也一块改了

4. 表格也做成了三线表的形式

---


## 安装

1. 把 `elegantbook-obsidian.css` 放进仓库的 `.obsidian/snippets/` 文件夹。
2. 在 **设置 → 外观 → CSS 代码片段**中刷新并启用。已有旧版片段时，关闭旧版。
3. 安装所需字体后，重新启动 Obsidian。想对照原版 PDF，可以使用浅色主题。


## 字体

| 用途 | 字体 |
| --- | --- |
| 中文正文与标题 | SimSun 宋体、SimHei 黑体 |
| 中文引用与字体回退 | KaiTi 楷体、FangSong 仿宋 |
| 英文正文与标题 | TeX Gyre Termes X，建议安装 Regular、Bold、Italic、BoldItalic |
| 代码 | Latin Modern Mono，可安装 `lmmono10-regular.otf` |

CSS 调用系统已安装的字体。Windows 若已具备所列中文字体，只需补装西文字体。分享包不附字体文件。

**与原版的差异**：优先使用原 PDF 的正文和标题字体，给普通正文和粗体加了轻微同色描边，让小字号下的笔画更清楚。公式由 Obsidian 自带的 MathJax 渲染，字形与原版的 NewTX Math 有所不同。

## 样式

- 章标题居中，节标题用蓝色。正文使用较宽的行距，阅读视图首行缩进两个字并留出段距。
- 三线表整体居中，单元格文字也居中。代码块使用蓝色细框和 ElegantBook 风格的语法配色。
- **双链**：ElegantBook 用 LaTeX 交叉引用。Obsidian 的双链沿用周围文字的颜色和字重，用较清晰的点状下划线标出可点击的位置。未解析的双链也跟随正文颜色，用短虚线区分。
- 紧接行间公式的续文顶格。

## 写法示例

[打开完整 Markdown 示例](examples.md)，包含 Callout、双链、图和三线表。

定义、定理、命题分别用 `definition`、`theorem`、`proposition`。引理、推论、公理和公设分别用 `lemma`、`corollary`、`axiom`、`postulate`。编号写在标题里。

```markdown
> [!definition] 定义 1.1（矩形）
> 四个角都是直角的四边形叫作矩形。
```

例题用 `eb-example`，题头为绿色，正文接在同一行。

```markdown
> [!eb-example] 例 1.5　计算矩形面积
> 一个矩形长 8 厘米、宽 3 厘米，面积为 24 平方厘米。
```
