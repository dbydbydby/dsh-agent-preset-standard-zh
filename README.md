# 标准模式（中文）· dsh-agent-preset-standard-zh

[![npm version](https://img.shields.io/npm/v/dsh-agent-preset-standard-zh.svg)](https://www.npmjs.com/package/dsh-agent-preset-standard-zh)
[![npm downloads](https://img.shields.io/npm/dm/dsh-agent-preset-standard-zh.svg)](https://www.npmjs.com/package/dsh-agent-preset-standard-zh)
[![license](https://img.shields.io/npm/l/dsh-agent-preset-standard-zh.svg)](./LICENSE)
[![DSH](https://img.shields.io/badge/DeepSeek%20Harness-0.4.0--rc.1-blue)](https://github.com/deepseek-ai/deepseek-harness)

给 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 加一个名为 **标准模式（中文）** 的 Agent 预设：工具、子智能体、上下文压缩、计划模式、文档工具等插件行与官方 `standard` 预设**逐项一致**，只把人设与语言规则换成中文推理版本。

- 包名：`dsh-agent-preset-standard-zh`
- 预设 id：`standard-zh`（装载器行 id `preset-standard-zh`，排在官方「标准」之后，两者并存互不影响）
- 包内**没有 npm 依赖**，装完不需要再联网
- 当前版本 `0.3.0`，适配 **DSH 0.4.0-rc.1**，`package.json` 声明 `engines.dsh: ^0.4.0-rc.1`

## 它改了什么

相对官方 `standard`，只有两处不同：

1. `persona` 的 prefix 改为「你是一个由 {{model}} 模型驱动的编程智能体。你的内部推理始终使用简体中文。」
2. `persona` 的 suffix 追加 6 条语言要求：内部推理必须中文、对外回复默认中文、代码/路径/专有名词不翻译、分阶段中文小结、误用英文要即时纠正等。

其余插件行、顺序、启停条件与配置和 DSH 0.4.0-rc.1 官方 `standard` 逐项一致，包括新增的 `progress-updates`、Windows / 非 Windows 的工具自动切换（`pwsh` ↔ `bash`）、`planning` / `compaction` 分组及直接挂载的子智能体工具。

## 升级到 0.3.0

DSH 0.3.0-rc.3 移除了 workflow 和 Ralph 工具及其引擎，0.4.0-rc.1 的官方 `standard` 预设也已改版。0.2.0 的 `engines.dsh` 不接受 0.4.x，清单里也仍保留已退役的插件行，因此升级到 **DSH 0.4.0-rc.1** 时请同步升级到 `0.3.0`：

- 删除 `delegation` 组中的 `workflow-ptc` 与 `tool-workflow`，并移除仅供它们使用的 `workflowEngine` 隔离；三个子智能体工具行按官方布局直接挂载。
- 同步官方新增的 `progress-updates` 行。
- 中文人设和 6 条语言规则保持不变。
- `engines.dsh` 从 `^0.3.0-rc.1` 提升到 `^0.4.0-rc.1`。

升级后在 Plugins 面板把包更新到 `0.3.0`，然后**新建会话**（老会话沿用启动时的预设）。

### 从 0.1.x 升级到 0.2.0（历史记录）

DSH 0.3.0-rc.1 改了插件清单，0.1.x 的预设行在 0.3.x 上会激活失败，0.2.0 已同步：

- `@deepseek-ai/dsh-tool-office` 已从 DSH 移除，对应拆成官方新版的两行 `tool-cordis`（`cordis_inspect`）与 `tool-document`（`document_*` 工具）。
- `tool-fs` 的 `applyPatch: false` 已移除：0.3.0 起 `apply_patch` 默认跟随 `edit`，官方 standard 也是如此。

## 安装

### 方式 A：在 DSH 里让 agent 装

在任意会话里说：

> 用 plugin_manager 的 install_bundle 安装 `dsh-agent-preset-standard-zh`

`install_bundle` 的 target 直接填包名即可；也可以加上 `@0.3.0` 明确指定适配 DSH 0.4 的版本。

### 方式 B：图形界面

左侧 **Plugins（插件）** → **Add plugin（添加插件）** → 输入包名 `dsh-agent-preset-standard-zh`。

装完在 Plugins 面板确认 `dsh-agent-preset-standard-zh` 已启用（默认启用），然后**新建会话**，在模式选择器里选 **标准模式（中文）**。

> 国内网络注意：若安装源指向 `registry.npmmirror.com`，镜像同步新发布的包可能需要几分钟到几小时。急着装时，可在插件管理界面或安装配置中改用 `https://registry.npmjs.org`。

### 方式 C：从本仓库安装（不走 npm）

```bash
git clone https://github.com/dbydbydby/dsh-agent-preset-standard-zh.git
```

然后在 DSH 里用 `plugin_manager` 的 `install_bundle`，把 target 填成本地仓库的绝对路径；没有该工具时，在 **Plugins → Add plugin** 中选择这个本地目录。仓库里就是发布到 npm 的同一份内容。

## 验证装好了

1. **Plugins** 列表里出现 `dsh-agent-preset-standard-zh@0.3.0`，没有兼容性或激活报错。
2. 新建会话，模式选择器里出现 **标准模式（中文）**（位置在「标准」之后）。
3. 提问后回复是中文；展开思考过程，推理也应是中文（模型可能中途切回英文，属正常现象，规则里已要求它自我纠正）。

## 兼容性

| 项目 | 说明 |
|---|---|
| DSH 版本 | 基于 **DSH 0.4.0-rc.1** 的 `standard` 预设编写，插件名与这一版自带的 `@deepseek-ai/dsh-*` 包一一对应；`engines.dsh` 声明 `^0.4.0-rc.1`（0.4.x 可用，0.2.x 与 0.3.x 会被宿主判为不兼容）。 |
| 操作系统 | Windows、macOS、Linux 通用。包内按 `process.platform` 在 `pwsh` 与 `bash` 工具之间切换，无需按平台改配置。 |
| 模型 | 任意。规则是提示词约束，遵守程度取决于模型本身。 |
| 与官方预设 | 只**新增**一行，不覆盖 `standard`。 |

不同 DSH 大版本请使用对应的插件版本：

| DSH 版本 | 插件版本 |
|---|---|
| 0.4.x（0.4.0-rc.1 起） | `0.3.0` |
| 0.3.x（0.3.0-rc.1 起） | `0.2.0` |
| 0.2.2-rc.5 | `0.1.1` |

版本差距较大时，官方可能改名或移除个别 `@deepseek-ai/dsh-*` 包，导致预设激活失败；遇到就在插件详情里看诊断，按你的 DSH 版本换用对应的插件版本。

## 卸载

**Plugins** → 找到该包 → **Remove**。

## 排查

| 现象 | 处理 |
|---|---|
| 模式选择器里没有「标准模式（中文）」 | 包未启用，或宿主没重启。到 Plugins 面板确认启用；无 HMR 时需要重启 runtime，再新建会话。 |
| 包在列表里但标记未运行 / 有诊断 | DSH 版本与插件版本不匹配，或某个 `@deepseek-ai/dsh-*` 包在当前 DSH 中不存在或已改名。DSH 0.4.x 请确认装的是 `0.3.0`。 |
| 诊断里出现 `workflow-ptc`、`tool-workflow` 或 `workflowEngine` | 安装的是面向 DSH 0.3.x 的旧版 `0.2.0`；DSH 0.4.x 请升级到 `0.3.0` 并新建会话。 |
| 诊断里出现 `dsh-tool-office` 缺失 | 安装的是面向 DSH 0.2.x 的 `0.1.x`；DSH 0.3.x 请装 `0.2.0`，DSH 0.4.x 请装 `0.3.0`。 |
| 装了但对话仍是英文推理 | 老会话沿用启动时的插件版本，请**新建会话**再试；提示词只能约束模型，不能保证每次都完全遵守。 |

## 成本参考

作者实测（同一批题、每组 10 次，DSH 0.2.2-rc.5；6 条语言规则未变，仅插件清单随 DSH 版本同步）：

- 系统提示词 **+128 token**，且只影响首轮（之后走缓存）；
- 输出 token 约 **+24%**；
- 墙钟耗时无可见差异。

也就是说，中文推理主要贵在输出 token。

## 版本历史

| 版本 | 日期 | 说明 |
|---|---|---|
| 0.3.0 | 2026-12-27 | 适配 DSH 0.4.0-rc.1：删除已退役的 `workflow-ptc` / `tool-workflow` 行及 `workflowEngine` 隔离，同步 `progress-updates` 与官方子智能体工具布局，升级 `engines.dsh` 至 `^0.4.0-rc.1`。 |
| 0.2.0 | 2026-12-14 | 适配 DSH 0.3.0-rc.1：`tool-office` → `tool-cordis` + `tool-document`，移除 `applyPatch` 覆盖，声明 `engines.dsh`。 |
| 0.1.1 | 2026-11-28 | 文档调整：README 精简为使用者视角，仓库结构与发布流程移入 `CONTRIBUTING.md`（预设内容未变）。 |
| 0.1.0 | 2026-11-26 | 首次发布，面向 DSH 0.2.2-rc.5。 |

## 反馈

- 问题与建议：[Issues](https://github.com/dbydbydby/dsh-agent-preset-standard-zh/issues)
- 上游项目：[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)
- 想改这份预设、自己发版本：见 [CONTRIBUTING.md](./CONTRIBUTING.md)

## License

[MIT](./LICENSE) © 2026 dbydbydby
