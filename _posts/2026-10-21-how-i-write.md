---
layout: post
title: 我怎样写一篇博客
date: 2026-10-21
excerpt: 从一句想说的话开始，写到可以发布为止。
tags:
  - 写作
---

写博客最难的部分不是排版，是开始。我的办法是先写一句最想说的话，再慢慢把它撑开。

## 三个步骤

1. 先写一句结论，哪怕很短，比如「这次我终于搞懂了相对路径」。
2. 列出三到五个要点，每个要点一句话，暂时不展开。
3. 给每个要点补一个例子：一段代码、一个报错、或者一次失败。

## 文件长这样

```yaml
---
layout: post
title: 我怎样写一篇博客
date: 2026-10-21
excerpt: 从一句想说的话开始，写到可以发布为止。
tags:
  - 写作
---
```

第二个 `---` 之后才是正文。文件名必须是 `YYYY-MM-DD-title.md`，否则 Jekyll 不会把它当成文章。

## 发布前检查

- 文件名日期和 Front Matter 的 `date` 一致
- 三个 `---` 都在，没有多余空格
- 图片放在 `assets/` 下，用 `/assets/xxx.png` 这样的绝对路径引用
- 推送前跑一次 `git diff`，确认没有误改配置

写完之后不要立刻发布，放一晚再看，通常会删掉三分之一。删掉的部分，往往才是让文章变清楚的地方。

```yaml
---
# 文章模板
---
layout: post
title: "文章主标题：例如 Minecraft 1.21.1 模组推荐"
date: 2026-12-21
excerpt: "这里填写文章摘要，会显示在博客列表页（支持简短纯文本）"
tags:
  - Minecraft
  - 游戏
  - MOD分享
---

<!-- ==================== 正文开始 ==================== -->

这里是一段引导正文。支持 **粗体文字**、*斜体文字*、~~删除线~~ 以及行内代码 `mods`。

## 一、标题与段落排版

### 1.1 三级标题
标题前后建议各保留一个空行，结构更清晰。

#### 1.1.1 四级标题
普通段落直接换行书写。若需强制换行（不产生新段落），可在行尾加两个空格或使用 `<br>`。

> 这是一段引用块（Blockquote），适合放提示、注意事项或模组作者原话。
> 支持多行引用。

---

## 二、列表与任务清单

### 无序列表
- 模组一：Grass Drops Everything
- 模组二：xCraft: Drop, XP & Furnace Multiplier
  - 子项：支持掉落倍率配置
  - 子项：支持经验倍率配置

### 有序列表
1. 安装对应版本的 NeoForge
2. 下载模组 `.jar` 文件并放入 `mods` 文件夹
3. 启动游戏验证是否加载成功

### 任务清单（部分主题支持）
- [x] 已完成：整理模组列表
- [ ] 待完成：补充配置文件截图

---

## 三、表格（模组信息对比）

| 模组名称 | 适用版本 | 核心功能 | 是否可配置 |
| :--- | :---: | :--- | ---: |
| Grass Drops Everything | 1.21.1 | 破坏草方块掉落随机物品 | 是 |
| xCraft: Drop, XP & Furnace Multiplier | 1.21.1 | 掉落物、经验与熔炉速度倍率 | 是 |

> 对齐语法：`:---` 左对齐，`:---:` 居中，`---:` 右对齐。

---

## 四、代码与配置示例

行内代码示例：修改 `config/xcraft-common.toml` 文件。

普通代码块：
```toml
# xCraft 配置示例
[general]
dropMultiplier = 2.0
xpMultiplier = 1.5
furnaceSpeedMultiplier = 3.0
```

Jekyll 高亮并标记特定行（Jekyll 4.4+）：
{% highlight toml mark_lines="2 3" %}
[general]
dropMultiplier = 2.0
xpMultiplier = 1.5
{% endhighlight %}

---

## 五、文字颜色与样式高亮

### 方式 1：内联样式（即写即用）
普通文字，<span style="color: #e74c3c; font-weight: bold;">红色加粗警告文字</span>，
<span style="color: #2ecc71;">绿色成功文字</span>，
<span style="color: #f39c12;">橙色提醒文字</span>，
<span style="background-color: #fff3cd; color: #856404; padding: 2px 6px; border-radius: 4px;">黄底徽章样式</span>。

### 方式 2：CSS 类（推荐统一维护）
需先在 CSS 中定义（见文末配套 CSS），再在文章中调用：
<span class="text-red">红色高亮文字</span> 与 <span class="badge">版本标签</span>。

### 方式 3：Kramdown 块级属性
这是一整段被设置成蓝灰色的文字。
{: style="color: #3498db; font-size: 0.95em;" }

---

## 六、链接写法

### 6.1 外部链接
[NeoForge 官网](https://neoforged.net/ "NeoForge 官方网站")
[新窗口打开外部链接](https://example.com/){:target="_blank" rel="noopener"}

### 6.2 站内文章链接（推荐 `link` 标签）
[参考：静态博客技术栈]({% link _posts/2026-10-18-static-blog-stack.md %})
[参考：如何写作]({% link _posts/2026-10-21-how-i-write.md %})
[关于本站]({% link about.md %})

### 6.3 锚点跳转
本页跳转：[回到模组列表](#二列表与任务清单)

跨文章跳转：[查看另一篇文章的指定小节]({% link _posts/2026-10-18-static-blog-stack.md %}#自定义锚点)

定义自定义标题锚点示例：
### 自定义锚点标题 {#custom-anchor}
跳转链接写法：`[跳转到此处](#custom-anchor)`

---

## 七、图片写法

假设图片已上传到仓库的 `assets/images/` 目录下，文件名为 `demo.png`。

### 7.1 标准 Markdown 图片
![模组效果截图]({{ site.baseurl }}/assets/images/demo.png)

### 7.2 控制宽度并居中（HTML）
<p align="center">
  <img src="{{ site.baseurl }}/assets/images/demo.png" alt="模组效果截图" width="600">
</p>

### 7.3 带图注的图片
<figure style="text-align: center;">
  <img src="{{ site.baseurl }}/assets/images/demo.png" alt="模组效果截图" width="600">
  <figcaption style="color: #666; font-size: 0.9em; margin-top: 6px;">图 1：Grass Drops Everything 掉落测试</figcaption>
</figure>

### 7.4 图片点击跳转大图 / 外链
[![点击查看原图]({{ site.baseurl }}/assets/images/demo.png)]({{ site.baseurl }}/assets/images/demo.png){:target="_blank"}

---

## 八、特殊提示块与转义

### 8.1 组合引用提示
> **提示：** 如果模组未生效，请检查是否放入了正确的 `mods` 目录，以及 NeoForge 版本是否匹配。

> **注意：** 修改配置后需重启游戏才能生效。

### 8.2 展示 Liquid 原始代码（防止被 Jekyll 解析）
如果文章需要展示双大括号变量本身：
{% raw %}
{{ site.baseurl }} 或 {% link about.md %}
{% endraw %}

---

<!-- ==================== 正文结束 ==================== -->

## 配套 CSS（可选，用于支持模板中的 CSS 类）
如果你的博客没有定义 .text-red / .badge 等类，可以把下面样式加到你的 assets/css/main.css（或主样式文件）中：
/* 文字颜色类 */
.text-red {
  color: #e74c3c;
  font-weight: bold;
}
.text-green {
  color: #2ecc71;
}
.text-blue {
  color: #3498db;
}

/* 小徽章标签 */
.badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.85em;
  color: #fff;
  background-color: #3b82f6;
  border-radius: 4px;
}

/* 表格基础美化（如主题未自带） */
table {
  width: 100%;
  border-collapse: collapse;
  margin: 1em 0;
}
th, td {
  border: 1px solid #ddd;
  padding: 8px 12px;
}
th {
  background-color: #f5f5f5;
}

# 使用要点速查

Front Matter：必须位于文件最顶部 --- 之间，date 与文件名日期对应。

图片存放：统一放在 assets/images/，引用时加 {{ site.baseurl }}，避免部署到子路径后丢图。

站内链接：一律使用 {% link 文件路径 %}，不要手写 .html 路径。

颜色控制：少量用 <span style="...">，多次复用用 CSS 类。

代码高亮：三反引号后写语言名（如 toml、json、bash）。

特殊字符：需要显示 {{ }} 或 {% %} 本身时，用 {% raw %}...{% endraw %} 包裹。

---
```
