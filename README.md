# ide-page-design-catalog

自研 IDE / 代码编辑器的用户可见页面规范：54 页全集、位置与出现时机、五态矩阵、布局与断点、对标 VS Code / IntelliJ IDEA / Xcode 的取法与裁定、版本规则。

## 内容

- 54 页（45 张常备页 + 9 张条件页），逐页给出位置、出现时机、含义、设计思路
- 三方对标：结构差异、逐页对照、独有能力清单、15 条冲突裁定
- 布局区与容器：主侧栏 / 副侧栏、分屏组、多窗口、Zen
- 尺寸与断点、页面状态矩阵、入口与快捷键、焦点与键盘顺序
- 流转闭环，构建记录，页面生命周期与新增 / 废弃评审条件
- 版本规则：Beta 0.0.1 Build(1) → Alpha 1.0.X → Release 1.X.X

## 用法

把整个目录放进 `skills/` 下，目录名保持 `ide-page-design-catalog`。

`SKILL.md` 的 frontmatter 必须保持六行结构：第 1 行 `---`，第 2 行 `name:`，第 4 行 `description:`，第 6 行 `---`。不要对该文件执行编辑器的「格式化文档」，会把分隔线改成 `***` 并使 skill 无法加载。

## 许可

MIT，Copyright (c) 2026 Xino。许可原文见 `LICENSE`，署名与来源说明见 `ATTRIBUTION.md`，作者信息见 `AUTHORS.md`。

Based on ide-page-design-catalog by Xino
https://github.com/KimShenwei/ide-page-design-catalog
