# Dark 2026 by wangxdmm

由 **wangxdmm** 维护的 VS Code 深色主题，基于 Microsoft 的 **2026 Dark**，提供四个可切换的版本：

- **Dark 2026 wangxdmm**：保留原版界面配色，将原先使用 `#ff7b72` 的关键字等语法颜色改为原类型色青绿 `#4EC9B0`，类型名改为雾蓝 `#A5B8CC`，并同步类型语义高亮。
- **Dark 2026 Kanagawa wangxdmm**：基于 2026 Dark 界面，将原版中性深灰背景轻微提亮，采用 Kanagawa 的代码文字、语法高亮、语义高亮、括号层级及活动括号引导线配色，并保留上游粗体、斜体等样式。
- **Dark 2026 Kanagawa Soft wangxdmm**：沿用 Kanagawa 版本的代码配色，参考 Vitesse Dark Soft 并略微压深，采用 `#1F1F1F` 编辑区、侧栏和终端背景，搭配 `#262626` 当前行及浮层背景和中性灰边框。
- **Dark 2026 Kanagawa Deep wangxdmm**：沿用 Kanagawa 版本的代码配色，背景及配套边框恢复为 VS Code 2026 Dark 原版：编辑区 `#121314`、侧栏及终端 `#191A1B`、浮层 `#202122`。

Kanagawa 版本使用 `#161718` 编辑区背景、`#1D1E1F` 侧栏及终端背景、`#242526` 浮层背景；主要背景及配套边框在原版基础上将 RGB 各通道提高 4，保留中性色调和明暗层次。选区、搜索、诊断提示、Git 状态和终端文字配色沿用 2026 Dark。四个版本均启用语义高亮；具体语义信息由对应的语言扩展提供，用户自定义配色设置仍可覆盖主题。

## 安装与使用

需要 VS Code 1.150.0 或更高版本。

1. 打开扩展面板，点击右上角菜单，选择 **Install from VSIX...**。
2. 选择 `wangxdmm-dark-2026-0.0.4.vsix`。
3. 执行 **Preferences: Color Theme**，选择 **Dark 2026 Kanagawa Deep wangxdmm**，或另外三个主题之一。

也可以在扩展目录执行：

```sh
code --install-extension wangxdmm-dark-2026-0.0.4.vsix
```

## 本地打包

安装 Node.js 22 或更高版本及 pnpm，然后执行：

```sh
pnpm install --frozen-lockfile
pnpm run package
```

生成的安装包为 `wangxdmm-dark-2026-0.0.4.vsix`。

## 来源与定制

上游：https://github.com/microsoft/vscode/blob/main/extensions/theme-defaults/themes/2026-dark.json

原版主题保留完整继承链：Dark 2026 wangxdmm → Dark Modern → Dark+ → Dark (Visual Studio)。所有主题文件随扩展一起提供，无运行时依赖。

2026 Dark 主题定义位于仓库内的 themes/2026-dark.json，通过相对路径继承同目录下的基础主题，并在本层覆盖关键字及类型配色，定制时请保留这些引用。

Kanagawa 版本定义位于仓库内的 themes/2026-dark-kanagawa.json。该文件保存合并并提亮背景后的 2026 Dark 界面颜色及 Kanagawa 高亮规则，不继承旧主题的语法或语义规则；后续更新原版界面时，需要同步更新此版本的界面颜色，并保留背景调整。

Soft 版本定义位于仓库内的 themes/2026-dark-kanagawa-soft.json，通过相对路径继承 Kanagawa 版本，仅覆盖背景及配套边框颜色。背景明度参考 Vitesse Dark Soft：https://github.com/antfu/vscode-theme-vitesse ，代码高亮仍使用 Kanagawa。

Deep 版本定义位于仓库内的 themes/2026-dark-kanagawa-deep.json，通过相对路径继承 Kanagawa 版本，仅将背景及配套边框恢复为本仓库 2026 Dark 原版颜色，不引入原版语法或语义规则。

Kanagawa 配色来源：https://github.com/barklan/kanagawa.vscode ，固定于提交 `ad86cc9940e45be9181309bb410a746c00b3a38b`。在上游规则基础上，将代码属性名的语法和语义高亮统一调整为浅灰 `#BFC3C8`，普通变量及局部只读变量使用较亮的暖白 `#E6E1C8`，参数使用较亮的灰蓝 `#B7C9DD`，参数的语义声明、定义与引用使用同色。普通、Soft 和 Deep 三个 Kanagawa 版本共同生效；其余上游规则保留，包括 JSON 分层颜色及 Markdown 样式。

2026 Dark 原始主题版权归 Microsoft Corporation 所有，沿用 MIT 许可，详见 LICENSE。Kanagawa 移植代码的版权声明为 Copyright (c) 2022 Gleb Buzin，MIT 许可全文见 LICENSE.kanagawa；该主题源自 rebelot 的 Kanagawa.nvim，最初的 VS Code 移植由 conner-calhoun 完成。个人扩展由 wangxdmm 维护。
