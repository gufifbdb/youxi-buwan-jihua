# 游戏补完计划

PC 游戏中文支持、DualSense（DS5）体验与 HDR 支持资料索引，可按游戏名查找中文补丁、原生手柄支持、HDR 修复和相关 MOD。条目提供原作者或官方来源链接；本项目不托管游戏或 MOD 文件。

## 在线查看

打开 [游戏补完计划在线目录](https://gufifbdb.github.io/youxi-buwan-jihua/)，可搜索游戏名、别名、MOD 名称和作者，切换中文支持、DS5 支持或 HDR 支持分类，并按 A–Z 首字母筛选子类。

## 离线查看

1. 在 [GitHub 仓库](https://github.com/gufifbdb/youxi-buwan-jihua)选择 **Code → Download ZIP**，下载并解压。
2. 双击解压目录中的 `index.html`，即可在浏览器中离线浏览；无需安装依赖或启动服务器。

## 本地构建

修改资料或页面后，需要 Node.js 20 或更新版本。在项目根目录运行：

```powershell
node scripts/build.mjs
```

命令会根据 `data/catalog.json` 和 `site/` 中的页面文件重新生成根目录 `index.html`。

## 资料与贡献

游戏资料保存在 `data/catalog.json`。DS5 的自适应扳机与触觉反馈分别记录；只有来源明确说明时才标为支持或不支持。收录范围、字段规则和投稿要求见 [`CONTRIBUTING.md`](CONTRIBUTING.md)。欢迎通过 [Issue](https://github.com/gufifbdb/youxi-buwan-jihua/issues) 提供线索，或提交 [Pull Request](https://github.com/gufifbdb/youxi-buwan-jihua/pulls)。

HDR 支持目前收录 [RenoDX Mods wiki](https://github.com/clshortfuse/renodx/wiki/Mods) 主表中确认可用（Status 为绿色勾选）的 PC 游戏条目，作者名直接取 Maintainer 列；试验中的条目、通用引擎兼容表、Related Mods 与已废弃 mod 不在收录范围。

HDR 条目的游戏名优先采用官方或 Steam 简体中文名，缺失时采用可信百科或游戏库常用译名；官方中文名中的拉丁字母、缩写、数字或罗马数字可保留，英文原名和旧称保留在搜索别名中。条目含 Nexus Mods 链接时，资料名称 `title` 使用 N 网发布页的 MOD 原名；没有 N 网链接、仅以 RenoDX wiki 等为来源时保留 `RenoDX HDR`。RenoDX wiki 中下载入口只有 Discord 邀请链接的条目，会同时列出 GitHub wiki 页面链接和 Discord 邀请链接，并在 `HDR 支持` 标签后标注“仅Discord邀请链接，需自行注册下载”。

MOD 名称在页面统一显示为「中文名 (英文原名)」：原发布页名称保留在 `title` 字段并用于括号展示与检索，中文展示名写入可选字段 `titleZh`；品牌词、平台名与技术缩写（如 RenoDX、DualSense、HDR、DLSS）保留原文，不添加来源未说明的功能或版本信息。发布页原名本身为中文或仅为品牌名（如 `RenoDX HDR`）的条目不重复括号。MOD 中文名与英文原名均可搜索。

中文补丁和翻译修正卡片统一显示 **中文支持** 标签；DS5 条目沿用 **DS5 原生支持** 或 **DS5 MOD 支持** 标签；HDR 条目显示 **HDR 支持** 标签。全部列表、分类列表和搜索结果均保留类型标记。

## 许可

项目代码与文档采用 MIT 许可（见 [`LICENSE`](LICENSE)）；项目自编目录说明按有限权利范围采用 CC BY 4.0（见 [`LICENSE-DATA.md`](LICENSE-DATA.md)）。这些许可不覆盖第三方游戏、MOD 文件、图片或其他材料。
