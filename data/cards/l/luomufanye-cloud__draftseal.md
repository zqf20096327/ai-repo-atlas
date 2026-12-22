# luomufanye-cloud/draftseal

⭐ 25 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/luomufanye-cloud/draftseal) · 个人维护 · 中文 README

**给 AI Agent 用的 CAD 制图技能与 MCP 工具包**

DraftSeal 是面向 Claude Code、Codex 等 Agent 宿主的 CAD 技能与 MCP 工具集：可离线生成可编辑 DXF、做几何质检与局部修改，也可通过 stdio MCP 附着 Windows 上已运行的 AutoCAD 读写活动 DWG。按建筑、室内、机械等行业图种配置绘图规则，内置独立复核代理与改图暂存校核机制，复核记录绑定成果 SHA-256。需 Node.js 18+ 与 Git；活动 AutoCAD 功能仅限 Windows 且需已授权 AutoCAD。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线生成可编辑 DXF 并做几何质检，无需 AutoCAD
- 通过 stdio MCP 附着已运行的 AutoCAD 读写活动 DWG
- 独立复核代理只读原件取证，记录绑定成果 SHA-256
- 局改在暂存区校核，检测范围外未授权变动并拒绝写回

## 适用场景

- 让 Agent 按专业制图习惯生成平面图、零件图等 DXF 图纸
- 把 PDF 图纸矢量化转成可编辑 DXF
- 对已有图纸做指定构件的局部修改并防止误改
- 交付前用独立复核代理审查图纸成果

## 场景标签

 · 领域:建筑设计/CAD 自动化

## 证据(README 行号)

> L5: **从需求到可交付的 CAD 图纸：AI 按专业制图习惯画图，核对无误再交给你。**
> L23: |**从需求直接出可编辑图纸**|在开着的 AutoCAD 里直接绘制和修改：多窗口可并行，用错文档令牌会被拒绝；没有 AutoCAD 时离线生成 DXF。参考图、扫描图和 PDF 可按原样复绘。多窗口工作流|
> L169: 本仓库是供 Agent 进行图纸读取、参考复绘、离线 DXF 生成、局部修改、图纸检查及技术资料学习的通用 CAD 辅助 Skill。当前版本包含多模型独立审查、共享 CAD 任务协调和操作授权记录，并保留 29 类行业图种与标

## 星数曲线

```mermaid
xychart-beta
    title "luomufanye-cloud/draftseal 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22"]
    y-axis "stars" 18 --> 26
    line [19, 20, 21, 22, 23, 24, 25, 25]
```

2026-11-30 19 → 2026-12-22 25（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `237203aaffb5` · [字段定义](../../DATASET.md)*
