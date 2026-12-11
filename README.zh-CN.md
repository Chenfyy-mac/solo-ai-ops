# Solo AI Ops

**一个人用的 AI 运维架构：** 统一规则库、分工清楚的几个 Bot、隔离执行线程、用事件叫醒而不是轮询。

作者：**陈龙 / Long Chen**（2026）。许可证：MIT。

作者在一家自动驾驶供应商担任 AI 项目经理。

本仓库记录这套架构的设计：各部分如何协作、所有 Bot 共同遵守的统一规则库，以及可按自己环境调整的技能模板和配置形状。公开的是设计，不是现网环境的拷贝。

## 架构图

见 [`assets/architecture-v5.png`](assets/architecture-v5.png)（英文渲染）。

介绍视频（33 秒，英文画面）：[`assets/solo-ai-ops-intro.mp4`](assets/solo-ai-ops-intro.mp4)。

- **用户 + 统一规则库**
- **Dot**（目标与决策）· **Grok Bot**（驱动与督导）· **T3 Code**（执行与验收）
- Dot 与 Grok Bot 同步规则与任务状态；Grok Bot 主动叫醒 Dot
- **Orca Bot**（组织与交付）+ 运维圈（平台 / 环境 / 资源）覆盖公司环境与项目环境
- **Orca Thread** 真正干活

## 原则（短）

1. 一事一主  
2. 「装上了」不等于「可用」，要以客户端读回为准  
3. 密钥永不进聊天  
4. `exit 0` 不算验收通过  
5. 没有作者授权就不合入、不 push  
6. 新任务优先组织交付层；执行验收层只做兜底  
7. 卡住 2–3 次空闲超时就换后端  
8. 没变化就保持安静  

全文见 [`rules/unified-rulebook.md`](rules/unified-rulebook.md)。

## 本仓库有什么 / 没有什么

有：设计文档、脱敏后的技能模板、配置形状、架构图。  
没有：现网角色表、发布件原文、Bot UUID、公司名/项目名/主机号、密钥、完整事件总线源码、未脱敏截图。

## 说明

英文 README 为主文档：[`README.md`](README.md)。
