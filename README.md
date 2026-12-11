# 温健锋 AIGC 影视作品集

这是一个可以直接部署到 GitHub Pages 的静态网站。

## 网站与日常维护

- 网站：https://2965311742f-design.github.io/aigc-portfolio/
- 源码仓库：https://github.com/2965311742f-design/aigc-portfolio
- 部署记录：https://github.com/2965311742f-design/aigc-portfolio/actions
- 发布分支：`main`，发布目录：仓库根目录。
- 网站内容由 `content.js` 配置；图片存放在 `assets/images/`，视频存放在 `assets/videos/`。
- `style.css` 控制外观和手机布局，`script.js` 控制详情页、视频和复制功能。

日常更新流程：

1. 修改作品、文案或页面，保留未提交的其他工作。
2. 运行 `node --check content.js` 和 `node --check script.js`，核对素材路径、作品 ID 和文件名大小写。
3. 本地预览，检查桌面、手机布局、详情页、视频和联系方式。更新样式或脚本时，同步更新 `index.html` 中相关资源的版本号。
4. 查看 Git 差异，只提交本次要发布的文件，然后推送到 `origin/main`。
5. 在仓库 Actions 中核对 `pages build and deployment` 是否成功，并确认运行对应本次提交。
6. 访问上面的网站链接，确认实际显示的是新版本；部署成功后仍需核对页面与素材。

也可使用 GitHub Desktop 打开本仓库所在文件夹，在 Changes 中检查并提交修改，再点击 Push origin。应用中使用当前维护账号 `2965311742f-design`，并核对远程地址为上面的新仓库。

代码上传和网站部署是两个步骤。仅在需要将修改上线时推送发布分支；公开仓库中的文档和文件不应包含登录令牌或本机凭据。

推送账号需要对本仓库有写入权限。当前维护账号是 `2965311742f-design`；若出现 `Permission denied` 或 HTTP 403，先核对本机 Git 使用的账号与仓库访问权限。此类错误与 ChatGPT 的操作确认设置不同。

2026 年 12 月起，网站在当前维护账号的仓库中继续发布，保留此前版本历史。旧账号的仓库与旧网址单独保留，日常更新使用上面的新仓库和网址。

## 上传到 GitHub 时需要上传的内容

请上传本文件夹里的全部内容，包括：

- `index.html`
- `content.js`
- `script.js`
- `style.css`
- `assets/`
- `.nojekyll`
- `README.md`

注意：不要只上传外层文件夹，要把这些文件和 `assets` 文件夹放在仓库根目录。

## GitHub Pages 设置

1. 打开 GitHub 仓库。
2. 进入 `Settings`。
3. 左侧找到 `Pages`。
4. `Source` 选择 `Deploy from a branch`。
5. `Branch` 选择 `main`，文件夹选择 `/root`。
6. 点击 `Save`。
7. 等 1 到 3 分钟，GitHub 会生成一个可以公开访问的网址。

网址通常长这样：

```text
https://你的GitHub用户名.github.io/仓库名/
```

## 本网站内容

- 商业落地项目
- 代表作品
- 其他作品
- 联系方式

所有图片和视频都已经放在 `assets/` 文件夹中。
