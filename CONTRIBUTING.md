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

改完 `cordis.patch.yml` 直接生效，无构建步骤、无运行时依赖。

改插件行时需与目标 DSH 版本的官方 `standard` 预设逐项核对；预设 id 与装载器行 id 保持稳定，否则老用户升级后会变成另一个模式。

官方对照文件在 DSH 安装目录：`node_modules/@deepseek-ai/dsh-web-app/presets/standard.patch.yml`。除 `persona` 的 `config` 外应完全一致，可用 YAML 解析器按 `plugins[].id` 结构化比对（解析 `!!js` 时保留表达式原文，不要按字符串求值来比较）。

## 适配一个新的 DSH 版本

1. 以新版 `standard.patch.yml` 为基重生成 `cordis.patch.yml`，保留 `config.id: standard-zh`、`name`/`description`、`order: 1.5` 和中文 persona。重点检查官方是否新增、删除、改名或移动了插件行。
2. 同步 `package.json` 的 `version` 与 `engines.dsh`（用新版 DSH 的版本号作下界，如 `^0.4.0-rc.1`）。`engines.dsh` 也是市场展示兼容性的依据。
3. 更新 README 的兼容性表格、升级说明与「版本历史」，以及本文件的对照版本示例。
4. 阅读新版本 `docs/upgrade-guide/` 中与预设插件行、`@deepseek-ai/dsh-agent-preset` 或所引用包相关的条目，并在提交说明中记录所用版本与迁移内容。
5. 本地验证：
   - 用 `plugin_manager` 的 `install_bundle` 安装本地包目录，确认 `application` 为 `applied` 且无兼容性或激活诊断；
   - 新建会话，确认模式选择器出现「标准模式（中文）」，并能实际使用该预设；
   - 执行 `npm pack --dry-run`，确认包内只含 `lib/index.js`、`cordis.patch.yml`、`README.md`、`LICENSE`、`package.json` 等预期文件；
   - 核对 `git diff`，确保 `persona` 之外没有语义差异。
6. 在市场（awesome-dsh-plugin）里无需为版本发 PR：市场从 npm 读取最新版本，CI 每日刷新；只有描述/分类/图标变化时才改 `data/plugins/dbydbydby__dsh-agent-preset-standard-zh.yml`。

## 发布

npm 账号开启了两步验证，发布需要交互式输入 OTP：

```bash
npm login --registry=https://registry.npmjs.org   # 只在本机登录态失效时需要
npm pack --dry-run                                # 核对发布内容
git push origin main --follow-tags
npm publish --registry=https://registry.npmjs.org  # 可能提示输入 OTP
```

版本提交使用 `feat: 适配 DSH <版本>（v<版本>）` 风格，并创建带说明的附注标签 `v<版本>`；推送前确认工作区干净、提交与标签指向同一版本。

发布后核对：

```bash
npm view dsh-agent-preset-standard-zh version dist-tags engines --registry=https://registry.npmjs.org
npm view dsh-agent-preset-standard-zh@<版本> dist.tarball --registry=https://registry.npmjs.org
npm pack dsh-agent-preset-standard-zh@<版本> --pack-destination <临时目录>  # 可选：下载并核对在线 tarball
```

确认 npm 的 `latest` 指向新版本、`engines.dsh` 与 GitHub 标签一致，并在安装新版本后新建会话做一次实际可用性检查。
