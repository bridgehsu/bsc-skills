# `@bsc-skills/skills`

文本型技能的 README 目录包。由 `bscskills.com` 通过 GitHub 依赖引入：

```json
"@bsc-skills/skills": "github:bridgehsu/bsc-skills#4f03f33"
```

（也可钉 tag，例如 `#v0.1.0`。）

## 结构

```text
bsc-skills/
├── hello/README.md
├── skill2/README.md
├── bnbskillcreator/README.md
├── scripts/gen-catalog.mjs
└── src/
    ├── catalog.generated.ts   # 由 gen / prepare 生成
    └── index.ts
```

## 新增文档

1. 新建 `<id>/README.md`（可带 YAML frontmatter：`name` / `description` / `version`）
2. 执行：

```bash
pnpm gen
```

3. 提交并打 tag：

```bash
git tag v0.1.1 && git push origin main --tags
```

4. 在 `bscskills.com` 把依赖改成对应 tag，再 `pnpm install`

## API

```ts
import {
  listPackagedSkillIds,
  getPackagedSkillDoc,
  getPackagedSkillMarkdown,
} from "@bsc-skills/skills";
```
