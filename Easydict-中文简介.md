

## Easydict 是什么？



`Easydict` 是一个简洁易用的 Raycast 词典扩展，可轻松优雅地查找单词或翻译文本，特别针对英语和中文单词进行了优化。开箱即用，能自动识别输入的文本语言，借助有道、百度和彩云翻译 API 支持 23 种翻译语言。

![log](https://cdn.jsdelivr.net/gh/tisfeng/ImageBed@main/uPic/log.png)

## 功能

- [x] 开箱即用，方便查找单词或翻译文本。

- [x] 优雅实用的用户界面，友好的 UI 交互和提示。

- [x] 自动识别输入文本的语言类型，并将其翻译成偏好语言。

- [x] 提供丰富的单词查询信息，包括基本翻译、发音、多个词性和解释、形式和时态、网络翻译和网络短语。

- [x] 显示包含单词的考试类型，如四级和六级、托福、雅思等。

- [x] 支持自动查询剪贴板内容，默认启用。

- [x] 支持打开 [欧路词典](https://www.eudic.net/v4/en/app/eudic) 快速查找单词（若电脑上有安装）。

- [x] 支持快速搜索在线词典翻译，支持 Eudic、Youdao 词典和谷歌翻译。

- [x] 支持文本合成语音（TTS）。

- [x] 支持快捷方式 `Cmd`+`S 快速播放查询词的发音。

- [x] 支持显示多个翻译结果，目前支持有道、百度和彩云翻译 API。

- [x] 支持 23 种语言。

下一步：

- [ ] 支持更多词典 API，如同义词、同义词、反义词、金山词霸等。

- [ ] 支持更多翻译 API，如苹果系统翻译、谷歌翻译等。

- [ ] 优化文本合成语音的实现，当前只是是简单的调用 `say` shell 命令。

- [ ] 更多功能正在开发中...

![log-exam-action](https://cdn.jsdelivr.net/gh/tisfeng/ImageBed@main/uPic/log-exam-action.png)

![With](https://cdn.jsdelivr.net/gh/tisfeng/ImageBed@main/uPic/With.png)

![增强](https://cdn.jsdelivr.net/gh/tisfeng/ImageBed@main/uPic/%E5%A2%9E%E5%BC%BA.png)

![你是非常可爱](https://github.com/tisfeng/ImageBed/blob/main/uPic/你是非常可爱.png?raw=true)

## 进阶

实际上，你不需要做任何额外设置它就能工作得很好。 以下是进阶文档，面向那些希望更好地使用 `Easydict` 或想了解该扩展工作原理的用户。

### 偏好语言

默认偏好语言为简体中文和英文。您可以根据自己的喜好进行更改。
偏好语言有两个主要功能：

<details>
  <summary> 首先，它提高了输入文本语言自动识别的准确性。 </summary>
在自动识别过程中，偏好语言将按顺序优先。这是因为一些单词可能同时代表多种语言，自动识别程序无法按预期工作。在大多数情况下，输入文本的自动识别功能都能正常工作，只有极少数特殊情况除外。例如，有道翻译会自动将英语单词 `heel` 识别为荷兰语，然后翻译结果就不是我们所期望的。此时，如果您的 `Easydict` 偏好语言包含英语，它将首先被识别为英语并正确翻译。
</details>

<details>
  <summary> 其次，它用于确认目标翻译语言。 </summary>
例如，如果您任意输入一个句子，它将被翻译成第一种偏好语言。如果输入句子自动识别的语言与第一种偏好语言相同，它将自动翻译为第二种偏好语言。
</details>

[有道翻译](https://fanyi.youdao.com/?keyfrom=dict2.top)

![image-20220531223631425](https://cdn.jsdelivr.net/gh/tisfeng/ImageBed@main/uPic/image-20220531223631425.png)

![image-20220531223609010](https://cdn.jsdelivr.net/gh/tisfeng/ImageBed@main/uPic/image-20220531223609010.png)

### 剪贴板自动查词

<details>
	<summary> 自动查询剪贴板文本功能，默认开启。 </summary> 
为了更好地匹配自动剪贴板查询功能，最好为 `Easydic`设置一个快捷键，例如 `Shift`+`Cmd`+`E`，这样在复制文本后，您可以直接通过快捷键查询单词，这将非常流畅和优雅。
此外，为了避免频繁查询相同的剪贴板单词，我们设置了一个 `10分钟` 限制，也就是说，剪贴板上的最新单词在10分钟内只会自动查询一次，当然，您可以随时手动粘贴和查询。
</details>


### 选择目标翻译语言

<details>
  <summary> 指定目标翻译语言功能。默认关闭。 </summary>
默认情况下，扩展将自动选择偏好语言作为目标翻译语言，但有时如果您想手动指定某一种语言作为目标语言，您可以在偏好设置页打开 `选择目标翻译语言` 选项，然后您就可以在操作面板中临时选择另一种目标语言。
</details>

### 翻译服务

为了便于使用，我们提供了一些内置翻译服务的 appId 和 appKey，但这些服务本身是有请求频率限制的。如果许多人同时使用它们，它可能会变慢甚至停止。因此，为了获得更好的使用体验，您最好申请自己的 appId 和 appKey，然后替偏好设置页的内置服务。

别担心，这些翻译服务有免费配额。一般来说个人使用足够了。

申请链接：

- [有道翻译](https://ai.youdao.com/price-center.s#servicename=fanyi-text)

- [百度翻译](https://fanyi-api.baidu.com/)

- [彩云小译](https://dashboard.caiyunapp.com/user/sign_in/)


## 感谢

这个项目的灵感来自 [raycast-Parrot](https://github.com/Haojen/raycast-Parrot)，并以此为基础开发。`Easydic` 改进了许多 UI 显示，添加了更实用的功能，删除了一些复杂或不适当的操作，并对原始项目进行了大量优化和改进。

最后，欢迎所有对这个项目感兴趣的人来提 issue 和 PR，该项目目前还处在快速发展阶段，任何实用的建议或是有趣的想法都是可以的，不保证一定会接受，但一定会考虑。另外，如果是提交 PR 的话，建议可以先开一个 issue 简单描述一下 PR 的内容，或是在 [discussions](https://github.com/tisfeng/Raycast-Easydict/discussions) 简短讨论一下，避免 PR 内容与我目前正在开发的特性冲突，感谢。


