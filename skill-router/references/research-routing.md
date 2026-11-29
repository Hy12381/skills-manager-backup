# 科研优选路由

此表记录当前本地能力的职责选择，不表示经统一实验测得模型效果排名。先按目标与研究阶段匹配，再按用户指定格式和语言执行；用户明确指定的技能或更合适的项目规则优先。

## 默认主技能

| 用户的真实任务或常见表达 | 默认主技能 | 范围与必要协作 |
|---|---|---|
| “这个方向值得做吗”“几个 idea 哪个更好”“可行吗” | `idea-evaluator` | 包含研究价值、创新与可行性；只看概念时排除实验完成度评价，明确“不评价实验”时也排除实验可行性。缺少最近工作证据时配合检索。 |
| “帮我改进这个 idea”“找机制”“这个方向怎么救” | `ccf-idea-optimizer` | 发展问题、缺口、机制和区分性证据计划。评价与发展同时请求时分别完成。 |
| “论文怎么组织”“贡献和方法对不上” | `tech-paper-template` | Benchmark 或评测论文改用 `benchmark-paper-template`。 |
| “怎么用 AI 做科研” | `vibe-research-workflow` | 工具与协作方法建议，不自动启动研究。 |
| “查相关工作/数据集/benchmark”“核实这条文献” | `nature-academic-search` | 新文献发现与单条引用核验；检索结论以实际原始来源为据。 |
| “做系统综述”“梳理这个领域” | `deep-research` | 多来源证据综合与分类，不把单条文献查询扩成综述。 |
| “最近有没有类似工作”“跟踪这个课题的新进展” | `ccf-literature-monitor` | 一次增量扫描记录时间窗与变化。周期跟踪需另设实际自动化，不因“跟踪”二字创建后台任务。 |
| “解释公式”“全文中英对照”“读一下论文” | `nature-reader` | 遵守片段或全文范围；明确要求其他阅读工具时按指定技能。 |
| “精读卡”“拆方法和证据链” | `nature-paper-card` | 科学内容分析，不等同于写作技巧范例卡。 |
| “提炼这篇的写法”“建个人写作范例库” | `ccf-paper-to-exemplar` | 保留原文位置与版本；注册库、设默认需请求中有相应授权。一次参考学习不强制建卡。 |
| “实验怎么设计”“baseline/消融怎么做”“分析这些结果” | `ccf-experiment-designer` | 计划与实际测量分开；代码实现需要时配合科研工程。只有计划请求不启动训练。 |
| “复现这篇”“实现方法”“排查训练/显存/吞吐” | `ccf-research-engineer` | 保留项目已有实现；协议设计与实测、静态检查分开。 |
| “初始化研究项目”“搭论文目录/模板” | `ccf-project-scaffolder` | 保留现有文件，模板服从用户和当前官方要求，不重建成熟项目。 |
| “拆阶段/看项目进度”“自主科研迭代” | `ccf-pipeline-orchestrator` | 区分规划与执行；仅明确授权的自主研究运行完整循环；不重复另开总编排器。 |
| “写 Introduction”“重组引言论证” | `intro-drafter` | 局部引言任务不强制整篇规划。 |
| “根据材料写章节/摘要/正文” | `paper-writer` | 复杂整篇论证重构或 Nature 系列语体用 `nature-writing`；一般任务选一个主写作技能。 |
| “润色这段”“改自然一些”“中译英用于投稿” | `paper-polish` | Nature 系列专项、复杂 Results/Discussion 结构或 LaTeX 版式用 `nature-polishing`；输出语言服从明确要求。 |
| “模拟审稿”“文章有什么科学硬伤” | `nature-reviewer` | 明确要求多角色评审时用 `academic-paper-reviewer`；不能因技能有多个角色就宣称独立验证。 |
| “检查数字/引用/图表与结论是否一致” | `ccf-integrity-auditor` | 对已有材料做支持关系审计；找新文献时配合检索，不泛化为全部审稿。 |
| “查匿名/页数/模板/PDF 元数据/artifact”“投稿包检查” | `ccf-submission-checker` | 核对确切会议、年份和 track 的当前官方规则。科学成熟度评价另用 `nature-reviewer`。 |
| “怎么回复这个审稿人” | `rebuttal-guidance` | 主交付是回复策略；正式逐点回复、返修信和返修包用 `nature-response`。 |
| “设计 Figure 1/方法总览”“选什么图” | `figure-designer` | 数据图用 `scipilot-figure-skill`，投稿级图形输出按需配合 `nature-figure`。 |
| “给图选配色”“只改图例/字体/颜色” | 按现有图类型选择绘图技能 | 数据图用 `scipilot-figure-skill`，机制/投稿图用 `nature-figure`，现有位图局部编辑用 `imagegen`；只选配色不重画整图，不强制完整 Figure 设计。 |
| “把这张图变成可编辑 Draw.io” | `drawio-reconstruction` | 保留可编辑要求，不转为仅 PNG；位图生成/编辑使用 `imagegen`。 |
| “论文排版/题注/引用跳转” | `academic-paper-layout` | 配合 Word/PDF 能力；只修链接不改措辞，按要求渲染验证。 |

`research-paper-writing-agent` 保留作 ML/AI 任务中的证据约束和完整研究流程参考。已经由 CCFA 编排时，不再启动第二套状态文件或角色流程；有已有可信记录就复用。

## 代表性组合与边界

- “根据这组结果写英文 Discussion” → `paper-writer`，必要时选择 `nature-writing` 作为主技能，再融合英文自然化、学术保真和反防御表达；不得补造缺少的数值。
- “只查这五条引用是否真的支持正文” → `ccf-integrity-auditor`；按实际缺口检索，不重做整篇综述。
- “研究 X 最近一周有没有新工作，不要建文件” → `ccf-literature-monitor` 一次扫描，遵守不建文件；不创建周期任务。
- “这个想法不管实验能不能做，先判断概念创新” → `idea-evaluator` 的限定范围；不把尚无实验结果判为概念缺陷。
- “检查投稿前是否准备好了” → 若包含科学成熟度与会议合规，用 `nature-reviewer` + `ccf-submission-checker`，各查自己的范围。
- “解释定理但不要改原文”“只改错别字” → 阅读/解释或精确校对，不启动整套改写、审稿和实验。

## 安装与依赖

Skills Manager 的 `科研默认` 预设记录默认可复用集合。管理命令一律先按 `manage-skills` 技能解析实际 CLI 路径；库安装、预设成员与客户端部署分别现场核查，不把预设存在当作已部署。部署到其他客户端需要相应任务授权。

优选配置将 CCFA 的完整 18 模块保存在管理库，默认集合包含 11 个：`ccf-humanization`、`ccf-common`、`ccf-idea-optimizer`、`ccf-literature-monitor`、`ccf-experiment-designer`、`ccf-research-engineer`、`ccf-paper-to-exemplar`、`ccf-project-scaffolder`、`ccf-pipeline-orchestrator`、`ccf-integrity-auditor`、`ccf-submission-checker`。实际文件、版本与部署须核查；当前会话列表可能尚未刷新。

其余 7 个 CCFA 模块仅在库中提供完整相邻参考与可选替代，不是默认主技能：

| CCFA 内部名称 | 当前默认职责归属 |
|---|---|
| `ccf-idea-reviewer` | `idea-evaluator` |
| `ccf-literature-searcher` | `nature-academic-search` / `deep-research` |
| `ccf-paper-writer` | `paper-writer` / `nature-writing` / `paper-polish` |
| `ccf-paper-reviewer` | `nature-reviewer` / 按请求的 `academic-paper-reviewer` |
| `ccf-rebuttal-writer` | `nature-response` / `rebuttal-guidance` |
| `ccf-visual-composer` | 按图类型选择 `figure-designer` / `scipilot-figure-skill` / `nature-figure` / `imagegen` / `drawio-reconstruction` |
| `ccf-skill-forger` | `manage-skills` / `skill-creator` |

使用 CCFA 时先读 `ccf-humanization`，再读 `ccf-common`，最后读任务主技能，已读且仍适用的规则复用。家族内部路由名称按上表衔接现有默认技能；保留需要的科学检查，不机械加载重复实现。

默认的 CCFA 入口与其脚本、相邻参考从管理库的规范路径读取和运行，使未部署的相邻模块仍可定位：解析本路由 `SKILL.md` 的真实路径；只有它位于 `<manager-base>/skills/skill-router/SKILL.md` 且 `<manager-base>/skills-manager.db` 存在时，才采用其上两级目录作为 `skills` 根。入口在源码、复制部署或其他位置时，使用按 `manage-skills` 解析出的 CLI 执行 `--json repo status`，取 `skills_dir`。再确认目标入口和所需参考实际存在。不要假定任意客户端目录都有依赖。相邻 `ccf-latex-templates` 是受清单记录的模板资源，不是独立可触发技能。

复用到另一客户端时，部署此路由和 `科研默认` 预设；复用到另一台机器时还要恢复完整管理库及 `.skills-manager/ccfa-support.json` 记录的模板资源，或从固定 release 源恢复。只复制 11 个入口或只复制 `SKILL.md` 不构成完整安装。

旧 `pre-submission-reviewer` 已退役。其他旧技能提及该名称或它的风格禁词参考时，科学内容检查转 `nature-reviewer`，会议合规转 `ccf-submission-checker`；不追找退役文件，不沿用绝对禁词、禁标点和无差别 CRITICAL 的规则。
