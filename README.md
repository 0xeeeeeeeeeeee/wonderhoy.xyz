# Hello World — Cloudflare Pages 示例

这是一个极简静态站点示例，用于部署到 Cloudflare Pages。

包含文件

- `index.html` — 项目根目录下的静态首页

快速部署（推荐通过 GitHub）

1. 在 GitHub 上新建一个仓库（例如 `wonderhoy.xyz`）。
2. 在本地将此项目初始化并推送：

```bash
git init
git add .
git commit -m "Initial commit: Hello World for Cloudflare Pages"
git branch -M main
git remote add origin git@github.com:YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

3. 登录 Cloudflare Pages（https://pages.cloudflare.com），创建一个新项目，并连接刚才的 GitHub 仓库。
   - 框架预设（Framework preset）：选择 `None`（静态站点）。
   - Build command（构建命令）：留空。
   - Build output directory（输出目录）：填写 `.` 或留空（表示仓库根目录）。

4. 点击 Deploy，Cloudflare 会自动从仓库拉取并发布你的静态页面。

通过 Wrangler 发布（可选）

如果你更喜欢命令行方式并已安装 `wrangler`：

```bash
npm install -g @cloudflare/wrangler
wrangler login
wrangler pages publish . --project-name=YOUR_PAGES_PROJECT
```

替换 `YOUR_PAGES_PROJECT` 为你在 Cloudflare Pages 上的项目名。

说明

- 这是最小可用的静态页面示例；后续你可以添加 CSS、JS、图片或静态站点生成器（如 Hugo、11ty、Gatsby 等）。
- 如果需要，我可以帮你：
  - 初始化 GitHub 仓库并生成 `.gitignore`。
  - 添加 CI 配置或 `wrangler` 配置文件以实现自动化发布。
  - 使用静态站点生成器创建更丰富的站点结构。
