# McpTier 组织主页

McpTier 建设开放、可审计、可复用的 Model Context Protocol（MCP）服务生态。组织以统一治理规则、可验证发布产物和真实冒烟测试为边界，帮助使用者安全地发现、安装和集成 MCP 服务。

## 组织定位

- **治理一致**：所有公共仓库遵循 `mcptier-v1` 治理基线，正式变更通过 Issue、PR、签名提交和人工验收推进。
- **发布可追溯**：MCP 服务以 `mcptier.json` 为唯一上架清单，版本与 npm 包、Release 和市场索引保持一致。
- **安全优先**：默认拒绝安装期脚本、未锁定依赖和疑似凭据；真实启动并完成 `initialize` 与 `tools/list` 握手后才可进入市场索引。
- **状态诚实**：文档区分已实现、已发布、已部署和待验证状态，不把规划写成既成事实。

## 核心仓库

| 仓库 | 职责 |
| --- | --- |
| [mcptier-gov](https://github.com/McpTier/mcptier-gov) | 组织治理规范、受管文件模板、可信检查与自动化服务 |
| [mcptier-market](https://github.com/McpTier/mcptier-market) | MCP 服务市场索引、注册元数据与聚合目录 |
| [browser-mcp](https://github.com/McpTier/browser-mcp) | 浏览器自动化与页面交互 MCP 服务 |
| [minimaxcode-mcp](https://github.com/McpTier/minimaxcode-mcp) | MiniMax Code 能力接入的 MCP 服务 |
| [stepcode-mcp](https://github.com/McpTier/stepcode-mcp) | StepCode 能力接入的 MCP 服务 |

组织入口：<https://github.com/McpTier>。

## 使用与贡献

使用者应从具体服务仓库的 README 获取安装、配置和调用说明；不要从市场索引推断尚未验证的部署状态。贡献者先阅读 [贡献指南](../CONTRIBUTING.md)，再选择对应仓库提交 Issue 或 PR。行为规范与安全报告分别见 [行为准则](../CODE_OF_CONDUCT.md) 和 [安全政策](../SECURITY.md)。

## MCP 服务上架指引

1. 在服务仓库根目录维护严格 JSON 格式的 `mcptier.json`，确保 `metadata.name` 与仓库短名一致、`metadata.version` 为递增 semver。
2. 可发布 npm 包统一使用 `@mcptier/` scope，提交 lockfile，并移除 `postinstall` 等安装期脚本。
3. README 必须包含介绍、使用说明和开发进度；开发进度需区分已发布、已部署与待验证事项。
4. 按“Release → 测试/冒烟 → npm OIDC/provenance → 市场索引 PR → 所有者手动合并”的顺序执行。
5. 冒烟测试必须真实启动服务并完成 MCP `initialize` 与 `tools/list` 握手；记录命令、退出码、版本、提交 SHA 和脱敏结果。
6. 在 [mcptier-market](https://github.com/McpTier/mcptier-market) 新增或更新注册条目，使用指向 tag 或完整 commit SHA 的不可变 Manifest URL，并记录 npm 完整性摘要与 Manifest SHA-256。
7. 所有必需检查和独立验收通过后，由所有者手动 Squash 合并；未实际回读 npm 与市场索引前，不得声称已发布或已上架。

完整门禁与失败回滚以 [mcptier-gov 发布与上架手册](https://github.com/McpTier/mcptier-gov/blob/main/docs/RELEASE.md) 为准。当前文档描述组织协议与执行要求，不代表任何远端发布、部署或上架已经完成。
