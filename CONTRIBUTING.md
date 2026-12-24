# 贡献指南

感谢你参与 McpTier。本指南适用于 `McpTier/.github` 以及 McpTier 组织内的公共仓库；具体仓库的 [PROJECT.md](PROJECT.md) 或根目录项目说明可能附加更严格要求。

## 开始之前

1. 阅读 [行为准则](CODE_OF_CONDUCT.md)、[安全政策](SECURITY.md) 和目标仓库的 README、PROJECT 说明与受管入口。
2. 先搜索现有 Issue，避免重复提交。一个 Issue 对应一个可独立验收的目标。
3. 选择合适的 [Issue 表单](ISSUE_TEMPLATE/)：Task 用于明确交付，Bug 用于行为偏差，Feature 用于用户能力，Design 用于决策，Spike 用于有投入上限的研究。
4. 在开始实现前确认范围、依赖、允许修改的文件和可验证的验收条件。信息不足时先补充 Issue，不要自行扩大范围。

## Issue 与 PR 工作流

- 中间 PR 在描述中使用 `Refs #<编号>`；只有合并后即完成 Issue 全部约定交付时才使用 `Closes #<编号>`。
- 跨仓引用写完整名称，例如 `Refs McpTier/mcptier-gov#12`。市场上架、部署或跨仓验证尚未完成时，不得使用 `Closes` 提前关单。
- 分支保持短期和单一目的，提交遵循 Conventional Commits，使用真实人类身份签名。AI 代理不得作为作者、提交者、共同贡献者或自动署名对象。
- PR 必须说明变更与影响、验收证据和待验项。测试未运行、环境不具备或结果失败时，明确写出，不得用“应该通过”代替证据。
- 正式变更由所有者在必需检查与独立验收通过后手动 Squash 合并；任何角色不得绕过审批、删除检查或伪造批准。

## 通用验收要求

- 修改范围与 Issue 授权一致，不混入无关重构或生成物。
- 代码、配置、文档和测试相互一致；新增行为具备适用的正向与反向验证。
- 运行目标仓库规定的格式化、类型检查、单元测试、集成测试或构建，并记录实际命令与退出码。
- Markdown 相对链接指向存在的文件；YAML、JSON 和其他结构化配置可解析。
- 不提交 Token、密码、私钥、Cookie、真实用户数据或未经脱敏的日志。
- 临时材料放在 `staging/`，除 `staging/README.md` 外不提交；验收后清理失效材料。

## MCP 服务仓额外要求

MCP 服务仓除通用要求外，还必须满足以下发布门禁：

1. **唯一清单**：根目录包含严格 JSON 格式的 `mcptier.json`，由 `McpTier/mcptier-gov` 的清单校验器核对。`metadata.name` 必须与仓库短名一致，`metadata.version` 必须为 semver，且相对市场索引递增。不得维护第二份并行清单。
2. **npm scope**：可发布包名必须使用 `@mcptier/` scope。`package.json`、lockfile 根包版本、`mcptier.json`、CHANGELOG、Git 标签和 Release 版本必须一致。
3. **锁定依赖**：提交与候选版本匹配的 lockfile；安装和 CI 使用锁定依赖。缺少 lockfile 时禁止合并发布变更。
4. **禁止安装期脚本**：移除 `postinstall`、`preinstall`、`install` 等安装期脚本。验证安装时使用 `--ignore-scripts`，不得以关闭审计或忽略失败代替安全修复。
5. **凭据边界**：所需密钥只在 `mcptier.json` 的 `spec.requiredEnv` 中声明，不在代码、README、测试、日志或清单中写入真实值。发布前扫描疑似凭据。
6. **真实冒烟**：真实启动服务并完成 MCP `initialize` 与 `tools/list` 握手。单元测试、模拟器或静态检查不能替代冒烟；记录命令、退出码、版本、提交 SHA 和脱敏结果。
7. **README 三门禁**：README 必须具备“介绍”“使用说明”“开发进度”三个章节，并随每次发版更新。开发进度必须区分已发布、已部署和待验证事项，不得把目标配置写成已完成事实。
8. **发布证明**：npm 发布使用 OIDC 和 `--provenance`，发布后回读精确版本、dist-tag、完整性与 provenance；缺少任一证据时不得进入市场索引。

## 发布与市场上架顺序

固定顺序为：**Release → 测试/冒烟 → npm OIDC/provenance → 市场索引 PR → 所有者手动合并**。任一步失败都不得进入下一步。

市场索引 PR 必须包含版本、不可变 Manifest URL、Manifest SHA-256、npm 包完整性、Git tag/commit、冒烟结果和回滚方式。`manifestUrl` 只能指向 Release tag 或完整 commit SHA，不得指向 `main`、其他分支或浮动标签。索引生成、校验或 PR 失败时只重试索引自动化，不得重复发布同一 npm 版本。

完整门禁见 [mcptier-gov 发布与上架手册](https://github.com/McpTier/mcptier-gov/blob/main/docs/RELEASE.md)。

## 受管文件与治理规则

不得手工修改 `AGENTS.md`、`CLAUDE.md`、`GEMINI.md` 的受管正文，不得改变其 `mcptier:managed-file` 标记或校验和。`.claude/settings.json` 的 `attribution` 与 `.gitignore` 的 staging 规则同样受管；项目自定义内容写入目标仓库的 PROJECT 说明。

需要修改组织治理基线时，请向 [McpTier/mcptier-gov](https://github.com/McpTier/mcptier-gov) 提交 Issue 和 PR，并同时更新模板、测试与反向测试清单。不得在业务仓建立第二套治理规则。

## 完成定义

一个 Issue 只有在以下事项全部满足后才能关闭：

- 约定代码、文档、配置和测试已经交付。
- 必需检查、真实冒烟和独立验收均有适用证据。
- 发布、部署、市场索引和跨仓验证等约定事项已经完成，或已由所有者明确从交付范围中移除。
- PR 描述、Issue 状态和 README 开发进度一致，没有未说明的待验项。

如果其中任何一项仍待验证，请使用 `Refs` 并保持 Issue 开放。
