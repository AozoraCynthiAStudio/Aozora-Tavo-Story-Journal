<p align="center">
  <img src="docs/story-journal.jpg" alt="Aozora 故事手记：海湾夜色中的故事档案" width="960">
</p>

<h1 align="center">Aozora 故事手记</h1>
<p align="center"><strong>把故事里值得记住的事，留给下一章。</strong></p>
<p align="center">
  <a href="https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Story-Journal/releases/latest"><strong>下载 .tpg</strong></a>
  &nbsp;·&nbsp; <a href="#快速上手">快速上手</a>
  &nbsp;·&nbsp; <a href="#english">English</a>
</p>

---

## 长篇聊天的前情，随时翻得到

故事聊久了，几章前的约定、人物关系和未解的线索容易被新剧情盖过去。故事手记会分批把已发生的剧情整理成条目。你可以翻阅、编辑或重新整理，续聊时插件再把相关前情按时间顺序带回去。

<p align="center">
  <img src="docs/journal-home.png" alt="手记首页：整理进度、整理间隔和保留楼数" width="280">
  &nbsp;&nbsp;
  <img src="docs/journal-entries.png" alt="记忆簿：按楼层查看已经整理的剧情条目" width="280">
</p>

| 功能 | 怎么用 |
| --- | --- |
| **自动整理** | 默认攒够 10 个待整理楼层就开始整理，也可以点「立即整理」。 |
| **按聊天分开保存** | 在记忆簿里查看和编辑条目，不同聊天的手记不会混在一起。 |
| **保留最近原文** | 默认保留最近 5 楼。开启自动隐藏后，手记保存成功才收起对应的旧楼层。 |
| **选择整理模型** | 默认跟随当前聊天的文本模型，也可以在「模型连接」中指定 API。 |

## 快速上手

1. 使用 **Tavo 1.16.0 或更新版本**，从 [Releases](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Story-Journal/releases/latest) 下载 `.tpg`。
2. 在 Tavo 的插件管理中导入并启用，确认聊天已开启支持插件运行的渲染模式。
3. 在聊天右侧栏打开「Aozora 故事手记」。整理间隔和保留楼数都能在首页调整。

手记可以独立使用，不需要安装剧情罗盘。整理会额外调用文本模型；如果使用自定义 API，待整理的剧情原文会交给所选的服务处理。

如果现在用的是编号为 2.x 的内部开发包，先保留原安装包和聊天数据：正式版重新从 1.0.0 起算，尚未验证能否直接覆盖较高版本的开发包。

## English

**Aozora Story Journal** is a standalone long-term memory plug-in for Tavo. It turns past scenes, character relationships, and promises into editable notes, then brings relevant context back when you continue the story. Notes are kept separately for each chat. Story Compass is not required.

Requires **Tavo 1.16.0 or later**. Download the `.tpg` from [Releases](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Story-Journal/releases/latest), import and enable it in Tavo, then open the journal from the chat sidebar. The plug-in interface and package metadata are in Simplified Chinese.
