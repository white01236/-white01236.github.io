# 个人网站（GitHub Pages）

`white01236` 的个人主页与项目作品集，纯 HTML + CSS + JavaScript，零依赖，托管在 GitHub Pages。

- 线上地址：https://white01236.github.io/-white01236.github.io/
- 仓库：`https://github.com/white01236/-white01236.github.io`
- 个人资料：遥感科学与技术 · 苏州市昆山市 · C++ / Python / Java · 「思考，行动和改变」

## 本地预览

直接用浏览器打开 `index.html` 即可；如需本地服务器：

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

## 修改网站内容

| 位置 | 文件 | 可修改的内容 |
| --- | --- | --- |
| 浏览器标题与 SEO | `index.html` 的 `<title>`、`<meta name="description">` | 姓名、专业、简介 |
| 主视觉 | `index.html` 的 Hero 区块与 `.code-preview` | 标题、徽章、介绍、代码卡片 |
| 关于与数据 | `index.html` 的 `#about` | 个人简介、四张数据卡片 |
| 技能方向 | `index.html` 的 `#skills` | 编程语言、专业背景、在研方向 |
| 项目卡片 | `index.html` 的 `#projects` | 项目名称、描述、技术标签、`data-category` 分类 |
| 项目方案详情 | `index.html` 末尾的 `#modal-codeloom`、`#modal-geokb`、`#modal-toolkit`、`#modal-devtrack` | 已落地功能、技术选型、下一步 |
| 路线与联系 | `index.html` 的 `#direction`、`#contact` | 时间线、GitHub 链接 |
| 配色与字体 | `assets/styles.css` 顶部 `:root` 与 `[data-theme="light"]` | 主色、圆角、容器宽度 |
| 站点图标 | `assets/favicon.svg` | 字母 `W` 或自定义图案 |

项目筛选按钮对应 `data-category`：`web`（编程学习平台）、`opensource`（个人知识库智能体）、`tool`（小型工具箱与智能体）、`tracker`（进度追踪台）。详情弹窗通过 `data-project` 与 `modal-<id>` 匹配。

四个项目均为在研/持续更新状态，已分别开源为独立仓库，并与本主页双向关联（主页卡片 / 项目联动区 / 页脚 ↔ 各仓库 README 顶部导航与工作台页脚）：

| 项目 | 在线应用入口 | GitHub 网站（Pages） | 仓库 | 本地启动 | 说明 |
| --- | --- | --- | --- | --- | --- |
| 编程学习平台 CodeLoom | https://codeloom-learn.app.workbuddy.host/?sharecode=H3UHFJ77XE | https://white01236.github.io/codeloom/ | https://github.com/white01236/codeloom | `python server.py`（默认 8000） | 10 道分阶题库、三语言在线判题、渐进提示、错题本 |
| 个人知识库智能体 GeoKB | https://geokb-agent.app.workbuddy.host/?sharecode=CPXKEW2ATY | https://white01236.github.io/geokb/ | https://github.com/white01236/geokb | `python server.py`（默认 8019） | Markdown/TXT/PDF 导入、混合检索、引用溯源问答、遥感影像 CV 分析、综述草稿 |
| 工具箱与编排智能体 GeoPipe | https://geopipe-toolbox.app.workbuddy.host/?sharecode=M4HNK2TNBN | https://white01236.github.io/geotoolbox/ | https://github.com/white01236/geotoolbox | `python server.py`（默认 8020） | 14 个遥感/CV 算子、C++17 性能内核、自然语言流水线编排、CLI |
| 项目及技术更新进度追踪台 DevTrack | 本地运行 | https://white01236.github.io/devtrack/ | https://github.com/white01236/devtrack | `python server.py`（默认 8021） | 每日更新计划、日志、设计决策、技术总结、里程碑与 Markdown 报告导出 |

前三者构成「学算法 → 沉淀知识 → 编排工具」的闭环：CodeLoom 练遥感/CV 基础算法，GeoKB 管理文献与实验知识并做溯源问答，GeoPipe 把影像处理算子封装为可编排流水线；DevTrack 负责记录这个闭环的每日更新与设计/技术总结。每个仓库的 README 顶部均有「← 返回个人主页」入口，工作台页脚也可互相跳转。

## 更新线上网站

```bash
cd portfolio-site
git add .
git commit -m "update site"
git -c http.proxy=http://127.0.0.1:1815 push origin main
```

> 当前网络环境访问 GitHub 需要走本机代理 `http://127.0.0.1:1815`；也可执行一次 `git config --global http.proxy http://127.0.0.1:1815` 后直接 `git push`。
> Pages 已开启（Source: `main` / `/ (root)`），推送后约 30 秒至 2 分钟生效。

## 其他部署方式（备用）

若要改为用户主页地址 `https://white01236.github.io/`，可在 GitHub 上新建仓库 `white01236.github.io` 或将本仓库重命名为该名称，然后：

```bash
git remote set-url origin https://github.com/white01236/white01236.github.io.git
git -c http.proxy=http://127.0.0.1:1815 push -u origin main
```

绑定自定义域名时，在仓库根目录新建 `CNAME` 文件写入域名，并在域名服务商处添加 CNAME 记录指向 `<用户名>.github.io`。
