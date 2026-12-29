# 约束

## 准备和检查点

- 在新建的关联工作树首次使用、必需的环境前置有缺失或过期证据、或明确要求准备时，使用 [prepare-worktree-environment](../skills/prepare-worktree-environment/SKILL.zh-CN.md)，在开始依赖工作前要求获得该确切根目录的 environment-ready 结果。其他检出的就绪状态不能代替。
- 首次实施编辑前使用 [change-set-verification](../skills/change-set-verification/SKILL.zh-CN.md) 建立比较基线。同一检查点的既有基线仍有效时直接复用。对一致、完整的实施检查点，使用同一 Skill 由独立验证者执行，在依赖结果前解决必需影响或证据缺口。检查点通过不建立合并或发布权限，也不替代交付专用的评审或官方 CI。
