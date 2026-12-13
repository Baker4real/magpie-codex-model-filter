# Codex 模型过滤

本目录是 Magpie 设置面板插件：通过官方 Codex 供应商模型设置控制桌面模型选择器，不直接编辑模型目录或 Codex 配置。

## 运行与验证

- 使用方式、安装、恢复与安全边界见 `README.md`。
- 完整验证：`npm run check`。改了插件代码后用 `npm run reload` 让运行中的 Magpie 换上新代码，`npm run status` 看 Magpie 版本、服务健康和本插件日志；看界面用 `npm run preview`（假数据，在浏览器面板里打开），不在真实设置面板里点。
- `test/invoke-sandbox.ps1 -SandboxRoot <隔离目录>` 只用于含 `.codex` 子目录的隔离 HOME。
- 收尾检查只读回读，不在真实 Magpie 里点「应用」；普通代码与文档改动不需要重新应用真实模型设置。
- Codex 和 Claude 常同时改本目录：收尾汇报前跑 `git status --short`，把不是本会话改的文件点名列出，提交只带自己的文件。

## Magpie 上游

插件 API 以已安装版本的仓库原文为准。用 `npm run status` 返回的 `magpie` 版本取原文。

```powershell
gh api -H 'Accept: application/vnd.github.raw' "repos/yetone/magpie/contents/<路径>?ref=v<版本>"
```

用 `rg -n` 定位，只读相关段落。查 manifest 与 CLI 读 `docs/reference.md`，查宿主与面板读 `docs/subsystems/plugin-runtime.md`、`docs/subsystems/gui-shell.md`，查 frame 和 CSP 读 `internal/gui/pluginpage.go`，查 `plugin options` 和宿主重启读 `internal/cli/plugins_cli.go`。

## 技术栈与目录

- 零 npm 依赖；Bun 插件服务、Node 测试、PowerShell 验证脚本。
- `panel/` 是 Magpie 设置入口，`lib/` 是本地页面、CLI、计划、目录验收、状态与预览，`test/` 是隔离测试。
- 状态输出只保留白名单字段，避免传播 Magpie 返回的账号等无关信息。
