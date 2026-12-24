# McpTier 组织协议层

本仓库定义 [McpTier](https://github.com/McpTier) 组织的公共协作协议、默认文档入口和受管文件边界，供组织内仓库一致接入与外部贡献者使用。

## 仓库导航

- [组织主页](profile/README.md)：组织定位、核心仓库与 MCP 上架指引。
- [项目指南](PROJECT.md)：协议层职责、文件清单、受管边界与规则变更路径。
- [贡献指南](CONTRIBUTING.md)：Issue、PR、验证、发布和 MCP 服务仓额外要求。
- [行为准则](CODE_OF_CONDUCT.md)：社区行为标准与举报处理。
- [安全政策](SECURITY.md)：漏洞、凭据泄露、恶意行为和越权报告。
- [支持说明](SUPPORT.md)：问题分类、求助入口与升级路径。
- [Issue 表单](ISSUE_TEMPLATE/)：Task、Bug、Feature、Design、Spike 五类模板。
- [PR 模板](PULL_REQUEST_TEMPLATE.md)：变更影响、验收证据与待验项说明。

## 核心仓库

| 仓库 | 说明 |
| --- | --- |
| [mcptier-gov](https://github.com/McpTier/mcptier-gov) | 治理规范、受管模板、可信检查和自动化服务 |
| [mcptier-market](https://github.com/McpTier/mcptier-market) | MCP 市场索引和注册元数据 |
| [browser-mcp](https://github.com/McpTier/browser-mcp) | 浏览器自动化 MCP 服务的协议与发布基线（当前为不联网占位实现） |
| [minimaxcode-mcp](https://github.com/McpTier/minimaxcode-mcp) | MiniMax Code 能力接入 |
| [stepcode-mcp](https://github.com/McpTier/stepcode-mcp) | StepCode 能力接入 |

## 治理基线

- 每个 PR 关联一个主 Issue；中间交付使用 `Refs`，完成全部约定交付后才使用 `Closes`。
- 正式提交使用真实身份签名，遵循 Conventional Commits，并由所有者在检查通过后手动 Squash 合并。
- 受管 Markdown 带有 `mcptier:managed-file` 与 `version="mcptier-v1"` 标记；治理规则变更提交到 `McpTier/mcptier-gov`，不得直接改写受管文件。
- MCP 服务发布遵循 Release、测试与真实冒烟、npm provenance、市场索引 PR、所有者手动合并的固定顺序。
- 文档必须区分本地修改、已发布、已部署和待验证状态；未实际查询远端不得声称已经上线。

## 当前状态

本仓库已建立组织协议层文档、Issue/PR 模板和受管文件说明。远端规则同步、仓库设置、发布、部署与市场上架均须在所有者在对应环境完成验收后另行记录；本文件不预设这些远端结果。
