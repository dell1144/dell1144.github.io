---
layout: post
title: "Markdown 语法速查与写作指南"
date: 2026-12-17 10:00:00 +0800
categories: 教程
tags: [markdown, jekyll, 写作]
---

Markdown 是一种用纯文本编写结构化文档的轻量级标记语言。本站使用 **Jekyll + kramdown** 渲染文章，因此下面介绍的 GitHub 风格 Markdown（GFM）基本都可以直接使用。

这篇文章既可以当作入门介绍，也可以当作写作时的速查表。

## 标题

用 `#` 表示标题，`#` 的数量表示层级：

```markdown
# 一级标题
## 二级标题
### 三级标题
#### 四级标题
```

文章的标题已经在 front matter 的 `title` 中设置，所以正文通常从 `##` 开始，避免出现两个一级标题。

## 段落与换行

段落之间空一行即可：

```markdown
这是第一段。

这是第二段。
```

如果只想在段内换行，可以在行尾加两个空格，或者使用反斜杠：

```markdown
第一行  
第二行

第三行\
第四行
```

不要用缩进来表示段落，缩进在 Markdown 中通常会被当成代码块。

## 强调

```markdown
*斜体* 或 _斜体_
**粗体**
***粗斜体***
~~删除线~~
```

效果分别是：*斜体*、**粗体**、***粗斜体***、~~删除线~~。

## 列表

### 无序列表

```markdown
- 第一项
- 第二项
  - 嵌套项
  - 另一个嵌套项
- 第三项
```

也可以使用 `*` 或 `+` 作为标记，但同一列表中最好保持一致。

### 有序列表

```markdown
1. 第一步
2. 第二步
3. 第三步
```

Markdown 会自动编号，所以即使源码里都写成 `1.`，渲染后也会按顺序显示。

### 任务列表

```markdown
- [x] 已完成的任务
- [ ] 未完成的任务
```

渲染效果：

- [x] 已完成的任务
- [ ] 未完成的任务

## 链接

### 行内链接

```markdown
[链接文字](https://example.com)
[带标题的链接](https://example.com "链接标题")
```

### 引用式链接

当同一个链接在文章中多次出现时，引用式写法会更清爽：

```markdown
[Markdown 官网][md]

[md]: https://daringfireball.net/projects/markdown/
```

### 自动链接

```markdown
<https://example.com>
<someone@example.com>
```

## 图片

图片语法和链接类似，只是在前面多一个 `!`：

```markdown
![图片替代文字](图片地址)
![图片替代文字](图片地址 "图片标题")
```

由于本站部署在 `https://dell1144.github.io/dell1144/`，图片路径最好使用站点的 `baseurl`，否则会指向域名根目录而 404。例如：

{% raw %}
```markdown
![示例图片]({{ site.baseurl }}/assets/images/example.png)
```
{% endraw %}

把图片文件放在仓库的 `assets/images/` 目录下即可。本仓库使用 Git LFS 管理 `png`、`jpg`、`pdf` 文件，构建工作流已经配置了拉取 LFS 内容，所以正常提交图片就能显示。

## 引用

在段落前加 `>` 表示引用：

```markdown
> 这是一段引用。
>
> 引用中也可以包含 **其他 Markdown 语法**。
```

嵌套引用：

```markdown
> 第一层
>
> > 第二层
```

效果：

> 这是一段引用。
>
> 引用中也可以包含 **其他 Markdown 语法**。

## 代码

### 行内代码

用一对反引号包住代码：

```markdown
使用 `git status` 查看当前状态。
```

效果：使用 `git status` 查看当前状态。

### 代码块

用三个反引号包住多行代码，并在开头标注语言，可以获得语法高亮：

````markdown
```javascript
function hello(name) {
  console.log(`Hello, ${name}!`);
}
```
````

效果：

```javascript
function hello(name) {
  console.log(`Hello, ${name}!`);
}
```

如果要展示代码围栏本身，可以外层用比内层更多的反引号。例如下面用五个反引号包住四个反引号：

`````markdown
````markdown
```js
console.log("Hello");
```
````
`````

## 表格

GFM 支持表格，用 `|` 分隔单元格，用 `---` 分隔表头和内容：

```markdown
| 语法 | 作用 | 示例 |
| :--- | :---: | ---: |
| `**粗体**` | 加粗 | **文字** |
| `*斜体*` | 倾斜 | *文字* |
| `` `代码` `` | 行内代码 | `code` |
```

对齐方式由分隔行决定：

- `:---` 左对齐
- `:---:` 居中
- `---:` 右对齐

效果：

| 语法 | 作用 | 示例 |
| :--- | :---: | ---: |
| `**粗体**` | 加粗 | **文字** |
| `*斜体*` | 倾斜 | *文字* |
| `` `代码` `` | 行内代码 | `code` |

## 分隔线

单独一行写三个或更多 `-`、`*`、`_` 可以生成分隔线：

```markdown
---
```

注意：如果 `---` 紧跟在文字下面，它可能会被识别为二级标题的下划线，所以前后最好留空行。

## 脚注

kramdown 支持脚注语法：

```markdown
Markdown 最初由 John Gruber 设计[^1]。

[^1]: 这是一个脚注，会被放在文章末尾。
```

效果：

Markdown 最初由 John Gruber 设计[^1]。

[^1]: 这是一个脚注，会被放在文章末尾。

## 转义字符

如果想让 Markdown 符号按原样显示，可以在前面加反斜杠：

```markdown
\*不是斜体\*
\# 不是标题
\[不是链接\]
```

可以转义的字符包括：

```text
\ ` * _ { } [ ] ( ) # + - . ! | >
```

## 内嵌 HTML

Markdown 允许直接写 HTML，适合实现一些 Markdown 没有的排版效果：

```html
<details>
  <summary>点击展开</summary>
  这里是折叠的内容。
</details>
```

效果：

<details>
  <summary>点击展开</summary>
  这里是折叠的内容。
</details>

## 目录

kramdown 可以根据标题自动生成目录：

```markdown
* 目录
{:toc}
```

把这段放在文章开头附近，就能得到一个可点击的目录。不过目录会包含文章中的所有标题，篇幅较短的文章不一定需要。

## 在 Jekyll 中写作的注意事项

### 文章文件的位置和命名

新文章放在 `_posts/` 目录下，文件名格式为：

```text
YYYY-MM-DD-文章短名.md
```

例如：

```text
_posts/2026-12-17-markdown-syntax-guide.md
```

### Front matter

每篇文章开头都需要 front matter：

```yaml
---
layout: post
title: "文章标题"
date: 2026-12-17 10:00:00 +0800
categories: 教程
tags: [markdown, 写作]
---
```

其中 `layout: post` 会使用主题的文章布局，`title` 和 `date` 会显示在页面上，`categories` 和 `tags` 可用于分类和检索。

### Liquid 与代码示例

Jekyll 会先处理 Liquid 模板，再渲染 Markdown。因此，如果代码示例中包含双花括号或百分号标签，需要用 Liquid 的 `raw` 标签包起来，避免被提前执行。前面图片示例中的 `site.baseurl` 就是这样处理的。

### 图片和附件

- 图片建议放在 `assets/images/`
- PDF 等附件可以放在 `assets/files/`
- 引用时记得带上 `site.baseurl`，或者使用 Jekyll 的 `relative_url` 过滤器

## 常用语法速查

| 需求 | 写法 |
| :--- | :--- |
| 标题 | `## 标题` |
| 粗体 | `**文字**` |
| 斜体 | `*文字*` |
| 删除线 | `~~文字~~` |
| 行内代码 | `` `code` `` |
| 代码块 | 三个反引号包裹 |
| 链接 | `[文字](https://example.com)` |
| 图片 | `![说明](图片地址)` |
| 引用 | `> 引用内容` |
| 无序列表 | `- 项目` |
| 有序列表 | `1. 项目` |
| 任务列表 | `- [x] 完成` |
| 表格 | 用竖线和 `---` 组织 |
| 分隔线 | `---` |
| 脚注 | `文字[^1]` 加 `[^1]: 内容` |

掌握这些语法之后，日常写博客基本就够用了。真正开始写的时候，不必一次记住全部内容，把这篇放在手边当速查表即可。
