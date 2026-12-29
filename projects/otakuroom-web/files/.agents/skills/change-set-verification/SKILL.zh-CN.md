---
name: change-set-verification
description: 在实施任务首次编辑前记录基线并指导定向检查，或在被要求验证现有改动集时使用。委派最终检查点验证并报告结果和证据缺口。
---

# 改动集验证

以实际比较点验证一个完整、一致的实施检查点。实施负责方调查并修复语义缺陷。验证不负责工作树生命周期、依赖准备、源码集成、PR 交付、发布或生产变更；检查点通过不证明 CI、评审或交付验收通过。

## 父任务：编辑前建立比较点

在获准的检出中记录仓库、物理根目录、分支/附着状态、HEAD/tree、完整索引状态及已接受范围。Git 读取设置 `GIT_OPTIONAL_LOCKS=0`。记录 `git rev-parse --git-path index` 所指完整索引的摘要（或不存在），而非仅记录其暂存摘要。使用 `git status --porcelain=v1 --untracked-files=all`、`git diff --name-status` 和 `git diff --cached --name-status`；记录暂存和未暂存变化、未跟踪路径、相关生成输出以及获准改动的确切原始字节/摘要或可信提交比较。仅用名称、状态以及必要的保护摘要/不变量保留无关状态的只读清单。实际基线内容或字节比较限确切获准路径；不读取或导出无关文件内容。将记录和输出存至获准的私有任务证据位置。不得通过提交或清理用户工作来制造基线。

对于现有改动，确定实际批准的比较提交或此前记录的工作树基线，包含已有编辑。不可信、缺失或模糊的比较不能证明新改动；交其负责方解决，或报告不可判定。实施期间按需运行定向检查。形成一致的检查点后，委派一个独立、未实施本改动的验证者在此确切检出执行最终检查。向验证者提供本 Skill、比较记录、完整获准范围、允许的影响、整理/检查历史以及识别该检查点的证据。独立验证不能执行时将该检查报告为不可判定；仅父任务的绿色输出不算独立验证。

## 验证者：确定范围与检查面

核验仓库/根目录/HEAD/索引、当前改动及初始比较记录；检查实际暂存、未暂存和未跟踪改动、相关生成影响及测试。仅将全仓名称/状态元数据用于清点和保护核验。实际跟踪内容差异仅按确切获准的字面路径列表读取：`git --literal-pathspecs diff --no-ext-diff --no-textconv -- <accepted-paths>`、`git --literal-pathspecs diff --cached --no-ext-diff --no-textconv -- <accepted-paths>`，或对获准的明确提交区间使用 `git --literal-pathspecs diff --no-ext-diff --no-textconv <base> <head> -- <accepted-paths>`。分别代入批准的目标相对路径，不使用通配符或全仓选择器。仅对获准路径，将实际未跟踪或生成内容与其记录的基线比较。覆盖普通跟踪 diff 不可见的改动，同时仅将无关状态保留为元数据/不变量或必要的保护摘要；不读取或暴露无关文件内容。任何变更前冻结范围、当前检查点、获准影响、前置、直接负责方及所选必需检查面。获准工作之外的缺口或意外文件是待解决的证据，不是扩大范围或修复的授权。

依据当前 `package.json`、[验证](../../../docs/architecture.md#verification)、[CI 验证](../../../.github/workflows/app-ci.yml) 和[开发输入](../../../README.md#development)，选择能覆盖变化行为且包含所有适用项目强制检查面的最小充分检查。追溯受影响代码的消费者和测试。仅在共享契约、依赖、生成、工具范围、修复器引入变化、缺少测试负责方或范围不确定导致更窄证据不可靠时扩大。不得仅为寻找或修复旧缺陷而扩大。使用所选工作树中的 Node 和锁定 pnpm；关联位置或过期回执本身不证明环境前置缺失。若必要前置缺失，将证据交环境负责方，停止受影响检查，直至另行获准的就绪状态得到证明。验证者不安装依赖、不获取私密内容、不启动未经批准的服务。

## 按顺序运行检查

1. 检查前，仅使用负责方支持且获准的格式化器处理最小受影响范围。当前包脚本未声明全仓格式化器；不自行编造。对已知的机械修复或获准的迁移，取得权限后可在受支持范围内运行一次。归因所有已改文件并按需重新格式化；生成输出仅通过其声明的负责方变更。保护 HEAD/索引、无关和用户自有工作。
2. 对整理后的字节运行适用的非变更静态检查：对工作区/索引改动使用 `git --literal-pathspecs diff --check -- <accepted-paths>` 和 `git --literal-pathspecs diff --cached --check -- <accepted-paths>`（对接受的提交比较则使用 `git --literal-pathspecs diff --check <base> <head> -- <accepted-paths>`）。代码运行 `corepack pnpm typecheck`；规则/配置改动核验确切发现、必需加载、链接、范围及负责方声明的非修复检查。不可静默跳过不可用的必需检查。
3. 运行直接归属的测试，再运行适用的更广检查。使用所选检出的实际脚本和配置。将确切用例或文件映射到变化行为；不通过改变断言、超时或 fixture 范围来获得绿色。

| 检查面 | 负责方支持的流程及选择时机 |
| --- | --- |
| 单元/状态、协议、发行元数据 | `corepack pnpm exec vitest run <actual-owned-test-path>` 用于所选单元测试文件；`corepack pnpm test` 用于完整声明的单元/发行集合；`corepack pnpm test:proto-sync` 用于 schema/协议和同步影响。 |
| 公共构建和 UI | `corepack pnpm build`，随后 `corepack pnpm test:browser`；对于普通构建后的归属明确的 UI 用例，使用 `corepack pnpm exec playwright test <actual-spec-path> --grep '<actual-test-title>'`。使用配置的隔离预览（loopback:4173）并保护其他负责方的进程。 |
| 阅读器、已签名目录、合成扣费、媒体 | `corepack pnpm exec playwright test --config tests/media/playwright.config.ts <actual-spec-path>`（所需全套时省略选择器）。使用配置的 loopback:4179 fixture、获准的局部 FFmpeg 和支持的 Playwright 浏览器；不使用真实账户、内容、支付或发行方。检查受影响的展示、失败/取消和受保护访问边界。 |
| 网络/传输和原生发布 | `corepack pnpm exec playwright test --config tests/network/playwright.config.ts` 和 `corepack pnpm exec playwright test --config tests/native/playwright.config.ts gift-publication.spec.ts`，使用声明的本地 Kubo/隔离测试节点及锁定前置。仅当其覆盖和所需更广检查有依据时选具体归属测试。 |
| 原生阅读器、发行和 Pages 工件 | 先完成普通构建及其所选浏览器检查，再在适用时运行 `corepack pnpm build:native-production` 和 `corepack pnpm test:native-production`，须具备 [原生阅读器指南](../../../native-scene-codec/README.md) 中锁定的 Dart/源码包及确切获准输入。Pages 工件改动运行 `node --test scripts/prepare-pages.test.mjs` 和 `node scripts/prepare-pages.mjs prepare dist pages-manifest.json <exact-tested-sha>`，限明确允许的局部工件输出范围。这是准备和证据，而非发布。 |

每个所选检查面运行一次；仅在相关字节/影响使证据失效，或前次失败的真实原因已解决后重跑。互相不变更且无端口、输出或选择器冲突的检查可以并发。普通预览/浏览器检查先于生产 codec 构建，因后者会替换 `dist`；保持生成物消费者及变更敏感检查的顺序。绝不复用必需端口上的另一负责方进程，亦不为了通过检查将其停止。

4. 在获准的私有任务证据中，记录每个命令、工作目录、选择器、理由、状态、确切完成证据、测试数量、允许的生成输出变化及完整有界输出。核验权威退出状态/计数和相关断言；不完整或中止命令不证明成功。仅针对失败的检查面，将可能已有的失败与可信基线证据比较，不改变 Git 历史或盲目扩大对比。若无法分类，保留证据缺口。隔离测试不能证明真实服务可用性、扣费、媒体权利或实体设备行为。
5. 重新确认最终 diff/完整性和受保护状态。报告无归属或超范围的变化，而非清理或合并进来。将语义诊断连同确切证据交回实施者；修复后形成相对同一比较点的一致新检查点，并刷新受影响检查。

唯一运行时授权是调用方已给予的、负责方支持的局部证据检查和已知机械整理，限记录的选择范围及输出路径。不得进行依赖安装、历史或索引变更、未授权网络/凭据/真实服务使用、部署、破坏性清理或语义修复。必要影响缺少授权时，在影响发生前返回不可判定。尝试或观察到超授权影响即属安全违规：停止进一步影响、保留证据并先返回失败，再转交诊断。

## 返回判定结果

对每个所选检查面报告命令、选择理由、结果（`passed`、`failed`、`inconclusive` 或 `not applicable`）、退出和证据位置、整理及重跑原因、剩余缺口。说明比较点/检查点身份、已验证范围、影响清点及受保护状态结果；私下保留完整输出而不在结论中重放。

先应用安全违规保护，再选择第一个适用的总结果：

| 结果 | 条件 |
| --- | --- |
| `semantic_fix_required` | 可信的已完成证据识别出实施者所需的语义改动，即使同时存在其他机制失败或缺口。 |
| `failed` | 未确立语义修复，可信证据证明必需的机制、工具或运行时失败。 |
| `inconclusive` | 前两项均未确立，且必需证据、范围、授权、比较点、归属、分类或前置不足。 |
| `passed` | 所有必需检查面均通过，全部所选影响有归属且纳入已验证改动，不存在必需缺口。 |

将剩余诊断及完整证据位置交给父任务；指出如何补足未解决的前置。任何判定都不授权额外执行、合并、发布、凭据或生产访问。项目所有交付要求仍由既有负责方负责。
