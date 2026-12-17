# inkmill

> **当前阶段：开发/测试**

## 硬约束

- **整体视觉风格保持当前方向**——配色、留白、风格、双主题切换
- **如果用户用的是疑问句，那就先回答问题，而不要盲目执行。**

## 工具链
- Zola ：`.\.tmp\zola\zola.exe`
- SASS 编译：`themes/inkmill/sass/style.scss` → `public/style.css`（注意不是 `public/css/`）
- 构建/预览：`.\.tmp\zola\zola.exe build` / `serve --port 1111 --interface 127.0.0.1`

## 仓库结构
- 主题源码位于 `themes/inkmill/`（Git submodule），本地独立主题仓库位于同级的 `../inkmill-theme`
- 主题仓库根目录同时是可直接运行的 Demo 站点；修改主题应改主题仓库本身，再更新本仓的 submodule 指针
- 站点 `config.toml` 顶层设置 `theme = "inkmill"`；站点自己的 `content/` 与配置不会被主题仓库的 Demo 内容覆盖

### 关键文件
- 个人仓库（根目录：`inkmill`）：
    - `.tmp/` — 存临时文件
    - `config.toml` — 站点配置（含 `theme = "inkmill"`）
    - `content/` — 站点文章等个人内容
    - `static/` — 站点个人素材（avatar、favicon）；根目录不再放主题代码
    - `.agents/` — 用户自定义AGENTS.md存放目录，该文件夹**非用户明确授权，不得触及、读取、更改**
- 主题仓库（根目录：`../inkmill-theme`）：
    - `<主题仓库>/sass/_variables.scss` + `style.scss` — 主题 CSS 变量 + 全部样式
    - `<主题仓库>/templates/base.html` / `index.html` / `page.html` / `404.html` — 核心模板
    - `<主题仓库>/templates/taxonomy_list.html` + `taxonomy_single.html` — 分类/标签
    - `<主题仓库>/templates/partials/head.html` — `<head>`（主题防闪烁、KaTeX CSS/JS + math.js、引入 seo.html；Fuse 由 search.js 动态加载）
    - `<主题仓库>/templates/partials/seo.html` — SEO / 分享元数据
    - `<主题仓库>/templates/partials/social_icon.html` — 首页社交图标（Bootstrap Icons 内联 SVG）
    - `<主题仓库>/templates/partials/header.html` / `footer.html` / `search.html` — 导航/页脚/搜索
    - `<主题仓库>/templates/components.html` — Tera 2 内容组件
    - `<主题仓库>/static/js/math.js` — 只渲染 `.inkmill-math` 的 KaTeX 脚本
    - `<主题仓库>/static/js/theme.js` — 主题切换（toggle + Giallo + Giscus + ECharts + Mermaid）
    - `<主题仓库>/static/js/search.js` — Fuse.js 站内搜索

## 已知坑点

### CSS / 样式
1. CSS 输出路径是 `public/style.css`（不是 `public/css/style.css`）；模板通过 `get_url(path='/style.css')` 引用
2. **Giallo `.z-code` 会覆盖 `pre` 背景**：`.post-content pre.giallo`（优先级 0,2,1）覆盖 `[data-theme] .z-code`（0,2,0），确保代码块背景使用 CSS 变量

### 子路径部署
- 主题模板和 JS 中的站内资源/链接必须使用 `get_url`，或从当前链接推导，不要写死 `/style.css`、`/js/*` 等根路径
- Demo 部署在 GitHub Pages 项目子路径 `https://angel-hair.github.io/inkmill/`
- `theme.js` 切换 Giallo CSS 时替换现有 href 中的文件名，保留 `base_url` 前缀

### 主题防闪烁
- `<主题仓库>/templates/partials/head.html` 内联 `<script>` 在 CSS 加载前设置 `data-theme`，同时 `document.write` 同步加载对应 Giallo CSS（`giallo-light/dark.css`）
- `<主题仓库>/static/js/theme.js` 仅处理 toggle + 系统偏好监听 + Giallo CSS 切换

### Giscus
- 已预留，配置后主题需自动跟随亮/暗切换

### Tera 2 / 组件
- 组件输出还会经过 Markdown 解析：**组件模板里的 HTML 标签顶格写**，关闭标签不要缩进，否则空行后会被 Markdown 识别成代码块。
- 依赖页面的组件（`card` / `table` / `echarts`）通过 Tera implicit parameter `@page` 获取 `page`，内容中不需要手动传。
- Tera 2 的 tests 需要关键字参数，例如 `starting_with(pat=...)`、`containing(pat=...)`；可能缺失的字段使用 `?.`。

## 执行规则

1. **先规划、再动手**，分阶段 git commit，每步验证
2. **涉及工具/框架行为边界以官方文档/源码为准**——搜索结果和社区文章仅作线索
3. **受阻时自己查**
4. 不要过度约束修改范围，不要担心破坏（git 随时回滚）
5. 用户和你是同步工作的，行动前确认 git 状态

## 提交指南

- **父仓库**（`inkmill`）提交站点配置、个人相关；**子仓库**（`../inkmill-theme`）提交主题相关。
- 改主题时先在子仓库提交，再回父仓库更新 `themes/inkmill` 指针并单独提交；不要把主题源码复制回父仓库根目录。

## 验收标准

- 构建零错误，本地可访问所有页面
- 暗色/亮色切换正常，移动端不崩
- 公式正确渲染，分类/标签页正常
- **验收方式**：`zola serve` 启动后，用子代理调 Playwright MCP 检查对应项目（样式和布局检查优先用截图）
