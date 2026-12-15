# Editorial Deck Skill

**Apple 官网极简 × 4A 大画幅编辑张力** —— 专治“小字堆砌、框里套框、模板油腻感”的 AI PPT / Keynote 视觉生成 Skill。

只需提供一份产品介绍或方案大纲，AI 即可严格按大字层级、满幅压底构图与极简留白法则，输出画廊级商业演示稿。

---

## Showcase · 集之 KOS 产品介绍示例

以下 4 页演示稿由本 Skill 基于 [集之 KOS](https://kos.zitzolab.com/) 公开产品介绍提炼生成，完整示范 **全屏大片、50/50 满幅分屏、无缝三联拼贴、深空黑巨幅数据** 四种核心版式：

**01 · 封面｜全屏大片压底（Layout A）**
![Slide 01 - Cover](./assets/01-cover.png)

**02 · 破局定调｜50/50 满幅分屏 + 纤细铺垫与重锤金句（Layout B）**
![Slide 02 - Insight](./assets/02-insight.png)

**03 · 产品闭环｜0px 无缝三联全屏拼贴 + 粗细混排大字（Layout C）**
![Slide 03 - Triptych](./assets/03-triptych.png)

**04 · 商业模式｜深空黑画布 + 苹果渐隐叙事与巨幅数字**
![Slide 04 - Metrics](./assets/04-metrics.png)

---

## 为什么这套风格不一样

本 Skill 内置四条一票否决红线：

- **拒绝碎字**：全套画布不出现 `< 22pt` 正文与灰色小描述，宁可删去一半废话把字放大。
- **零琐碎装饰**：彻底移除页顶英文眉标、底部固定页脚条、页码、胶囊标签与碎小彩色序号。
- **零框里套框**：没有卡片嵌套、没有描边相框、没有圆底小图标，只用留白与字重制造秩序。
- **图片 100% 压底**：单图直抵画布边缘，多图 0px 无缝满幅拼贴，绝不缩在黑边或白框里悬浮。

---

## 目标人群

- **创始人与产品负责人**：需要快速做出发布会级产品介绍、融资路演与官网级 Deck。
- **品牌、市场与 4A 提案团队**：需要高审美、强视觉统治力的商业提案与公司介绍（Credential）。
- **独立创作者与 AI 工作流玩家**：受够了传统 AI PPT 满屏小卡片与廉价渐变，希望一键产出克制高级的视觉稿。

---

## 快速使用

### 1. 安装 Skill

将本仓库中的 [`SKILL.md`](./SKILL.md) 放入你常用 AI Agent 的 skills 目录：

```bash
# Claude Code / Codex / OpenCode / Antigravity 通用路径示例
mkdir -p ~/.agents/skills/editorial-deck
curl -fsSL https://raw.githubusercontent.com/zitzolabcc/editorial-deck-skill/main/SKILL.md \
  -o ~/.agents/skills/editorial-deck/SKILL.md
```

或者直接克隆仓库并引用 `SKILL.md`：

```bash
git clone https://github.com/zitzolabcc/editorial-deck-skill.git
```

### 2. 对话调用

在支持 Agent Skills 的工具中直接发给 AI：

```text
请使用 editorial-deck skill，根据以下产品资料生成 5 页商业介绍 PPT（HTML 16:9 演示稿）。
品牌强调色使用 #F05B26（可替换为你的任意品牌主色），不放多余页眉页脚。
```

### 3. 自由定制品牌

本 Skill 面向所有品牌通用，可在提示词中直接覆盖默认配置：

- **强调色**：默认 `#F05B26`（Signal Orange），可替换为任意单一高对比品牌色。
- **画布节奏**：自由交替纯白 `#FFFFFF`、深空黑 `#111111` 与全屏实拍大片。
- **字体**：锁定 100% 免费商用字体 `Noto Sans SC / 思源黑体` + `Inter`（或整体平替为 `HarmonyOS Sans SC` / `MiSans`）。

---

*Distilled from the **Z/TZO 集之互动** Editorial Brand System v2.0 · [MIT License](./LICENSE)*
