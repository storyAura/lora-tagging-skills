# LoRA Tagging Skills

[English](README_en.md)

两个用于**角色 LoRA 训练集打标**的 Agent Skills（标准 `SKILL.md` 格式）：

| 技能 | 作用 |
|---|---|
| [`character-tag-auditor`](character-tag-auditor/SKILL.md) | 以「一个锁定触发词 + 一张视觉参考图」为准绳，对整个数据集的 booru 标签逐条给出 `keep / delete / replace / uncertain` 决策，并产出角色核心 prompt。支持单角色与双角色（多合一）数据集。 |
| [`prompt-pyramid`](prompt-pyramid/SKILL.md) | 把一堆散乱的 booru 标签整理成**一条按视觉权重金字塔排序**的干净 prompt（触发词 → 主体数 → 眼睛/头发 → 头部细节 → 上装到下装 → 腿部 → 鞋），并做去重、去画师词、去无效修饰的净化。 |

这两份技能是 [BooruDatasetTagManager+](https://github.com/storyAura/BooruDatasetTagManagerPlus)（BDTM+）「角色标签审查」功能的生产提示词，本仓库是它们的独立发布版：既可以在 BDTM+ 里开箱即用，也可以装进 Claude Code，或者嵌入任何支持 system prompt 的 LLM 管线。

## 解决什么问题

给角色 LoRA 洗标签时最常见的几类脏数据：

- **泛化词与碎片词并存**：`hat` + `white headwear` 其实是同一顶帽子 → 归一成 `white hat`；`skirt` + `bikini skirt` → `pink skirt`。
- **无色服装词**：参考图里明明能确认颜色，标签却只有 `jacket`、`boots` → 替换成 `black jacket`、`black boots`（即使数据集里从未出现过这个带色标签）。
- **发型碎片**：`twintails`、`twin braids`、`low twintails` 混着出现 → 只留视觉确认的那个最具体形态。
- **发色被泛化词吞掉**：`white hair → colored hair / multicolored hair` 这类替换一律禁止——具体发色是头发块的锚点；`multicolored hair` 等结构词只在参考图确认两种以上发色时保留，且必须与具体颜色词并存。
- **精简模式下的非核心细节**：`bangs`、`hair between eyes`、`ahoge`、`mole under eye`、蕾丝/格纹/材质词……按 sparse/full 两档规则删或留。
- **误删保护**：触发词、动作、姿势、表情、场景、构图、画质、普通物件一律受保护——AI 不允许删，只有人工复核可以覆盖。
- **多人图污染**：另一个角色的发色、`2girls`/`multiple girls` 这类主体数词保留在数据集里，但不进入锁定角色的 prompt。
- **多角色合并训练集**（双角色审查）：按触发词（优先）和 repeat 文件夹（兜底）判断每张图属于谁；同一个 `skirt` 在 A 的图里换成 `pink skirt`、在 B 的图里换成 `blue skirt`；两人同图时冲突替换保留原词，并由调用方注入 `2girls, multiple girls`（或 `1girl, 1boy`）。

## 使用方式

### 1. 在 Claude Code 里用

```bash
# 个人技能（全局可用）
cp -r character-tag-auditor prompt-pyramid ~/.claude/skills/

# 或项目技能
cp -r character-tag-auditor prompt-pyramid <你的项目>/.claude/skills/
```

之后直接说「帮我把这串 tag 整理成干净的 prompt」（触发 prompt-pyramid），或贴出标签清单 + 参考图让它按审查规则给决策（触发 character-tag-auditor）。

### 2. 在 BooruDatasetTagManager+ 里用（原生集成）

BDTM+ 会把这两份 SKILL.md 直接注入审查请求的 system prompt：菜单 **测试 → 角色标签审查**，选择触发词、参考图、精简/完整风格，即可跑「文本筛查 → 视觉复核」两阶段审查；双角色模式额外支持第二触发词、性别与 repeat 文件夹归属。

### 3. 嵌入自己的 LLM 管线

把两份 SKILL.md 正文拼进 system prompt，并要求模型输出严格 JSON：

```json
{"tags":[{"tag":"原始标签","decision":"keep|delete|replace|uncertain",
  "replacement_tag":"仅 replace 时给一个目标词",
  "category":"identity|hair|eyes|face|body|clothing|footwear|legwear|wearable_accessory|action|pose|expression|scene|composition|quality|object|other",
  "reason":"简短依据","include_in_prompt":true,"prompt_order":3}]}
```

调用方需要自行校验：每个输入标签恰好出现一次、替换目标合法（非空、不等于源、无逗号/换行）、无替换链/环、受保护类目的 AI 删改强制回退为 keep。BDTM+ 的 [`CharacterTagAuditResponseParser`](https://github.com/storyAura/BooruDatasetTagManagerPlus) 是一个参考实现。

## 案例

完整的逐步案例在 [`examples/`](examples/)：

- [单角色精简审查](examples/single-character-audit.md) —— 从 26 个原始标签到 12 词核心 prompt 的完整决策表（归一、删除、保护、金字塔排序）。
- [双角色数据集审查](examples/dual-character-audit.md) —— 触发词/文件夹归属、分角色替换同名标签、双人同图注入 `2girls, multiple girls`、冲突保留原词。
- [prompt-pyramid 排序](examples/prompt-pyramid.md) —— 散乱 tag 堆 → 金字塔单行 prompt 的前后对比。

### 一分钟示例（character-tag-auditor，精简模式）

输入（节选）：

```
chisa (peach parfait) (wuthering waves) ×40, 1girl ×40, swimsuit ×31, bikini ×29,
hat ×22, white headwear ×19, skirt ×27, bikini skirt ×9, twintails ×26, twin braids ×8,
low twintails ×21, plaid ×12, looking at viewer ×33, outdoors ×25, 2girls ×6, blonde hair ×6
```

输出决策（节选）：`swimsuit→delete`（已有具体泳装词）、`bikini→replace: pink bikini`、`hat + white headwear→replace: white hat`、`skirt + bikini skirt→replace: pink skirt`、`twintails / twin braids→replace: low twintails`、`plaid→delete`、`looking at viewer / outdoors / 2girls / blonde hair→keep`（保护或他人特征，不进 prompt）。

最终角色 prompt：

```
chisa (peach parfait) (wuthering waves), 1girl, red eyes, black hair, long hair, low twintails, white hat, white hairband, earrings, pink bikini, pink skirt, bracelet
```

### 标准精简 prompt 参考（目标形态）

```
lynae (peppermint) (wuthering waves), 1girl, solo, purple eyes, blonde hair, very long hair, low twintails, hair flower, earrings, white choker, black necklace, white cropped shirt, blue bikini, blue denim shorts, bracelet, white thigh strap
alf \(silver palace\), 1girl, blue eyes, pink hair, hair ribbon, cable tail, white maid apron, black skirt, red bowtie, bandolier, thigh strap, white pantyhose, high heels
promeia \(zenless zone zero\), 1girl, purple eyes, purple hair, short hair, low ponytail, black leotard, black cape, jewelry, black thighhighs, thigh boots
```

一条合格的精简 prompt 通常是 8–16 个标签：触发词开头，每个特征槽位只留一个视觉确认过的最具体标签，不含画质/姿势/场景词。

## 目录结构

```
character-tag-auditor/SKILL.md   # 审查规则（决策、类目边界、sparse/full、双角色、输出安全）
prompt-pyramid/SKILL.md          # 六层金字塔排序 + 净化规则 + 角色审查模式
prompt-pyramid/evals/evals.json  # prompt-pyramid 的回归用例
examples/                        # 三个完整案例
```

## 许可

MIT，见 [LICENSE](LICENSE)。上游同步：这两份 SKILL.md 的权威版本随 BDTM+ 迭代（有源码守卫测试锁内容），本仓库跟随其发布更新。
