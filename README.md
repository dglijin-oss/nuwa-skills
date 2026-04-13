# 🦋 Nuwa Skills - 女娲造人技能框架

> 用雷军视角等人物Skill蒸馏思维框架

## 简介

本仓库包含使用 **女娲造人 (Nuwa)** 框架蒸馏的人物视角技能。

**女娲造人** 是一套系统性的人物思维框架蒸馏方法论，能够：
- 深度调研人物的著作、对话、表达风格、决策记录
- 提炼心智模型、决策启发式、表达DNA
- 生成可运行的Skill，让你用另一个人的眼睛看自己的问题

## 已蒸馏技能

### 🎯 lei-jun-perspective (雷军视角)

**小米创始人雷军的思维框架**

**核心心智模型**：
- 顺势而为 / 风口理论
- 七字诀：专注、极致、口碑、快
- 效率革命
- 和用户交朋友
- 长期主义
- 高端化生死论

**决策启发式**：
- 大决策慎重调研（造车75天）
- 只投熟人（天使投资原则）
- 10倍投入守正出奇
- 首战即决战

**表达DNA**：
- 自嘲式权威
- 方法论高频
- 先铺垫困难再突破
- 真诚克制不煽情

## Nuwa 框架核心文件

### nuwa-skill/SKILL.md

女娲造人的完整方法论文档，包含：
- Phase 0: 入口分流（直接路径 vs 诊断路径）
- Phase 0.5: 创建Skill目录结构
- Phase 1: 6个调研Agent并行工作
- Phase 2: 框架提炼（心智模型、决策启发式、表达DNA）
- Phase 3: Skill构建
- Phase 4: 质量验证
- Phase 5: 双Agent精炼

### nuwa-skill/references/

框架的支撑文件：
- `skill-template.md` - Skill标准模板
- `extraction-framework.md` - 心智模型提取方法论

## 使用方法

### 1. 安装到 OpenClaw

将技能目录复制到你的 OpenClaw workspace：

```bash
cp -r lei-jun-perspective ~/.openclaw/workspace/skills/
cp -r nuwa-skill ~/.openclaw/workspace/skills/
```

### 2. 激活雷军视角

在对话中触发：

```
用雷军的视角分析一下我的创业决策
雷军会怎么看这个问题？
雷军式思考：如何做产品定位？
```

### 3. 使用女娲蒸馏新人物

```
蒸馏芒格
做一个费曼skill
女娲造人：蒸馏马斯克
```

## 调研来源

雷军技能的调研来源包括：
- 《小米创业思考》书籍
- 年度演讲 (2020-2025)
- 深度访谈（36氪、数英等）
- 公开决策记录
- 外部评价与批评

详见 `lei-jun-perspective/references/research/` 目录。

## 作者

- 女娲框架来源：[花叔](https://x.com/AlchainHust)
- 雷军技能蒸馏：OpenClaw Agent

## License

MIT

---

> "写不进去的那部分，才是你真正的护城河。" —— 但写得进去的部分，已经足够强大。