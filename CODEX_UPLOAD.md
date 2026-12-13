# 给 Codex 的上传任务

将本目录作为全新 V28 公开模板上传到我明确指定的 GitHub 仓库。

1. 先检查 `git status`、当前目录和远程仓库。若该仓库存在旧私人版本的提交历史，暂停并提示我改用新仓库；不要执行历史重写、强制推送或删除其他项目。
2. 仅提交本包根目录的 `index.html`、`README.md`、`THIRD_PARTY_NOTICES.md`、`CODEX_UPLOAD.md` 和 `.gitignore`；不要复制本机旧 HTML、原图、截图、ZIP 或隐藏凭据。
3. 检查 `index.html` 不包含 `data:image/jpeg;base64,`、私人姓名、私人祝福、密码和联系方式。检查 `demoPhotos` 为 20 个公开来源。
4. 提取主脚本，运行 `node --check`，检查内嵌 3D JSON 模块；使用本地 HTTP 服务进行网页测试，必要时报告外部资源不可用。
5. 仅在我明确指定目标仓库并完成必要授权后提交并推送到 main，启用 GitHub Pages（main / 根目录），输出访问链接与测试结果。
6. 若需要决定项目新增代码许可证，暂停询问仓库所有者，不要擅自覆盖第三方许可声明。
