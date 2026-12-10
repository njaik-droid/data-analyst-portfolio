# 数据分析师作品集 · Portfolio

一个单页静态作品集，用来在面试里展示「怎么把一个不可信的数字变成可信的」。

| | |
|---|---|
| **在线访问** | <https://njaik-droid.github.io/data-analyst-portfolio/> |
| **仓库** | <https://github.com/njaik-droid/data-analyst-portfolio> |
| **技术栈** | 原生 HTML / CSS / JavaScript，零构建、零依赖、零外部请求 |

---

## 目录

- [页面结构](#页面结构)
- [技术实现](#技术实现)
- [本地预览](#本地预览)
- [待替换清单（先看这个）](#待替换清单先看这个)
- [部署到 GitHub Pages](#部署到-github-pages)
- [设计与素材来源](#设计与素材来源)
- [内容真实性说明](#内容真实性说明)

---

## 页面结构

单页 + 编号章节，导航锚点直达。整站只有一条 760px 的正文栏，所有左边缘对齐。

| 区块 | 编号 | 内容 |
|---|---|---|
| 首页 Hero | — | 姓名、目标岗位、一句话价值主张、四个关键数字 |
| 关于 | 01 | 我解决什么问题（以「三种口径算出三个人数」为例） |
| 技能 | 02 | SQL 与建模 / BI 与可视化 / Python 处理 / 数据质量四组 |
| 项目案例 | 03 | 五个端到端案例，每张卡片是「问题 → 做法 → 结果 → 产出」 |
| 经历与教育 | 04 | 时间线，日期列 + 内容列 |
| 联系 | 05 | 邮箱 / GitHub / 简历，三个大按钮 |

项目卡片里的「做法与产出」是可展开的 `<details>`，默认收起，不打断阅读节奏。

---

## 技术实现

- **无构建**：`index.html` + `assets/style.css` + `assets/main.js`，改完刷新即可，不需要 npm。
- **零外部请求**：字体用系统字体栈，图标是内联 SVG，没有 CDN、没有追踪脚本。首屏不需要等任何网络请求。
- **深浅色**：默认跟随系统（`prefers-color-scheme`），右上角可手动切换，选择记在 `localStorage`。首屏前有内联脚本定色，不会闪白。
- **响应式**：760px 单栏；≤720px 转单列、导航收进汉堡菜单、时间线改上下结构。
- **无障碍**：跳转链接、语义化 landmark、`aria-expanded` / `aria-label`、焦点可见轮廓、`prefers-reduced-motion` 时关闭动画。
- **打印**：`Ctrl/Cmd + P` 直接得到一份干净的 PDF 版本，导航和按钮自动隐藏，外链会附上完整地址。
- **健壮性**：滚动淡入有双重兜底（首屏元素立即显示 + 3.5s 后强制可见），即使 `IntersectionObserver` 不触发也不会出现白屏。

---

## 本地预览

直接双击 `index.html` 可以看，但用本地服务器更接近线上：

```bash
# 任选一种
python -m http.server 8080
npx serve .
```

然后打开 <http://localhost:8080>。

---

## 待替换清单

### 已完成

| 位置 | 当前值 |
|---|---|
| `<title>`、`meta author`、`og:title` | 宰宇鹏 |
| Hero `<h1>` 与 `.brand-txt` | 宰宇鹏 |
| 联系：邮箱 | `njaik@qq.com` |
| 联系：GitHub | `github.com/njaik-droid` |
| 页脚 | © 年份 + 宰宇鹏 |

### 仍待补充

经历区块的三条工龄时间、学历（院校 / 专业）目前标为「待补充」，简历 PDF 尚未上传。这些信息原素材里没有，**没有编造**，需要你补：

| 位置 | 当前值 | 改为 |
|---|---|---|
| 经历：字节跳动 | 日期 `待补充` | 起止年月 |
| 经历：银行 | 日期 `待补充` | 起止年月 |
| 经历：电商 / 二手回收 | 日期 `待补充` | 起止年月 |
| 经历：学历 | `院校与专业待补充` | 学校 + 专业 + 起止年月 |
| 联系：简历 | `PDF 待上传` | 把 PDF 放进仓库，改成相对路径如 `assets/resume.pdf` |
| Hero 小标题 `.eyebrow` | 数据分析师 · SQL / Power BI / Python | 如需调整目标岗位 |

> 页面里还留了一个调试开关：访问 `index.html?debug=1`，带 `data-todo` 属性的元素会用橙色虚线框高亮（目前只剩 Hero 小标题一处）。

> 项目案例里的数字来自本仓库配套的虚构数据集，**可以保留**——它们确实是跑出来的，也能在面试里被追问细节。如果你想换成自己的项目，保留「问题 → 做法 → 结果」这个结构即可。

---

## 部署到 GitHub Pages

**线上状态：已部署并验证**（HTTP 200，CSS / JS 资源均正常加载）。

| 项目 | 值 |
|---|---|
| 线上地址 | <https://njaik-droid.github.io/data-analyst-portfolio/> |
| 仓库地址 | <https://github.com/njaik-droid/data-analyst-portfolio> |
| Pages 来源 | `main` 分支 / 根目录（`/`） |

仓库已包含 `.nojekyll`，跳过 Jekyll 处理，静态文件按原路径直出。

### 修改后如何重新部署

本地改完文件后提交并推送即可，Pages 会自动重新构建（约 1 分钟）：

```bash
git add -A
git commit -m "update: 更新内容"
git push
```

### 从零复刻到自己的账号

```bash
git init
git add .
git commit -m "feat: portfolio site"
git branch -M main
git remote add origin https://github.com/<你的用户名>/data-analyst-portfolio.git
git push -u origin main
```

然后在仓库页面：**Settings → Pages → Source 选 `Deploy from a branch` → Branch 选 `main` / `root` → Save**，约 1 分钟后访问 `https://<你的用户名>.github.io/data-analyst-portfolio/`。

---

## 设计与素材来源

设计参考的是公开可查的两种风格，没有直接套用任何付费模板：

- **Inkline 编辑体例**：单栏窄排版、暖白底、单一深蓝强调色、发丝线分隔、编号章节、让数字承担强调作用，避免形容词堆砌。
  <https://skillmd.com/skills/b1-ing/inkline>
- **Weekday 的首页六段结构**：Hero（姓名 + 目标岗位 + 一句话价值）→ 关键数字条 → 精选作品 3–5 个 → 关于 → 技能 → 联系。
  <https://www.weekday.works/post/portfolio-website-examples>

素材方面全部自制，没有引入图库照片，因此不存在授权问题：

- **图标**：按 Lucide（MIT 许可）的线条风格手写的 SVG 路径，内联在 HTML 里，不引外部文件。
- **字体**：系统字体栈（`-apple-system` / `Segoe UI` / `PingFang SC` / `微软雅黑`）。等宽字体栈里显式补了中文字体，避免 Windows 把中文回落到宋体与正文不搭。
- **插画/配图**：无。视觉全部由排版、发丝线和数字构成。

如果你要替换配色，只改 `assets/style.css` 顶部的 `:root` 变量即可，深浅色两套都已定义好。

---

## 内容真实性说明

五个项目案例基于一套**自行构建的虚构数据集**（20 个城市回收站报表、银行逾期流水、电商订单、运营周报、异常明细），脚本可复现、数字可核对。所有公司名、人名、手机号、订单号均为伪造，不涉及任何真实企业或个人信息。

在面试中使用时，请如实说明这是自建练习数据——这本身也是加分项：它证明你能自己造数据验证方法论，而不是只会跑别人的表。

---

## License

代码部分以 MIT 许可发布，可自由取用修改。页面中的个人文案与项目叙述请替换为你自己的内容后再使用。
