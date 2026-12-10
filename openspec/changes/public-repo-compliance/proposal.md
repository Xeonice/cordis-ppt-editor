# Proposal

级别：L2
依赖：dev-process、design-language-v3、prd-v3-current

## Why

仓库 2026-11-12 改写历史后已经公开。公开前审计列出的合规缺口里，有四项当天没做：仓库根没有 LICENSE 与 NOTICE——Apache-2.0 早已裁决（rulings §4.16 Q12），但落点原定随 M0 骨架，在那之前公开等于保留所有权利，GitHub 也认不出许可证；保留下来的 291 张第三方产品截图没有任何版权声明，Microsoft、Canva、Google 开发者文档要求的署名也没写；playground 复制的 shadcn/ui 组件与三套图标、`.claude/` 下由 OpenSpec 生成的技能与命令都是 MIT 内容，全仓没有一份 MIT 许可全文；`.gitignore` 只有 5 条，`.env`、`.npmrc`、`.claude/settings.local.json` 都不会被忽略，公开仓库误提交一次就外泄。用户当天选择另开这个小变更、公开后马上做（待裁决第 1 题）。

## What Changes

- **根 `LICENSE`**：新增，内容是 Apache License 2.0 原文（apache.org 的 `LICENSE-2.0.txt`），逐字照抄、不追加别的许可，这样 GitHub 能识别为 Apache-2.0。这把 rulings §4.16 Q12「根 LICENSE/NOTICE（M0 骨架）」的落点提前到现在；可发布包的 `license` 字段与包模板（40-modules/01）仍随 M0 骨架，不变。
- **根 `NOTICE`**：新增。它是 Apache-2.0 §4(d) 规定再分发时须随附的归属声明，用英文写（许可原文与厂商规定的署名都是英文）。分三段：
  1. 版权行：`Cordex` 与 `Copyright 2026 The Cordex Authors`（第 2 题；具体作者以 git 提交记录为准，不另建 AUTHORS 文件）。
  2. 第三方截图：一段话按目录模式说明——`openspec/changes/` 下各变更的 `benchmarks/` 目录，以及 `screens/` 下放标杆并排图、画框副本的目录（变更归档后在 `openspec/changes/archive/` 下），含第三方产品截图，版权和商标归各自的权利人，不在 Apache-2.0 许可范围内；声明与出处见这些目录里的 README 与 `sources.json`。不写具体路径，变更归档、目录整体搬走后照样成立。
  3. 第三方代码（MIT），见下一条。

  不写 rulings §4.21 待裁项 T-01 说的 CC-BY 数据包署名：caniuse-lite 只是 playground 锁文件里登记的依赖，包本身不入库，spdx-exceptions 也不在仓库里，仓库本身不分发这两个数据包。T-01 不受本变更影响，照原定在 M0 骨架落地前裁决，署名写进哪份 NOTICE 随它定。
- **MIT 署名**：写进 NOTICE 第三段，逐项写名称、版权行与它在仓库里的位置，后面附一份 MIT 许可全文（下面五个上游的 MIT 许可条款正文相同，只是版权行不同，已逐份核对）：
  - shadcn/ui（Copyright (c) 2023 shadcn）：`docs/20-design/playground/src/components/ui/` 下由 shadcn CLI 复制的 45 个组件；
  - Tabler Icons 3.49.0（Copyright (c) 2020-2026 Paweł Kuna）：playground `src/v3/kit/FileTypeIcon.tsx` 里照抄的 5 个字形；
  - Phosphor Icons core 2.1.1（Copyright (c) 2023 Phosphor Icons）与 Bootstrap Icons 1.13.2（Copyright (c) 2019-2024 The Bootstrap Authors）：playground `src/v3/scenarios/export/fileTypeIcons.tsx` 里照抄的字形；
  - OpenSpec（Copyright (c) 2024 OpenSpec Contributors）：`.claude/commands/opsx/` 与 `.claude/skills/openspec-*/` 下由 OpenSpec 1.2.0 生成的 8 个文件。它不在 playground 里，但公开前审计把它和上面几项列为同一个缺口（复制了 MIT 内容、没有许可全文），义务相同，一并写上。NOTICE 里这一项按目录写（`.claude/` 下由 OpenSpec 生成或改编的技能与命令），不写版本与个数，`gate-enforcement` 刷新 opsx 文件、新建改编自 OpenSpec 的 `cordex-*` 技能后照样成立，不用再改。

  写在 NOTICE、不在 playground 里另放许可文件：做法与 50-frontend/17 已定的一致（内置的 Tabler 原件在发布物 NOTICE 里保留版权行与 MIT 全文），也不用在设计线目录里增加文件。三个图标文件头里已有的出处与版权行不动。playground 的复制件 M2 迁入 ui-react 之后，产品包怎样署名照 50-frontend/17 与 ADR-0049 执行，不在本变更。
- **截图声明**：给保留下来的第三方产品截图加声明（来自第三方教程站的 10 张，以及由其中 7 张生成的画框副本，已在公开前删去）。现状（2026-11-12）：29 个目录直接放着第三方截图，共 291 张，都在 `openspec/changes/design-language-v3/` 下——`benchmarks/` 下 26 个目录的标杆原图 156 张，`screens/batch2-benchmark/` 与 `screens/batch3-benchmark/` 的并排图 103 张（左半是标杆原图，右半是 Cordex 样张），`screens/master-view/bench/` 的画框副本 32 张；`docs/` 里没有第三方图。放法见第 3 题（每个截图目录一份），内容不随放法变：
  - 固定文字：每份声明都以同一段文字开头，各处逐字相同，写通用声明的要点（版权和商标归原权利人、不在 Apache-2.0 许可内、只用于设计对照与评论、不表示厂商认可或与本项目有关联、权利人可要求从当前版本删除），附英文。这段文字与下面各厂商署名的原文记入 §4.28，作为唯一出处。`gate-enforcement` 第 10 题已定以后的标杆截图目录照本变更定的文字与放法放声明，它的 G3 按这段文字认声明。
  - 通用声明：这些截图的版权和商标归各自的权利人，不是本仓库的作品，不在 Apache-2.0 许可范围内，本仓库不对它们作任何授权；收录只为设计对照与评论，不表示任何厂商认可或赞助本项目，也不表示与本项目有关联；`sources.json` 与 README 里引用的帮助文档原文（都是短句）同样如此。出处：原图看同目录的 `sources.json`（来源页、原图地址、检索日期；`batch3-review/figma-import-dialog.png` 是维护者提供的 Figma 截图，公开前已裁成只剩对话框，这一条只记提供日期）；画框副本看 `screens/master-view/manifest.json` 里该图的 `sourcePath`；并排图看图上的标注（第 2 批写产品与帮助文章名，第 3 批写产品与界面位置），原图在 `benchmarks/batch2/`、`benchmarks/batch3/` 的同名目录。权利人认为某张图不应放在这里，可以在本仓库提 issue 写明文件路径，维护者核实后从当前版本删除；git 历史里的旧版本要另行改写历史才能清除。中文正文后附一段英文摘要。
  - 厂商要求的署名，各自注明适用的目录（按第 3 题的放法，只写在这些目录里）：
    - Microsoft（`benchmarks/master-view/desktop/`、`benchmarks/batch3-review/`）：写「Used with permission from Microsoft.」，产品名用全称（Microsoft PowerPoint、Microsoft Excel 网页版）。其中 `ppt-04` 至 `ppt-07` 是官方培训视频的截帧，视频画面不在 Microsoft 的截图许可之内，声明里单独注明它们只按对照与评论使用。`screens/master-view/bench/` 里由 Microsoft 原图生成的 13 张画框副本（含 `ppt-05`、`ppt-07` 两张截帧）放大后居中放进灰色画框、重存为 JPG；Microsoft 的条件是除缩放外不得改动截图，加画框算不算改动拿不准，所以那里不写这句，同样注明只按对照与评论使用。
    - Canva（`benchmarks/master-view/web/` 的 4 张、`benchmarks/batch3-review/` 的 1 张）：附 Canva 商标政策规定的免责声明原文。
    - Google 开发者文档的 `gslides-13`（在 `benchmarks/master-view/web/`）：附 Google 给定的署名段，并链回原页。原页页脚写明页面内容按 CC BY 4.0 许可，但 Google 开发者站点政策另说页内图片除特别注明外不在许可内，所以不写成「本图按 CC BY 4.0 授权」，它同样适用通用声明。
    - 商标行：Microsoft 的商标脚注、Apple 的 Keynote 商标归属句；其余产品名称和商标归各自的所有者。Google 产品截图、Figma、Apple、Pitch、Gamma 没有规定截图署名语，除这两句商标行外不另写。
  - 只加声明文字：不动图片、`sources.json` 与 `manifest.json`，也不改 design-language-v3 的 docs-sync 与评审行。声明里的链接只用变更目录内的相对路径，design-language-v3 归档、整体搬走后不会断。
- **`.gitignore` 补 10 条**（9 条忽略、1 条放行），原有 5 条不动：
  - 机密与凭据：`.env`、`.env.*`、`!.env.example`（写在 `.env.*` 之后，放行 40-modules/11 登记要入库的 `apps/web/.env.example`）、`*.env`（60-backend/17 的 compose 用 `server.env`、`web.env` 放部署配置，§10 要求它们与机密目录一同离线保管，前两条匹配不到；口令、密钥这些机密本身按 §6 只从文件读，放在 compose 旁的 `./secrets/`，那条忽略规则等部署文件入库的变更连同 compose 一起加）、`.npmrc`（只放鉴权、不入库，30-architecture/02 §2、rulings §4.15 Q9）。
  - Claude Code 的本机文件：`.claude/settings.local.json`（个人的权限与环境设置；共享的 `.claude/settings.json` 照常入库）、`.claude/worktrees/`（这个目录已经存在；不忽略时 `git add -A` 会把里面的 worktree 当作嵌入仓库加进提交）。
  - 会话记录：`*.jsonl`（Claude Code 会话记录的格式，含完整对话与本机路径，公开前审计列过；仓库里现在没有 `.jsonl` 文件。文档里要入库的 JSON Lines 只有一处：70-testing/09 §10 把性能结果追加到 `perf-history` 分支，没定文件扩展名，也没定分支怎么建；引入它的变更若用 `.jsonl`、分支又带着这份 `.gitignore`，自己补放行规则）。
  - 本机工具产物：`__pycache__/`（换一个 Python 跑门禁脚本，就会在 `docs/_tools/` 下生成，还会被 G1–G3 算作本分支改动）、`*.bundle`（迁移仓库用的 git bundle；改写前的包里还留着已清掉的内容）。
  - 在只读仓库的克隆里逐条实测：新规则都生效；已跟踪的 1830 个文件没有一个被新规则忽略；要入库的 `apps/web/.env.example`、`.claude/settings.json`、`LICENSE`、`NOTICE` 不受影响。
  - 这次不加：`*.tsbuildinfo`（playground 有两份已跟踪，加了就得取消跟踪，留给把 playground 并入根 workspace 的 `m0-monorepo-skeleton`）；`test-results/`、`coverage/`、`.turbo/`、`.pnpm-store/`、`*.har` 等由引入对应工具的 `m0-*` 变更连同配置一起加；`.idea/`、`.vscode/` 这类个人编辑器目录建议各自放进全局忽略。新规则除 `.claude/` 下两条外都不带路径，任何层级都生效：以后要入库同名夹具的变更（如 40-modules/01 §9 lockfile-guard「`.npmrc` 含非鉴权设置」的反例若用夹具文件）自己补放行规则。
- **文档回写**（「其他」线，四份文档；本变更覆盖已有裁决的落点，按 80-process/01 §6 在 rulings 另记一节）：
  - rulings：新开 §4.28「公开后的合规项」，记本变更第 1–4 题的裁决（「另开小变更」以这里为准；「移除教程站图」属公开前处置，由 `gate-enforcement` 的 §4.27 记，这里只写一句背景、不另立条目，它写到合规项时引用 §4.28）、截图声明的固定文字与各厂商署名的原文，以及第 4 题定的合入先后（见「合入时机与先后」）；「被修订的既有口径」表登记 §4.16 Q12 落点的修订（根 LICENSE、NOTICE 由本变更在仓库公开后落地；包模板与可发布包的 `license` 字段仍随 M0 骨架）；§4.16 Q12 行末加修订注记（照 §4.25 的注记写法）；状态头追加一条。用 §4.28 是因为 §4.27 已留给 `gate-enforcement`；本变更先合时，文件里暂时是 §4.26 后面接 §4.28，文档引用检查只核对被引用的小节存在，不受影响；本变更写进 `docs/` 的文字不引用 §4.27（提到公开前处置时写变更 id，不写节号）。
  - 40-modules/01：§5.1 表前说明补一句「两个文件已由本变更落地，NOTICE 另写仓库内第三方材料的声明」；§11 第 1 步与图 11-1 去掉 LICENSE、NOTICE，免得 `m0-monorepo-skeleton` 照这一步再建一次；状态头。§4 目录树早已登记这两个文件，不新增登记。
  - 30-architecture/02：§2 根目录树的 LICENSE 一行由「待决 A-7（建议 Apache-2.0）」改为 Apache-2.0 全文，下面补一行 NOTICE（以 40-modules/01 §4 为准，这里只做对齐）；状态头。
  - 30-architecture/README：§4 待决事项 A-7 照 A-1、A-2 的写法结案（Q12 早已裁决，根文件已落地）；状态头。
  - 不改：章程 §10 Q12（只写了已裁决，没写落点）；PRD 05 M4 发布前检查第 3 条与 EM-16 的验收（条文照样成立，根文件只是提前就位）；80-process（标杆截图今后怎样入库归 `gate-enforcement` 第 10 题）。改完跑 G4、G5、G7，40-modules/01 加跑 validate-module，图 11-1 加跑 mermaid lint。
- **登记与实现步**：LICENSE、NOTICE 已在 40-modules/01 §4 目录树登记；`.gitignore` 是已有文件，30-architecture/02 §2 已列；截图目录里的 README 是变更目录里的说明文件、不是源文件，不进 40-modules（同目录的 `sources.json` 也没登记）。都不需要新登记。这些文件在评审通过后的实现步添加，逐个列进 tasks，加完用 `git check-ignore` 与 `git ls-files -ci --exclude-standard` 复核；docs-sync 的回写记录只登记上面四份 `docs/` 文档。NOTICE 与截图声明的全文放进评审摘要，由用户确认。
- **合入时机与先后**：初始化 PR 已于 2026-11-12 合入 main（`gate-enforcement` 第 3 题，合并提交 `ea84e8c`），从 main 拉 `change/public-repo-compliance`，在单独的 worktree 里做，免得工作区里还没提交的 `gate-enforcement` 目录进入同一个检出。两者的 `created` 都是 2026-11-12，现行 G3 同一天按 id 字母序判先后，本变更算后开的：两者的回写记录一旦出现在同一个检出里，本变更的 G3 就要求写「依赖：gate-enforcement」，对方在依赖行写上本变更也不能代替（在克隆里实测过）；按 80/01 §7 还要等它先合，与用户要的「公开后马上做」相反。所以本变更须在 `gate-enforcement` 进入文档步、写回写记录之前合入，这是对 80/01 §7「先开的合入后再合」的一次例外：那时它还没有回写记录，G3 不要求本变更写它，依赖行不写 `gate-enforcement`；它随后把本变更补进自己的依赖行（同它提案里「与 public-repo-compliance 的先后」一条），手工合并 rulings、40-modules/01 状态头同一行的文本冲突，把 §4.27 插在 §4.28 前面。`gate-enforcement` 等本变更合入后才进入文档步、写回写记录；本变更若不能在那之前合入，先回到用户重新确认先后，不自行改为它先合。这个先后用户 2026-11-12 已确认（第 4 题），记入 §4.28。合入后 GitHub 才会在 main 上认出 Apache-2.0。
- **不在本变更**：标杆截图今后怎样入库（`gate-enforcement` 第 10 题；本变更只给现有目录补声明，定下的文字与放法供它沿用）；可发布包的 `license` 字段、包模板与发布物的第三方 NOTICE（M0 骨架、50-frontend/17、ADR-0049）；`*.tsbuildinfo` 取消跟踪（`m0-monorepo-skeleton`）。

## 需求编号

无：不增删改 PRD 需求。EM-16 验收与 PRD 05 M4 发布前检查第 3 条里的「根 LICENSE / NOTICE」随本变更提前就位，条文不变。相关 rulings：§4.16 Q12（落点由本变更修订）、§4.15 Q9（`.npmrc` 只放鉴权）；本变更的裁决记入新开的 §4.28。

## 文档影响矩阵

| 线 | 表态 | 说明 |
|---|---|---|
| 产品 | 不涉及：不增删改需求，PRD 05 M4 发布前检查第 3 条与 EM-16 验收的条文照样成立 | 已核对两处原文：「可发布包 `license: Apache-2.0`，根 LICENSE / NOTICE 就位」与「根 `LICENSE` + `NOTICE`，可发布包 `license: Apache-2.0`」；根文件只是提前就位，可发布包仍随 M0 骨架与 M4 发布 |
| 设计 | 不涉及：不改界面、样张与设计系统，也不在 `docs/20-design/` 下增改文件 | MIT 署名写在根 NOTICE，不在 playground 里加文件；截图声明放在 `openspec/changes/design-language-v3/` 的截图目录里，不改设计文档；设计质量门不触发 |
| 前端 | 不涉及：50-frontend 不写仓库根的许可文件与忽略规则 | 50-frontend/17 里发布物 NOTICE 的做法（内置源码保留版权行与 MIT 全文）不变，本变更的 MIT 署名照这个做法写 |
| 后端 | 不涉及：不改服务端与部署文档 | `.gitignore` 新增的 `*.env` 只是不让 60-backend/17 compose 用的 `server.env`、`web.env` 误入库，不改它们的内容与用法 |
| 测试 | 不涉及：不改测试设计 | `.gitignore` 规则与许可文件的核对是实现步的一次性检查，写在 tasks |
| 其他 | 需更新 | rulings：状态头、§4.16 Q12 行的修订注记、新开 §4.28（含「被修订的既有口径」）；40-modules/01：状态头、§5.1 表前说明、§11 第 1 步与图 11-1；30-architecture/02：状态头、§2 根目录树的 LICENSE 一行并补 NOTICE 一行；30-architecture/README：状态头、§4 待决事项 A-7。章程、PRD 与 80-process 不改。仓库根的 `LICENSE`、`NOTICE`、`.gitignore` 与截图目录里的声明在评审后的实现步添加，记在 tasks，不进回写记录 |

## 待裁决

1. 公开后的合规项放在哪里做 → 已裁决：另开小变更 `public-repo-compliance`，公开后马上做（2026-11-12，用户在选项中选「另开小变更（推荐）」）。选项原文：「开一个 public-repo-compliance 变更，公开后马上做：LICENSE 与 NOTICE 提前落地（修订 Q12 的落点）、截图声明、MIT 署名、.gitignore。内容少，很快能评审。以后标杆截图存放在哪里的规则，并入 gate-enforcement 的设计质量门修改。」后一句即 `gate-enforcement` 第 10 题。同一天用户对第三方截图选了「移除教程站图」（原文：「这次改写顺带删掉来自第三方教程站的 10 张及其并排图，同步改 sources.json 与 docs-sync 引用；官方帮助文档的图保留并加声明。」），已在改写历史时执行：删去 10 张原图与由其中 7 张生成的画框副本。本变更只给保留下来的图补声明。Apache-2.0 本身早已裁决（rulings §4.16 Q12），不再讨论。
2. NOTICE 里的版权人写谁 → 已裁决：`Copyright 2026 The Cordex Authors`（2026-11-12，用户在「项目作者统称 / GitHub 账号名 / 真实姓名」中选「项目作者统称（推荐）」）：NOTICE 第一段是版权行（40-modules/01 §4 登记为「Cordex 版权行 + 第三方归属」），文档里原先没定权利人写什么名字；这一行随仓库公开，别人再分发时须原样保留。具体作者以 git 提交记录为准，不另建 AUTHORS 文件（Go 的写法：只写 The Go Authors，2022 年起删了 AUTHORS 文件、以提交记录为准）。不出现个人名字，以后接受外部贡献或转到组织名下都不用改。裁决记入 §4.28，作为这一写法的唯一出处。未采用：`Copyright 2026 Xeonice`（GitHub 账号名，与提交作者一致，但转到组织名下或有了外部贡献者时要改这一行）；本人的真实姓名（会随仓库公开，与改写历史时清掉个人信息的做法相反）。
3. 截图声明放在哪里 → 已裁决：每个截图目录一份（2026-11-12，用户在「每个目录一份 / 只放顶层两份 / 已有 README 不改」中选「每个目录一份（推荐）」）：声明的内容见 What Changes「截图声明」，不随放法变。29 个目录直接放着第三方截图（`benchmarks/` 下 26 个、`screens/` 下 3 个），只有 `benchmarks/master-view/web/`、`benchmarks/master-view/desktop/` 两个目录已有 README（内容是标杆分析）；GitHub 打开目录时只显示 README.md，Microsoft 要求附注一句话，Canva 要求声明写在图下方。放法：完整声明只写一份，新建 `benchmarks/README.md`；另外 27 个目录各新建一份几行字的 README：开头是固定文字，接着一句出处（原图、画框副本、并排图三种目录各用一种固定写法），再链到完整声明；厂商署名另起一段，只写在用到其截图的目录。`web/`、`desktop/` 两份已有 README 在标题下加一段引用，内容同短 README，原有分析不动。共新建 28 个文件、改 2 个。这也是以后的规则：`gate-enforcement` 第 10 题已定以后新增的标杆截图目录照这里的放法放声明，它的 G3 按固定文字核对。本项在 design-language-v3 回写记录登记过的 3 个目录里加文件，并改它登记过的 2 份 README，但不动它的图片、`sources.json`、docs-sync 与评审行；实测它自己的 G3 照样通过，`openspec validate` 也不受影响。依赖行本来就要写 design-language-v3（rulings 等四份文档也和它重叠），不因放法改变。`gate-enforcement` 第 6 题已定的评审时效只看该变更自己分支上的提交，别的变更后来改到同一文件不算，所以改这 2 份 README 不会让 design-language-v3 重新评审。未采用：只在 `benchmarks/` 和 `screens/` 顶层各放一份（进到具体目录看不到声明，厂商要求的署名离图片远）；同本项但两份已有 README 不改、旁边另放 `NOTICE.md`（GitHub 目录页不显示它，这两处的声明不点开看不到，文件名也和其余 27 个目录不一致）。
4. 与 `gate-enforcement` 的合入先后 → 已裁决：本变更先合入（2026-11-12，用户在「合规先合 / 按规则，门禁先合」中选「合规先合（推荐）」）：两者的 `created` 都是 2026-11-12，现行 G3 对同一天开出的按 id 字母序排先后，本变更算后开的，按 80/01 §7 本该等 `gate-enforcement` 先合入，与「公开后马上做」相反。所以本变更在 `gate-enforcement` 进入文档步、写回写记录之前合入，这是对 80/01 §7「先开的合入后再合」的一次性例外，记入 §4.28；做法与它随后要做的见 What Changes「合入时机与先后」。rulings 预留的小节号不变（`gate-enforcement` §4.27、本变更 §4.28），`gate-enforcement` 合入前 main 上暂缺 §4.27。未采用：按规则等 `gate-enforcement` 先合入（它要改脚本、hooks、CI 与多份流程文档，要几天到几周，这段时间仓库根没有许可证文件，第三方截图也没有版权声明）。
