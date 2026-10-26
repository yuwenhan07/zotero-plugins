# Zotero 插件安装包

[下载两个安装包](https://github.com/yuwenhan07/zotero-plugins/releases/tag/installers-2026-10-26)，展开 Assets：

- Local Chat 0.4.3：`zotero-local-chat-0.4.3.xpi`
- Translate 划词修复版 2.4.8.2：`translate-for-zotero-selection-fix-2.4.8.2.xpi`

## 安装与使用

1. 登录自己的 GitHub 账号下载 XPI。
2. Zotero → 工具 → 插件（附加组件）→ 齿轮 → 从文件安装，分别选择两个 XPI，按提示重启。
3. 打开 PDF，展开右侧 ChatGPT，选择 ChatGPT 网页；更多 → 网页登录，登录自己的账号后刷新侧栏。
4. 点击附上当前 PDF，等待上传完成后提问；划词后可点击带入选区或翻译选区，检查后发送。
5. Translate 的翻译服务与个人 API 配置需要在新电脑自行设置。

网页模式不需要 Codex、Python、Node.js 或 API key。插件上传原 PDF，不运行 OCR；ChatGPT 服务内部解析由服务决定。本机 Codex 模式需要安装并登录 Codex；专用 PDF 图表工具另需 Python、pypdf、Pillow 和 Poppler。

## 说明

- 私人安装包备份，本次没有重新构建；不包含论文、聊天记录或个人账号配置。本地论文与聊天关联不会随安装包迁移。
- Local Chat 曾在原 Mac 的 Zotero 10.0.6 上验证，其他系统及版本尚未验证。
- Local Chat 请手动更新。Translate 保留上游更新声明，上游更新可能覆盖本地修复版。
- Translate 基于 [windingwind/zotero-pdf-translate](https://github.com/windingwind/zotero-pdf-translate)，保留包内原作者信息。
