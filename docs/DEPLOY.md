# 官网部署规范

适用范围：公司官网 `https://www.genuineknowledge.cn` 及其子站。
维护仓库：`genuineknowledge/genuineknowledge.github.io`（本文件位于 `docs/DEPLOY.md`）。

## 1. 发布结构

官网只有一个发布入口：主站仓库的 `.github/workflows/hugo-deploy.yml`。
它每次拉取三个仓库，构建后合并为一个站点发布到 GitHub Pages。

| 路径 | 源码仓库 | 构建方式 |
|---|---|---|
| `/` | `genuineknowledge/genuineknowledge.github.io` | Hugo |
| `/joinus/` | `genuineknowledge/joinus` | 静态文件，原样拷贝 |
| `/haitun/` | `genuineknowledge/haitun` | Hugo，`baseURL` 为 `https://www.genuineknowledge.cn/haitun/` |

```
joinus  合并到 main ──┐
haitun  合并到 main ──┼─► 主站 hugo-deploy.yml ──► GitHub Pages ──► www.genuineknowledge.cn
主站    合并到 main ──┘
```

所有仓库均归属 `genuineknowledge` 组织，不依赖任何个人账号下的仓库。

## 2. 固定配置

以下配置已就位，非必要不要改动。改动前须在团队内确认。

### 2.1 GitHub Pages

| 仓库 | Pages | 设置 |
|---|---|---|
| 主站 | 开启 | Source：**GitHub Actions**；Custom domain：`www.genuineknowledge.cn`；**Enforce HTTPS** 开启 |
| `joinus` | **关闭** | - |
| `haitun` | **关闭** | - |

- 主站 Source 必须是 GitHub Actions。若改成 "Deploy from a branch"，Pages 会把仓库根目录原样发布，覆盖构建产物，主站和 `/joinus/` 变成 404。
- 子站不得开启 Pages。同一组织下，项目仓库的 Pages 会占用同名路径（如 `/haitun/`），导致线上内容与主站构建的不一致，且绕过主站的 HTTPS 设置。

### 2.2 DNS

| 记录 | 值 |
|---|---|
| `www` CNAME | `genuineknowledge.github.io` |
| 根域 A | `185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153` |

域名由哪个仓库响应，取决于哪个仓库的 Pages 设置了该自定义域名，不取决于 DNS。同一域名只能绑定在主站仓库。

### 2.3 分支保护（三个仓库的 `main`）

- 必须通过 PR 合并，至少 1 人批准（作者不能批准自己的 PR）。
- 禁止 force push，禁止删除分支。
- 必须通过的检查：主站、`haitun` 要求 `build` 通过；`joinus` 为纯静态文件，无检查。
- 管理员可在紧急情况下用 `--admin` 绕过，事后须补审核。

### 2.4 Workflow

| 仓库 | 文件 | 触发 | 作用 |
|---|---|---|---|
| 主站 | `hugo-deploy.yml` | push 到 main、手动 | 构建三站并发布 |
| 主站 | `pr-build-check.yml` | PR | Hugo 构建检查 |
| `haitun` | `deploy.yml` | PR、push 到 main、手动 | PR 时做构建检查；main 上构建通过后触发主站部署 |
| `joinus` | `trigger-main-deploy.yml` | push 到 main、手动 | 触发主站部署 |

主站部署设置了 `concurrency: pages` 且不取消进行中的任务，多次触发会排队依次执行。

## 3. 日常改动流程

1. 从 `main` 新建分支，完成改动。
2. 提 PR，等待构建检查通过，请至少 1 位同事审核批准。
3. 合并到 `main` 后自动上线：
   - 主站：直接部署。
   - `joinus` / `haitun`：子站 workflow 触发主站部署。
4. 在主站仓库 Actions 页面确认 "Deploy all websites to GitHub Pages" 成功，打开对应页面检查。

**手动重新发布**：主站仓库 Actions → "Deploy all websites to GitHub Pages" → Run workflow。
不要用空提交触发部署。

## 4. 跨仓库触发凭据

子站触发主站部署使用 Secret `SITE_DEPLOY_TOKEN`，在 `joinus`、`haitun` 各存一份，值相同。

| 项目 | 要求 |
|---|---|
| 类型 | Fine-grained personal access token |
| Resource owner | `genuineknowledge` |
| Repository access | 仅 `genuineknowledge/genuineknowledge.github.io` |
| Permissions | Actions：Read and write（其他保持默认） |
| 有效期 | 按公司安全要求设定，到期前轮换 |

创建：https://github.com/settings/personal-access-tokens/new
组织 token 策略：https://github.com/organizations/genuineknowledge/settings/personal-access-tokens

设置或轮换 Secret，在网页上操作（点 Update 粘贴新值）：

- https://github.com/genuineknowledge/haitun/settings/secrets/actions
- https://github.com/genuineknowledge/joinus/settings/secrets/actions

轮换后，在两个子站各手动运行一次触发 workflow，确认日志中 `GH_TOKEN` 显示为 `***` 且主站部署被触发。

Token 失效只影响"子站合并后自动部署主站"，不影响线上页面。失效期间可手动运行主站部署。

## 5. 新增子站

1. 在 `genuineknowledge` 组织下建仓库，不开启 Pages。
2. 在主站 `hugo-deploy.yml` 中增加：checkout 该仓库、构建（如需）、拷贝到 `main-site/public/<路径>/`。
3. 子站仓库加入触发 workflow（参考 `joinus/.github/workflows/trigger-main-deploy.yml`），配置 `SITE_DEPLOY_TOKEN`。
4. 子站 `main` 开启分支保护（同 2.3）。
5. 更新本文档第 1 节和 2.4 节。

## 6. 故障排查

| 现象 | 原因 | 处理 |
|---|---|---|
| 主站、`/joinus/` 404，`/haitun/` 正常 | 主站 Pages Source 被改成从分支发布 | 改回 GitHub Actions，手动重新部署 |
| 某子路径内容与源码不一致，或 http 不跳转 https | 子站仓库开启了 Pages，抢占了路径 | 关闭该子站 Pages，手动重新部署主站 |
| 子站触发 job 失败，日志 `GH_TOKEN:` 后为空 | Secret 为空或未设置 | 在网页上重新设置 Secret。注意：在非交互环境运行 `gh secret set` 不会提示输入，会存入空值 |
| 触发 job 报 403 / Resource not accessible | Token 过期、权限不含 Actions 写，或待组织审批 | 重新生成 Token 或请组织管理员审批 |
| 官网 http 不跳转 https | 主站 Enforce HTTPS 未开启 | Settings → Pages 勾选 Enforce HTTPS（需证书已签发） |
| 绑定域名后无法勾选 Enforce HTTPS | 证书签发中 | 等待几分钟到一小时 |
| 主站部署失败于 checkout 子站 | 子站仓库改名、转移或删除 | 更新 `hugo-deploy.yml` 中的 `repository:` |

## 7. 变更记录

| 日期 | 变更 |
|---|---|
| 2026-11-30 | 三个仓库收归 `genuineknowledge` 组织；官网发布入口统一到主站仓库；关闭 `haitun` 独立 Pages；开启 HTTPS 强制跳转、分支保护、PR 构建检查、子站自动触发主站部署 |
