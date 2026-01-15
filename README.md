# 吴骏熙 - 个人简历静态网站

这是基于你提供的简历 HTML 制作的静态网站（index.html）。页面支持三种语言（简体中文 / 繁体中文 / 英文）、打印、复制联系人信息与邮件链接。

## 本地预览
1. 直接在文件管理器中双击 `index.html` 用浏览器打开（适用于简单预览）。
2. 或在项目目录使用本地静态服务器（推荐）：
   - Python 3:
     ```
     python -m http.server 8000
     ```
     然后打开 http://localhost:8000
   - Node.js (http-server):
     ```
     npx http-server -p 8000
     ```

## 部署到 GitHub Pages
1. 新建一个仓库（或使用已有仓库）。
2. 将 `index.html`（及其他文件）提交到仓库的 `main` 分支（或 `gh-pages`）。
3. 在仓库设置 -> Pages 中选择 branch（例如 `main` / root）并保存。
4. 等待几分钟，页面将通过 GitHub Pages 提供的 URL 访问。

简单命令示例：
```bash
git init
git add index.html
git commit -m "Add resume site"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
# 然后在 GitHub 上开启 Pages
```

## 部署到 Netlify
1. 登录 Netlify，选择 "New site from Git" 并连接你的仓库，或直接将 `index.html` 拖拽到 Netlify Deploy 页面（Drag & Drop）。
2. 部署完成后会得到一个可访问的 URL。

## 部署到 Vercel
1. 使用 Vercel 的 "Import Project"，选择你的 Git 仓库并部署（默认配置即可）。
2. Vercel 会自动生成站点 URL。

## 可定制项（建议）
- 修改联系方式、英文翻译或教育/经历内容。
- 添加头像图片：替换 `.profile-img` 中的占位图标为 `<img src="avatar.jpg" alt="头像">` 并把头像文件放入同目录。
- 增加简历下载（PDF）链接：把 PDF 放在仓库并在页脚添加下载链接。
- 自定义域名：在 GitHub Pages / Netlify / Vercel 中配置自定义域名并添加 DNS 记录。

## 问题或改进
如果你希望我：
- 把站点推送到你指定的 GitHub 仓库（需要仓库地址与权限说明），
- 生成 PDF 简历版本并添加下载按钮，
- 或为页面添加图片资源（头像、展示图）和 Seo 元信息，

告诉我你的偏好，我可以继续帮你处理部署或生成附加文件。