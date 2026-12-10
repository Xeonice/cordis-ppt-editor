# Design

## Context

docs-sync 评审 2026-11-14 通过。确认的范围有三样：四份文档的回写、rulings §4.28 全文，以及实现步要加的文件全文（见评审节的说明）。要加的文件与内容由 rulings §4.16 Q12、§4.28 RC-1…RC-3、RC-5…RC-7 与 proposal「`.gitignore` 补 10 条」决定，共三类：
- 根 `LICENSE`、`NOTICE`；
- `openspec/changes/design-language-v3/` 下 29 个截图目录的声明，新建 28 份 README，改 2 份；
- `.gitignore` 追加 10 条。

这些都不是源文件，不进 40-modules：`LICENSE`、`NOTICE` 早已登记在 40-modules/01 §4，`.gitignore` 已列在 30-architecture/02 §2，截图目录的 README 是说明文件（见 proposal「登记与实现步」）。本文件只记三件事：怎样写入、怎样核对、怎样合入。

## Goals / Non-Goals

**Goals:**
- 仓库根的 `LICENSE` 与 Apache-2.0 原文逐字相同，合入 main 后 GitHub 识别为 Apache-2.0。
- 每个直接放第三方截图的目录都有声明，开头两段与 RC-5 逐字相同，厂商署名只出现在 RC-6 列出的目录。
- `.gitignore` 的新规则生效，已跟踪的文件一个也不被忽略。

**Non-Goals:**
- 不动图片、`sources.json`、`manifest.json`，不改 `design-language-v3` 的 docs-sync 与评审行（RC-3）。
- 不做持续核对。以后新增的截图目录由 `gate-enforcement` 的 G3 按 RC-5 核对；本变更的核对脚本只用一次，不入库。
- 不加留给 `m0-*` 变更的忽略规则（`*.tsbuildinfo` 等，见 proposal）。

## Decisions

1. **声明文件由脚本从评审稿生成，不手抄。** 评审确认的稿有三份：完整声明、27 份短 README 的三种模板与逐目录表、两份已有 README 的插入段。一次性脚本按下面的顺序做，任何一步不符就停下、不写文件：
   - 从 rulings §4.28 RC-5 读出中英两段固定文字，断言每份稿的开头两段与它逐字相同；
   - 按逐目录表填模板，生成 27 份短 README；
   - 把生成结果与稿里两份填好的示例逐字比对；
   - 写入前断言目标文件不存在、所在目录里确有图片。

   写完再按目录扫一遍：`benchmarks/` 下每个放图的目录与 `screens/` 下三个标杆目录各有一份 README；`screens/` 的其余目录放的是 Cordex 样张截图，不加。
2. **两份已有 README 只插入、不改原文。** 插入点固定在一级标题与原有第一个引用块（`> 2026-10-28 …`）之间，前后各空一行。脚本先断言这三行的现状，写完用 `git diff` 核对只有新增行。固定文字在这两份里写在引用块中，每行多一个「> 」前缀，所以 `gate-enforcement` 的 G3 认声明时要先去掉前缀再比对。这一条在它进入文档步时写进 80-process/03 的 G3 判定。
3. **`LICENSE` 逐字节照抄 apache.org 的 `LICENSE-2.0.txt`。** 用 2026-11-12 下载留存的原文，写入后再与 apache.org 现行文件比对 sha256。附录里的样板不填版权人，末尾也不追加别的内容：版权行写在 `NOTICE`（RC-7），而 GitHub 识别许可证靠比对全文，改动越多越可能认不出。
4. **`NOTICE` 写成纯文本**：UTF-8、LF 换行、每行不超过 78 列、末尾一个换行；Paweł 的「ł」照上游版权行原样保留。核对三项：
   - 五个版权行与上游许可文件逐字一致；
   - 文中列出的路径都存在；
   - shadcn 组件数（45）与 Tabler 字形数（5）与 RC-7 一致。
5. **`.gitignore` 追加在原有 5 条之后。** 四组规则各带一行中文注释，共 14 行；原有 5 条不动，顺序不变。放行规则 `!.env.example` 写在 `.env.*` 之后，因为 gitignore 里后写的规则优先。核对四项：
   - `git ls-files -ci --exclude-standard` 为空，已跟踪的文件一个也没被忽略；
   - 逐条造临时路径，用 `git check-ignore -v --no-index` 看命中的规则；
   - `apps/web/.env.example`、`.claude/settings.json`、`LICENSE`、`NOTICE` 不被忽略；
   - 在有本机文件的主工作区，用新旧两份规则各跑一次 `git ls-files -o -i --directory --exclude-from=<规则文件>`，确认新规则只多忽略预期的本机文件（worktree 里没有本机文件，前后对比说明不了问题）。
6. **提交与合入在用户要求时做。**
   - 提交前查 `debugger`，按内容拆成五组：四份文档的回写；变更容器；根许可文件；截图声明；忽略规则。
   - 推 `change/public-repo-compliance` 并开 PR，正文首行 `Change: public-repo-compliance`。
   - 推送后把 `LICENSE` 与 GitHub 收录的 Apache-2.0 模板（`gh api licenses/apache-2.0`）比对；合入 main 后再用 `gh api` 读仓库的许可证识别结果，`spdx_id` 应为 `Apache-2.0`。推送后直接读本分支的识别结果做不到：带 `ref` 的许可证接口对本分支与 PR 引用都返回 404（2026-12-10 实测，见 docs-sync 偏差记录）。
   - 合并由用户做；按 RC-4，要在 `gate-enforcement` 进入文档步之前合入。

## Risks / Trade-offs

- [固定文字共有 31 份：29 个截图目录各一份，`benchmarks/README.md` 的完整声明一份，加 rulings 一份] → 要改只能先改 RC-5，再同步全部副本。`gate-enforcement` 的 G3 落地前没有自动核对，这次由一次性脚本断言逐字相同。
- [完整声明里的图片数是 2026-11-12 的数] → 原文写明了日期，以后增删图片不必改数字；新增目录照 RC-3 放声明。
- [`*.jsonl`、`*.env`、`.npmrc` 不带路径，任何层级都生效] → 以后要入库同名文件的变更自己补放行规则（proposal 已写）。已知的一处：70-testing/09 §10 把性能结果按 JSON Lines 追加到 `perf-history` 分支，这个分支若从 main 切出、文件又用 `.jsonl`，结果会被 `*.jsonl` 忽略，`git add -A` 不报错也不暂存；引入它的变更补放行规则，或用不带这份 `.gitignore` 的孤儿分支。
- [`desktop/README.md` 原有分析用简称 PowerPoint，Microsoft 要求用全称] → RC-3 定了原有分析不动，用户评审时接受了这一处（见 docs-sync 评审节的说明）。
- [插入引用块后，两份已有 README 的行号后移] → 全仓检索过，没有按行号引用这两份文件的地方；标题没变，锚点链接不受影响。
