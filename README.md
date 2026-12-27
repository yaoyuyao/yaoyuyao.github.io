# 姚国才（Guocai Yao）学术主页

一个零依赖、单页、中英双语、响应式的个人学术主页。

**在线访问：** <https://yaoyuyao.github.io/yaoguocai-homepage/>

![Desktop preview](preview.png)

## 直接预览

用浏览器打开 `index.html` 即可，无需安装依赖或构建。

也可以在当前目录启动一个本地静态服务器：

```bash
cd yaoguocai-homepage
python3 -m http.server 8000
# 打开 http://localhost:8000
```

语言支持：

- 默认跟随浏览器语言；中文浏览器自动显示中文，其他默认英文。
- 右上角 `中文 / EN` 按钮可随时切换，并记住选择。
- 也可以用 URL 参数直达：`index.html?lang=zh`、`index.html?lang=en`。

## 文件结构

```
yaoguocai-homepage/
├── index.html              # 页面内容、样式和交互（全部内联）
├── assets/
│   ├── portrait.jpg        # 主页头像（由 speaker_portrait_4x5.jpg 复制）
│   └── favicon.svg         # 站点图标
├── preview.png             # 桌面端预览截图
├── preview-mobile.png      # 移动端预览截图
└── README.md               # 本说明
```

## 页面模块

- **Hero**：姓名、职位、简短定位、Google Scholar / 邮箱 / ORCID、代表性顶会、关键数字。
- **About**：中英文完整简介（第三人称）和 “At a glance” 信息卡。
- **Research**：智能机器人系统、具身数据基础设施、具身模型与评测三个方向。
- **Selected Publications**：两组代表性论文（具身智能与机器人学习 / 机器人系统与医疗机器人）。
- **Datasets & Infrastructure**：RoboCOIN、HumanCOIN、RoboXstudio 三个项目卡片。
- **News & Updates**：2025—2026 年数据集、论文与获奖动态。
- **Honors & Service**：最佳论文、发明展金奖、智源与 EAI-100 荣誉，以及学会、标准、联培导师等学术服务。
- **Contact**：邮箱、单位和所在地。
- **Footer**：版权、更新时间和快捷链接。

## 自定义指南

### 1. 替换头像

把新的竖版头像保存为 `assets/portrait.jpg`（建议 4:5，800×1000 或更高分辨率）。如果主体位置不理想，可以在 `index.html` 中调整：

```css
.portrait-card img {
  object-position: 50% 24%;
}
```

### 2. 修改简介、论文、新闻和数字

所有内容都在 `index.html` 中。直接搜索对应文字即可修改。

需要同步更新的数字出现多次，例如：

- `50+`：论文数（页面注明 published or submitted / 含投稿）
- `20+`：专利数（页面注明 granted or pending / 申请或授权）
- `100M+`：RoboCOIN 下载量（截至 2026 年 12 月）
- `140+`：RoboCOIN 施引论文数（截至 2026 年 12 月）

当前数字来自 2026 年 12 月的公开资料与本人更正，后续更新时请同步修改 Hero 统计条、About 简介、Datasets 数据卡和 News 对应条目。

### 3. 增删论文

在 `index.html` 的 `#publications` 部分，复制/删除一个 `<article class="pub-item">...</article>` 即可。论文标题链接、作者列表、venue badge、角色/获奖 badge 都是独立字段。

### 4. 更换平台或域名链接

当前 `RoboXstudio BAAI Embodied Data Innovation Platform` 的英文译名；如官方有正式英文名，可在 `index.html` 中统一替换。

### 5. 部署

把整个 `yaoguocai-homepage/` 目录上传到任意静态托管即可：

- **GitHub Pages**：见下方单独步骤。
- **Netlify**：直接拖拽整个文件夹上线。
- **Vercel**：导入仓库，框架选择 “Other”，无需构建命令。
- **自定义域名**：部署后在托管平台绑定域名，或按平台说明添加 `CNAME`。

#### GitHub Pages 步骤

**方式 A：网页上传**

1. 在 GitHub 新建 public 仓库，例如 `yaoguocai-homepage`。
   - 若希望网址是 `https://<username>.github.io/`，仓库名必须是 `<username>.github.io`。
   - 项目仓库则使用 `https://<username>.github.io/<repo>/`。
2. 在仓库页面点击 **Add file → Upload files**，将 `yaoguocai-homepage/` 文件夹**里面的内容**上传到仓库根目录。
   - 确保根目录直接有 `index.html`、`assets/`；建议同时上传 `.nojekyll`。
   - 不要只上传外层的 `yaoguocai-homepage` 文件夹，否则 Pages 根路径会找不到 `index.html`。
3. 进入 **Settings → Pages → Build and deployment**：
   - **Source**：`Deploy from a branch`
   - **Branch**：`main`，目录选 `/ (root)`
   - 点击 **Save**
4. 等待 Pages 构建（通常 1—3 分钟），页面地址会显示在 Settings → Pages 顶部。

**方式 B：命令行推送**

```bash
cd /Users/baai1236/Documents/deepseek-harness/paper-workspace/yaoguocai-homepage
git init -b main
git add .
git commit -m "Create academic homepage"
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

推送后仍然需要在仓库 **Settings → Pages** 中启用 Pages，设置同上。

如果有 GitHub CLI，也可以先登录再创建仓库并推送：

```bash
gh auth login
gh repo create <repo> --public --source=. --remote=origin --push
```

然后到网页端 Settings → Pages 开启部署。

**自定义域名**

在 Settings → Pages → Custom domain 填写域名；按 GitHub 提示配置 DNS，等待校验后勾选 **Enforce HTTPS**。使用项目仓库时，确保自定义域名解析配置正确。

## 技术说明

- 单文件 HTML + 内联 CSS / JS；仅 `assets/portrait.jpg`、`assets/favicon.svg` 两个本地资源。
- 无外部字体、图标库、分析脚本或追踪器。
- 响应式布局，含移动端折叠导航、键盘可操作、`prefers-reduced-motion` 适配。
- 包含 `Person` 结构化数据（JSON-LD）、基础 SEO 与社交分享 meta。
- 内容为第三人称，中英文简介保持一致。

## 内容说明

- 页面内容整理自公开资料，并经用户对部分信息进行更正（包括清华大学计算机系博士后、论文/专利数量、RoboXstudio 名称等）。
- 人物照片使用工作区中用户提供的 `speaker_portrait_4x5.jpg`。
- 调研资料另见工作区中的《姚国才_学术简历调研报告》，不随主页部署。
