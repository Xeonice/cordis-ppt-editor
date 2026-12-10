# Docs Sync

## 回写记录

| 线 | 文件 | 章节 | 摘要 |
|---|---|---|---|
| 其他 | docs/00-charter/rulings-2026-09-14.md | 状态头、§4.16 Q12、§4.28（新增） | 新开 §4.28「公开后的合规项」：RC-1…RC-4 记第 1–4 题（另开小变更、版权行 `Copyright 2026 The Cordex Authors`、每个截图目录一份、先于 `gate-enforcement` 合入的一次性例外）；小节「按裁决写定的文字」记 RC-5 截图声明的固定文字（中文、英文各一段）、RC-6 厂商署名的原文与适用目录（Microsoft、Canva、Google 开发者文档与两种商标行，引文附来源地址）、RC-7 根 `NOTICE` 的三段写法与 MIT 署名，随本次文档评审确认。「被修订的既有口径」登记 §4.16 Q12 的落点；§4.16 Q12 行的落点格加修订注记；状态头追加一条。评审确认后（2026-11-14）小节「按裁决写定的文字」的标题补上确认日期，状态头再加一条 |
| 其他 | docs/40-modules/01-tooling-and-governance.md | 状态头、§5.1、§11 | §5.1 表前说明补一句：两个文件已由本变更落地，`NOTICE` 另写仓库内第三方材料的声明；§11 第 1 步与图 11-1 去掉 `LICENSE`、`NOTICE`，免得 `m0-monorepo-skeleton` 照这一步再建一次；§4 目录树早已登记这两个文件，不改，文件数不变 |
| 其他 | docs/30-architecture/02-layering-and-packages.md | 状态头、§2 | 根目录树的 `LICENSE` 一行由「待决 A-7（建议 Apache-2.0）」改为「Apache-2.0 全文（rulings §4.16 Q12）」，下面补 `NOTICE` 一行；两行注释照 40-modules/01 §4 |
| 其他 | docs/30-architecture/README.md | 状态头、§4 | 待决事项 A-7 照 A-1、A-2 的写法结案：事项划线，写「已结案」与出处 rulings §4.16 Q12、§4.28，决策人一格改为「已结（保留追溯）」 |

## 检查结果

2026-11-14 实现收尾时，在本变更的 worktree 根目录复跑全部检查，本表取代文档步写的结果（分支 `change/public-repo-compliance`，基点 origin/main，merge-base `ea84e8c`，改动都还没有提交）。

| 检查 | 结果 |
|---|---|
| check-links | 来源 229 个文件，链接 8985 处、章节引用 7354 处，失配 0（退出 0）。全量检查只扫 `docs/`，另带文件参数查 `design-language-v3` 下的 30 份 README（新建 28、改动 2）：链接 162 处、章节引用 3 处，失配 0 |
| check-terms | 扫描 229 个文件、术语 86 条，旧名残留 0（退出 0）。全量检查不扫 `openspec/`，另带文件参数查 30 份 README 与本变更的 4 个文件：新加的文字 0 处；`benchmarks/master-view/desktop/README.md` 原有分析里有 8 处（ribbon 2、状态栏 5、范围条 1），插入前的原文就有，写的是标杆产品的界面，RC-3 定了原有分析不动 |
| check-plugin-counts | 失配 0，cordis 插件 48（退出 0） |
| check-scanner-names | 122 处，0 unresolved（退出 0） |
| G4 `check-req-coverage.py` | 需求 164 条（P0 93、P1 45、P2 14、无优先级 12），缺口 81 处全在基线内，新增 0、可收紧 0（退出 0） |
| G5 `check-doc-refs.py` | 来源 228 个文件、引用 21233 处，失配 178 处全在基线内，新增 0、可收紧 0（退出 0）；新加的 `rulings §4.28` 引用都解析到 `## 4.28`；两份基线未改 |
| mermaid-check | 本变更改动的 4 份文档共 21 张图，`--lint-only` 与完整模式都是 0 invalid（完整模式用 mermaid 11.16.1 在本机 Chrome 里解析；仓库没有装 playwright，用装在仓库外临时目录的 playwright-core 1.64.1，经 `PLAYWRIGHT_MODULE` 交给脚本） |
| validate-module | `python3 docs/_tools/validate-module.py docs/40-modules/01-tooling-and-governance.md`：章节齐、围栏偶，§4 文件 135、§5 行 151，同上展开 0（退出 0） |
| G1–G3 `check-change-impact.py --change public-repo-compliance` | 本分支改动 42 个文件（工作区 7、未跟踪 35），代码路径 0 个：根目录的 `LICENSE`、`NOTICE`、`.gitignore` 与 `openspec/changes/` 下的 README 都不在 80-process/03 §2.1 的代码路径里，G1、G2 不触发。G3 通过：矩阵 6 行、需更新 1 行（其他），回写记录 4 条、路径 4 个，新增需求无；与 design-language-v3 重叠 4 个文件、与 dev-process 与 prd-v3-current 各重叠 1 个文件，都已声明依赖；设计质量门不适用（退出 0） |
| `openspec validate public-repo-compliance --strict` | OpenSpec 1.14.0，在隔离的 HOME 与 XDG 目录下运行：Change 'public-repo-compliance' is valid（退出 0）；本机 `~/.config/openspec/config.json` 运行前后的修改时间与大小不变 |
| 根许可文件（tasks 1） | `LICENSE` 与 apache.org 现行的 `LICENSE-2.0.txt` 逐字节相同，sha256 `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30`。`NOTICE` 与评审稿逐字节相同：UTF-8、LF、最长 78 列、末尾一个换行。五个版权行与上游许可文件逐字一致（npm 包 @tabler/icons 3.49.0、@phosphor-icons/core 2.1.1、bootstrap-icons 1.13.2、@fission-ai/openspec 1.2.0，shadcn/ui 仓库的 LICENSE.md），MIT 条款正文与五个上游相同；文中路径都存在，`components/ui/` 下 45 个组件、`FileTypeIcon.tsx` 里 5 个 Tabler 字形 |
| 截图声明（tasks 2） | 由一次性脚本从评审稿生成：开头两段与 RC-5 逐字相同；按模板生成的 `benchmarks/batch3-review/`、`screens/master-view/bench/` 两份与评审稿里的示例逐字相同。`benchmarks/` 下放图的 26 个目录与 `screens/` 下 3 个标杆目录各有一份 README，共 291 张图；`screens/` 其余 10 个放图目录是 Cordex 样张截图，不加。两份已有 README 只有新增行（desktop 16 行、web 14 行），插入后与原有引用块是两个分开的引用块。`design-language-v3` 下只有 28 个新文件与 2 个改动的 README，图片、`sources.json`、`manifest.json` 与它的 docs-sync、proposal 都没改 |
| 忽略规则（tasks 3） | `git ls-files -ci --exclude-standard` 为空（已跟踪 1830 个文件）；每条规则用 `git check-ignore -v --no-index` 造路径核对，都命中预期规则（`.env` 显示命中后写的 `*.env`，结果相同）；`apps/web/.env.example`、`.env.example`、`.claude/settings.json`、`LICENSE`、`NOTICE` 不被忽略。在主工作区比较新旧规则，只多忽略了 `.claude/worktrees/` |
| GitHub 许可证识别（tasks 4.2，2026-12-10 推送后） | 分支推送到 `860fa86` 后，`gh api 'repos/Xeonice/cordis-ppt-editor/license?ref=change/public-repo-compliance'` 每 20 秒一次、连续 5 分钟都返回 404；`ref` 换成 `refs/heads/change/public-repo-compliance`、提交号、PR #2 的 `refs/pull/2/merge` 与 `refs/pull/2/head`，也都是 404。改为与 GitHub 收录的模板比对：`gh api licenses/apache-2.0` 返回的正文与本分支的 `LICENSE` 只差首尾空行（apache.org 原文开头一个空行，模板末尾多一个换行），其余 201 行逐字相同。合入 main 后读识别结果是 tasks 4.3 |
| 复核 | 四个维度各一名核查者只读核查（许可文件与上游、截图声明与实际图片、忽略规则与改动范围、流程文件与文档），每个维度另有一名复核者逐条反驳。共报 5 条，成立 3 条，都已改：design.md 的依据漏了 §4.16 Q12 与 RC-1；固定文字的副本数应为 31；proposal 加 `*.jsonl` 的理由漏了 `perf-history`，见偏差记录。驳回 2 条：① OpenSpec 上游仓库 2026-11-13 在 v2.0.0 之后把版权行改成「Copyright (c) 2025 FISSION AI INC」，已发行的 npm 包到 2.0.0 为止仍是旧行，`NOTICE` 对仓库里由 1.2.0 生成的文件是对的；② `openspec/schemas/cordex-docs-first/templates/` 的 design、tasks 两份模板与 OpenSpec 原文逐字相同，但只有标题与占位注释，是空白表格，不算需要署名的实质部分 |

## 设计质量门

不触发：本变更只加许可文件、截图声明与忽略规则，不改界面规格、设计系统与样张

## 评审

评审：已确认 | 确认人：用户 | 日期：2026-11-14

说明：这次确认的范围有三样：上面四份文档的改动、rulings §4.28 全文，以及实现步要加的文件全文。实现步的文件是根 `LICENSE`、`NOTICE`，`design-language-v3` 下新建的 28 份 README（完整声明 1 份、短 README 27 份），两份已有 README 插入的声明段，以及 `.gitignore` 的 10 条。评审时按推荐定下的四处一并确认：编号前缀用 RC-；Google 要求的署名段只放在变更 `design-language-v3` 的 `benchmarks/master-view/web/README.md` 开头的声明里，页尾不再放一份；`batch3-review/` 的短 README 保留一段说明，交代那张 Figma 截图的来源；商标行按目录里截图所属的产品写。用户同时接受一处残余风险：Microsoft 要求提到产品时用全称，`benchmarks/master-view/desktop/README.md` 原有分析里写的是简称 PowerPoint；RC-3 定了原有分析不动，这次不改。

## 偏差记录

| 日期 | 发现 | 处理 | 是否重新评审 |
|---|---|---|---|
| 2026-11-14 | proposal「`.gitignore` 补 10 条」的会话记录一项说文档没登记要入库的 `.jsonl`，漏了 70-testing/09 §10：性能结果按 JSON Lines 追加到 `perf-history` 分支，并永久保留（12 §10）。JSON Lines 惯用 `.jsonl` 扩展名；这个分支若从 main 切出、结果文件用 `.jsonl`，会被 `*.jsonl` 忽略 | 改 proposal 这一项的括注，写明这一处与放行做法；design 风险一节同步。`.gitignore` 不变：`*.jsonl` 防的是会话记录误入库，这个风险照旧存在，`perf-history` 的写法在引入它的变更里定 | 否：忽略规则与 docs/ 都不变，只改提案里的理由说明 |
| 2026-12-10 | design 决策 6 与 tasks 4.2 定的核对方法「推送后用 `gh api` 读本分支的许可证识别结果」做不到：带 `ref` 的许可证接口对本分支、提交号与 PR #2 的两个引用都返回 404。同一接口对 cli/cli 的非默认分支能返回 MIT，对不存在的分支返回 404，可见 `ref` 参数是生效的。本仓库 main 还没有 `LICENSE`，据此判断 GitHub 不给未合入 main 的引用识别许可证 | 推送后改为与 GitHub 收录的 Apache-2.0 模板比对（结果见检查结果）；合入后读识别结果拆为 tasks 4.3，归档前做；design 决策 6 同步 | 否：只改本变更的核对方法，`LICENSE` 与 docs/ 都不变 |
