# Dark 2026 by wangxdmm

由 **wangxdmm** 维护的 VS Code 深色主题，基于 Microsoft 的 **2026 Dark**，保留原版界面配色、语法高亮和语义高亮。

## 安装与使用

需要 VS Code 1.150.0 或更高版本。

1. 打开扩展面板，点击右上角菜单，选择 **Install from VSIX...**。
2. 选择 `wangxdmm-dark-2026-0.0.1.vsix`。
3. 执行 **Preferences: Color Theme**，选择 **Dark 2026 wangxdmm**。

也可以在扩展目录执行：

```sh
code --install-extension wangxdmm-dark-2026-0.0.1.vsix
```

## 本地打包

安装 Node.js 22 或更高版本及 pnpm，然后执行：

```sh
pnpm install --frozen-lockfile
pnpm run package
```

生成的安装包为 `wangxdmm-dark-2026-0.0.1.vsix`。

## 来源与定制

上游：https://github.com/microsoft/vscode/blob/main/extensions/theme-defaults/themes/2026-dark.json

主题保留完整继承链：Dark 2026 wangxdmm → Dark Modern → Dark+ → Dark (Visual Studio)。所有主题文件随扩展一起提供，无运行时依赖。

定制时修改 `themes/2026-dark.json` 中的颜色或高亮规则。主题通过相对路径继承同目录下的基础主题，定制时请保留这些引用。

原始主题版权归 Microsoft Corporation 所有，沿用 MIT 许可，详见 LICENSE。个人扩展由 wangxdmm 维护。
