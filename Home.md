# ai-product-skills Wiki

适用于产品/AI产品同学的工作流技能包。

## 导航

| 页面 | 说明 |
|------|------|
| [产品原则 PRINCIPLES](PRINCIPLES) | 8 条产品原则 + 元原则，校准方向用 |
| [产品方案 SOP](SOP) | 从想法到可执行方案的四步流程 |
| [UI/体验 Review 清单](REVIEW) | 五层 checklist，做 demo 前当约束，做完当验收 |
| [海外方案审查 /review-plan](Review-Plan) | 专门针对海外版产品方案的 6 大类审查 |
| [简历整理 cv-skill](CV-Skill) | 工作记录 → 简历 bullet points（中英双版本） |
| [面试准备 intern-introduction](Intern-Introduction) | STAR 口头介绍 + 模拟考核问答 |

## 快速开始

### 两种使用方式

**1. 作为 Claude Code skill 使用**

先克隆仓库，再复制到 Claude Code skills 目录：

```bash
# 1. 克隆仓库
git clone https://github.com/LunaXuanqi/ai-product-skills.git
cd ai-product-skills

# 2. 复制到 Claude Code skills 目录
cp -r product-methodology ~/.claude/skills/
cp -r intern-experience ~/.claude/skills/
```

**2. 接入飞书 / QQ 机器人使用**

将 skill 文件放入 [Nanobot](https://github.com/pinkpixel-dev/nanobot) 等 AI agent 平台的 workspace/skills 目录，即可通过飞书或 QQ 机器人调用。适合直接在聊天中提取云文档和本地文件信息。

```bash
# 示例：复制到 Nanobot workspace
cp -r product-methodology ~/.nanobot/workspace/skills/
cp -r intern-experience ~/.nanobot/workspace/skills/
```

**3. 作为方法论文档阅读**

直接浏览本 Wiki 各页面，按需取用。

### 推荐工作流

```
做方案前：读 PRINCIPLES → 校准方向
做方案时：按 SOP 四步流程推进
做 demo 前：把 REVIEW 喂给 AI 当生成约束
做完后：用 REVIEW 逐层自检
方案审查：用 /review-plan 结构化审查海外方案
整理简历：用 cv-skill 把工作记录变成简历
面试准备：用 intern-introduction 生成话术和模拟问答
```
