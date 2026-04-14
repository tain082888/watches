# 名表百科 / watchpedia

个人腕表知识库。多品牌 · 全历史型号 · 结构化档案 · 跨品牌对比。

技术栈：Hugo（静态生成）+ Git（版本控制）+ Obsidian（编辑器）+ Cloudflare Pages / 自有服务器（部署）。

## 项目状态

当前阶段：**Phase 0 — 地基搭建**。暂无内容页面，只有架构、schema、工作规范。

路线图见 `docs/ROADMAP.md`（后续创建）。

## 目录结构

```
watchpedia/
├── CLAUDE.md                   # 与 Claude 协作的契约，每次 session 必读
├── README.md                   # 本文件
├── hugo.toml                   # Hugo 站点配置
├── archetypes/
│   └── model.md                # 新建型号页的模板（hugo new 自动使用）
├── docs/                       # 项目自身的文档（不发布）
│   ├── PRD.md                  # 产品需求
│   └── SCHEMA.md               # 三层 schema 规范
├── data/                       # 结构化数据（Hugo 读取）
│   ├── brands/                 # 各品牌扩展 schema
│   │   ├── rolex.yaml
│   │   ├── iwc.yaml
│   │   └── cartier.yaml
│   ├── models/                 # 型号数据（每个 ref 一个 yaml，后续填充）
│   │   └── {brand}/{ref}.yaml
│   └── glossary.yaml           # 术语表（黑水鬼、蓝金迪等）
├── content/                    # Markdown 内容（Hugo 渲染成页面）
│   ├── brands/
│   │   └── {brand}/{collection}/{ref}.md
│   ├── reviews/                # 评测
│   ├── comparisons/            # 对比
│   ├── news/                   # 资讯
│   └── guides/                 # 科普
├── assets/
│   └── images/{brand}/{ref}/   # 图片
└── themes/                     # Hugo 主题（稍后安装）
```

## 首次搭建步骤（本机执行）

### 1. 安装 Hugo（extended 版，必须）

macOS：

```bash
brew install hugo
hugo version    # 应显示 extended
```

需要 v0.128+ 以支持最新 Tailwind 集成和图片处理。

### 2. 初始化 Git 仓库

```bash
cd ~/Documents/Claude/Projects/watches
git init
git add .
git commit -m "chore: phase 0 scaffold"
```

远程仓库（任选其一，后续部署需要）：

- GitHub / GitLab 新建 private repo，然后 `git remote add origin <url> && git push -u origin main`
- 或接自有服务器的 Git（bare repo）

### 3. 安装主题（推荐 PaperMod，轻量、支持多语言、好改）

```bash
git submodule add https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
```

主题可以之后换，schema 和内容与主题解耦。

### 4. 本地预览

```bash
hugo server -D
# 打开 http://localhost:1313
```

目前没有内容页面，只会看到空站，属于预期。

### 5. 配置 Obsidian 当编辑器

1. 下载 Obsidian（obsidian.md）
2. "Open folder as vault" → 选择 `~/Documents/Claude/Projects/watches`
3. 安装社区插件 **Obsidian Git**，配置自动 commit 间隔（建议 30 分钟）
4. 安装 **Front Matter** 插件，可视化编辑 YAML
5. 手机端装 Obsidian + Working Copy（iOS）/ Termux（Android）做 Git 同步

### 6. 部署（有域名+服务器后）

两种路径，任选：

**路径 A：Cloudflare Pages**（推荐，零运维）
- Cloudflare Pages 连接 Git 仓库
- Build command: `hugo --minify`
- Output: `public`
- 自定义域名在 Cloudflare DNS 绑定

**路径 B：自有服务器**
- 服务器装 Nginx，指向 `/var/www/watchpedia/`
- 本地 `hugo --minify` 生成 `public/`，rsync 到服务器
- 或在服务器装 Git hook 自动 pull + build

具体脚本等域名确定后再写。

## 日常工作流

新增一款表（举例：IWC Mark XX，ref IW328201）：

```bash
hugo new content/brands/iwc/pilot-mark/iw328201.md
# 用 Obsidian 或 VSCode 打开，按 archetypes/model.md 的模板填写
# front matter 字段必须匹配 SCHEMA.md 规定
git add -A && git commit -m "feat(iwc): add Mark XX iw328201"
git push
```

Cloudflare Pages 会自动构建发布。

详细工作流见 `CLAUDE.md`。

## 向 Claude 寻求帮助的正确姿势

每次新 session，Claude 会先读 `CLAUDE.md`。如果你说："加一下 Rolex 126710GRNR"，Claude 会：

1. 读 `data/brands/rolex.yaml` 了解 Rolex 专属字段
2. 按 `archetypes/model.md` 模板创建新文件
3. 调 WebFetch 拿 Rolex 官网规格
4. 填充 schema 规定的必填字段
5. 提示你需要补的图片

不要让 Claude 在没有 CLAUDE.md 的情况下"凭直觉"写内容，会产生字段漂移。
