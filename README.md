# QSH 应用支持

官网：[https://qshmac.github.io/Website/](https://qshmac.github.io/Website/)

[隐私政策](https://qshmac.github.io/Website/privacy.html) · [服务条款](https://qshmac.github.io/Website/terms.html)

中英文静态站，无需构建。在此目录运行 `python3 -m http.server 8000 --bind 127.0.0.1` 后，可在 [本机预览](http://127.0.0.1:8000/)。

发布到 GitHub Pages 时，将站点文件和 `.nojekyll` 放在发布目录。支持邮箱由 `site-config.js` 配置。更换邮箱时，请同步更新三页 HTML 的静态邮件链接。
