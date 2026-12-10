# 第三方截图声明

这里的第三方产品截图，版权和商标归各自的权利人，不在本仓库的 Apache-2.0 许可范围内。收录只为设计对照与评论，不表示任何厂商认可本项目，也不表示与本项目有关联。权利人可以要求从当前版本中删除。

Copyright and trademarks in the third-party product screenshots here belong to their respective owners, and the screenshots are not covered by this repository's Apache-2.0 license. They are included only for design comparison and commentary and do not imply that any vendor endorses or is affiliated with this project. Rights holders may request their removal from the current version.

## 范围

本变更有三处直接放着第三方产品截图（数目是 2026-11-12 的现状）：

- 本目录下 26 个目录：标杆原图 156 张，取自 Figma、Microsoft、Google、Apple、Pitch、Canva、Gamma 的官方帮助文档、官方博客、官网产品页、开发者文档与官方视频；其中 `batch3-review/figma-import-dialog.png` 是维护者提供的 Figma 截图。
- [`../screens/batch2-benchmark/`](../screens/batch2-benchmark/)、[`../screens/batch3-benchmark/`](../screens/batch3-benchmark/)：评审用的并排图 103 张，左半是标杆原图，右半是 Cordex 样张截图。
- [`../screens/master-view/bench/`](../screens/master-view/bench/)：标杆原图等比缩放后居中放进灰色画框、重存为 JPG 的副本 32 张。

这些目录各有一份 README，开头是与本文相同的两段文字，接着写本目录的出处与适用的厂商署名。

## 声明

这些截图的版权和商标归各自的权利人。它们不是本仓库的作品，不在本仓库 Apache-2.0 许可的范围内，本仓库也不对它们作任何授权。`sources.json` 与 README 里引用的帮助文档原文（都是短句）同样如此。

收录这些截图只为设计对照与评论：评审 Cordex 界面时与样张并排比较，并在文档里写明差异与取舍。这不表示任何厂商认可或赞助本项目，也不表示与本项目有任何关联。并排图右半的 Cordex 样张截图不在此列。

## 出处怎么查

- 原图：每张图的来源页、原图地址与检索日期记在所在目录的 `sources.json`。`batch3-review/figma-import-dialog.png` 是维护者提供的 Figma 截图，公开前已裁成只剩对话框，这一条只记提供日期。
- 画框副本：每张对应哪张原图，见 [`../screens/master-view/manifest.json`](../screens/master-view/manifest.json) 里该图的 `sourcePath`（路径相对本变更目录）；原图的出处再查原图所在目录的 `sources.json`。
- 并排图：看图上的标注，第 2 批写产品与帮助文章名，第 3 批写产品与界面位置；原图在 [`batch2/`](batch2/)、[`batch3/`](batch3/) 下与文件名前缀同名的目录。

## 删除请求

权利人认为某张图不应放在这里，可以在本仓库提 issue，写明文件路径。维护者核实后从当前版本删除；git 历史里的旧版本要另行改写历史才能清除。

## 厂商要求的署名

各条只适用括号里的目录，那些目录的 README 里写着同样的文字。

- Microsoft PowerPoint（[`master-view/desktop/`](master-view/desktop/)）与 Microsoft Excel 网页版（[`batch3-review/`](batch3-review/) 的 `microsoft365-web-export-submenu.png`）：Used with permission from Microsoft.
  - `master-view/desktop/` 的 `ppt-04` 至 `ppt-07` 是 Microsoft 官方培训视频的截帧，视频画面不在 Microsoft 的截图许可之内，这四张只按设计对照与评论使用。
  - [`../screens/master-view/bench/`](../screens/master-view/bench/) 里由 Microsoft PowerPoint 原图生成的 13 张画框副本（含 `ppt-05`、`ppt-07` 两张截帧）放大后放进了画框，那里不写上面这句，同样只按设计对照与评论使用。
- Canva（[`master-view/web/`](master-view/web/) 的 `canva-01` 至 `canva-04`、[`batch3-review/`](batch3-review/) 的 `canva-download-file-types.jpg`）：The Canva trademark is owned by Canva. This publication is not endorsed, sponsored, or otherwise approved by Canva or its brands.
- Google 开发者文档（[`master-view/web/`](master-view/web/) 的 `gslides-13-api-placeholder-inheritance.png`，原页 [Pages, Page Elements, and Properties](https://developers.google.com/workspace/slides/api/concepts/page-elements)）：Portions of this page are reproduced from work created and shared by Google and used according to terms described in the Creative Commons 4.0 Attribution License.
  - 这是 Google 要求附上的署名段，不表示这张图按 CC BY 4.0 授权：原页页脚写明页面内容按 CC BY 4.0 许可，但 Google 开发者站点政策说页内的图片、音视频除特别注明外不在许可范围内，原页对这张图没有另行注明。它同样适用上面的声明。

Google 产品截图、Figma、Apple、Pitch、Gamma 没有规定截图署名语，除下面的商标行外不另写。

## 商标

- Microsoft, Excel, and PowerPoint are trademarks of the Microsoft group of companies.（适用 `master-view/desktop/`、`batch3-review/`、`../screens/master-view/bench/`）
- Keynote is a trademark of Apple Inc., registered in the U.S. and other countries and regions.（适用有 Keynote 截图的目录：`batch2/` 的 `fidelity/`、`offline-conflict/`、`version-history/`，`batch3/` 的 `export/`、`import/`、`presence-scale/`、`present/`、`settings/`、`templates/`，`master-view/desktop/`，`../screens/batch2-benchmark/`、`../screens/batch3-benchmark/`、`../screens/master-view/bench/`）
- 其余产品名称和商标归各自的所有者。

## English summary

This change keeps screenshots of third-party products in three places (counts as of 2026-11-12): 156 original benchmark images in 26 directories under this directory; 103 side-by-side review images in `../screens/batch2-benchmark/` and `../screens/batch3-benchmark/`, whose left half is a benchmark image and whose right half is a Cordex mockup; and 32 framed copies of benchmark images in `../screens/master-view/bench/`. Copyright and trademarks in these screenshots belong to their respective owners. The screenshots are not the work of this repository, are not covered by its Apache-2.0 license, and no rights in them are granted here; the same applies to the short excerpts of help articles quoted in `sources.json` and the README files. They are included only for design comparison and commentary and do not imply endorsement by, sponsorship by, or affiliation with any vendor. Sources: `sources.json` in each directory of original images; `sourcePath` in `../screens/master-view/manifest.json` for the framed copies; the label on each side-by-side image. To request removal, open an issue in this repository with the file path; after checking, the maintainers remove the file from the current version (older versions stay in the git history unless the history is rewritten). The attributions and trademark notices required by vendors are listed above, each with the directories it applies to. The Microsoft permission statement does not cover `ppt-04` to `ppt-07` in `master-view/desktop/`, which are frames from Microsoft training videos, or the 13 framed copies of Microsoft images in `../screens/master-view/bench/`; these are included only for design comparison and commentary. The Google attribution for `gslides-13-api-placeholder-inheritance.png` does not mean that the image is licensed under CC BY 4.0, because Google's site policies exclude images on its pages from that license unless specifically noted.
