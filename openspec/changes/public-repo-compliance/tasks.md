# Tasks

## 1. 根许可文件

- [x] 1.1 新建根 `LICENSE`：逐字节照抄 apache.org 的 `LICENSE-2.0.txt`，附录样板不填（依据：docs/00-charter/rulings-2026-09-14.md §4.16 Q12、§4.28 RC-1；docs/40-modules/01-tooling-and-governance.md §4 已登记、§5.1；验证：sha256 为 `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30`，与 apache.org 现行文件相同）
- [x] 1.2 新建根 `NOTICE`，照评审确认的全文写入（依据：rulings §4.28 RC-2、RC-7；docs/40-modules/01-tooling-and-governance.md §4 已登记；验证：UTF-8、LF、每行不超过 78 列、末尾一个换行；五个版权行与上游许可文件逐字一致；文中路径都存在；`components/ui/` 下 45 个组件、`FileTypeIcon.tsx` 里 5 个 Tabler 字形）

## 2. 截图声明

- [x] 2.1 新建完整声明 `openspec/changes/design-language-v3/benchmarks/README.md`（依据：rulings §4.28 RC-3、RC-5、RC-6；验证：开头两段与 RC-5 逐字相同；`python3 docs/_tools/check-links.py <文件>` 0 失配）
- [x] 2.2 新建 27 份短 README：原图目录 24 份、画框副本目录 1 份、并排图目录 2 份（依据：同上；验证：生成脚本断言开头两段与 RC-5 逐字相同，生成结果与评审稿的两份示例逐字相同；厂商署名只出现在 RC-6 列出的目录；29 个截图目录各有一份 README；`check-links.py` 0 失配）
- [x] 2.3 `benchmarks/master-view/web/README.md`、`desktop/README.md` 的一级标题下插入声明引用块（依据：rulings §4.28 RC-3；验证：`git diff` 只有新增行，原有分析未改；`check-links.py` 0 失配）
- [x] 2.4 核对没有改动图片、`sources.json`、`manifest.json` 与 `design-language-v3` 的 docs-sync（依据：rulings §4.28 RC-3；验证：`git status` 在 `openspec/changes/design-language-v3/` 下只有 28 个新文件与 2 个改动的 README）

## 3. 忽略规则

- [x] 3.1 `.gitignore` 在原有 5 条之后追加 10 条规则与 4 行注释（依据：proposal「`.gitignore` 补 10 条」；rulings §4.15 Q9；docs/30-architecture/02-layering-and-packages.md §2；验证：`git ls-files -ci --exclude-standard` 为空；逐条用 `git check-ignore -v --no-index` 核对命中的规则；`apps/web/.env.example`、`.claude/settings.json`、`LICENSE`、`NOTICE` 不被忽略；在有本机文件的主工作区，用新旧两份规则各跑一次 `git ls-files -o -i --directory --exclude-from=<规则文件>`，新规则只多出预期的本机文件）

## 4. 收尾

- [x] 4.1 全部检查复跑，结果写入 docs-sync「检查结果」（依据：docs/80-process/03 §1；验证：全过或按棘轮通过）
- [x] 4.2 推送后核对 `LICENSE` 能被 GitHub 识别为 Apache-2.0（依据：rulings §4.28 RC-1；验证：GitHub 用 Licensee 把 `LICENSE` 与它收录的许可证模板比对；`gh api licenses/apache-2.0` 返回的模板正文与本分支的 `LICENSE` 只差首尾空行，其余 201 行逐字相同。原定的「读本分支的识别结果」做不到：带 `ref` 的许可证接口对本分支与 PR 引用都返回 404，见 docs-sync 偏差记录 2026-12-10）
- [ ] 4.3 合入 main 后复核 GitHub 的识别结果，归档前做（依据：同上；验证：`gh api repos/Xeonice/cordis-ppt-editor/license` 返回的 `license.spdx_id` 为 `Apache-2.0`）
