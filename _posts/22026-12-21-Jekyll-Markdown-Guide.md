---
layout: post
title: "Jekyll 博客 Markdown 排版与富文本写作指南"
date: 2026-12-21
excerpt: "在 Jekyll 静态博客中如何使用 Markdown、Liquid 标签与 HTML 完成排版、颜色设置、链接与图片插入。"
tags:
  - Jekyll
  - Markdown
  - 博客教程
---

这是一篇可以直接在 Jekyll 博客中显示的写作指南。内容涵盖标题排版、列表、表格、文字颜色、站内与站外链接、图片插入以及 Liquid 代码转义。

## 一、基础排版

### 1. 标题
正文一般从二级标题 `##` 开始使用，避免与文章主标题冲突。

```markdown
## 二级标题
### 三级标题
#### 四级标题
```

### 2. 文本强调
支持 **加粗**、*斜体*、~~删除线~~ 以及行内代码 `mods`。

```markdown
**加粗**、*斜体*、~~删除线~~、`行内代码`
```

### 3. 引用提示
> **提示：** 修改配置或安装模组后，建议重启游戏进行验证。
>
> **注意：** 不同加载器版本之间不要混用模组文件。

```markdown
> **提示：** 修改配置或安装模组后，建议重启游戏进行验证。
```

### 4. 列表
无序列表：

- Grass Drops Everything
- xCraft: Drop, XP & Furnace Multiplier
  - 支持掉落倍率
  - 支持经验倍率

有序列表：

1. 安装对应版本的 NeoForge
2. 将模组放入 `mods` 文件夹
3. 启动游戏检查加载结果

### 5. 表格
| 模组名称 | 核心功能 | 是否可配置 |
| :--- | :--- | :---: |
| Grass Drops Everything | 破坏草方块掉落随机物品 | 是 |
| xCraft | 掉落物、经验与熔炉倍率 | 是 |

## 二、文字颜色与高亮

### 1. 内联样式
这种方式无需额外修改 CSS，直接在文章中生效：

普通文字，
<span style="color: #e74c3c; font-weight: bold;">红色加粗警告</span>、
<span style="color: #2ecc71;">绿色成功提示</span>、
<span style="color: #3498db;">蓝色说明文字</span>，
以及
<span style="background-color: #fff3cd; color: #856404; padding: 2px 6px; border-radius: 4px;">黄底标签</span>。

写法示例：

```html
<span style="color: #e74c3c; font-weight: bold;">红色加粗警告</span>
<span style="background-color: #fff3cd; color: #856404; padding: 2px 6px; border-radius: 4px;">黄底标签</span>
```

### 2. 使用 Kramdown 块属性
这是一段带有蓝灰色样式的整段文字。
{: style="color: #3498db; font-size: 0.95em;" }

写法示例：

```markdown
这是一段带有蓝灰色样式的整段文字。
{: style="color: #3498db; font-size: 0.95em;" }
```

### 3. CSS 类方式（可选）
如果希望统一管理颜色，可以在样式文件中定义类，再在文章中使用 `<span class="...">` 调用。适合长期维护，但首次使用前需要添加 CSS。

## 三、添加链接

### 1. 外部链接
[NeoForge 官网](https://neoforged.net/)

新窗口打开示例：
[前往示例网站](https://example.com/){:target="_blank" rel="noopener"}

写法示例：

```markdown
[NeoForge 官网](https://neoforged.net/)
[前往示例网站](https://example.com/){:target="_blank" rel="noopener"}
```

### 2. 站内文章链接
推荐使用 Jekyll 的 `{% raw %}{% link %}{% endraw %}` 标签，指向文件真实路径：

- [静态博客技术栈]({% link _posts/2026-10-18-static-blog-stack.md %})
- [我是如何写文章的]({% link _posts/2026-10-21-how-i-write.md %})
- [Minecraft 模组推荐]({% link _posts/2026-12-21-Minecraft-Java-mod.md %})
- [关于本站]({% link about.md %})

写法示例：

```liquid
{% raw %}
[静态博客技术栈]({% link _posts/2026-10-18-static-blog-stack.md %})
[关于本站]({% link about.md %})
{% endraw %}
```

### 3. 页内锚点
跳转到本文的图片章节：[查看图片写法](#四插入图片)

自定义锚点示例：

### 自定义锚点标题 {#custom-anchor}

跳转到自定义锚点：[点击跳转](#custom-anchor)

写法示例：

```markdown
[查看图片写法](#四插入图片)

### 自定义锚点标题 {#custom-anchor}
[点击跳转](#custom-anchor)
```

## 四、插入图片

图片建议统一放在 `assets/images/` 目录下。以下示例使用占位路径，实际发布时替换为真实文件名即可。

### 1. 标准 Markdown 图片

![Minecraft 模组效果截图]({{ site.baseurl }}/assets/images/minecraft-demo.png)

写法示例：

```liquid
{% raw %}
![Minecraft 模组效果截图]({{ site.baseurl }}/assets/images/minecraft-demo.png)
{% endraw %}
```

### 2. 控制宽度并居中

<p align="center">
  <img src="{{ site.baseurl }}/assets/images/minecraft-demo.png" alt="Minecraft 模组效果截图" width="600">
</p>

写法示例：

```html
{% raw %}
<p align="center">
  <img src="{{ site.baseurl }}/assets/images/minecraft-demo.png" alt="Minecraft 模组效果截图" width="600">
</p>
{% endraw %}
```

### 3. 带图注的图片

<figure style="text-align: center;">
  <img src="{{ site.baseurl }}/assets/images/minecraft-demo.png" alt="Minecraft 模组效果截图" width="600">
  <figcaption style="color: #666; font-size: 0.9em; margin-top: 6px;">图 1：模组运行效果示意</figcaption>
</figure>

### 4. 点击图片查看原图

[![点击查看原图]({{ site.baseurl }}/assets/images/minecraft-demo.png)]({{ site.baseurl }}/assets/images/minecraft-demo.png){:target="_blank"}

## 五、代码块与 Liquid 转义

### 1. 普通代码块
```toml
[general]
dropMultiplier = 2.0
xpMultiplier = 1.5
furnaceSpeedMultiplier = 3.0
```

### 2. 在文章中展示 Liquid 原始语法
若要在页面上直接显示双大括号或百分号标签本身，需要用 `raw` 包裹：

{% raw %}
变量示例：`{{ site.baseurl }}`

标签示例：`{% link about.md %}`
{% endraw %}

写法示例：

```liquid
{% raw %}
{% raw %}
变量示例：{{ site.baseurl }}
标签示例：{% link about.md %}
{% endraw %}
{% endraw %}
```

## 六、速查总结

- 基础排版使用标准 Markdown。
- 站内链接优先使用 `link` 标签，避免路径变更后失效。
- 图片统一放入 `assets/images/`，路径前加 `{{ site.baseurl }}`。
- 文字颜色可用 `<span style="color:...">` 或自定义 CSS 类。
- 涉及 Liquid 原始代码展示时，务必使用 `raw` 包裹，防止被 Jekyll 解析。
