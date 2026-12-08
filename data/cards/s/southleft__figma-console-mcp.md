# southleft/figma-console-mcp

⭐ 3,551 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/southleft/figma-console-mcp) · [官网](https://southleft.com) · 个人维护

**把 Figma 设计系统暴露为 MCP 工具的 AI 连接服务器**

面向 Figma 的 Model Context Protocol 服务器，将设计系统以结构化数据交给 AI 使用，双向工作：读取变量/组件/样式，也直接写入 Figma（创建组件、frame、FigJam、Slides）。提供设计-代码一致性确定性检查、WCAG 无障碍扫描、DTCG token 双向同步、代码库反提设计系统等功能，共 158 个工具并按工具集分载以降低 token 占用。支持 NPX、本地 Git、Cloud Mode、Remote SSE 四种接入方式，写操作需 Desktop Bridge 插件配对。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 158 个 MCP 工具，覆盖设计读取、创建、token 管理、FigJam/Slides
- 设计-代码 parity 的确定性检查与 14 项 WCAG 无障碍扫描
- Figma 变量与 DTCG JSON 等 10 种格式的双向 token 同步
- 按需工具集将工具定义从约 60k 降至约 9k token/消息

## 适用场景

- 让 AI 助手直接从 Figma 提取设计 token 与组件规范生成代码
- 用 AI 在 Figma 中创建和修改组件、frame 与图表
- 对 Figma 文件与前端代码做无障碍和一致性审计
- 把生产代码库的反事实样式挖掘成 DTCG 设计 token

## 场景标签

 · 领域:开发工具/设计系统工具链

## 证据(README 行号)

> L9: > **Your design system as an API.** A design-system-focused Model Context Protocol server for Figma. It works in bot
> L15: Figma Console MCP connects AI assistants (like Claude) to Figma, enabling:
> L38: - **🔄 Four ways to connect** - Remote SSE, Cloud Mode, NPX, or Local Git

## 星数曲线

```mermaid
xychart-beta
    title "southleft/figma-console-mcp 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3174 --> 3585
    line [3208, 3268, 3285, 3293, 3303, 3317, 3318, 3328, 3344, 3359, 3368, 3375, 3384, 3387, 3398, 3428, 3449, 3454, 3460, 3471, 3492, 3515, 3535, 3544, 3546, 3551, 3551]
```

2026-11-08 3,208 → 2026-12-08 3,551（+343）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `b239ee1f07a6` · [字段定义](../../DATASET.md)*
