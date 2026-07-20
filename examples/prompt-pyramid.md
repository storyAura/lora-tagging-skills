# 案例 3：prompt-pyramid 排序 / Visual-weight ordering

把散乱 tag 堆整理成一条按视觉权重金字塔排序的干净 prompt：**触发词/主体数 → 眼·发颜色 → 头部细节 → 上装（外→内） → 手 → 腿 → 鞋 → 姿势 → 场景/画质**。同时净化：下划线转空格、去画师词、去 `cute/beautiful` 类无效修饰、去重、去权重括号。

## 例 1：散乱角色表 / Scattered character sheet

输入：

```
artist:greg rutkowski, long_hair, black_boots, 1girl, blue_eyes, ahoge, red_jacket,
white_dress, blonde_hair, sidelocks, hair_ribbon, black_gloves, black_thighhighs,
cute, beautiful, solo, hair_between_eyes
```

输出（一行）：

```
1girl, solo, blonde hair, blue eyes, long hair, ahoge, sidelocks, hair between eyes, hair ribbon, red jacket, white dress, black gloves, black thighhighs, black boots
```

层级流：`1girl, solo`（主体）→ `blonde hair, blue eyes`（颜色锚点）→ 发型/发饰（头部一次成型）→ `red jacket → white dress`（外层先于内层，防止内层颜色渗到外套）→ 手→腿 → `black boots` 收尾锚定下半身。画师词与 `cute/beautiful` 被净化删除。

## 例 2：带中间层的穿搭 / Outfit with a midlayer

输入：

```
green_cape, 1girl, brown_eyes, twin_drills, pink_hair, hairband, white_blouse,
long_skirt, ankle_boots, white_gloves, sitting
```

输出：

```
1girl, pink hair, brown eyes, twin drills, hairband, green cape, white blouse, long skirt, white gloves, ankle boots, sitting
```

`green cape`（外）→ `white blouse`（内）→ `long skirt`；`sitting` 是姿势，放角色块末尾。

## 例 3：角色审查模式 / Character-audit mode

与 character-tag-auditor 配合时，prompt-pyramid 负责最终角色 prompt 的排序：触发词永远第一（`prompt_order 0`），只输出 `include_in_prompt: true` 的标签，且同一特征槽只留最具体的带色 canonical 形态：

```
alf \(silver palace\), 1girl, blue eyes, pink hair, hair ribbon, cable tail, white maid apron, black skirt, red bowtie, bandolier, thigh strap, white pantyhose, high heels
```

注意它不会把 `skirt` 和 `black skirt` 同时留下，也不会自己发明颜色——带色形式必须来自视觉确认。
