# Changhui Wu 学术主页

正式地址为 <https://changhuisjtu.github.io/>。本站沿用 [SeanLmax 主页](https://github.com/SeanLmax/seanlmax.github.io) 使用的 AcademicPages / Minimal Mistakes 页眉、作者侧栏和文章布局，按单页学术主页调整。模板的 MIT 许可见 [LICENSE](LICENSE)。

## 日常更新

- 在 `index.md` 修改英文简介、论文及项目经历。更新论文时请同时核对 DOI、作者顺序和共同贡献标记。
- 在 `_config.yml` 的 `author` 下更新邮箱、所属单位和个人链接。`scholar`、`orcid`、`github` 填完整网址即可显示。添加照片时，把本人选定的照片放入 `assets/`，将 `photo` 设为 `/assets/照片文件名`。
- 将公开的一页 CV 覆盖为 `files/changhui-wu-cv.pdf`，保持文件名不变。这个仓库中的文件面向公众，只加入要在主页公开的内容。

## 预览与发布

本地安装 Jekyll 后，可在仓库目录执行 `jekyll serve`，打开 <http://localhost:4000/>。站内静态资源和下载使用 Jekyll 的 `relative_url` 生成站内路径。

在 GitHub 仓库 `changhuisjtu/changhuisjtu.github.io` 的 **Settings → Pages** 使用 **Deploy from a branch → main → / (root)**。提交到 `main` 后，GitHub Pages 会自动重新构建。可在 **Actions** 查看部署进度，并在正式地址验证移动端导航、论文 DOI 和 CV 下载。
