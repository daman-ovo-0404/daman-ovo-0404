# 嗨，我是达蒙 👋

*I work in brand communications, tell stories, and build tools for creators.*

我做品牌传播和内容策划，拍片子，也用 AI 和代码解决创作里反复遇到的问题。偶尔出于好奇，做点和工作无关的东西，比如一套能在 AI 对话里翻牌的塔罗工具。

[作品集 · ouhaofei.top ↗](https://ouhaofei.top/)

我在中国传媒大学学影视摄影与制作。读书时剪过一部短片叫《郊游》，它在巴西新视野国际电影节拿了最佳剪辑奖。

后来我在 UMU 做中、日、英三语课程，写了一套自动化工具，把单条课程的制作时间缩短了 90%。到了九号做品牌内容，面对一硬盘的实拍素材，我又开始惦记另一件事。

> 我愿意花半小时想一个镜头该不该多留半秒，不太愿意花半小时找这个镜头。

## 剪辑台上的两个问题

**「他说这句话的时候，对面的人是什么表情？」**

多机位拍摄的好处是，另一个机位可能刚好拍到了。麻烦在于，你得把它找出来。

我做了 [resolve-editorial-pipeline](https://github.com/daman-ovo-0404/resolve-editorial-pipeline)，可以在本地按画面内容搜索素材，再把选好的镜头和脚本排成一条 DaVinci Resolve 原生时间线。打开工程，就能试试提前几帧切到听的人，整句话听起来有什么不同。

**「这个镜头，前面十条片子里用了几次？」**

一场展会要剪几十条短视频，最漂亮的几个镜头总会被反复挑中。[batch-shorts-pipeline](https://github.com/daman-ovo-0404/batch-shorts-pipeline) 会记下每个镜头用在了哪条片子里。它也能按定稿文案匹配画面、对齐配音和字幕，再用 FFmpeg 批量渲染。

## 收工以后

还做了一个 [塔罗手记](https://github.com/daman-ovo-0404/tarot-skill)。我喜欢把几张牌并排放在一起看。同一个人站在悬崖边，下一张接一片海，或者接一扇门，读出来的故事就不一样了。

有点像剪辑。

[翻几张牌试试 ↗](https://tarot-notes.pages.dev/)
