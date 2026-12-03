# aikeda-data-analysis

把数据集、工作簿、数据库导出或参考报告转化为一套可重复执行的经营分析交付流程。

该 Skill 覆盖数据质量检查、指标口径、经营分析、可编辑图表、交互式仪表盘与飞书报告，并要求关键结论可追溯到原始数据、计算过程和可验证的图表证据。仪表盘默认采用组件化单页数据应用，而不是互不联动的静态图表集合。

## 功能亮点

- **质量先行** — 识别重复、缺失、孤儿键、异常日期和口径风险，并给出分析准入结论。
- **指标可复现** — 明确公式、分子、分母、粒度、时间窗口、筛选和数据来源。
- **结论可下钻** — 从整体结果进入时间、地区、产品、渠道、客群或 cohort 等解释维度。
- **交互式仪表盘** — 支持共享筛选状态、动态重算、异常状态、数据追溯与浏览器验收。
- **证据化报告** — 将结论、图表证据、限制和行动建议组织为可验证的飞书文档。

## 安装

将仓库克隆到你所使用的 Agent 的 Skill 目录：

```bash
git clone https://github.com/aikeda-ai/aikeda-data-analysis.git <skills-directory>/aikeda-data-analysis
```

确保运行环境能够读取目录中的 `SKILL.md`，并支持 Skill 所需的数据处理、浏览器验收和文档发布能力。

## 使用方式

在任务中引用 `aikeda-data-analysis`，同时提供数据源、业务问题、分析周期和期望产出。例如：

```text
请使用 aikeda-data-analysis 分析这份经营数据。
先完成数据质量检查和指标口径，再生成可交互仪表盘，
最后分别产出数据质量与指标口径、完整经营分析两份飞书文档。
```

用户可以指定停止点，例如只生成演示数据、只做质量检查、只制作仪表盘，或只更新报告。

## 文件结构

```text
aikeda-data-analysis/
├── SKILL.md
└── references/
    └── deliverable-contract.md
```

- `SKILL.md`：入口、适用场景、分析流程和核心约束。
- `references/deliverable-contract.md`：报告、图表、仪表盘、飞书发布和最终验收标准。

## 工作流程

```text
业务问题与数据
      ↓
分析范围与数据质量检查
      ↓
指标定义与口径确认
      ↓
整体分析与多维下钻
      ↓
可编辑图表与交互式仪表盘
      ↓
飞书报告、追溯信息与最终验收
```

## 许可与使用范围

本项目当前采用 [免费非商业使用授权协议](LICENSE)（自定义许可，属于源码公开，不属于 OSI 认可的开源许可）。**仅限免费、非商业使用；禁止转售，禁止商业使用。使用本项目生成或制作的报告、文档、图表、图像、动效及成品视频等内容也不得用于商业用途。**

商业接单、客户委托、商业经营分析、广告、带货、品牌宣传、付费课程及其他营利性业务或内容制作，须事先取得作者明确书面授权。免费分享原版或修改版时，须保留版权声明和完整许可。第三方软件、素材及用户自有数据的权利保持不变。

### 历史 MIT 授权边界

此变更从新增授权说明及后续有权另行许可的新增或修改内容起适用。此前按 MIT 发布或已取得 MIT 授权的内容，其原有权限继续有效，本次修改不会自动撤回旧版本的商用、转售等权利。

许可变更前最后提交：[`9ce0e8e`](https://github.com/aikeda-ai/aikeda-data-analysis/tree/9ce0e8e29d4a5b67a7de8a39500bbb2ac6f67cd9)。历史 MIT 原文见 [LICENSE-MIT-legacy.txt](LICENSE-MIT-legacy.txt)；具体适用范围以 [LICENSE](LICENSE) 为准。

<!-- AUTO-README-START -->

## Auto-generated Project Map

- Project: `aikeda-data-analysis`

This block is managed by `update-readme` and can be regenerated at any time.

<!-- AUTO-README-END -->
