# 李政航 · 个人主页

个人博客 / 作品集网站，展示个人经历、项目作品与开源仓库。

## 在线预览

部署后访问：`https://jiangshang-dev.github.io/bloggithub/`

## 本地预览

直接用浏览器打开 `index.html`，或使用本地服务器：

```bash
# Python
python3 -m http.server 8080

# Node.js
npx serve .
```

然后访问 http://localhost:8080

## 部署到 GitHub Pages

### 方式一：项目站点（推荐）

1. 在 GitHub 创建仓库 `bloggithub`（或任意名称）
2. 将本目录所有文件推送到仓库
3. 进入仓库 **Settings → Pages**
4. Source 选择 **Deploy from a branch**
5. Branch 选择 `main`，文件夹选择 `/ (root)`
6. 保存后等待几分钟，访问 `https://<你的用户名>.github.io/bloggithub/`

### 方式二：用户站点

如果希望访问地址为 `https://jiangshang-dev.github.io/`：

1. 创建仓库名为 `jiangshang-dev.github.io`
2. 将文件推送到该仓库
3. 在 Settings → Pages 中启用，无需额外配置
4. 访问 `https://jiangshang-dev.github.io/`

## 目录结构

```
bloggithub/
├── index.html          # 主页面
├── css/
│   └── style.css       # 样式
├── js/
│   └── main.js         # 交互脚本
├── assets/
│   └── wechat-qr.png   # 微信二维码（合作联系用）
└── README.md           # 说明文档
```

## 自定义

- 修改 `index.html` 中的个人信息、项目、经历等内容
- 调整 `css/style.css` 中的 `:root` 变量可更换主题色
- 头像可放在 `assets/` 目录并在 HTML 中引用
- 微信号或二维码要换时，直接替换 `assets/wechat-qr.png` 即可，页面无需改动

## 技术栈

纯静态站点：HTML5 + CSS3 + JavaScript，无需构建工具，直接部署。
