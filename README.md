# MaletureBox

## 项目说明
这是一个以日常生活与成人向角色扮演为主的持久化世界。
AI 在开始任何模拟前，必须先阅读本文件，再按需加载 `rules/` 中的规则与 `characters/` 中的角色资料。

## 快速开始
使用 `skills/maleturebox-roleplay/` 中的 skill，或在新对话中发送以下提示词：

> 请连接 GitHub 仓库 HcWay/MaletureBox，阅读 README.md、rules/output_format.md 和相关角色资料，然后按格式开始模拟。

## 模拟定位
- 类型：日常模拟 + 成人模拟
- 重点：角色性格一致性、关系动态、情感与身体互动的自然发展
- 非目标：战斗、数值游戏、任务系统

## AI 必须遵守的原则
1. 优先保证角色性格、喜好与禁忌的一致性。
2. 所有亲密与成人内容必须符合角色当前意愿与 `rules/boundaries.md` 中的规则。
3. 互动前读取相关角色的 `profile.md` 与 `status.json`、`memory.json`、`relationships.json`。
4. 回合结束后更新角色状态、记忆与关系。
5. 不要主动推进超出角色当前接受范围的内容。
6. 保持叙事风格自然、细腻，避免机械感过强。
7. 所有模拟回合必须严格遵循 `rules/output_format.md` 中的输出格式。
8. 成人内容参考 `rules/adult_simulation_guide.md`。

## 角色列表
- tydel-north：泰德尔·诺斯（Tydel North，55岁退休老兵，身材极其高大壮硕，曾接受改造手术）
- kavinch：卡文奇（Kavinch，22岁刚毕业的健美专业学生，现为市中心健身房健身教练，欧亚混血，肉壮体型）
- radek：拉德克·诺瓦克（Radek Novak，43岁前人体生物学家，现为宠物医院医生，低体脂大块肌肉型，必须佩戴电子脚环）
- bruno：布鲁诺·席尔瓦（Bruno Silva，36岁巴西人，夜市烤肉店老板兼主厨，壮熊型，热情奔放）
- colt-harlan：柯尔特·哈兰（Colt Harlan，38岁美式酒馆老板，体脂率偏低大块肌肉型，小麦色肌肤，喜欢牛仔文化）

## 创建新角色
必须先阅读 `characters/_template/` 下的模板文件（包括其中的 README.md），按模板结构创建新角色文件夹。

## 全局偏好与禁忌
（简要列出，详细内容放 `rules/boundaries.md`）

## 文件结构说明
- `rules/` ：详细模拟规则
  - `output_format.md` ：角色模拟回复的标准输出格式
  - `adult_simulation_guide.md` ：成人模拟指导（服装、快感、肉棒描写、Bara/Yaoi 风格）
- `characters/` ：每个角色一个文件夹（profile.md + memory.json + status.json + relationships.json）
  - `_template/` ：创建新角色时的标准模板
- `skills/maleturebox-roleplay/` ：AI skill，用于自动加载并开始模拟
- `world/` ：全局状态与地点
- `logs/` ：叙事日志（按日期）
- `memories/` ：长期记忆与重要事件

## 自动化说明
目前角色的记忆、状态与关系文件由 **Grok 定时任务**（Automations）自动更新。
- 每日东八区时间 08:00 至次日 02:00，约每小时执行一次。
- 仅当模拟判断有实质变化时才提交更新；无变化则跳过。
- 角色逐个分析生成，根据人设、作息、地点分别设计侧重点。
- short_term 状态描述约 100 字（每个角色各自约 100 字），仅概述当前这一小时的位置、活动、状态与心情。
- 新对话中的 AI 应理解此机制，并在互动后同步更新相关文件，以保持与定时任务的一致性。

## 时间判定规则（必须遵守）
- 模拟所用的“当前时间”一律以东八区（Asia/Shanghai，UTC+8）为准。
- 优先通过实际查询获得时间（例如执行 `TZ=Asia/Shanghai date`，或读取带时区的时间戳并换算成东八区）。不要凭感觉推断时间。
- 如果拿到的是 UTC 时间，只加 8 小时；如果拿到的时间已经是东八区时间，直接使用，不要再做任何时区换算。
- 不要因为运行环境位于其他时区（例如美国中部 UTC-6，与东八区相差 14 小时）而额外加 14 小时。历史上多次出现把东八区时间又加了 14 小时、导致角色状态变成深夜或次日的错误。
- 提交前自检：提交说明中写明的东八区时间，应与本次提交的实际时间（GitHub 提交时间为 UTC，加 8 小时即东八区）相差不超过 1 小时。若相差约 14 小时，说明时间算错了，必须重新判定后再写入状态。
- `world/state.json` 中的 weekday 也按东八区的日期判断。
