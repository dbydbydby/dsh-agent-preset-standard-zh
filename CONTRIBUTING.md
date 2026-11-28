# 维护者说明

这份文档是给仓库维护者看的，普通使用者请回到 [README](./README.md)。

## 仓库结构

| 文件 | 作用 |
|---|---|
| `cordis.patch.yml` | 预设声明，唯一的实质内容 |
| `lib/index.js` | 空模块（`export {}`），仅作包入口占位 |
| `package.json` | 清单：声明 `dsh.bundle.patch` 与 `listedByDefault`，以及 npm 上的仓库/主页/Issue 链接 |
| `.github/workflows/publish.yml` | 打 `v*` 标签时自动发布到 npm（需配置 `NPM_TOKEN` secret） |
| `CONTRIBUTING.md` | 本文档，不会进入 npm 包 |
| `README.md` / `LICENSE` | 随包发布（npm 自动包含） |

`package.json` 的 `files` 字段只白名单了 `lib/` 与 `cordis.patch.yml`，所以 README、LICENSE 会自动随包发布，而 CI 配置、`.gitignore` 等不会进入 npm 包。

## 开发

本仓库没有构建步骤，也没有依赖，改完 `cordis.patch.yml` 直接生效。

改预设时注意：

- 修改 `persona` 的 prefix / suffix 属于「换人设」，不改变插件行；
- 增删插件行必须与目标 DSH 版本的官方 `standard` 预设逐行核对，否则容易出现某个 `@deepseek-ai/dsh-*` 包不存在导致整行激活失败；
- 预设 id（`standard-zh`）与装载器行 id（`preset-standard-zh`）改了就相当于出一个新预设，老用户装的新版本会变成另一个模式。

## 发布

npm 对 `npm publish` 强制要求两步验证，GitHub Actions 里没有人能提供验证码，所以 `.github/workflows/publish.yml` 现在只能手动触发、且大概率以 `EOTP` 失败，仅作为将来可用的骨架保留。

实际发布走本地：

```bash
npm version patch        # 或 minor / major，会同步改 package.json 并打 v* 标签
git push --follow-tags
npm publish --registry=https://registry.npmjs.org
```

两点注意：

- **必须带 `--registry=https://registry.npmjs.org`**。本机默认源是 `registry.npmmirror.com`，镜像站只读，发布时会返回 404（看起来像权限问题，其实是发错地方了）。
- `npm publish` 遇到 2FA 时会打印一行 `Authenticate your account at: https://www.npmjs.com/auth/cli/...`，浏览器打开点确认即可，不需要手输 6 位码。

发布前建议本地先 `npm pack --dry-run` 确认包内文件列表，应该是 5 个文件（`package.json`、`cordis.patch.yml`、`lib/index.js`、`README.md`、`LICENSE`）。