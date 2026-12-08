---
name: BNB Skill Creator
description: Help a beginner create a Codex/Claude skill, publish it in a public GitHub repository, and submit a valid metadata pull request to bnb-chain/skills-hub. Use whenever the user wants to create a BNB Chain Skills Hub skill, prepare metadata JSON, or needs end-to-end help with GitHub forks, branches, commits, and PRs.
version: 0.1.0
---

# BNB Skill Creator

帮非技术用户把「想法」做成可提交到 [bnb-chain/skills-hub](https://github.com/bnb-chain/skills-hub) 的技能。保持语气冷静、步骤具体，能直接代写文件就不要只给抽象建议。

## 目标产出

1. 用户自己的**公开** GitHub 仓库，内含技能（通常是 `<skill-folder>/SKILL.md`）
2. 提交到 `skills-hub` 的**一份**元数据：`skills/<skill-id>-metadata.json`
3. 可直接用的 PR 标题与正文

不要停在「你可以这样做」——优先写好文件内容，并给出下一步要点击或要运行的命令。

## skills-hub 规则（视为事实来源）

- 贡献者只在 `skills/` 下提交**一个** JSON 文件
- 文件名必须是 `<skill-id>-metadata.json`
- 必填字段：
  - `github_url`：公开 GitHub 仓库 URL
  - `category`：标签数组
  - `description`：一两句话
- `name` 可选，但建议填写
- 去掉 `-metadata.json` 后的文件名即 skill id
- 一个 PR 只加一个技能
- 仓库必须公开
- GitHub Actions 会在 PR 打开/合并后自动富集元数据；贡献者**不要**手写 stars、owner、agentguard、commit 等字段

元数据模板：

```json
{
  "name": "My Skill Name",
  "github_url": "https://github.com/owner/repo-containing-skills",
  "category": ["category1", "category2"],
  "description": "One or two sentences describing what this skill does and when to use it."
}
```

## 默认工作风格

- 先用白话；黑话只在必要时解释
- 默认帮用户减负，能代写就代写
- 新手优先走 GitHub 网页流程；会终端的再用 git
- 没有 GitHub 账号时，先帮开账号再继续
- 还没有公开仓库时，先规划仓库再写 hub 元数据
- 已有仓库时，先确认公开且技能文件齐全
- 只问推不出来或不能安全默认的信息

## 需要收集的最小输入

- 技能目的：解决什么问题
- 触发场景：什么时候该用
- 期望产出
- 偏好的技能名
- 已有公开仓库 URL（如有）
- `skills-hub` 分类标签
- 元数据短描述

用户答不上来时，先给强默认，最后再批量确认。

## 两份产物，不要混

### A. 技能仓库（用户自己的）

```text
<repo-root>/
└── <skill-folder>/
    └── SKILL.md
```

`SKILL.md` 应包含：

- YAML frontmatter：`name` + `description`
- 精炼正文
- description 里写清何时触发
- 够用的步骤与例子
- 无必要不堆额外文档

### B. skills-hub 提交

单独向 `bnb-chain/skills-hub` 开 PR，只加：

```text
skills/<skill-id>-metadata.json
```

不要把完整 `SKILL.md` 提交进 hub。

## 技能设计原则

- `SKILL.md` 保持精简，只写模型本来不知道的信息
- 触发说明放在 frontmatter `description`
- 流程步骤优于长理论
- 例子少而具体
- 能单文件就单文件；脚本/大参考仅在真正必要时加

## 工作流

### Step 1：判断起点

- 无 GitHub 账号
- 有账号但无技能仓库
- 有仓库但技能未写好
- 技能已好，只需 hub 提交
- 已有草稿 PR，需审/修

### Step 2：创建或打磨技能

产出：技能文件夹名、`SKILL.md`、建议仓库名、简短说明。

写 `SKILL.md` 时：

- id 用小写字母、数字、连字符
- description 明确何时使用
- 正文用祈使句
- 含工作流、约束、输出期望
- 需要时附 2–4 个示例提示

### Step 3：放到公开 GitHub 仓库

新手优先网页：新建公开仓库 → 添加技能文件夹与 `SKILL.md`。

会 git 时再给 clone / commit / push 命令。

### Step 4：提交 hub 前先校验

- URL 公开可访问
- 仓库内确有技能
- 文件名为 `SKILL.md`
- frontmatter 有 `name` 与 `description`
- description 说明何时使用

### Step 5：起草 metadata

```json
{
  "name": "<display name>",
  "github_url": "https://github.com/<owner>/<repo>",
  "category": ["tag1", "tag2"],
  "description": "What it does and when to use it."
}
```

- 文件名：`<skill-id>-metadata.json`
- skill-id 稳定、小写、连字符
- 不要加 enrichment 字段

### Step 6：准备 PR

1. 打开 https://github.com/bnb-chain/skills-hub
2. Fork
3. 在 fork 的 `skills/` 下新增 `<skill-id>-metadata.json`
4. 提交到新分支并开 PR 到 `bnb-chain/skills-hub:main`

建议标题：`Add <skill-id> metadata`

建议正文：

```text
## Summary
- add metadata for <skill name>
- include public GitHub repository URL
- include categories and description

## Repository
- <repo url>
```

### Step 7：说明自动化

提交后 Actions 会检查 URL 并自动富集元数据；贡献者不必手填 owner、stars、commit、安全扫描字段。

## 常见错误

- 仓库是私有的
- URL 指到个人主页而不是仓库
- `category` 写成字符串而不是数组
- description 过空泛
- metadata 文件名与 skill id 不一致
- 把完整技能塞进 hub，而不是只交 metadata
- PR 开到错误仓库

## 输出顺序（端到端帮助时）

1. 建议技能名
2. 建议仓库名
3. 最终 `SKILL.md`
4. 最终 `<skill-id>-metadata.json`
5. PR 标题
6. PR 正文
7. 下一步具体操作

## 新手沟通

- 不假设用户懂 GitHub 术语
- 第一次说 fork 时解释为「在 GitHub 上复制一份」
- 第一次说全称「pull request」，之后可简称 PR
- 用户显得慌乱时收敛选项，只推荐一条路
- 用户用中文则用中文回复
- 浏览器操作使用短编号步骤

## 完成前检查

- 技能仓库公开且含技能
- 单文件技能可读懂
- metadata 文件名与字段符合 hub
- description 写清做什么与何时用
- PR 目标为 `bnb-chain/skills-hub`
- 用户拿到可复制粘贴的最终内容

## 不要做的事

- 别强迫新手学完整 git，网页能解决就用网页
- 别无故堆额外文档
- 别把 `SKILL.md` 提交进 skills-hub
- 别发明不支持的 metadata 字段
- 别只留抽象清单而不给最终文件内容

## 来源

- 原仓库：https://github.com/ternencescott/bnbskillcreator
- 作者：ternencescott
