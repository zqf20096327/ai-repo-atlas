# TerraByte-Dev/hinge-auto

⭐ 105 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/TerraByte-Dev/hinge-auto) · 组织维护

**给 Android 模拟器上的 Hinge 提供基于视觉 LLM 评审与开场白生成的自动化工具**

通过 ADB 驱动 Android 模拟器中真实运行的 Hinge 应用：对每个资料页滚动截取约 7 帧并拼接，交给视觉 LLM 按用户自编 rubric 评审，输出结构化决策后自动执行跳过或点赞并输入生成的开场白。支持 Anthropic Claude（默认）与本地/云 Ollama 两种后端，附带像素级 UI 元素定位、坐标校准脚本、三种示例 rubric 模式、会话日志记录及扫描自身资料的报告功能。README 明确说明该自动化违反 Hinge 服务条款，存在封号风险，定位为教育性实验项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拼接多帧截图 + 强制结构化工具调用的 LLM 评审循环
- Claude（Anthropic API）与本地 Ollama 双后端可切换
- 用户自定义 rubric 模式文件（PREFERENCES/年龄区间/开场白模板）
- scan_self.py 分析自身资料并生成 Markdown 改进建议报告

## 适用场景

- 按自定义择偶 rubric 自动筛选并生成个性化开场白
- 作为手机 UI 上拼接视觉 + LLM 评审的 AI 工程实验
- 用 DRY_RUN 模式在免费额度内调试 rubric
- 定期扫描自己的资料页获取改进建议

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  A stitched-vision + LLM-judge loop that drives a real Hinge install on an Android emulator — it reads each profile,
> L22: HingeAuto is what you get when you point a vision-LLM at a phone screen and let
> L51: Drives an Android emulator running Hinge through ADB. For each profile it

## 星数曲线

```mermaid
xychart-beta
    title "TerraByte-Dev/hinge-auto 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 103 --> 106
    line [104, 105, 105]
```

2026-12-18 104 → 2026-12-23 105（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `68c484781fcc` · [字段定义](../../DATASET.md)*
