# artifact-skill-set

[English](README.md)

Artifact 产品线面向 Claude Code、CodeBuddy/WorkBuddy、OpenAI Codex、Kimi Code 与 Qoder 的统一技能族插件市场。

**市场版本：** `20261204135128`

**作者：** 广州市风荷科技有限公司

本仓库只存放多平台市场索引清单；各技能族插件的实现代码、版本号与发布标签均在其各自源仓库中独立维护。

## 添加市场

在所用宿主环境中执行对应命令，即可接入本市场：

| 平台 | 命令 |
| --- | --- |
| Claude Code | `/plugin marketplace add ifoohoo/artifact-skill-set` |
| CodeBuddy / WorkBuddy | `/plugin marketplace add ifoohoo/artifact-skill-set` |
| OpenAI Codex | `codex plugin marketplace add ifoohoo/artifact-skill-set` |
| Kimi Code | `/plugins marketplace https://raw.githubusercontent.com/ifoohoo/artifact-skill-set/main/kimi-marketplace.json` |
| Qoder | `qodercli plugin marketplace add ifoohoo/artifact-skill-set --scope user` |

## 使用 HTTPS，不走 SSH

Claude Code 默认通过 SSH 解析 GitHub 的 `owner/repo` 简写，本市场中使用 `source: "github"` 的插件条目也遵循这一规则。如果本机未配置 GitHub 账号、SSH 密钥或 SSH Agent，请在启动 Claude Code **之前**设置以下环境变量，强制改走 HTTPS 拉取：

- **macOS / Linux：** `export CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1`
- **Windows PowerShell：** `$env:CLAUDE_CODE_PLUGIN_PREFER_HTTPS='1'`

也可以直接使用完整 HTTPS 地址添加市场：

```
/plugin marketplace add https://github.com/ifoohoo/artifact-skill-set.git
```

设置该环境变量后，后续通过 `owner/repo` 简写安装具体插件时也会走 HTTPS；拉取公开仓库无需登录 GitHub。

> 如果设置后 Git 仍然把 HTTPS 地址改写成 SSH，请检查本机 Git 配置中的 `url.*.insteadOf` 规则。

## 国内用户下载加速方式

没有科学上网的手段，又需要拉取本站技能时，可参考下面的配置，让 Git 通过第三方下载代理访问本站在 GitHub 上公开发布的仓库。下面以 `ghfast.top` 为例：

```bash
git config --global \
  url."https://ghfast.top/https://github.com/ifoohoo/".insteadOf \
  "https://github.com/ifoohoo/"
```

配置完成后，照常执行上方的添加市场与安装命令即可。Git 只会在本机改写实际下载地址，市场清单和插件清单里记录的权威 GitHub 仓库坐标不会改变。

> **安全与核验说明：** 本站技能最终以 GitHub 上由 `ifoohoo` 维护的仓库为准。`ghfast.top` 是第三方下载代理，并非本站维护的官方镜像，也不参与版本发布。该方式仅限公开仓库的只读拉取；不要通过代理访问私有仓库，也不要向代理发送 GitHub Token、密码等敏感凭证。若第三方代理中断服务或缓存滞后，市场仍按插件的 Git Tag 和完整 Commit SHA 核对版本，取不到对应提交时请停止安装。

查看本机当前生效的 URL 改写配置：

```bash
git config --global --get-regexp '^url\..*\.insteadof$'
```

网络恢复直连或不再需要代理时，可执行以下命令删除这项配置：

```bash
git config --global --unset-all \
  url."https://ghfast.top/https://github.com/ifoohoo/".insteadOf
```

## 已收录插件

| 插件 | 版本 | 源仓库 | Claude Code | CodeBuddy | Codex | Kimi Code |
| --- | --- | --- | --- | --- | --- | --- |
| artifact-chain-assistant | 1.3.0 | `ifoohoo/artifact-chain-assistant` · [在线文档](https://ifoohoo.github.io/artifact-chain-assistant-site/) | ✓ | ✓ | ✓ | ✓ |
| artifact-user-story | 0.2.0 | `ifoohoo/artifact-user-story` | ✓ | — | ✓ | — |
| cost-modeler | 0.1.7 | `ifoohoo/cost-modeler` | ✓ | — | ✓ | — |
| e2e-test | 0.2.5 | `ifoohoo/e2e-test` | ✓ | ✓ | ✓ | — |
| flow-architect | 0.6.4 | `ifoohoo/flow-architect` | ✓ | — | ✓ | — |

表中“✓”表示该插件已写入对应平台的市场清单，“—”表示未向该平台分发。是否分发只看事实源中的 `platforms` 显式开关；即使 CodeBuddy/WorkBuddy 支持回退读取 `.claude-plugin/plugin.json`，也不会在开关关闭时自动开启分发。

添加市场后，请使用所用宿主的插件管理器安装所需插件，例如在 Claude Code 中执行 `/plugin install <name>@artifact-skill-set`。

在 Qoder 中可复用 Claude 市场清单安装技能插件（`qodercli plugin install <name>@artifact-skill-set --scope user --json`）；Qoder 仅加载 `skills/` 技能目录，不承诺兼容 Claude 专属 commands 或 hooks；当前在 `supportedHosts` 声明支持 `qoder` 的插件有 `artifact-chain-assistant`。

## Google Antigravity 直装指引

Google Antigravity 通过官方中心目录管理插件，第三方技能族插件可直接将对应发布标签克隆至 `~/.gemini/config/plugins/<插件名>` 由宿主自动识别加载：

- `artifact-chain-assistant`（`1.3.0`）：`git clone --branch artifact-chain-assistant-v1.3.0 https://github.com/ifoohoo/artifact-chain-assistant.git ~/.gemini/config/plugins/artifact-chain-assistant`
- `artifact-user-story`（`0.2.0`）：`git clone --branch v0.2.0 https://github.com/ifoohoo/artifact-user-story.git ~/.gemini/config/plugins/artifact-user-story`
- `cost-modeler`（`0.1.7`）：`git clone --branch cost-modeler-v0.1.7 https://github.com/ifoohoo/cost-modeler.git ~/.gemini/config/plugins/cost-modeler`
- `e2e-test`（`0.2.5`）：`git clone --branch v0.2.5 https://github.com/ifoohoo/e2e-test.git ~/.gemini/config/plugins/e2e-test`
- `flow-architect`（`0.6.4`）：`git clone --branch v0.6.4 https://github.com/ifoohoo/flow-architect.git ~/.gemini/config/plugins/flow-architect`

## 基础组件

下列已发布的 npm 包属于 Artifact 产品线的基础组件，不是 IDE 市场插件，因此不会进入任何平台的插件清单。目标项目有需要时请直接按 npm 包安装。表中的“相关插件”仅说明工作流上的协同关系，不代表该插件封装了表中所列的 npm 版本；各插件独立声明自身兼容的依赖版本。

| 基础组件 | 已发布版本 | npm 包 | Git 标签 | 提交 SHA | 相关插件 | 定位 |
| --- | --- | --- | --- | --- | --- | --- |
| `agent-method-registry` | `0.3.3` | [agent-method-registry@0.3.3](https://www.npmjs.com/package/agent-method-registry/v/0.3.3) | [`agent-method-registry-v0.3.3`](https://github.com/ifoohoo/agent-method-registry/tree/agent-method-registry-v0.3.3) | [`9dc65db00a53a67099bc9cccb99534925f45228c`](https://github.com/ifoohoo/agent-method-registry/commit/9dc65db00a53a67099bc9cccb99534925f45228c) | `artifact-chain-assistant` | 提供确定性方法目录解析、提供方核验、项目覆盖绑定与环境诊断的程序库及命令行工具。 单独接入方法注册表时请直接安装此 npm 包；artifact-chain-assistant 虽支持基于注册表的方法路由，但其依赖版本由插件自身独立管理。 |
| `artifact-graph` | `1.3.0` | [artifact-graph@1.3.0](https://www.npmjs.com/package/artifact-graph/v/1.3.0) | [`artifact-graph-v1.3.0`](https://github.com/ifoohoo/artifact-graph/tree/artifact-graph-v1.3.0) | [`786da73eb42e9e38053a2b057c279fec98fa5095`](https://github.com/ifoohoo/artifact-graph/commit/786da73eb42e9e38053a2b057c279fec98fa5095) | `artifact-chain-assistant` | Git 原生的制品图运行时与命令行工具，负责制品扫描、关系查询、完整性校验与追溯版本锁管理。 请在目标项目中直接安装此 npm 包；artifact-chain-assistant 负责配套工作流引导，并独立声明自身兼容的运行时版本。 |

## 关于这个市场

- 当前收录：`artifact-chain-assistant`、`artifact-user-story`、`cost-modeler`、`e2e-test`、`flow-architect`。各平台的具体开放范围以上表为准。
- 每个插件的版本权威归属自身仓库的清单与不可变 Git Tag，本市场仅引用已完成核验的发布坐标。
- 采用 MIT 许可证发布，详见 [LICENSE](LICENSE)。
