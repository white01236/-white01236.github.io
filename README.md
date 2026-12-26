# 个人网站（GitHub Pages）

一个零依赖的单页个人主页 / 作品集，纯 HTML + CSS + JavaScript，可直接托管在 GitHub Pages。

## 本地预览

直接用浏览器打开 `index.html` 即可；如需本地服务器：

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

## 替换成你的信息

目前页面使用示例人物「林屿」占位，按下面清单替换即可：

| 位置 | 文件 | 需要修改的内容 |
| --- | --- | --- |
| 浏览器标题与 SEO | `index.html` 的 `<title>`、`<meta name="description">` | 姓名、职业、简介 |
| 姓名 / 职业 / 简介 | `index.html` 的 Hero 区块 | 标题、状态徽章、介绍文案 |
| 社交与邮箱 | `index.html` 的 `.social-row`、`#contact` | GitHub、知乎、掘金链接与 `hello@example.com` |
| 代码卡片 | `index.html` 的 `.code-preview` | 个人信息或换成自己的技术栈 |
| 统计数据 / 技能 / 经历 | `index.html` 的 `#about`、`#skills`、`#experience` | 年限、项目数、公司与时间 |
| 项目卡片 | `index.html` 的 `#projects` | 项目名称、描述、链接、`data-category` 分类 |
| 配色与字体 | `assets/styles.css` 顶部 `:root` 与 `[data-theme="light"]` | 主色、圆角、容器宽度 |
| 站点图标 | `assets/favicon.svg` | 字母或自定义图案 |

> 项目筛选按钮对应 `data-category`：`web`、`opensource`、`tool`。新增项目时保持这三个分类之一，或同步修改筛选按钮的 `data-filter`。

## 部署到 GitHub Pages

### 方式一：用户主页（推荐）

访问 `https://github.com/new` 创建仓库，仓库名必须是 **`<你的GitHub用户名>.github.io`**（例如 `zhangsan.github.io`），设为 Public。

### 方式二：项目站点

仓库名任意，发布地址为 `https://<用户名>.github.io/<仓库名>/`。此时若使用了绝对路径资源需改为相对路径；本项目全部使用相对路径，可直接用。

### 推送代码

```bash
cd portfolio-site
git init
git add .
git commit -m "Initial commit: personal website"
git branch -M main
git remote add origin https://github.com/<用户名>/<仓库名>.git
git push -u origin main
```

### 开启 Pages

在仓库页面进入 **Settings → Pages → Build and deployment**：

- Source 选择 **Deploy from a branch**
- Branch 选择 **main**，目录选择 **/ (root)**
- 点击 Save

等待 1–2 分钟，访问 `https://<用户名>.github.io/`（或项目站点地址）即可看到网站。

### 使用 GitHub CLI（可选）

```bash
gh repo create <用户名>.github.io --public --source=. --remote=origin --push
gh api -X POST repos/<用户名>/<用户名>.github.io/pages \
  -f source.branch=main -f source.path=/
```

### 绑定自定义域名（可选）

在仓库根目录新建 `CNAME` 文件，内容为你的域名（如 `www.example.com`），并在域名服务商处添加 CNAME 解析记录指向 `<用户名>.github.io`。
