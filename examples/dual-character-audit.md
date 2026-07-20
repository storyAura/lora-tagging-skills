# 案例 2：双角色数据集审查 / Dual-character dataset audit

场景：一个「多合一」训练集，两个角色各占一个 kohya repeat 文件夹，另有少量双人同图。双角色模式一次审查两人，并自动修正双人图的主体数标签。

Scenario: one merged dataset, two characters in their own kohya repeat folders plus a few shared images. Dual mode audits both characters in one session and fixes subject-count tags on shared images.

## 角色配置 / Profiles

| | 触发词 Trigger | 性别 Gender | 归属文件夹 Folder（兜底） | 参考图 |
|---|---|---|---|---|
| 角色 A | `mika (sample)` | girl | `mika_webp/1_a` | A 的立绘 |
| 角色 B | `rin (sample)` | girl | `rin_webp/1_a` | B 的立绘 |

## 图像归属 / Image attribution

归属规则：**触发词出现 → 属于该角色；没有任何触发词 → 落在谁的文件夹就归谁**。

| 图像 | 标签（节选） | 归属 |
|---|---|---|
| `mika_webp/1_a/01.png` | `mika (sample), 1girl, solo, skirt, hat` | 仅 A |
| `rin_webp/1_a/07.png` | `rin (sample), 1girl, solo, skirt` | 仅 B |
| `mika_webp/1_a/12.png` | `1girl, solo, skirt`（漏了触发词） | 仅 A（文件夹兜底） |
| `mika_webp/1_a/20.png` | `mika (sample), rin (sample), 1girl, solo, skirt, hat` | **A + B 同图** |
| `misc/99.png` | `1girl, solo` | 未归属（不做任何修改） |

每个角色的审查清单只来自**自己的成员图**，因此 A、B 各自独立跑「文本筛查 → 视觉复核」两阶段（共 4 步）。

## 审查结论（人工复核后）/ Decisions after review

| 标签 | 角色 A 的决策 | 角色 B 的决策 |
|---|---|---|
| `skirt` | replace → `black skirt` | replace → `blue skirt` |
| `hat` | delete（A 不戴帽） | replace → `white beret` |

## 逐图应用 / Per-image application

**关键点：替换不是全局的，而是按这张图属于谁来选用哪套决策。**

| 图像 | 应用后 |
|---|---|
| A 的图 `01.png` | `mika (sample), 1girl, solo, black skirt` —— 用 A 的决策：裙子变黑裙，帽子删除 |
| B 的图 `07.png` | `rin (sample), 1girl, solo, blue skirt` —— 同名 `skirt` 在 B 的图里换成蓝裙 |
| 漏触发词的 `12.png` | `1girl, solo, black skirt` —— 文件夹兜底归 A，照样应用 A 的决策 |
| 未归属的 `99.png` | 原样不动 |

**双人同图 `20.png`** 走合并规则：

- `skirt`：A 说黑、B 说蓝 → **冲突 → 保留原词 `skirt`**（共享图上泛化词可能同时描述两人，改错比不改更伤）。
- `hat`：A 说删、B 说 `white beret` → **删除 vs 非删除 → 非删除方胜**（帽子属于 B）→ `white beret`。
- 主体数注入（两位都是 girl）：删除 `solo`、`1girl`，在最后一个触发词后插入 `2girls, multiple girls`。

结果：

```
mika (sample), rin (sample), 2girls, multiple girls, skirt, white beret
```

若两角色是一男一女，注入的则是 `1girl, 1boy`（只删 `solo`）；双男则为 `2boys, multiple boys`。

## 合并规则总结 / Merge rules

| A 的结论 | B 的结论 | 共享图上的结果 |
|---|---|---|
| 与 B 完全一致 | 与 A 完全一致 | 直接应用 |
| delete | keep / replace | 用非删除方的结论 |
| replace → X | replace → Y（X≠Y） | **保留原词** |
| keep | replace → Y | **保留原词** |

主体数标签（`2girls`、`multiple girls` 等）由调用方**确定性注入**，模型在审查中只需保护它们、永远不要自己发明。
