# AlekPet/Fooocus_Extensions_AlekPet

⭐ 15 · Python · GPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/AlekPet/Fooocus_Extensions_AlekPet) · 个人维护

**Fooocus 的扩展集：将正/负提示词翻译为英文**

为 Fooocus 图像生成工具提供的扩展仓库，目前包含 Prompt translate 扩展，将正向与负向提示词翻译成英文后用于生成。附带 Patcher webui.py 脚本，在 Fooocus 更新后自动重新安装扩展；README 描述将 patcher 放入 Fooocus 目录、修改 run.bat 启动行、复制 modules 文件到根目录并替换的手动安装步骤，并提供 git restore 恢复原始 webui.py 的方法。翻译服务可在 modules/config.json 中配置多个服务商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Prompt translate 扩展将正/负提示词翻译为英文
- Patcher webui.py 在 Fooocus 更新后自动安装扩展
- 支持通过 modules/config.json 配置多种翻译服务
- 提供 git restore 恢复原始 webui.py 的步骤

## 适用场景

- 在 Fooocus 中用非英文提示词生成图像
- Fooocus 更新后自动恢复已安装的扩展
- 切换不同的翻译服务处理提示词

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L15: |_Prompt translate_|Translate prompt positive and negative to the Englsih|Link to git|
> L5: **Patcher webui.py** automatic install extensions after update Fooocus.

## 星数曲线

```mermaid
xychart-beta
    title "AlekPet/Fooocus_Extensions_AlekPet 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2026-12-05 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `0f2dc40869e3` · [字段定义](../../DATASET.md)*
