+++
title = "Demo"
date = 2026-07-20
[taxonomies]
categories = ["测试"]
tags = ["Demo", "Zola", "测试"]
+++

本文用于集中展示和测试本项目所支持的全部能力，示例代码需自行查看源码。

---

## 基础支持

### Markdown 基础元素

| 特性 | [Zola](https://www.getzola.org/) | Hexo | Hugo |
|:------|:----:|:-----|-----:|
| 构建速度 | **极快** | 中等 | 快 |
| 模板引擎 | Tera (Jinja2) | EJS / Swig | Go Template |
| Tera Component | Tera 模板 | 脚本标签 | 内置 |
| 热重载 | 增量 | √ | √ |

> **不诱于誉 不恐于诽** 的原文出自荀子的《非十二子》：
>
> > 故君子耻不修，不耻见污;耻不信，不耻不见信;耻不能，不耻不见用。是以不诱于誉，不恐于诽，率道而行，端然正己，不为物倾侧，夫是之谓诚君子。
>
> 其意思是不为赞誉所诱惑，不因诽谤而恐惧。

### 代码高亮

代码块自动高亮：

```python
import numpy as np
from sklearn.linear_model import LinearRegression

X = np.linspace(0, 10, 100).reshape(-1, 1)
y = 3 * X.ravel() + 7 + np.random.randn(100) * 2

model = LinearRegression().fit(X, y)
print(f"斜率: {model.coef_[0]:.2f},  截距: {model.intercept_:.2f}")
print(f"R² = {model.score(X, y):.4f}")
```

### 表格加载

从本地加载 CSV 或 TOML 数据生成表格。CSV 首行为列名。TOML 需 `headers` + `rows` 键，可选 `caption`。

{{<inkmill.table src="sample.csv" />}}

{{<inkmill.table src="sample.toml" />}}

### 图片放大

图片支持点击放大

![测试图片](assets/test.jpg)

### 论文式引用

Zola 内置 footnote 的论文式引用效果：这是第一处引用[^demo1]，同一来源可被多次引用[^demo1]，也可以引用第二个来源[^demo2]。悬停数字可见来源摘要，点击数字跳转到文末来源列表。

---

## 科学工具

### KaTeX 数学公式

KaTeX 通过 CDN 按需加载，并且只渲染 `inkmill.math` 组件中的公式。组件 body 直接书写 TeX：行内公式传 `inline={true}`，块级公式使用块组件。公式会在进入 Markdown 之前被保护，因此不需要双反斜杠、`\_` 等额外转义，支持 `\boldsymbol`、`\mathbf`、`\text` 等 AMS 命令。

贝叶斯定理与全概率公式（行内）：{% <inkmill.math inline={true}> %}P(A \mid B) = \frac{P(B \mid A) \cdot P(A)}{P(B)}{% </inkmill.math> %}，其中 {% <inkmill.math inline={true}> %}P(B) = \sum_i P(B \mid A_i)P(A_i){% </inkmill.math> %}。

缩放点积注意力的核心计算（块级、`\text` + `\top` + `\sqrt`）：

{% <inkmill.math> %}
\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right) V
{% </inkmill.math> %}

多变量正态概率密度函数（块级、`\boldsymbol` + `\mathbf` + 上下标嵌套 + `\exp`）：

{% <inkmill.math> %}
f(\mathbf{x}; \boldsymbol{\mu}, \boldsymbol{\Sigma}) =
\frac{1}{(2\pi)^{k/2}\,|\boldsymbol{\Sigma}|^{1/2}}\,
\exp\!\left(-\frac{1}{2}(\mathbf{x} - \boldsymbol{\mu})^\top \boldsymbol{\Sigma}^{-1} (\mathbf{x} - \boldsymbol{\mu})\right)
{% </inkmill.math> %}

其中 {% <inkmill.math inline={true}> %}\boldsymbol{\Sigma}{% </inkmill.math> %} 为正定矩阵，{% <inkmill.math inline={true}> %}|\boldsymbol{\Sigma}|{% </inkmill.math> %} 为其行列式，{% <inkmill.math inline={true}> %}k{% </inkmill.math> %} 为变量维度。

### ECharts 支持

ECharts v6 通过 CDN 按需加载，具体支持的图像太多自行查阅[官方示例](https://echarts.apache.org/examples/zh/index.html)。2D 图表 SVG 渲染，3D 图表需加 `gl={true}` 参数。可选 `width` 和 `height` 参数。

#### 表面波

默认尺寸下 `gl = {true}` ：

{{<inkmill.echarts src="surface-wave.json" gl={true} />}}

#### 协方差矩阵

`height = "480px"` ：

{{<inkmill.echarts src="covariance-matrix.json" height="480px" />}}

#### 桑基图

`width = "95%"` ：

{{<inkmill.echarts src="sankey-right.json" width="95%" />}}

### Mermaid 支持

Mermaid 通过 CDN 按需加载。支持包括流程图、状态图、类图、ER图等等在类的各种工程类图，其他参阅[官方示例](https://mermaid.js.org/intro/)下的各图像章节。可选 `width` 和 `height` 参数

#### 类图

默认大小：

{% <inkmill.mermaid> %}
---
title: Animal example
---
classDiagram
    note "From Duck till Zebra"
    Animal <|-- Duck
    note for Duck "can fly<br>can swim<br>can dive<br>can help in debugging"
    Animal <|-- Fish
    Animal <|-- Zebra
    Animal : +int age
    Animal : +String gender
    Animal: +isMammal()
    Animal: +mate()
    class Duck{
        +String beakColor
        +swim()
        +quack()
    }
    class Fish{
        -int sizeInFeet
        -canEat()
    }
    class Zebra{
        +bool is_wild
        +run()
    }
{% </inkmill.mermaid> %}

#### 架构图

`width = "300px"` ：

{% <inkmill.mermaid width="300px"> %}
architecture-beta
    group api(cloud)[API]
    service db1(database)[DB1] in api
    service db2(database)[DB2] in api
    service db3(database)[DB3] in api
    service mcp(server)[MCP] in api
    db1:R --> L:mcp
    db2:R --> L:mcp
    db3:R --> L:mcp
    align column db1 db2 db3
{% </inkmill.mermaid> %}

#### 序列图

`width="70%", height="300px"`：

{% <inkmill.mermaid width="60%" height="300px"> %}
sequenceDiagram
    participant API@{ "type": "boundary" } as Public API
    actor DB@{ "type": "database" } as User Database
    participant Svc@{ "type": "control" } as Auth Service
    API->>Svc: Authenticate
    Svc->>DB: Query user
    DB-->>Svc: User data
    Svc-->>API: Token
{% </inkmill.mermaid> %}

---

## 信息提醒

### 提示框

包含 `info` / `tip` / `caution` / `warning` 四种类型，可选 `title` 参数。

#### 信息-Info

{% <inkmill.admonition type="info"> %}
Zola 是一个基于 **Rust** 编写的静态站点生成器，使用 Tera (Jinja2 风格) 模板引擎。无依赖二进制文件，内置 SASS 编译、语法高亮和搜索索引生成。Markdown 内容放在 `content/` 目录，模板在 `templates/`。
{% </inkmill.admonition> %}

#### 提醒-Tip

{% <inkmill.admonition type="tip" title="小技巧"> %}
写文章时，先用 `zola serve` 预览（增量热重载），定稿后再用 `zola build` 全量构建确保组件内部的 `load_data` / `get_page` 调用在构建期也能正确解析。
{% </inkmill.admonition> %}

#### 注意-Caution

{% <inkmill.admonition type="caution"> %}
修改全局配置前请注意：
1. 先备份 `config.toml`（或 `zola.toml`）
2. 修改后执行 `zola build` 验证，**不要仅依赖** `zola serve`
3. 若启用了 `hard_link_static`，确保 `public/` 无旧硬链接残留
{% </inkmill.admonition> %}

#### 警告-Warning

{% <inkmill.admonition type="warning" title="生产环境部署须知"> %}
部署前需确保：
- 构建无错误：`zola build` 返回码 = 0
- 外部链接有效：`zola check` 无 error
- 搜索索引更新：`public/search_index.*.js` 存在且非空

> ⚠️ 部署后立即用浏览器验证首页、分类页、搜索功能是否正常。
{% </inkmill.admonition> %}

### 信息卡

风格化信息卡片，可选的左侧头像框式展示（支持 缩写、小图、emoji 三类），和可选的副标题和颜色。

{% <inkmill.card title="分发摩擦系数" subtitle="从“想试试”到“第一次用”需要多少步？" left="03" type="text"> %}
- ✅ Cline：VS Code扩展市场一键安装
- ✅ Pi/Aider/Goose：npm/pip/brew一条命令
- ⚠️ OpenCode：需要下载二进制或桌面App
- ❌ CodeWhale：需要理解模式/配置Constitution/学Fleet
{% </inkmill.card> %}

{% <inkmill.card title="测试封面" left="test.jpg"> %}
图图片自适应裁剪，通过 `object-fit: cover` 居中裁剪为方形圆角。
{% </inkmill.card> %}

{% <inkmill.card title="设计理念" subtitle="卡片风格设计灵感来源于羊皮纸和草稿纸" left="🎨" type="emoji" color="#c55a5a"> %}
- 虚线边框模拟撕纸边缘
- SVG 褶皱蒙版叠加仿旧纹理
{% </inkmill.card> %}

### 统计卡片

通过卡片的形式突出展示统计数据。单个组件内按行平均分布，过多会自动缩放。可多个组件并列展示复杂布局。可选颜色。

#### 多列统计（无颜色）

{% <inkmill.stats> %}
- value: "12"
  label: "已完成项目"
- value: "365"
  label: "运行天数"
- value: "8.6K"
  label: "总字数"
- value: "114"
  label: "测试验证"
- value: "42"
  label: "代码提交"
{% </inkmill.stats> %}

#### 三列带颜色

{% <inkmill.stats> %}
- value: "3,200"
  label: "月访问量"
  color: "#2d96bd"
- value: "128"
  label: "发布文章"
  color: "#22c55e"
- value: "47"
  label: "分类标签"
  color: "#e67e22"
{% </inkmill.stats> %}

#### 两列 + 单列紧贴：展示分组布局

{% <inkmill.stats> %}
- value: "2.5K"
  label: "⭐ GitHub Stars"
  color: "#f59e0b"
- value: "180"
  label: "🍴 Forks"
{% </inkmill.stats> %}

{% <inkmill.stats> %}
- value: "1,024"
  label: "累计总数据"
{% </inkmill.stats> %}

### 时间线

用于展示时间线。可选颜色。

#### 默认颜色

{% <inkmill.timeline> %}
- year: "1944"
  description: "布雷顿森林体系建立：美元与黄金挂钩（$35/盎司），各国货币与美元挂钩"
- year: "1971.08.15"
  description: "**尼克松冲击** — 美国单方面关闭黄金兑换窗口，布雷顿森林体系瓦解"
- year: "1973–74"
  description: "第一次石油危机：OPEC 石油禁运，油价暴涨"
- year: "1974.06"
  description: "美沙协议签署 — 石油以美元计价，**石油美元体系**正式形成"
{% </inkmill.timeline> %}

#### 自定义蓝色

{% <inkmill.timeline color="#2d96bd"> %}
- year: "2025.07"
  description: "**项目启动**"
- year: "2025.08"
  description: "系统搭建"
- year: "2025.10"
  description: "组件开发"
{% </inkmill.timeline> %}


[^demo1]: Zola 官方文档 <https://www.getzola.org/>
[^demo2]: 示例来源：Rust 程序设计语言 <https://www.rust-lang.org/>
