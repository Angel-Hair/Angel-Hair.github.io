# Session relay

## 目标
inkmill 是一个 Zola 0.23.6+ 博客主题，本仓库是使用它的个人博客站点。主题和站点均已公开上线，后续重点是内容整理与主题维护。

## 当前状态
- 主题仓库：<https://github.com/Angel-Hair/inkmill>，`v0.2.0` tag 已推送，`main` 与该 tag 一致。
- 个人站点：<https://angel-hair.github.io/>，由 GitHub Pages 自动部署；站点子模块指向主题 0.2.0。
- 主题 Demo：<https://angel-hair.github.io/inkmill/>，由 GitHub Pages 自动部署。
- 站点仓库只保留一个初始提交，原旧博客 `master` 已归档为 `legacy-blog` tag。
- Giscus 评论已配置，使用站点仓库 Discussions 的 Announcements 分类，线上已验证可加载。
- 官方主题库 PR：<https://github.com/getzola/themes/pull/243>，已提交，等待审核。
- GitHub Release `inkmill 0.2.0` 已准备为[草稿](https://github.com/Angel-Hair/inkmill/releases)，尚未发布。

## 后续工作
1. 用户检查并发布 GitHub Release 草稿。
2. 跟进官方主题库 PR。
3. 后续内容整理：
   - 《SS及BBR优化》缺少 1.PNG–7.PNG
   - 默认分享图仍是 ICO
   - 未设置默认语言，搜索索引仍按英文生成

## 注意事项
- 主题仅支持 Zola 0.23.6 及以上；旧版 tag 仅保留，不再维护。
- 主题需保持对子路径部署（如 `/inkmill/`）的支持，新增站内资源或链接时不能假定部署在域名根路径。
- 主题仓库 [README](https://github.com/Angel-Hair/inkmill#readme) 顶部的预览图由用户维护，后续不要移除或改动。
- 当前 Git 提交身份已配置为 GitHub noreply 邮箱，后续提交沿用即可。
