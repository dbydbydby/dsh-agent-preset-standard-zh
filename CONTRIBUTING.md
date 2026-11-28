# 维护者说明

## 仓库结构

| 文件 | 作用 |
|---|---|
| `cordis.patch.yml` | 预设声明，唯一的实质内容 |
| `lib/index.js` | 空模块（`export {}`），仅作包入口占位 |
| `package.json` | 包清单 |
| `.github/workflows/publish.yml` | 手动触发的发布工作流 |

`package.json` 的 `files` 只包含 `lib/` 与 `cordis.patch.yml`，README、LICENSE 随包自动发布，其余文件不进包。

## 开发

改完 `cordis.patch.yml` 直接生效，无构建步骤、无依赖。

改插件行时需与目标 DSH 版本的官方 `standard` 预设逐行核对；预设 id 与装载器行 id 保持稳定，否则老用户升级后会变成另一个模式。

## 发布

```bash
npm version patch
git push --follow-tags
npm publish --registry=https://registry.npmjs.org
```