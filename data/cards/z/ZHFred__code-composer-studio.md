# ZHFred/code-composer-studio

⭐ 10 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/ZHFred/code-composer-studio) · 个人维护 · 中文 README

**面向 LLM 的作曲 Skill：代码作曲生成 MIDI 与音频工程**

一个供支持 Skills 的 AI 工具读取的开源作曲 Skill，以 SKILL.md 为入口。通过 scripts/score.py 程序化生成乐谱，输出 SMF Type 1 多轨 MIDI（含力度与 CC 控制器），用内置三套 SFZ 实录音源（手风琴、Yamaha C5 钢琴、竖琴）渲染各声部 WAV 分轨，生成可移植的 REAPER RPP 工程；verify.py 回读校验 MIDI、RPP 与音频。需要 Python 3.10+ 与 NumPy/SciPy，最终混音在 REAPER 中人工完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从同一事件表生成 960 PPQ 多轨 MIDI（力度、CC11、CC64）
- 内置三套实录音源，无需额外下载，支持 --bank 自定义 SFZ
- verify.py 回读 MIDI/RPP/音频做格式与峰值校验
- 交付分轨 WAV 与可移植 Studio.rpp 工程

## 适用场景

- 让支持 Skills 的 AI 工具按流程作曲并输出多轨 MIDI
- 为自写乐谱渲染真实乐器采样音频并导出 REAPER 工程
- 在 REAPER 中对 AI 生成的分轨进行混音与导出

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: 面向大语言模型（LLM）的开源作曲 Skill：用代码作曲、编曲、读谱，生成多轨 MIDI，并通过真实乐器的 SFZ 采样渲染音频，最后在 REAPER 中分轨混音，交付可移植的 RPP 工程。
> L40: 2. **交给支持 Skills 的工具**：把整个 `code-composer-studio` 文件夹放进该工具的技能目录。
> L41: 3. **交给只能读取文件的 AI**：让它先读 `code-composer-studio/SKILL.md`，再复制目录并运行测试。

## 星数曲线

```mermaid
xychart-beta
    title "ZHFred/code-composer-studio 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-23", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 11
    line [3, 5, 6, 9, 10, 10]
```

2026-12-20 3 → 2027-01-02 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bc6c74378fb3` · [字段定义](../../DATASET.md)*
