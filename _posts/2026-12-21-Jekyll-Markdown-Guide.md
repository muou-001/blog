---
layout: post
title: "Jekyll 博客写作指南：排版、链接、图片"
date: 2026-12-21
categories: [写作教程]
tags:
    - markdown
    - 教程
---

> 本文是一份可直接复制使用的写作速查表，按 Jekyll 默认的 Kramdown + GFM 配置验证。
> 放进 `_posts` 后即可看到效果，也可以当作日常写作的参考卡片。

## 一、标题排版

文章标题由 `_layouts/post.html` 中的 `<h1>` 输出，正文里**不要再用 `#`**，否则页面会出现两个 H1，不利于 SEO 和无障碍阅读。正文从 `##` 开始：

```markdown
## 二级标题
### 三级标题
#### 四级标题
##### 五级标题
###### 六级标题
```

建议：

- 一篇文中 `##` 不超过 6 个，作为主要章节；
- `###` 用于章节内小节；
- 再往下通常说明结构过深，考虑拆分成多篇文章。

## 二、列表

### 无序列表

```markdown
- 第一项
- 第二项
  - 嵌套项（缩进 2 空格）
  - 嵌套项
    - 第三层（缩进 4 空格）
```

### 有序列表

```markdown
1. 第一步
2. 第二步
   1. 子步骤（缩进 3 空格）
   2. 子步骤
3. 第三步
```

> 有序列表嵌套建议用 3 个空格，无序列表用 2 个空格，这是 GFM 的惯例。

### 任务列表（GFM）

```markdown
- [ ] 待办事项
- [x] 已完成事项
```

### 定义列表（Kramdown 扩展）

```markdown
Jekyll
: 一个静态网站生成器。

Liquid
: Jekyll 使用的模板语言。
```

## 三、表格

GFM 表格用 `|` 分隔，第二行用 `:` 控制对齐：

```markdown
| 语法 | 效果 | 对齐方式 |
|:---|:---:|---:|
| `**粗体**` | **粗体** | 左对齐 |
| `*斜体*` | *斜体* | 居中 |
| `~~删除线~~` | ~~删除线~~ | 右对齐 |
```

效果：

| 语法 | 效果 | 对齐方式 |
|:---|:---:|---:|
| `**粗体**` | **粗体** | 左对齐 |
| `*斜体*` | *斜体* | 居中 |
| `~~删除线~~` | ~~删除线~~ | 右对齐 |

注意：

- 表格前后各留一个空行；
- 单元格内不能直接换行，需要换行时用 `<br>`；
- 单元格内的 `|` 要写成 `\|`。

## 四、文字颜色与样式

Markdown 本身没有颜色语法，Jekyll 下有三种常用方式。

### 1. 行内 HTML（最通用）

```markdown
这是 <span style="color:#e74c3c;">红色文字</span>，
这是 <span style="background:#fff3cd;">黄色高亮背景</span>。
```

效果：这是 <span style="color:#e74c3c;">红色文字</span>，这是 <span style="background:#fff3cd;">黄色高亮背景</span>。

### 2. Kramdown 的 IAL（给整段加样式）

```markdown
这是一整段红色文字。
{: style="color:#e74c3c;"}
```

> IAL 必须紧跟在段落下一行，中间**不能有空行**。

### 3. 高亮标记

```markdown
==这段文字会被高亮==
```

效果：==这段文字会被高亮==

### 4. 推荐：用 CSS class

在 `assets/css/main.css` 中定义：

```css
.text-danger { color: #e74c3c; }
.text-muted  { color: #6c757d; }
```

正文写：

```markdown
这是<span class="text-danger">危险提示</span>。
```

这样样式和内容分离，主题换色时不用改文章。

## 五、链接

### 站外链接

```markdown
[Jekyll 官网](https://jekyllrb.com){:target="_blank" rel="noopener noreferrer"}
```

`{:target="_blank"}` 是 Kramdown 的 IAL，给 `<a>` 加上新窗口打开属性。

### 站内链接：文章之间

使用 `post_url`，参数是 `_posts` 下的文件名（**不含 `.md`，必须带日期前缀**）：

```
{% raw %}[写作指南]({% post_url 2024-01-01-hello-world %}){% endraw %}
```

### 站内链接：页面与静态资源

使用 `relative_url` 过滤器，自动拼接 `baseurl`：

```
{% raw %}[关于页]({{ '/about/' | relative_url }}){% endraw %}
```

```
{% raw %}[下载 PDF]({{ '/assets/files/guide.pdf' | relative_url }}){% endraw %}
```

### 锚点链接

```markdown
[跳到「表格」章节](#三表格)
```

> 中文标题生成的锚点通常是小写、空格转 `-`、去掉标点。不确定时可在浏览器里右键标题「复制链接地址」查看。

## 六、图片插入

### 基础写法

```markdown
![替代文本](/assets/img/demo.png)
```

### 带 `baseurl` 的推荐写法

```
{% raw %}![替代文本]({{ '/assets/img/demo.png' | relative_url }}){% endraw %}
```

`alt` 文本一定要写，既是无障碍要求，也是图片加载失败时的兜底说明。

### 加样式与懒加载

```markdown
![替代文本](/assets/img/demo.png){: .img-fluid loading="lazy"}
```

### 带图注的 figure

```
{% raw %}
<figure>
  <img src="{{ '/assets/img/demo.png' | relative_url }}"
       alt="替代文本" loading="lazy">
  <figcaption>图 1：示例图注</figcaption>
</figure>
{% endraw %}
```

### 图片存放建议

- 文章配图放 `assets/img/posts/YYYY-MM-DD-slug/`；
- 文件名用英文小写和连字符；
- 压缩后再提交，避免仓库膨胀。


## 七、发布前检查清单

- [ ] 正文没有出现 `#` 一级标题
- [ ] 站内文章用 `post_url`，静态资源用 `relative_url`
- [ ] 所有图片都有 `alt`
- [ ] 代码块里的 Liquid 标签已用 `raw` 或字符串输出转义
- [ ] 站外链接带 `target="_blank" rel="noopener noreferrer"`
- [ ] front matter 的 `date`、`categories`、`tags` 填写完整

---

按这份清单写，基本不会在渲染环节翻车。祝写作顺利。
