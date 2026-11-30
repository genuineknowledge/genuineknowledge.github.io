# 官网部署规范

## 发布结构

官网 `https://www.genuineknowledge.cn` 只有一个发布入口：本仓库的
`.github/workflows/hugo-deploy.yml`。它每次构建三个仓库并合并发布：

| 路径 | 源码仓库 | 说明 |
|---|---|---|
| `/` | `genuineknowledge/genuineknowledge.github.io` | Hugo 构建 |
| `/joinus/` | `genuineknowledge/joinus` | 静态文件，原样拷贝 |
| `/haitun/` | `genuineknowledge/haitun` | Hugo 构建 |

- 只有本仓库开启 GitHub Pages（发布方式：GitHub Actions，自定义域名
  `www.genuineknowledge.cn`，Enforce HTTPS 开启）。
- `joinus`、`haitun` 不开 Pages。若开启，同名路径会被它们自己的 Pages 抢占。
- DNS：`www` CNAME 指向 `genuineknowledge.github.io`，不要改动。

## 改动流程

1. 从 `main` 开分支，改完提 PR。三个仓库的 `main` 都受保护：必须走 PR、
   至少 1 人审核，禁止直接推送和 force push。
2. PR 会自动跑构建检查（本仓库 `pr-build-check.yml`、haitun `deploy.yml`），
   失败不能合并。
3. 合并后自动上线：
   - 本仓库合并 → `hugo-deploy.yml` 直接部署。
   - `joinus` / `haitun` 合并 → 子站 workflow 触发本仓库 `hugo-deploy.yml`。
4. 部署完成后打开对应页面确认。需要手动重发时，在本仓库 Actions 页面
   对 "Deploy all websites to GitHub Pages" 点 Run workflow，不要用空提交。

## 跨仓库触发凭据

子站触发主站部署使用 Secret `SITE_DEPLOY_TOKEN`（`joinus`、`haitun` 各存一份）：

- 类型：fine-grained PAT，资源所有者 `genuineknowledge`
- 仓库范围：仅 `genuineknowledge/genuineknowledge.github.io`
- 权限：Actions 读写
- 到期前由维护者轮换，并同时更新两个仓库的 Secret。
