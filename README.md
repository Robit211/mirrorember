# MirrorEmber · 镜与余烬

[mirrorember.com](https://mirrorember.com) 的公开首页仓库。

MirrorEmber 是一个关于 AI 角色、长期记忆与长篇叙事的个人实验站，连接两个正在推进的实验：

- **存在之镜**：本地运行的 AI 角色陪伴应用，研究多角色灵魂系统、长期记忆与生命闭环。数据全部保存在本机，本仓库不包含应用本体和任何私人数据。
- **火种未熄**：末日废土题材的长篇叙事实验，验证大语言模型在状态账本与一致性校验约束下持续写出百万字级别故事的可能性。

## 仓库文件说明

| 文件 | 用途 |
|---|---|
| `index.html` | 首页本身，单文件静态页面（中英双语） |
| `CNAME` | 告诉 GitHub Pages 本仓库对应域名 `mirrorember.com`，**不要删除**，删了域名绑定会断开 |
| `sitemap.xml` | 给搜索引擎的站点目录 |
| `robots.txt` | 搜索引擎抓取规则，指向 sitemap |
| `blog/` | 开发日志列表与文章 |
| `feed.xml` | RSS 订阅源，新文章发布时同步加一条 item |
| `README.md` | 本说明文件 |

## 部署方式

- 托管：GitHub Pages（`main` 分支根目录），自定义域名 `mirrorember.com`，已启用 Enforce HTTPS。
- DNS 在 Northwest 管理：根域名 A/AAAA 与 `www` CNAME 指向 GitHub Pages；邮箱相关记录（MX/SPF/DKIM/DMARC）与网站记录相互独立，不要动。
- 更新首页：修改 `index.html` 后提交到 `main`，GitHub Pages 会自动重新发布。

## 边界

- 本仓库只放公开介绍材料，不放私人长期记忆、灵魂数据、聊天记录、密钥或本地数据。
- 本站为个人非商用实验项目，内容随研究进展不定期更新。

联系：[stilldawn@mirrorember.com](mailto:stilldawn@mirrorember.com)
