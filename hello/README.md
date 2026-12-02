---
name: Hello 文本技能
description: 来自 @bsc-skills/skills 包的示例 README
version: 0.1.0
---

# Hello 文本技能

这是 **`@bsc-skills/skills`** 包中的文本型示例。

商店里选择「文本型」并指定文档 id 为 `hello` 时，详情页会直接渲染本文件。

## 怎么新增文档技能

1. 在 `bsc-skills/<id>/` 下新建 `README.md`
2. 运行 `pnpm gen` 刷新目录
3. 重启 / 重建 `bscskills.com`
4. 提交技能时形态选「文本型」，文档选对应 id

## 可选 frontmatter

- `name`：展示名称
- `description`：一句话简介
- `version`：版本号
