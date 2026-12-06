# AI 交接文档（Project Handoff）

> 给接手本项目的 AI / 开发者看。读完这份就能改代码、发版、不踩坑。
> 最后更新：2026-12-06　对应版本标签：`v1.0-2026-12`

---

## 1. 项目概览

外贸帽子工厂官网，Hugo 静态站，部署在 GitHub Pages，域名 `https://zanuea.com`。

| 项 | 值 |
|---|---|
| 仓库 | `https://github.com/nichole520/hat-factory-website` |
| 分支 | `main`（唯一长期分支） |
| 线上地址 | `https://zanuea.com/` |
| 构建方式 | GitHub Actions（push main 自动触发） |
| Hugo 版本 | `0.134.3`（**非 extended**，见 `.github/workflows/pages.yml`） |
| 构建命令 | `hugo --gc --minify`，产物目录 `public/` |
| 生效时间 | push 后约 1–2 分钟 |
| 网站语言 | 英文（`languageCode = 'en-us'`） |
| 站点标题 | `ZANUEA`（`config.toml` 的 `logoText`） |

**没有使用** Netlify、Decap CMS、OAuth 代理。仓库里的 `netlify.toml` 是早期遗留文件，**不参与部署**，可忽略。

---

## 2. 目录结构

```
hats-website/
├── config.toml                    # 站点配置 + 顶部导航（含子菜单顺序）
├── content/
│   ├── _index.md                  # 首页（banner）
│   ├── about.md                   # About 页（3 个 tab）
│   ├── contact.md                 # Contact 页（电话/邮箱/WhatsApp/地址）
│   ├── footer.md                  # 页脚（关于文字/联系方式/版权）
│   ├── news/                      # 新闻（_index.md + 若干文章）
│   └── products/
│       ├── _index.md              # 产品总览
│       └── <category>/            # baseball-hat、trucker-hat、snapback-hat、
│           ├── _index.md          # dad-hat、visor-hat、bucket-hat、beanie
│           └── product-N.md       # 每个分类 8 个产品
├── layouts/                       # Go 模板
│   ├── _default/                  # baseof / single / list / section
│   ├── partials/                  # head、header、footer、safe-url
│   ├── index.html                 # 首页（分类圆图区域）
│   ├── products/                  # 产品列表 / 分类 / 详情
│   ├── about/single.html
│   ├── contact/single.html        # 联系页 + Web3Forms 表单
│   └── news/single.html
├── static/
│   ├── admin/                     # 自研后台（index.html 登录 + cms.html 主界面）
│   ├── css/style.css              # 全站样式
│   ├── images/                    # 所有图片
│   ├── CNAME                      # zanuea.com
│   ├── robots.txt                 # 允许抓取 + 指向 sitemap
│   └── b4e7a1c9...txt             # IndexNow 校验文件（勿删）
└── .github/workflows/pages.yml    # 构建 + 部署
```

> `public/` 和 `resources/` 在 `.gitignore` 里，是构建产物，**永远不要手改或提交**。

---

## 3. 内容模型与排序

### 3.1 产品分类顺序

顺序由**两处**共同决定，改顺序时**必须同时改**，否则顶部菜单和首页圆图会不一致：

1. 首页分类圆图：各分类 `_index.md` 的 `weight`（1–7）
2. 顶部 Product 子菜单：`config.toml` 中 `[[menu.main]]` 的 `weight`（21–27）

当前标准顺序：

| # | 分类 | weight（内容） | weight（菜单） |
|---|---|---|---|
| 1 | Baseball Hat | 1 | 21 |
| 2 | Trucker Hat | 2 | 22 |
| 3 | Snapback Hat | 3 | 23 |
| 4 | Dad Hat | 4 | 24 |
| 5 | Visor Hat | 5 | 25 |
| 6 | Bucket Hat | 6 | 26 |
| 7 | Beanie | 7 | 27 |

> 后台 CMS 的「编辑分类封面」表单里已包含「排序」字段，防止保存封面时把 `weight` 丢掉。

### 3.2 产品字段

```yaml
---
title: Baseball Hat 01
image: /images/baseball-1791559315379.jpg     # 主图
gallery:
  - src: /images/xxx.jpg
  - src: /images/yyy.jpg
description: 列表页摘要（可选）
---

正文（Markdown，可选）
```

### 3.3 页脚 / 联系页字段

`content/footer.md` 和 `content/contact.md` 支持同名字段，模板中独立渲染：

| 字段 | 渲染效果 |
|---|---|
| `phone` | `T Mobile: +86 ...` |
| `email` | `E Email: ...` |
| `whatsapp` | WhatsApp 图标 + `https://wa.me/<纯数字>` 链接（模板用 `replaceRE "[^0-9]" ""` 清洗，带 `+`/空格/横杠都安全） |
| `address` | `A Address: ...`（可空；空字符串时前端不显示） |

---

## 4. 自研 CMS 机制（重要）

后台地址 `/admin`，共两个文件：

- `static/admin/index.html`：登录页。用户输入 GitHub 用户名 + **Personal Access Token**，存入 `localStorage`（键名 `gh_token`、`gh_username`）。
- `static/admin/cms.html`：主界面。直接调用 **GitHub Contents API**（`https://api.github.com/repos/...`）读写 `content/` 与 `static/images/`，每次保存产生一个真实 commit。

关键实现点（改代码前必读）：

1. **`COLLECTION_MAP`**（cms.html 约第 168 行）定义可编辑的集合及文件/目录路径。新增集合必须在这里注册。
2. **字段自动渲染**：从文件 frontmatter 的 key 自动生成表单，无需在 `config.yml` 里声明。
3. **`prettyFieldName()`**（约第 1055 行）把字段名映射为中文标签。**新增字段不映射就会直接显示英文 key**。
4. **YAML 序列化**：`serializeFrontmatter` / `serializeYamlKeyValue` 会重写整个 frontmatter。
   - 空字符串字段**仅当原文件里已存在**才保留 → 所以 `address: ""` 必须提前写进 md，否则后台保存后会消失。
   - 列表项按「所有项的字段并集」输出，避免新增列表项缺字段。
5. **图片上传**：写入 `static/images/<原文件名>-<时间戳>.<ext>`，返回值 `/images/<文件名>`。前端展示用原始文件名，所以**文件名请用英文/数字**。
6. **保存 commit message** 形如 `update footer: 页脚 Footer`，方便回滚定位。
7. `static/admin/config.yml` 是早期 Decap 配置，**自研 CMS 不读取它**；改字段只需改 frontmatter + `prettyFieldName`。

后台登录 Token 需要 **repo 权限（Contents: Read and write）**，建议用 Fine-grained token 只授权本仓库，并设置过期时间。

---

## 5. 外部服务与 DNS

DNS 托管在 **Spaceship**（`launch1.spaceship.net` / `launch2.spaceship.net`）。

| 类型 | 主机 | 值 | 用途 |
|---|---|---|---|
| A | `@` | `185.199.108.153` | GitHub Pages |
| A | `@` | `185.199.109.153` | GitHub Pages |
| A | `@` | `185.199.110.153` | GitHub Pages |
| A | `@` | `185.199.111.153` | GitHub Pages |
| CNAME | `www` | `nichole520.github.io` | 主站别名 |
| MX | `@` | `5 mx1.qiye.aliyun.com` | 阿里企业邮箱 |
| MX | `@` | `10 mx2.qiye.aliyun.com` | 阿里企业邮箱 |
| MX | `@` | `15 mx3.qiye.aliyun.com` | 阿里企业邮箱 |
| TXT | `@` | `v=spf1 include:spf.qiye.aliyun.com -all` | SPF（**全域名只能一条**） |
| TXT | `default._domainkey` | `v=DKIM1; k=rsa; p=MIIBIjANBg...`（在阿里邮箱后台复制完整值） | DKIM |
| TXT | `_dmarc` | `v=DMARC1; p=none; rua=mailto:penny@zanuea.com; fo=1` | DMARC（观察期，可逐步升 `quarantine` → `reject`） |

> 新增解析时主机名**只填前缀**，Spaceship 会自动补 `.zanuea.com`。
> 修改 DNS 前先截图备份现有记录。

### 其他账号 / 服务

| 服务 | 用途 | 说明 |
|---|---|---|
| GitHub `nichole520` | 代码托管、Pages 部署、CMS 写入 | Token 不放仓库 |
| 阿里云企业邮箱（免费版） | `penny@zanuea.com`、`postmaster@zanuea.com` | DKIM 免费版可用 |
| Spaceship | 域名 + DNS | 注册邮箱需自行保管 |
| Web3Forms | 联系表单收信 | access_key 在 `layouts/contact/single.html`，属公开密钥 |
| Google Search Console | Google 收录 | **尚未验证**（执行环境无法访问 Google） |
| IndexNow | Bing / Yandex 快速收录 | 已提交 72 个 URL |

---

## 6. SEO 现状

- `static/robots.txt`：`Allow: /` + `Sitemap: https://zanuea.com/sitemap.xml`
- Hugo 自动生成 `sitemap.xml`（含全部产品页）
- IndexNow 密钥文件：`static/b4e7a1c9d2f60538ab7e9c41d3a8025f.txt`，内容就是文件名本身
- 重新推送收录（改完内容后可执行）：

```bash
curl -sS -X POST https://api.indexnow.org/indexnow \
  -H "Content-Type: application/json" \
  -d '{"host":"zanuea.com","key":"b4e7a1c9d2f60538ab7e9c41d3a8025f","keyLocation":"https://zanuea.com/b4e7a1c9d2f60538ab7e9c41d3a8025f.txt","urlList":["https://zanuea.com/"]}'
```

- Google 收录需在 Search Console 验证域名（HTML 文件或 DNS TXT），**未完成**。

---

## 7. 开发约定

1. **只改 `content/`、`layouts/`、`static/`、`config.toml`**，不要动 `public/`。
2. 图片放 `static/images/`，引用写 `/images/xxx.jpg`（**带前导斜杠**）。
3. 新增后台可编辑字段的三步：
   - 在对应 `.md` frontmatter 加 key（空值写 `key: ""`）
   - 在 `prettyFieldName()` 加中文映射
   - 模板里用 `{{ with .Params.key }}` 渲染
4. 提交信息用中文简述，例如 `fix: 页脚地址图标顶端对齐`。
5. **不要提交任何 Token / 密码**。远端地址不应带凭据。
6. 改动后必须等 Actions 构建完成再验证线上：

```bash
# 轮询确认线上已更新
curl -sS https://zanuea.com/css/style.css | grep -A3 '\.footer-contact p'
```

---

## 8. 已知坑（踩过，别重复）

| 现象 | 原因 / 处理 |
|---|---|
| 后台编辑后 `weight` 丢失、分类顺序乱 | 「编辑分类封面」表单早期没有排序字段，已补；改 CMS 时不要删 |
| 后台保存后空字段消失 | `serializeFrontmatter` 对空字符串要求原文件已存在该 key |
| 图片不显示 | 路径必须是 `/images/xxx.jpg`；`fixImageUrl` 会把相对路径拼到 raw.githubusercontent |
| 页脚地址图标错位 | `.footer-contact p` 用 `align-items: flex-start`（多行文本） |
| 中文字段标签不显示 | 没在 `prettyFieldName()` 注册 |
| push 被拒 `fetch first` | 后台 CMS 也往 main 提交，先 `git pull --rebase` 再 push |
| Google 打不开 | 执行沙箱出口代理拦截 Google 系域名，不是网站问题 |
| 邮件进垃圾箱 | 已配 SPF/DKIM/DMARC；新域名有 1–2 周信誉培育期 |

---

## 9. 快速验证清单

```bash
curl -sS -o /dev/null -w "%{http_code}\n" https://zanuea.com/                 # 200
curl -sS https://zanuea.com/robots.txt                                        # 含 Sitemap
curl -sS -o /dev/null -w "%{http_code}\n" https://zanuea.com/sitemap.xml      # 200
curl -sS https://zanuea.com/ | grep -c "wa.me/8619075317950"                  # 页脚 WhatsApp
dig +short zanuea.com TXT                                                     # 只有一条 SPF
dig +short _dmarc.zanuea.com TXT                                              # DMARC
dig +short default._domainkey.zanuea.com TXT                                  # DKIM
```

---

## 10. 回滚

```bash
git fetch --tags
git checkout v1.0-2026-12        # 查看/对照
git checkout main
git revert <commit>              # 推荐：保留历史地撤销
# 或硬回退（谨慎）
git reset --hard v1.0-2026-12 && git push --force-with-lease
```

回滚后 push 到 `main` 会自动重新部署。
