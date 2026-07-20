# 案例 1：单角色精简审查 / Single-character sparse audit

场景：为 `chisa (peach parfait) (wuthering waves)` 洗一个 40 张图的泳装训练集。锁定触发词 + 一张泳装参考图，风格选 **sparse（精简）**。

Scenario: cleaning a 40-image swimsuit dataset for one character, with the trigger locked and one swimsuit reference image, style **sparse**.

## 输入清单 / Input inventory

调用方统计整个数据集的标签词频（每图去重）后交给模型：

```json
{"tags":[
  {"Tag":"chisa (peach parfait) (wuthering waves)","Count":40},
  {"Tag":"1girl","Count":40},          {"Tag":"looking at viewer","Count":33},
  {"Tag":"swimsuit","Count":31},       {"Tag":"bikini","Count":29},
  {"Tag":"skirt","Count":27},          {"Tag":"twintails","Count":26},
  {"Tag":"outdoors","Count":25},       {"Tag":"black hair","Count":24},
  {"Tag":"hat","Count":22},            {"Tag":"low twintails","Count":21},
  {"Tag":"red eyes","Count":21},       {"Tag":"long hair","Count":20},
  {"Tag":"white headwear","Count":19}, {"Tag":"smile","Count":18},
  {"Tag":"earrings","Count":16},       {"Tag":"white hairband","Count":15},
  {"Tag":"plaid","Count":12},          {"Tag":"plaid bikini","Count":11},
  {"Tag":"bracelet","Count":11},       {"Tag":"frills","Count":10},
  {"Tag":"bikini skirt","Count":9},    {"Tag":"twin braids","Count":8},
  {"Tag":"sky","Count":8},             {"Tag":"2girls","Count":6},
  {"Tag":"blonde hair","Count":6}
]}
```

## 模型决策（视觉复核后）/ Decisions after visual review

| 标签 | 决策 | 目标 | 依据 |
|---|---|---|---|
| chisa (peach parfait)… | keep | — | 锁定触发词，`prompt_order 0` |
| 1girl | keep | — | 主体数，进 prompt |
| red eyes / black hair / long hair | keep | — | 视觉确认的核心特征 |
| low twintails | keep | — | 视觉确认的发型canonical形态 |
| twintails | replace | `low twintails` | 泛化发型 → 已确认的具体形态 |
| twin braids | replace | `low twintails` | 误标 → 同上 |
| bikini | replace | `pink bikini` | 参考图确认颜色（带色形式此前不存在也允许） |
| plaid bikini | delete | — | sparse 模式删图案词 |
| skirt | replace | `pink skirt` | 泛化 → 视觉确认的带色词 |
| bikini skirt | replace | `pink skirt` | 碎片 → 同一目标（多源一目标合法） |
| swimsuit | delete | — | 已有具体泳装词，泛化类目冗余 |
| hat | replace | `white hat` | `hat`+`white headwear` 归一 |
| white headwear | replace | `white hat` | 同上 |
| white hairband / earrings / bracelet | keep | — | 视觉确认的佩饰 |
| plaid / frills | delete | — | sparse 删图案/褶边 |
| looking at viewer / smile / outdoors / sky | keep | — | 保护类目（构图/表情/场景），**不进 prompt** |
| 2girls / blonde hair | keep | — | 多人图证据 / 他人发色，保留在文件里，**不进 prompt** |

要点：受保护类目（动作、表情、场景、构图、主体数）模型**无权删改**——即使它想删，调用方也会强制回退为 keep；`uncertain` 用于参考图看不到的部位（不修改文件）。

Key points: protected categories can never be deleted by the model (the caller forces them back to `keep`); `uncertain` is reserved for features the reference cannot verify and modifies nothing.

## 最终角色 prompt / Final prompt

```
chisa (peach parfait) (wuthering waves), 1girl, red eyes, black hair, long hair, low twintails, white hat, white hairband, earrings, pink bikini, pink skirt, bracelet
```

排序由 prompt-pyramid 的金字塔决定：触发词 → 主体数 → 眼 → 发色 → 发长 → 发型 → 头饰 → 首饰 → 泳装 → 下装 → 手饰。数据集文件里 `looking at viewer`、`outdoors`、`2girls` 等原样保留。

## 应用到文件 / Applying to files

某张图原始标签：

```
chisa (peach parfait) (wuthering waves), 1girl, swimsuit, plaid bikini, bikini, skirt, twintails, hat, white headwear, smile, outdoors
```

应用决策后：

```
chisa (peach parfait) (wuthering waves), 1girl, pink bikini, pink skirt, low twintails, white hat, smile, outdoors
```

（`swimsuit`/`plaid bikini` 删除；`bikini`→`pink bikini`；`skirt`→`pink skirt`；`twintails`→`low twintails`；`hat` 与 `white headwear` 都归一到 `white hat` 并自动去重；保护词原位保留。）
