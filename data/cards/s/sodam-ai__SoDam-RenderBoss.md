# sodam-ai/SoDam-RenderBoss

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/sodam-ai/SoDam-RenderBoss) · 组织维护

**为建筑/室内图像编辑生成任务书并守护原图像素的 Claude Code 插件**

面向建筑·室内图像工作的 Claude Code 插件：Claude Code 生成任务书，图像由用户选定工具（Codex、Antigravity、本地 ComfyUI）产出，插件自身不调用图像生成 API。关键机制包括任务书驱动的工作流、掩码外像素按原图恢复合成、结果尺寸与宽高比（3% 容差）校验，以及独立的只读检收子代理做原图对比。限制：仅在 Windows 11 + Claude Code 2.1.337 环境实测，不处理视频/CAD/BIM/3D，需自备至少一个绘图工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 掩码外像素按原图恢复，防止建筑形状被改动
- 结果尺寸与宽高比自动校验并留下 JSON 记录文件
- 独立的只读检收子代理（renderboss-reviewer）对比原图与结果
- 支持 Codex、Antigravity、本地 ComfyUI 三种绘图工具

## 适用场景

- 把白天建筑照片改成夕阳光照且保持楼层、窗户、入口不变
- 为建筑效果图生成指定比例的新图像
- 用掩码只替换照片中的天空或局部材质

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **건물·건축·인테리어 이미지 작업에서 Claude Code가 지시서를 만들고, 그림은 사용자가 고른 도구(Codex, Antigravity, 이 PC의 ComfyUI)가 만들며, 돌려받은 결과를 검증하는 C
> L39: |감독|Claude Code + 이 플러그인|무엇을 바꾸고 무엇을 지킬지 **작업지시서**를 쓰고, 일이 끝나면 결과를 검사합니다. 그림은 직접 그리지 않습니다.|
> L40: |화가|사용자가 고른 도구(Codex, Antigravity, ComfyUI)|지시서를 보고 그림을 그립니다.|

## 星数曲线

```mermaid
xychart-beta
    title "sodam-ai/SoDam-RenderBoss 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-10 7 → 2026-12-11 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `334617cf70f1` · [字段定义](../../DATASET.md)*
