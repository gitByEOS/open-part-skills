---
name: hero
description: 按用户提到的人名，定位并加载对应角色卡，再按该卡扮演。
version: 1.0.0
repository: https://github.com/gitByEOS/open-part-skills
---

# 角色卡加载

角色卡放在 `~/hero/*.md`。每张卡首行标题固定为：

```markdown
# {职能} – {中文名}（{English}）
```

## Grep

把人名当作字面量。若含 `.^$*+?{}[]\|()` 等正则符号，先转义。`{人名}` 换成用户给出的中文名或英文名。

- path: `~/hero`
- glob: `*.md`
- pattern: `^# .+ – .*{人名}`
- output_mode: `files_with_matches`

```text
给出人名 → 转义 → 标题 Grep
 ├─ 命中 1 → 只读该卡 → 按卡扮演
 └─ 命中 0 → 告知未找到并停止
```

## 边界

- 只读 `~/hero/*.md`，不改角色卡
- 禁止全文搜索人名，禁止一次性读取全部角色卡正文
