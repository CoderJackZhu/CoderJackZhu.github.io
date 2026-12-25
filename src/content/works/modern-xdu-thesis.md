---
title: "modern-xdu-thesis"
description: "西安电子科技大学学位论文 Typst 模板，覆盖本科、硕士、博士论文及开题/中期等配套材料，已收录至 Typst Universe。"
kind: "开源模板"
year: "2026"
status: "Typst Universe 已收录"
cover: "/works/modern-xdu-thesis-preview.png"
coverAlt: "modern-xdu-thesis 硕士学位论文排版预览：封面、目录与正文版式"
coverWidth: 1595
coverHeight: 753
caption: "硕士学位论文默认模板的封面、目录与正文渲染预览。所有示例字段均为虚构样例。"
order: 2
featured: true
tags: ["Typst", "开源发布", "MIT"]
links:
  - label: "Typst Universe"
    href: "https://typst.app/universe/package/modern-xdu-thesis"
  - label: "查看源码"
    href: "https://github.com/CoderJackZhu/modern-xdu-thesis"
---

## 为什么做这套模板

写学位论文时，Word 容易在长文档的编号、交叉引用和目录里串位，LaTeX 的编译链和环境配置又偏重。Typst 编译几乎瞬时、语法轻量，但当时缺少一套按西安电子科技大学最新规范校对过、能直接通过 `typst init` 开箱即用的完整模板。

`modern-xdu-thesis` 以学校发布的 Word / LaTeX 模板与《撰写要求》为依据，把本科、硕士和博士论文以及开题、中期等配套材料的版式做成可维护的 Typst 包，并提交合并进了官方 [Typst Universe](https://typst.app/universe/package/modern-xdu-thesis)。

## 覆盖范围与核心特性

- **本科与研究生独立版式**：本科与硕博采用各自的版心尺寸、行距、页眉页码与前置页规则，彼此解耦。
- **学术 / 专业学位与盲审模式**：通过参数切换学术与专业学位字段；开启 `blind: true` 自动隐去封面、题名页、学号、致谢与 PDF 元数据中的作者身份信息。
- **自动编号与参考文献**：图表公式按章自动编号，内置 GB/T 7714-2015 参考文献样式，自动区分中文「等」与英文「et al.」。
- **零内置字体包**：不打包受版权限制的字体文件，优先调用系统自带宋体、黑体与 Times New Roman，并提供跨平台回退链。

## 规范核对与发布边界

学位论文模板最难的不是画出一个「长得像」的封面，而是处理边界条件和合规边界：

- **字段校验与中文报错**：对必填字段、固定单行槽位、长题目折行越界和超深标题层级做编译期检查，直接给出中文报错提示，避免静默跑版。
- **交叉核对与差异透明**：抽查对比了多份公开成品论文与官方 Word 模板，所有无法完全逐行一致的字体度量差异和已知边界都在仓库文档中逐条列出。
- **标识素材合规**：学校官方校名标准字与校徽的再分发条款不可得，包内不附带这两项素材，提供占位框与官方获取指引。

## 快速开始

安装 Typst 后，一条命令即可初始化硕士论文项目：

```bash
typst init @preview/modern-xdu-thesis:0.3.1 my-thesis
cd my-thesis && typst compile thesis.typ
```

本科、博士及开题/中期报告的独立入口、最新开发版本与发布记录见 [GitHub 仓库](https://github.com/CoderJackZhu/modern-xdu-thesis)。
