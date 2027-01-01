# mino短视频封面skill

把一个选题做成手机上看得清的封面。可以直接出一张，可以做两版对比，也可以根据同一条视频分别写抖音、小红书、视频号的发布文案。

## 两种做法有什么区别

同样一句「一份简历，能走出几条路？」，可以拍成两种完全不同的画面。

|  | 创意道具 · 珍妮丁丁方向 | 大字演示 · 抖音封面生成器方向 |
| --- | --- | --- |
| 画面 | 创作者把一张简历放进机器，五条纸带从同一出口伸出来 | 创作者把手机举到镜头前，手指落在五个选项中的一个 |
| 第一眼 | 一份经历能有多种走法 | 点进工具可以选什么 |
| 适合 | 让人记住抽象概念 | 展示具体操作 |
| 注意 | 道具要能看懂，不要让人误会在卖机器 | 高亮的选项容易被当作整期主题 |

[看两段完整提示词和配文](examples/resume.md) · [按题材选六种构图](references/layouts.md) · [抖音大字演示做法](references/douyin.md)

## 安装到 Codex

将下面这段话发给 Codex 即可。

```text
请从 https://github.com/shuminghuang1999-cmd/mino-short-video-cover 安装 mino-short-video-cover。SKILL.md 位于仓库根目录。保留 agents、references、examples 和 assets 的目录结构。如果已有同名的个人版，请先备份并保留本机案例与选图设置，不覆盖个人素材。
```

也可以在 Windows PowerShell 首次安装。

```powershell
$base = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
git clone https://github.com/shuminghuang1999-cmd/mino-short-video-cover.git (Join-Path $base 'skills/mino-short-video-cover')
```

装好后新开一个对话，输入 `$mino-short-video-cover`。只需这一个技能，无需安装下方提及的其他项目。实际生成图片需要当前助手具备出图能力，只有文字能力时仍可做选题、提示词和发布包装。

## 直接试一下

**真人实测**

```text
用 $mino-short-video-cover 做一张抖音封面。视频讲的是我怎么把一小时采访整理成一页提纲。用我上传的单人照和这张提纲截图，重点让人看到整理后的结果。
```

**同题两版**

```text
用 $mino-short-video-cover 给这条视频做珍妮丁丁版和抖音封面生成器版。用同一张人物照、同一个标题，换动作和场景。给我原图和缩略图对比。
```

**保留已定稿的部分**

```text
用 $mino-short-video-cover 只改我上传的这张图。把手指从第四个选项移到分叉起点，标题、人物、颜色和五个选项的文字全部保留。
```

**发布文案**

```text
用 $mino-short-video-cover 根据这份口播稿写抖音、小红书、视频号三版发布文案。说明我为什么做这个工具，用一个例子讲清楚第一步，邀请感兴趣的人留言。只写文案。
```

## 比一比缩小后还能看清什么

下载或克隆仓库，在浏览器里打开 [assets/compare.html](assets/compare.html)，选两张成品即可等宽对比或切换到约 160 像素宽的缩略图。页面在本机读取图片，不发起上传，也不保存手选的文件。对比工具不需要启动服务器。

[工作流入口](SKILL.md) · [出图检查](references/production.md) · [标题和平台写法](references/publishing.md)

## 素材与来源

公开版使用独立编写的工作流与文字案例，不包含个人照片、博主截图、账号资料或其他项目的原始技能包。想复用自己的照片，可以给助手一份仅在本机存放的选图说明，标明可用的单人照和仅限存档的合照。首次使用也可以直接提供照片。请勿将私人素材提交到公开仓库。

创意包装方法参考 [珍妮丁丁 · JennieWei](https://github.com/JennieWei/jennie-dingding-cover-packager)，大字演示方法参考 [Douyin Cover Builder · 0x00000003](https://github.com/0x00000003/douyin-cover-builder)。标题策略也借鉴了 [dontbesilent2025 的 dbskill](https://github.com/dontbesilent2025/dbskill)。刘量AI、阿杜Next 等名称指创作参考，案例由 mino 整理，未与相关创作者联合发布。
