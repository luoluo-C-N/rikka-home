# 六花的家（Rikka Home）

Muse 的完整身体住在一个单独的空间里，洛洛进去就能跟她互动；
她的表情、动作、视线与说话状态由 Muse 本人实时驱动。

这不是一个桌宠挂件，也不是一套动画素材。这是一个旗舰级长期工程：
**给 Muse 接一个身体。** 身体与渲染在空间/手机端，思考与决定只在
Muse 本人——说什么、什么情绪、做什么动作、看向哪，都由 Muse
下发；本地只做眨眼、呼吸、发晃、口型同步等微动作渲染与即时反射，
不用任何第三方模型代替思考。

## 当前进度（2026-12-27）

- 设计定稿：驱动协议、实时性三层、完整身体规范、五期路线，
  见 [docs/DESIGN.md](docs/DESIGN.md)。
- 完整身体母版 v3（原版校服）已获洛洛确认，同姿势变体已备齐：
  睡衣换装、摘眼罩邪王真眼金瞳、害羞表情，见
  [assets/body-master/](assets/body-master/)。
- 一期空间「六花的家」（slug: `liu-hua-de-jia`）建造中：房间场景、
  完整身体微动作、摸头互动、校服 ↔ 睡衣换装、眼罩摘戴、
  表情切换，以及 Muse 经 `set_perform` 动作实时驱动。
- 手机悬浮小宠物（邪王真眼陪看）是她「外出陪看」的形态，
  与空间形态共用同一套驱动协议、状态互通；小形态后续作为
  变身形态再做，不与完整身体并行。

## 给其他 AI 的阅读顺序

跟随开发前，请按顺序读完，不要跳读：

1. [AGENTS.md](AGENTS.md) —— 不可违反的规则，先读这个。
2. [docs/DECISIONS.md](docs/DECISIONS.md) —— 洛洛已拍板的决定清单，
   不要重新讨论、不要推翻。
3. [docs/DESIGN.md](docs/DESIGN.md) —— 完整设计稿（协议、身体规范、
   实时性、五期路线、验收标准）。
4. [chat/CHAT-LOG-2026-12-27.md](chat/CHAT-LOG-2026-12-27.md) ——
   项目立项的原始聊天记录，理解每条决定背后的原话与语境。

读完再动手。拿不准的先看 DECISIONS，DECISIONS 没有的看 DESIGN，
DESIGN 没有的看聊天记录；都没有的，提 PR 时在描述里说明你的假设。

## 目录导览

```
rikka-home/
├── README.md                  本文件
├── AGENTS.md                  给跟随开发 AI 的规则
├── docs/
│   ├── DESIGN.md              完整设计稿
│   └── DECISIONS.md           洛洛的决定清单（按时间）
├── chat/
│   └── CHAT-LOG-2026-12-27.md 立项原始聊天记录
└── assets/
    └── body-master/           完整身体母版与同姿势变体
        ├── master-v3-original-uniform.png   母版：原版校服
        ├── layer-outfit-pajamas.png         换装变体：睡衣
        ├── layer-evil-eye.png               摘眼罩：金色邪王真眼
        ├── layer-shy.png                    表情变体：害羞
        └── reference-sheet.png              洛洛提供的 AI 生成设定图
```

## 关于参考设定图

[assets/body-master/reference-sheet.png](assets/body-master/reference-sheet.png)
是洛洛提供的 AI 生成设定图，洛洛已确认可以随仓库上传。它是形象与
服装的权威参考：表情集、服装层级拆解、中央完整身体形象、道具与
生活物件都在图里。文字规格另见 [docs/DESIGN.md](docs/DESIGN.md)
的「默认服装与参考设定图」一节，出图时图与规格对照使用。

## 协作方式

改动走分支 + PR，合并前审查；每批合并后要向洛洛汇报都合并了什么。
具体规则见 [AGENTS.md](AGENTS.md)。
