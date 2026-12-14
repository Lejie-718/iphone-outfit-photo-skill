# iPhone 生活实拍上身图

**给一件衣服，做一组像朋友在街头随手拍下的穿搭图。**

`iphone-outfit-photo` 是一套面向 Codex 等支持 Skills 的助手的工作流程。它把参考图分工、拍摄计划、逐图验收和封面文案放在一起。你还可以只让它检查已有照片，或只修一处细节。

[快速下载](https://github.com/Lejie-718/iphone-outfit-photo-skill/archive/refs/heads/main.zip) · [技能入口](SKILL.md) · [拍摄案例索引](references/catalog.md) · [质量标准](references/project/QUALITY_BRIEF.md) · [MIT 许可](LICENSE)

## 用一件黑色牛仔外套试试

准备经授权的人脸照、自然站姿全身照、衣服正反面和关键细节图。对取景地点有要求时，加一张现场参考图。把照片附在对话里，发送下面这句话。

> 使用 $iphone-outfit-photo，按我提供的人物和黑色牛仔外套，做一组自然的街拍上身图。保留原来的体型，别改胸袋和纽扣。先做一张全身图，核对通过再扩展。最后选一张封面，配标题和文案。

默认计划是 **3 个场景，每景 3 张**。可以把数量改成一张，或指定场景和动作。下面是一份可调整的拍摄计划。

| 场景 | 第一张 | 第二张 | 第三张 |
| --- | --- | --- | --- |
| 街角 | 走过路口，展示衣摆 | 停下回望，展示侧面 | 整理衣领，拍胸袋细节 |
| 咖啡店 | 推门进店 | 靠窗落座 | 端杯看向街外 |
| 天台 | 靠栏远望 | 迎风整理袖口 | 转身展示背面 |

助手会对照原图检查人物、体型、版型、图案、现场光影和接触关系。每张记录通过、失败或无法确认。只交付通过的图片，默认从中选一张封面，附标题和约 100 字文案。张数是计划值，实际交付取决于素材、可用工具和验收结果。

## 安装到 Codex 项目

1. 下载并解压仓库，找到直接包含 `SKILL.md` 的文件夹。
2. 将这个文件夹改名为 `iphone-outfit-photo`，完整放进目标项目的 `.agents/skills/` 下。保留 `agents/` 和 `references/`。
3. 在目标项目打开 Codex，输入 `$iphone-outfit-photo` 调用。若未显示，重启 Codex 后再试。详见 [Codex Skills 文档](https://developers.openai.com/codex/skills/)。

也可在目标项目根目录执行以下命令，目标文件夹应为空或尚未创建。

```sh
git clone https://github.com/Lejie-718/iphone-outfit-photo-skill.git .agents/skills/iphone-outfit-photo
```

## 只验收，或只修局部

**不出图，先看素材够不够**

> 使用 $iphone-outfit-photo，只检查这组参考图。哪些衣服细节能看清，哪些需要补拍？给出拍摄计划，先不要生成。

**只验收已有图片**

> 使用 $iphone-outfit-photo，对照原始参考逐张检查这组照片，给出判断和简短依据。从通过的照片中选一张封面，不要修图。

**局部返工**

> 使用 $iphone-outfit-photo，只修第二张胸袋的形状和纽扣位置，保留人物、姿态、背景与光线。对照商品图复查，另存新版。

## 能力与素材边界

- 生成与编辑依赖运行环境中已授权、支持参考图的图像工具。本仓库不附带图像模型、额度或 API 密钥。没有适用工具时，可以先做规划和素材检查。
- iPhone 指期望的手机成像观感。生成图片不能宣称为真实设备拍摄，也不能用来判断衣服的实际尺码或合身程度。
- 公开版包含[工作流程](references/project/AGENTS.md)、[质量与验收](references/project/QUALITY_BRIEF.md)、[拍摄参考](references/project/references/上身图参考标准.md)和 14 批文字索引。所有案例均为文字，不含人物、商品、场景原图或历史成片。
- 请仅使用拥有相应授权的素材。把个人照片放在自己的工作区，勿上传到公开仓库或 Issue。

## 许可

Copyright © 2026 Lejie-718 · [MIT License](LICENSE)
