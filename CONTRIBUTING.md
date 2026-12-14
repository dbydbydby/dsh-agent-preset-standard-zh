# 维护者说明

## 仓库结构

| 文件 | 作用 |
|---|---|
| `cordis.patch.yml` | 预设声明，唯一的实质内容 |
| `lib/index.js` | 空模块（`export {}`），仅作包入口占位 |
| `package.json` | 包清单（含 `engines.dsh` 兼容声明） |
| `.github/workflows/publish.yml` | 手动触发的发布工作流（npm 强制 2FA，实际以本地发布为准） |

`package.json` 的 `files` 只包含 `lib/` 与 `cordis.patch.yml`，README、LICENSE 随包自动发布，其余文件不进包。

## 开发

改完 `cordis.patch.yml` 直接生效，无构建步骤、无依赖。

改插件行时需与目标 DSH 版本的官方 `standard` 预设逐行核对；预设 id 与装载器行 id 保持稳定，否则老用户升级后会变成另一个模式。

官方对照文件在 DSH 安装目录：`node_modules/@deepseek-ai/dsh-web-app/presets/standard.patch.yml`。除 `persona` 外应逐字一致，可用脚本按 `plugins[].id` 结构化比对。

## 适配一个新的 DSH 版本

1. 以新版 `standard.patch.yml` 为基重生成 `cordis.patch.yml`，保留 `config.id: standard-zh`、`name`/`description`、`order: 1.5` 和中文 persona。
2. 同步 `package.json` 的 `version` 与 `engines.dsh`（用新版 DSH 的版本号作下界，如 `^0.3.0-rc.1`）。`engines.dsh` 也是市场展示兼容性的依据。
3. 更新 README 的兼容性表格与「版本历史」。
4. 在市场（awesome-dsh-plugin）里无需为版本发 PR：市场从 npm 读取最新版本，CI 每日刷新；只有描述/分类/图标变化时才改 `data/plugins/dbydbydby__dsh-agent-preset-standard-zh.yml`。

## 发布

npm 账号开启了两步验证，发布需要交互式输入 OTP：

```bash
npm login --registry=https://registry.npmjs.org   # 只在本机登录态失效时需要
npm version minor                                  # 或 patch
git push --follow-tags
npm publish --registry=https://registry.npmjs.org  # 可能提示输入 OTP
```

发布后核对：

```bash
npm view dsh-agent-preset-standard-zh version dist.tarball --registry=https://registry.npmjs.org
npm pack --dry-run    # 本地确认包含 lib/、cordis.patch.yml、README.md、LICENSE
```
