# lobehub/lobehub-live2d-studio

⭐ 62 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/lobehub/lobehub-live2d-studio) · [官网](https://live2d.lobehub.com/) · 组织维护 · 中文 README

**把单张角色立绘在浏览器中变成可动的 Live2D 风格模型**

基于 WebGL2 的浏览器端工具：上传 PNG/JPG 立绘后自动分割为部件、为每个部件构建网格并绑定变形器与弹簧物理，实现呼吸、眨眼、头部转向、发丝摆动等动画。无 Cubism SDK、无后端、无 API key；分割默认使用本地启发式算法，可选接入图像模型获得更细分层。支持导入分层 PNG/ZIP、导出自有格式的 rig.json 与 PNG 部件包，需 Node.js 20+ 运行开发服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从单张立绘到绑定模型的完整流程全在浏览器内完成，图像不离开本地
- 分层眼睛、五种口型、八种表情及发丝/裙摆/缎带弹簧物理
- 不依赖 Cubism SDK，输出自有 rig.json 格式
- 可选 Nano Banana 3 图像模型分层工作流及 Claude Code/Cursor 技能文件

## 适用场景

- 把立绘快速变成可在网页里动的角色模型
- 为虚拟主播/形象展示生成 Live2D 风格动画
- 用分层 PNG 素材导入并自定义物理与表情

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Upload a character illustration, split it into layers, and watch it breathe, blink, turn its head and sway its hair 
> L6: WebGL2 only. No Cubism SDK, no backend, no API key.
> L123: The local split works with no key. For much finer layers, use an image model that can output transparent PNGs. Thi


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `a32aaaaa405a` · [字段定义](../../DATASET.md)*
