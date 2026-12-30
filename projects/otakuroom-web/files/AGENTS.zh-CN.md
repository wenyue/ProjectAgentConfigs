# OtakuRoom Web Agent 入口

## AI 维护项目

此项目由 AI 维护。在作出第一项任务决策前，加载并应用 `smartkit:rule-ai-maintained-project`。

## 项目规则

通用优先级遵循 SmartKit 插件规则。项目规则的具体要求保存在下列文件中。

### 必读规则

开始任务前，确保已获得下列每条规则的完整适用内容。上下文中的内容仍有效时可以复用。补读缺失的内容，包括上下文压缩后丢失的部分。有证据表明内容已变化时，重新读取受影响的部分。

- `.agents/rules/constraints.md`
- `.agents/rules/web-constraints.md`

## Web 技能

针对每项受影响的行为使用原生技能发现机制，审查时也适用。若未发现匹配项，在作出相应决定前直接读取对应的英文入口。缺少必需指引时，报告缺口并暂停依赖该指引的决定。中文镜像仅供查阅。

- [界面](.agents/skills/rule-web-ui/SKILL.zh-CN.md)涵盖 Vue、TypeScript 视图、导航、文案和浏览器状态。
- [资源](.agents/skills/rule-web-resources/SKILL.zh-CN.md)涵盖资源获取、签名目录、协议、缓存和媒体。
- [账户](.agents/skills/rule-web-account/SKILL.zh-CN.md)涵盖身份、钱包、邀请、礼物、购买意愿、扣费失败、恢复和展示确认。
- [验证改动](.agents/skills/verify-web-change/SKILL.zh-CN.md)指导编辑前选择检查项，以及测试、构建、PR 交付和发布核验。

## Agent 技能

### Issue 跟踪

- 通过 OtakuRoom/Web 的 GitHub Issues 跟踪问题与规格。[Issue 跟踪](docs/agents/issue-tracker.md)

### 分流标签

- 使用五个标准标签对 Issue 分流。[分流标签](docs/agents/triage-labels.md)

### 领域文档

- 本仓库采用单一领域上下文，使用根目录的 `GLOSSARY.md` 和 `docs/adr/`。[领域文档](docs/agents/domain.md)
