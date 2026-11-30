# IMBoy ECC 使用案例 / geo_regions

 > 本文是可直接复制到 Codex 会话的 ECC 使用案例库。每个案例均可独立复制，以 `$skill-name` 开头。原 72 个工程案例各提供一个提示词；新增功能场景提供 A 新增功能、B 优化现有功能、C 测试现有功能三个独立提示词。
>
> **使用约定**
> - 在已安装 ECC 的 Codex 会话中，复制单个案例的完整代码块执行。
> - 先确认当前工作目录和目标仓库；跨仓案例需明确各仓库实际 checkout 路径。
> - 仓库内 AGENTS.md、CLAUDE.md、项目架构文档、测试执行合同和安全规则优先于 ECC 通用建议。
> - 提示词中的“只读”案例不得修改文件；实施案例仅允许修改当前任务必需文件。
> - 默认不得 commit、push、合并、部署、执行生产写入或接触真实用户数据；需要时另行授权。
> - 不得通过删除/弱化测试、扩大 skip、关闭门禁或伪造证据制造 PASS。
> - 报告实际执行的命令、退出码、结果、未执行项和证据位置；未执行不得声称通过。
> - 数据与 SDK 提示词必须遵守 docs/PROMPT_QUALITY.md：建议评分至少 90/100，任一 hard-fail 直接失败；不能用高分覆盖许可、稳定身份、门禁或证据缺失。
> - 每项数据必须追溯来源、固定版本/commit、许可、日期、SHA-256、稳定 ID、质量状态和转换过程；research-seed、candidate、机器生成或未审核译名不得计作 production-ready。
> - 十国种子、十种 locale 或上游层级数量不等于全球国家/地区覆盖，也不等于每个节点都具有十种已审核译名。
>
> **案例编号全局唯一**：ECC-001 至 ECC-133。七个仓库按职责分配；四个产品仓与三个独立基础设施仓分层维护，后端主仓提供统一索引。

## 本仓库范围

本文件包含 geo_regions 工程案例 6 个，以及地区数据场景复刻/功能迭代案例 3 个；合计 9 个（ECC-004、046–050、108–109、125）。原 prompts/ 中的 ZCODE 工作提示词保持不变。

> **时间估算说明**：时间为单个案例的一次 A/B/C 模式执行预算，包含仓库阅读、代码分析、必要实施及相关验证；不是保证完成时间。A/B/C 只能选择一种执行。30 分钟及以上建议安排 ZCODE 闲时任务。遇到缺少设备、数据库、凭据、外部服务或需求决策时，应报告 BLOCKED/NOT RUN，不能为了符合预算而跳过验证。复杂度按当前仓库结构与案例提示词范围估算，实际会随工作树状态、测试环境和缺陷数量变化。
## 案例清单

### 项目理解与架构分析

#### ECC-004 · geo_regions SDK 架构梳理

**预计执行时间：20 分钟**（单次执行；包含代码阅读、定向实施/分析与相关验证）

**Skills：** `codebase-onboarding` · `contract-first`

```text
$codebase-onboarding $contract-first

只读分析 geo_regions。梳理数据导入、Schema、Manifest、Revision、SHA-256、Repository、Cache、Bundled、Remote、地区索引、名称解析和 Selection 完整链路。区分已经实现、尚未实现和仅有设计的功能。
```

### geo_regions 数据与 SDK

#### ECC-046 · 新增国家和语言数据

**预计执行时间：60 分钟**（单次执行；包含代码阅读、定向实施/分析与相关验证）

**Skills：** `change-impact` · `test-collaboration`

```text
$change-impact $test-collaboration

为 geo_regions 新增指定国家或语言制定实施方案。检查来源许可、source-lock、导入工具、数据质量、Schema、Manifest、locale revision、缺失翻译和 CI scope。严格区分 research-seed、candidate 和 production 数据，不得将机器生成内容直接认定为正式数据。
```

#### ECC-047 · Manifest 完整性

**预计执行时间：60 分钟**（单次执行；包含代码阅读、定向实施/分析与相关验证）

**Skills：** `security-review` · `test-collaboration`

```text
$security-review $test-collaboration

审计 Manifest、Revision、SHA-256 和资源加载链路。验证重复键、路径穿越、符号链接、资源长度不符、哈希错误、缓存污染、旧版本资源混用和并发请求。确保远程资源在 JSON 解码之前通过完整性验证。
```

#### ECC-048 · 数据来源和许可证审计

**预计执行时间：45 分钟**（单次执行；包含代码阅读、定向实施/分析与相关验证）

**Skills：** `change-impact` · `docs-governance`

```text
$change-impact $docs-governance

审计所有数据来源、来源快照、commit、URL、SHA-256、许可和生成工具。检查正式层与候选层的来源隔离、AI 生成数据标识和人工审校证据。找出无法证明来源或许可的资源。
```

#### ECC-049 · 生产成熟度审查

**预计执行时间：45 分钟**（单次执行；包含代码阅读、定向实施/分析与相关验证）

**Skills：** `production-audit` · `test-collaboration`

```text
$production-audit $test-collaboration

审计 geo_regions 是否达到生产 SDK 准入要求。检查 productionSdkExpected、readiness、生产数据质量、SDK 测试、远程完整性验证、缓存、错误分类和发布产物。明确阻塞项，不得把 Phase 1 或 Demo 完成等同于生产就绪。
```

#### ECC-050 · 接入 Flutter 方案

**预计执行时间：60 分钟**（单次执行；包含代码阅读、定向实施/分析与相关验证）

**Skills：** `contract-first` · `change-impact` · `parallel-execution-optimizer`

```text
$contract-first $change-impact $parallel-execution-optimizer

规划 geo_regions 接入 imboy-flutter。检查当前 SDK、IMBOY_INTEGRATION.md、CONSUMER_CONTRACT.md 和 Flutter 地区选择代码。明确 SDK、宿主 Adapter、账号缓存、结构化 Selection、旧字符串兼容、保存事务及测试责任。核对各仓当前 HEAD，不采用未经验证的历史 SHA/API。
```


## IMBoy 地区数据与国际化场景复刻（geo_regions）

> 本组面向客户业务场景复刻。每个场景提供三条独立提示词：A 新增功能；B 优化现有功能（重点适用于新模型复审旧 AI 代码）；C 测试现有功能。将提示词中的“客户”替换为具体客户、行业、角色和目标流程。



#### ECC-108 · 客户国家/地区/地址选择场景

**预计执行时间（单选一种模式）：A 新增功能 60 分钟 · B 优化现有功能 45 分钟 · C 测试现有功能 30 分钟**

**场景：** 地区选择和本地化

**A · 新增功能 · `product-capability` + `orch-add-feature` + `test-collaboration`**

```text
$product-capability $orch-add-feature $test-collaboration

业务场景：客户国家/地区/地址选择场景（地区选择和本地化）。客户信息：[填写客户行业、用户角色、业务目标、关键流程、特殊业务规则、数据规模和验收指标]。本次范围：[填写具体端、模块、功能切片]。

任务：为该场景新增功能。

先核对当前仓库 HEAD、工作区状态、AGENTS.md/CLAUDE.md、架构/产品文档、API/WS/数据契约、真实代码和测试。以代码与可执行证据为准，标记 CURRENT、TARGET、LOCKED、UNKNOWN、NOT_VERIFIED；不能把文档/API 存在等同于功能已经端到端交付。

数据质量与来源审查必须逐项使用 docs/PROMPT_QUALITY.md：建议评分至少 90/100，任一 hard-fail 直接失败；报告来源 URL、固定版本/commit、license、日期、SHA-256、稳定 ID/pathIds、locale/quality、覆盖范围和可重建命令。十国种子、十种语言目录或机器候选不得宣称全球覆盖或人工审核完成。

读取该场景对应的领域概念、路由/接口、数据模型、Flutter/Admin 消费入口和现有测试，先做能力盘点：哪些可直接复用、哪些可通过配置组合、哪些确实缺失。不得重复造轮子或把未开放能力当作已交付。

为真正缺失的能力形成 capability contract：角色与权限、用户旅程、状态机、输入输出、数据归属、API/WS、迁移兼容、失败恢复、观测和验收标准。客户输入不完整时列出阻塞问题并停在方案阶段；需求明确时按 orch-add-feature 的计划门禁执行，先写失败测试再实现最小差异。数据来源许可、source-lock、稳定 ID/pathIds、Schema、Manifest、Revision、SHA-256、候选/生产数据隔离和 SDK 消费契约。

运行相关定向测试和契约/架构门禁。只修改批准范围，不 commit、不 push、不合并、不部署。
```

**B · 优化现有功能 / 新模型复审旧 AI 代码 · `brownfield-retrospective` + `security-review` + `test-collaboration` + `verification-loop`**

```text
$brownfield-retrospective $security-review $test-collaboration $verification-loop

业务场景：客户国家/地区/地址选择场景（地区选择和本地化）。客户信息：[填写客户行业、用户角色、业务目标、关键流程、特殊业务规则、数据规模和验收指标]。本次范围：[填写具体端、模块、功能切片]。

任务：优化现有功能，重点用于新一代 AI 模型复审和改进旧 AI 模型生成的代码。

先核对当前仓库 HEAD、工作区状态、AGENTS.md/CLAUDE.md、架构/产品文档、API/WS/数据契约、真实代码和测试。以代码与可执行证据为准，标记 CURRENT、TARGET、LOCKED、UNKNOWN、NOT_VERIFIED；不能把文档/API 存在等同于功能已经端到端交付。

数据质量与来源审查必须逐项使用 docs/PROMPT_QUALITY.md：建议评分至少 90/100，任一 hard-fail 直接失败；报告来源 URL、固定版本/commit、license、日期、SHA-256、稳定 ID/pathIds、locale/quality、覆盖范围和可重建命令。十国种子、十种语言目录或机器候选不得宣称全球覆盖或人工审核完成。

按 brownfield-retrospective 的 slice-first 方法，把范围限制在约 15 个文件或 2000 行以内。不要信任旧模型自评、注释或现有测试完整性；独立重建真实行为、调用链、数据流、权限边界、失败路径、并发/竞态、资源生命周期和跨端契约，建立改动前测试/性能/错误行为基线。

重点检查：逻辑正确性、边界条件、异常处理、幂等与重试、安全、性能热点、重复/过度抽象、可维护性和跨端一致性；特别排查只改响应未改查询/持久化、只修主路径漏掉其他分支、字段/可空性漂移、异常吞掉、UI-only 权限、mock 通过但真实路径失败、测试与实现共享错误假设等 AI 常见盲点。

每项发现提供文件/行号、证据、影响、风险和最小修复方案。优先行为保持型优化；先新增/修正测试证明问题，再做最小改动。涉及公共 API/WS、数据库结构、E2EE、权限语义或用户可见行为变化时先请求确认。数据来源许可、source-lock、稳定 ID/pathIds、Schema、Manifest、Revision、SHA-256、候选/生产数据隔离和 SDK 消费契约。

先在会话中输出基线和差距清单；不要自动创建 docs/retro 或重复报告。对范围内明确且行为保持的改进可以实施；完成后运行相关测试、静态检查和 diff review，报告改动前后证据与未验证项。不 commit、不 push、不合并、不部署。
```

**C · 测试现有功能 · `test-collaboration` + `ai-regression-testing` + `verification-loop`**

```text
$test-collaboration $ai-regression-testing $verification-loop

业务场景：客户国家/地区/地址选择场景（地区选择和本地化）。客户信息：[填写客户行业、用户角色、业务目标、关键流程、特殊业务规则、数据规模和验收指标]。本次范围：[填写具体端、模块、功能切片]。

任务：测试现有功能，独立验证旧 AI 模型生成的实现。

先核对当前仓库 HEAD、工作区状态、AGENTS.md/CLAUDE.md、架构/产品文档、API/WS/数据契约、真实代码和测试。以代码与可执行证据为准，标记 CURRENT、TARGET、LOCKED、UNKNOWN、NOT_VERIFIED；不能把文档/API 存在等同于功能已经端到端交付。

数据质量与来源审查必须逐项使用 docs/PROMPT_QUALITY.md：建议评分至少 90/100，任一 hard-fail 直接失败；报告来源 URL、固定版本/commit、license、日期、SHA-256、稳定 ID/pathIds、locale/quality、覆盖范围和可重建命令。十国种子、十种语言目录或机器候选不得宣称全球覆盖或人工审核完成。

先不要修改业务实现。盘点该场景已有单元、集成、契约、E2E、平台/设备测试和 CI 门禁，建立“需求/不变量 → 测试资产或 TEST-ID → 命令 → 证据”矩阵。覆盖正常路径、权限拒绝、非法输入、边界值、重复请求、并发、超时、故障恢复、旧数据兼容和跨端行为。

针对 AI 生成代码特别检查 mock/sandbox 与真实路径不一致、数据库查询/写入字段遗漏、序列化遗漏、仅测 happy path、异常吞掉、重试重复副作用和测试 fixture 迎合实现。只新增有区分力的测试，不复制重复用例、不降低阈值、不扩大 skip。tool/import_data.py、tool/geo_data.py、tool/check_readiness.py、semantic audit、manifest 检查和 tests 现有入口。

逐项报告 PASS/FAIL/BLOCKED/NOT RUN、真实命令、退出码、测试数量和证据位置。发现缺陷先提供复现和最小修复建议；未经授权不修改业务代码。不得把未执行或环境缺失标记为 PASS。
```

#### ECC-109 · 客户国际化地区数据扩展

**预计执行时间（单选一种模式）：A 新增功能 60 分钟 · B 优化现有功能 45 分钟 · C 测试现有功能 30 分钟**

**场景：** 多国家多语言客户数据接入

**A · 新增功能 · `product-capability` + `orch-add-feature` + `test-collaboration`**

```text
$product-capability $orch-add-feature $test-collaboration

业务场景：客户国际化地区数据扩展（多国家多语言客户数据接入）。客户信息：[填写客户行业、用户角色、业务目标、关键流程、特殊业务规则、数据规模和验收指标]。本次范围：[填写具体端、模块、功能切片]。

任务：为该场景新增功能。

先核对当前仓库 HEAD、工作区状态、AGENTS.md/CLAUDE.md、架构/产品文档、API/WS/数据契约、真实代码和测试。以代码与可执行证据为准，标记 CURRENT、TARGET、LOCKED、UNKNOWN、NOT_VERIFIED；不能把文档/API 存在等同于功能已经端到端交付。

数据质量与来源审查必须逐项使用 docs/PROMPT_QUALITY.md：建议评分至少 90/100，任一 hard-fail 直接失败；报告来源 URL、固定版本/commit、license、日期、SHA-256、稳定 ID/pathIds、locale/quality、覆盖范围和可重建命令。十国种子、十种语言目录或机器候选不得宣称全球覆盖或人工审核完成。

读取该场景对应的领域概念、路由/接口、数据模型、Flutter/Admin 消费入口和现有测试，先做能力盘点：哪些可直接复用、哪些可通过配置组合、哪些确实缺失。不得重复造轮子或把未开放能力当作已交付。

为真正缺失的能力形成 capability contract：角色与权限、用户旅程、状态机、输入输出、数据归属、API/WS、迁移兼容、失败恢复、观测和验收标准。客户输入不完整时列出阻塞问题并停在方案阶段；需求明确时按 orch-add-feature 的计划门禁执行，先写失败测试再实现最小差异。数据来源许可、source-lock、稳定 ID/pathIds、Schema、Manifest、Revision、SHA-256、候选/生产数据隔离和 SDK 消费契约。

运行相关定向测试和契约/架构门禁。只修改批准范围，不 commit、不 push、不合并、不部署。
```

**B · 优化现有功能 / 新模型复审旧 AI 代码 · `brownfield-retrospective` + `security-review` + `test-collaboration` + `verification-loop`**

```text
$brownfield-retrospective $security-review $test-collaboration $verification-loop

业务场景：客户国际化地区数据扩展（多国家多语言客户数据接入）。客户信息：[填写客户行业、用户角色、业务目标、关键流程、特殊业务规则、数据规模和验收指标]。本次范围：[填写具体端、模块、功能切片]。

任务：优化现有功能，重点用于新一代 AI 模型复审和改进旧 AI 模型生成的代码。

先核对当前仓库 HEAD、工作区状态、AGENTS.md/CLAUDE.md、架构/产品文档、API/WS/数据契约、真实代码和测试。以代码与可执行证据为准，标记 CURRENT、TARGET、LOCKED、UNKNOWN、NOT_VERIFIED；不能把文档/API 存在等同于功能已经端到端交付。

数据质量与来源审查必须逐项使用 docs/PROMPT_QUALITY.md：建议评分至少 90/100，任一 hard-fail 直接失败；报告来源 URL、固定版本/commit、license、日期、SHA-256、稳定 ID/pathIds、locale/quality、覆盖范围和可重建命令。十国种子、十种语言目录或机器候选不得宣称全球覆盖或人工审核完成。

按 brownfield-retrospective 的 slice-first 方法，把范围限制在约 15 个文件或 2000 行以内。不要信任旧模型自评、注释或现有测试完整性；独立重建真实行为、调用链、数据流、权限边界、失败路径、并发/竞态、资源生命周期和跨端契约，建立改动前测试/性能/错误行为基线。

重点检查：逻辑正确性、边界条件、异常处理、幂等与重试、安全、性能热点、重复/过度抽象、可维护性和跨端一致性；特别排查只改响应未改查询/持久化、只修主路径漏掉其他分支、字段/可空性漂移、异常吞掉、UI-only 权限、mock 通过但真实路径失败、测试与实现共享错误假设等 AI 常见盲点。

每项发现提供文件/行号、证据、影响、风险和最小修复方案。优先行为保持型优化；先新增/修正测试证明问题，再做最小改动。涉及公共 API/WS、数据库结构、E2EE、权限语义或用户可见行为变化时先请求确认。数据来源许可、source-lock、稳定 ID/pathIds、Schema、Manifest、Revision、SHA-256、候选/生产数据隔离和 SDK 消费契约。

先在会话中输出基线和差距清单；不要自动创建 docs/retro 或重复报告。对范围内明确且行为保持的改进可以实施；完成后运行相关测试、静态检查和 diff review，报告改动前后证据与未验证项。不 commit、不 push、不合并、不部署。
```

**C · 测试现有功能 · `test-collaboration` + `ai-regression-testing` + `verification-loop`**

```text
$test-collaboration $ai-regression-testing $verification-loop

业务场景：客户国际化地区数据扩展（多国家多语言客户数据接入）。客户信息：[填写客户行业、用户角色、业务目标、关键流程、特殊业务规则、数据规模和验收指标]。本次范围：[填写具体端、模块、功能切片]。

任务：测试现有功能，独立验证旧 AI 模型生成的实现。

先核对当前仓库 HEAD、工作区状态、AGENTS.md/CLAUDE.md、架构/产品文档、API/WS/数据契约、真实代码和测试。以代码与可执行证据为准，标记 CURRENT、TARGET、LOCKED、UNKNOWN、NOT_VERIFIED；不能把文档/API 存在等同于功能已经端到端交付。

数据质量与来源审查必须逐项使用 docs/PROMPT_QUALITY.md：建议评分至少 90/100，任一 hard-fail 直接失败；报告来源 URL、固定版本/commit、license、日期、SHA-256、稳定 ID/pathIds、locale/quality、覆盖范围和可重建命令。十国种子、十种语言目录或机器候选不得宣称全球覆盖或人工审核完成。

先不要修改业务实现。盘点该场景已有单元、集成、契约、E2E、平台/设备测试和 CI 门禁，建立“需求/不变量 → 测试资产或 TEST-ID → 命令 → 证据”矩阵。覆盖正常路径、权限拒绝、非法输入、边界值、重复请求、并发、超时、故障恢复、旧数据兼容和跨端行为。

针对 AI 生成代码特别检查 mock/sandbox 与真实路径不一致、数据库查询/写入字段遗漏、序列化遗漏、仅测 happy path、异常吞掉、重试重复副作用和测试 fixture 迎合实现。只新增有区分力的测试，不复制重复用例、不降低阈值、不扩大 skip。tool/import_data.py、tool/geo_data.py、tool/check_readiness.py、semantic audit、manifest 检查和 tests 现有入口。

逐项报告 PASS/FAIL/BLOCKED/NOT RUN、真实命令、退出码、测试数量和证据位置。发现缺陷先提供复现和最小修复建议；未经授权不修改业务代码。不得把未执行或环境缺失标记为 PASS。
```

#### ECC-125 · 资源加载、缓存并发、原子更新与离线恢复

**预计执行时间（单选一种模式）：A 新增功能 120 分钟 · B 优化现有功能 90 分钟 · C 测试现有功能 60 分钟**

**场景：** GeoRegionsRepository 资源管线、Manifest/Revision、并发切换、缓存与发布集合更新

**A · 新增功能 · `contract-first` + `flutter-dart-patterns` + `tdd-workflow` + `verification-loop`**

```text
$contract-first $flutter-dart-patterns $tdd-workflow $verification-loop

业务场景：地区资源加载、缓存并发、原子更新与离线恢复。客户信息：[填写宿主平台、国家/语言组合、在线/离线策略、资源规模和性能目标]。本次范围：[填写 loader、store、verifier、Manifest、revision 或 UI 消费行为]。

任务：在现有 geo_regions SDK 中新增或扩展资源加载/更新能力。

先核对当前 HEAD、工作树、AGENTS.md/CLAUDE.md（若存在）、README.md、docs/PRD.zh-CN.md、docs/PROTOCOL.md、docs/CONSUMER_CONTRACT.md、docs/PROMPT_QUALITY.md、docs/UPDATE_RUNBOOK.md、数据许可/来源说明和实际源码。明确正式层 data/ 与候选层 datasets/csc-candidate 的独立身份、revision、来源和成熟度；不得把候选数据或 research-seed 说成 production-ready。

优先复用 lib/src/load/contracts.dart、repository.dart、bundled_loader.dart、memory_store.dart、Manifest/Revision/validators 和现有适配器。保持主包运行时依赖仅 Flutter/Dart SDK；网络、持久存储和 SHA-256 verifier 通过注入契约提供，不得在 Web 入口直接依赖 dart:io，也不得自行编写密码学算法。

资源身份和缓存键必须包含 datasetId、kind、country、locale、revision 与 hash。下载后先核对 Manifest 声明的字节数/SHA-256，再解析 Schema 与身份；损坏资源不得覆盖已验证缓存。相同资源并发请求应去重；切换国家/语言的 generation token 必须阻止旧响应提交；dispose 后不得通知或写缓存。

Manifest 更新必须先在隔离 staging 中获取并验证完整兼容资源集合，再原子切换活动集合。任一资源失败时旧集合保持可用并显式标记 stale；禁止把新旧 revision、结构和 locale pack 混合提供。成功更新后只复用 revision/hash 兼容的资源；未声明资源不得从旧集合泄漏。离线模式必须明确显示缓存/过期状态，未知/不完整范围不能伪装为“没有下级”。

新增能力先定义 contract 与失败测试，再实施最小差异。任何数据来源、许可、source-lock、稳定 ID 或生产成熟度变更都按独立数据治理流程审批，不得借 SDK 代码改动自动升级数据层。production gate 必须继续按 config/readiness.json 的真实策略工作，不能为了通过 CI 翻转 expectedProductionGateRefusal。
```

**B · 优化现有功能 / 新模型复审旧 AI 代码 · `brownfield-retrospective` + `security-review` + `test-collaboration` + `verification-loop`**

```text
$brownfield-retrospective $security-review $test-collaboration $verification-loop

业务场景：地区资源加载、缓存并发、原子更新与离线恢复。客户信息：[填写宿主平台、国家/语言组合、在线/离线策略、资源规模和性能目标]。本次范围：[填写 loader、store、verifier、Manifest、revision 或 UI 消费行为]。

任务：独立复审现有资源管线，修复可能由旧 AI 生成代码引入的并发、完整性和缓存一致性缺陷。

先核对当前 HEAD、工作树、AGENTS.md/CLAUDE.md（若存在）、README、PRD、PROTOCOL、CONSUMER_CONTRACT、PROMPT_QUALITY、UPDATE_RUNBOOK、Manifest、revision、实际源码与测试。区分运行时资源更新（GeoRegionsRepository.updateTo）与数据源/身份更新（tool/update_rehearsal.py）；二者不能互相替代。

重点检查：缓存键漏掉 datasetId/kind/country/locale/revision/hash；同 key 并发重复请求；失败请求被永久 memoize；旧国家/语言响应覆盖最新选择；dispose 后 listener/写缓存；Manifest 更新只换指针但未完整验证；部分 staging 泄漏到活动集合；跨 revision 混用结构和语言包；失败更新破坏旧集合；离线 stale 状态丢失；错误地将“无子级”与“未加载/范围未知/加载失败”混为一谈；校验器缺失时绕过 SHA-256；Web 路径误引入 dart:io；candidate/research 数据被提升为 production。

每项发现给出文件/行号、复现、影响、风险和最小修复。优先行为保持型修复，先补回归测试；不得降低哈希/Schema/许可/质量门禁，不得清空 retired identity registry，不得将机器候选名称冒充人工审核。保留旧完整发布集合的 stale-coherent fallback 和原子切换语义。

执行相关 Flutter 定向测试、dart analyze、Manifest/Schema/数据质量门禁。若涉及真实来源快照，严格按 docs/UPDATE_RUNBOOK.md 固定 source-lock 和双数据根流程，不触碰未授权生产数据。报告实际命令、退出码、证据和未验证项，不 commit、不 push、不合并、不发布。
```

**C · 测试现有功能 · `test-collaboration` + `ai-regression-testing` + `verification-loop`**

```text
$test-collaboration $ai-regression-testing $verification-loop

业务场景：地区资源加载、缓存并发、原子更新与离线恢复。客户信息：[填写宿主平台、国家/语言组合、在线/离线策略、资源规模和性能目标]。本次范围：[填写 loader、store、verifier、Manifest、revision 或 UI 消费行为]。

任务：不修改业务实现，独立验证资源身份、完整性、并发与离线更新合同。

先核对当前 HEAD、工作树、AGENTS.md/CLAUDE.md（若存在）、README、PRD、PROTOCOL、CONSUMER_CONTRACT、Manifest、Revision、实际代码和测试，建立“需求/不变量 → 测试资产 → 命令 → 证据”矩阵。至少覆盖：
- 同 key 并发加载只触发一次 loader；失败不永久缓存，后续 retry 能重新请求。
- 国家/语言快速切换时旧响应不得覆盖最新 active intent；dispose 后无 listener 通知和状态提交。
- Manifest entry 的 path、country、locale、datasetId、revision、bytes、SHA-256 和 Schema 不匹配必须拒绝。
- 完整更新先 staging 全部兼容资源，全部验证后一次原子切换；中途失败时旧集合继续可用并标记 stale。
- 更新成功后复用 revision/hash 兼容资源；旧 Manifest 未声明资源不得继续提供；不同 release 的结构和语言包不得混用。
- 断网、缓存缺失、缓存损坏、verifier 未配置、未知 childrenStatus、locale fallback 和资源不存在分别有可区分结果。
- Web/桌面/移动适配保持依赖边界；主包不能暗中依赖第三方 runtime 包或 dart:io。
- research-seed 与 candidate 数据不得通过 SDK 运行时测试推导为 production-ready；production gate 按当前 readiness 配置应有真实拒绝证据。

优先检查 test/load/concurrency_test.dart、test/load/update_test.dart、test/load/pipeline_test.dart、test/load/contracts_test.dart、test/load/unavailable_test.dart 和 test/load/adapters_test.dart。按需执行 flutter test 对应文件、dart analyze lib、python3 tool/check_readiness.py、python3 tool/geo_data.py manifest --check、python3 tool/geo_data.py validate --schema、python3 -m unittest discover -s tests -v。只运行与本次断言相关的门禁，不重复堆叠低价值全量检查。

逐项报告 PASS/FAIL/BLOCKED/NOT RUN、命令、退出码、测试数量、数据层/Manifest revision 和证据位置。真实网络、宿主平台或生产数据未验证时明确标记，不得以 fake loader 通过宣称生产 CDN/离线包验收完成。
```

## 维护说明

- 本文只维护本仓库职责范围内的提示词；跨仓案例的统一索引位于 [imboy 后端主仓 docs/prompts/README.md](https://github.com/imboy-pub/imboy/blob/main/docs/prompts/README.md)。
- 修改案例时保持 ECC 编号不变；新增案例先在后端主仓索引登记编号和归属，避免重复。
- Skill 名称必须与 ECC `skills/<name>/SKILL.md` 中的目录名一致；ECC 升级后应重新核对可用性。
- 提示词是任务入口，不是执行结果或质量证明；验收以真实代码、测试和 CI 证据为准。
