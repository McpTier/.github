# 项目指南（McpTier/.github）

本文件由本仓自由维护，不受 `McpTier/mcptier-gov` 自动覆盖。组织级治理基线与只读边界见 [AGENTS.md](AGENTS.md)；修改受管治理基线时，必须提交到 `McpTier/mcptier-gov`，不得直接改写本仓受管文件。

## 组织协议层职责

`McpTier/.github` 是组织的公共协议层，负责让新仓在一致、可审计的边界下接入 McpTier：

- 提供组织默认的 Issue、PR、贡献、安全、支持和行为规范入口。
- 维护组织定位、核心仓库导航与 MCP 服务上架指引。
- 说明受管文件的来源、可修改范围和规则变更路径，避免各仓自行分叉治理基线。
- 规定临时材料、验收证据和发布状态的表达方式，确保文档不把待验证事项写成已完成事实。
- 为 `McpTier/mcptier-gov` 的自动同步与巡检提供稳定、可校验的落地文件。

本仓不承载具体 MCP 服务的业务实现，也不替代市场索引、npm 发布记录或远端部署证据。

## 文件清单

| 路径 | 用途 | 维护方式 |
| --- | --- | --- |
| [README.md](README.md) | 组织协议层总览与仓库导航 | 本仓自由维护 |
| [PROJECT.md](PROJECT.md) | 项目职责、文件边界和本地工作约定 | 本仓自由维护，渲染永不覆盖 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Issue/PR 工作流、验证要求与 MCP 仓额外门禁 | 本仓自由维护 |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | 社区行为规范、举报与执行方式 | 本仓自由维护 |
| [SECURITY.md](SECURITY.md) | 安全报告、凭据泄露、恶意行为与越权处置 | 本仓自由维护 |
| [SUPPORT.md](SUPPORT.md) | 用户支持、问题分类与升级路径 | 本仓自由维护 |
| [profile/README.md](profile/README.md) | 组织主页、核心仓库链接与上架指引 | 本仓自由维护 |
| [staging/README.md](staging/README.md) | 临时材料使用约定 | 本仓自由维护；唯一允许提交的 staging 文件 |
| [.github/PULL_REQUEST_TEMPLATE.md](PULL_REQUEST_TEMPLATE.md) | PR 交付说明与验收证据模板 | 本仓自由维护 |
| [.github/ISSUE_TEMPLATE/](ISSUE_TEMPLATE/) | Task、Bug、Feature、Design、Spike 五类原生表单 | 本仓自由维护 |
| [AGENTS.md](AGENTS.md) | AI 协作与离线治理入口 | 受管只读 |
| [CLAUDE.md](CLAUDE.md) | Claude Code 入口 | 受管只读 |
| [GEMINI.md](GEMINI.md) | Gemini CLI 入口 | 受管只读 |
| [.claude/settings.json](.claude/settings.json) | Claude 署名策略 | 仅 `attribution` 字段受管 |
| [.gitignore](.gitignore) | 忽略临时目录、本地环境与构建产物 | `staging` 规则受管，其余可按需追加 |

## 受管文件边界

当前治理基线为 `mcptier-v1`，渲染器管理 6 个路径：`AGENTS.md`、`PROJECT.md`、`CLAUDE.md`、`GEMINI.md`、`.claude/settings.json` 和 `.gitignore`。不同路径的合并策略不同：

- `AGENTS.md`、`CLAUDE.md`、`GEMINI.md` 是整文件受管 Markdown。首行包含 `mcptier:managed-file`、`id`、`version="mcptier-v1"` 与校验和；禁止手工修改、追加或覆盖。
- `PROJECT.md` 只在缺失时由渲染器创建初始模板；一旦存在，渲染器始终保持不变。本仓项目说明统一写入此文件。
- `.claude/settings.json` 仅合并 `attribution` 字段，其他合法配置可按需维护；不得通过该文件绕过署名限制。
- `.gitignore` 仅保证 `/staging/*` 与 `!/staging/README.md` 的忽略边界，可追加 `node_modules/`、`.env`、`.env.*`、`!.env.example`、`*.log`、`coverage/`、`.DS_Store` 等本地忽略项。

不得为了通过检查而删除受管标记、修改校验和、改写成其他版本或把治理规则复制到未受管文件。发现受管文件冲突时，应停止手工覆盖，核对治理源后通过规则变更流程解决。

## 规则变更提交到 McpTier/mcptier-gov

以下内容属于组织治理基线，必须提交到 [McpTier/mcptier-gov](https://github.com/McpTier/mcptier-gov)：

- `AGENTS.md`、`CLAUDE.md`、`GEMINI.md` 的受管正文、标记格式、版本或校验和算法。
- `.claude/settings.json` 中 `attribution` 的受管默认值。
- `.gitignore` 中 `staging` 忽略与例外规则。
- 受管路径集合、合并策略、`mcptier-v1` 协议语义以及自动同步行为。

本仓只能通过 PR 维护协议层说明、Issue/PR 模板和项目扩展；不得把本仓改造为第二套治理源。跨仓变更先更新 `mcptier-gov` 的模板、测试和反向测试清单，再运行受管文件渲染并提交接入或升级 PR。未完成远端审批、合并和同步验收前，只能标记为待验证。

## 本地渲染与检查

在包含各仓本地目录的工作区根目录执行 merge-aware 渲染：

```sh
node mcptier-gov.git/scripts/render-managed.mjs mcptier-github.git .github
```

第一个参数是本地目录 `mcptier-github.git`，第二个参数是 GitHub 仓短名 `.github`。

渲染器会保留 `PROJECT.md`，合并 `.gitignore` 的 staging 规则与 `.claude/settings.json` 的署名配置；受管 Markdown 必须通过标记和校验和验证。修改治理源后，应连续执行两次渲染并确认第二次全部输出“保持不变”。

本仓没有独立的构建产物。文档与模板变更至少检查：YAML/JSON 可解析、相对链接目标存在、受管文件未被手工改写、全仓不含禁用残留名称。涉及远端发布、部署或市场索引时，还必须保留对应环境的真实验收证据。
