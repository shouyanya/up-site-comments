# up-site-comments

「狩焰呀」个人网站的评论区数据仓库，基于 [Giscus](https://giscus.app) + GitHub Discussions。

访客用 GitHub 账号登录即可在网站评论，评论内容以 Discussion 形式存放在本仓库的 General 分类中，无需数据库与后端。

## 网站侧已填好的参数

| 参数 | 值 |
| --- | --- |
| repo | shouyanya/up-site-comments |
| repoId | R_kgDOWaYRcQ |
| category | General |
| categoryId | DIC_kwDOWaYRcc4DN521 |

## 生效条件

1. 在 https://github.com/apps/giscus 安装 giscus app 并授权本仓库。
2. 网站部署到公开域名；本地 file:// 打开时 Giscus 无法校验域名。
3. 本仓库保持 Public 且 Discussions 处于启用状态。

本仓库无需部署代码，仅用于存放评论数据。
