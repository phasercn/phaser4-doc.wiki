原文：[Phaser 4 Development Process](https://www.patreon.com/posts/phaser-4-process-29671934)

发布时间： 2019 年 9 月 3 日

很多同学都问我关于 Phaser 4 的情况。为了避免以后出现疑惑，我来澄清一些事实。截止本文发布之日：

1.  Phaser 4 的开发工作还没有开始。现在仍处在研发阶段。

2.  Phaser 3 的开发工作还在继续，至少会持续到 2019 年底。

3. 现在还没有 git 库，原因见第 1 条。

4.  git 库会在准备好的时候开放出来。但是只有 Phaser Patrons 上可以看到示例。

5. 没错， Phaser 4 将使用 TypeScript 开发。

6. 你并不一定要用 TypeScript 开发你的游戏。

7. 如果你想提交 PR ，你需要使用 TypeScript 。

8. 目前还不确定 API 会发生什么样的变化，原因见第 1 条。不过本文后面会继续阐释相关原因。

我注意到这个星期微软发布了 [TypeScript 3.6 版本](https://devblogs.microsoft.com/typescript/announcing-typescript-3-6/)。其中包含了很多非常炫酷的新特性。如果你没接触过 TypeScript ，并且想了解为什么我要使用 TypeScript ，你可以读一下上面的链接。

我想对底层语言的更改是我在开发过程中必须习惯的。至少，从这个新版本开始，我会迈出正确的一步。在改版的过程中跟踪TypeScript的变化非常重要，这样才能把新特性始终掌握好，以便在后面将他们引入。

### 新版本存在的问题

每次 Phaser 发布新版本的时候，你在更新日志中最关心什么内容？如果你和大多数同学一样，肯定会最先关注新特性。事实上，从 Phaser 最初发布的时候起，我就把新特性放在首位。对新事物、新特性和新技术的兴趣是人类与生俱来的，尤其是在技术领域。我们所处的环境一直在强化一个信念——越多就是越好。速度越快的 CPU 可以运行越多的指令，新的 GPU 绘制更多的图形，各种框架包含了无数的新特性，软件也有更多更酷炫的功能。这种循环永不终止，事实上消费者和终端用户也一直期待如此。

你还记得什么时候看到过一个软件很自豪地**删除**了很多特性？这种情况似乎永远不会发生，因为这似乎不是一个值得称赞的现象。所以，现在的软件变得越来越臃肿、复杂。软件界面也跟着不断地改善，来帮助用户发掘一些可能永远也不会用到的特性。

![dilbert-400-features](https://raw.githubusercontent.com/phasercn/phaser4-doc/master/src/assets/blog/%E3%80%90%E5%AE%98%E6%96%B9%E3%80%91%20Phaser%204%20%E5%BC%80%E5%8F%91%E8%BF%9B%E5%B1%95/dilbert-400-features.gif)

历史总是相同的，很多 APP 最初都本着极简主义的思想，后来却发展得越来越庞大，这时候出现一个功能相似、简单易用的新 APP ，人们就会惊讶：“运行起来好快啊，没有那些杂七杂八没用的功能”，于是老 APP 就慢慢的销声匿迹了。我敢肯定你现在能想到很多款类似的 APP 。我就经历过 ICQ 、 MSN 和 Winamp 等软件的兴衰。它们的功能都疯狂地膨胀，最终走向了死亡。

用早期的 Photoshop 和 Word 为例做个比较，它们最早的功能只是现在所有功能的一小部分，但是有多少人用到了它们的新功能呢？像 Adobe 和微软这样的公司总是增加新功能，但却甚少见到它们砍掉某些功能。所以它们开发软件的时候一定是在想“这个功能也许可能会有用”。毕竟功能越多，就越容易在同类产品相比较的时候胜出。

![microsoft-word-feature-creep](https://raw.githubusercontent.com/phasercn/phaser4-doc/master/src/assets/blog/%E3%80%90%E5%AE%98%E6%96%B9%E3%80%91%20Phaser%204%20%E5%BC%80%E5%8F%91%E8%BF%9B%E5%B1%95/microsoft-word-feature-creep.png)

像 Phaser 这样的开源框架尤其如此。因为我在开发 Phaser 的时候，并没有一个指标可以作为参考。我并不知道 Phaser 的哪些特性会被用到。举个例子，我完全没办法了解是不是只有我一个人用到了 `Phaser.Display.Align.To.TopCenter` 这个功能！

由于我没办法知道你的产品会用到什么功能，我只能假设某个功能会被某个同学在某个地方用到，所以这些功能我只能保留在 Phaser 中。更何况我花了很多时间为这个功能写代码、写示例和文档。我更没有理由把这个功能删掉，它肯定对某些同学有用，对吧？

最终的结果就是，所有的软件都变得越来越大、越来越复杂。而那些经典的功能反而被淹没了。然而， Phaser 不能像普通软件一样通过 UI 隐藏其复杂性。随着游戏的开发，你代码的业务逻辑难度和复杂度会指数型增长。现代编译工具提供一些缩减代码量的方法，例如 tree-shaking ，但在实际项目中很少起到真正的作用。

随着 API 数量的增长，开发人员需要学习的内容也不断增加。最直接的结果就是导致学习曲线变得陡峭，尤其是当同一个问题有很多种解决方案时，“你可以这样做，或者这样，也许那样也可以……”。随着新特性不断被加入，雪球也被越滚越大，解决方案越来越复杂。

简而言之， API 越复杂，解决问题所花费的时间就越长。正因如此，你需要很多学习资源才能入门，比如官方教程。一些有经验的开发者会直接浏览 Phaser 的源代码来了解其工作原理，因此我也尽可能的保证代码的可读性。但这也改变不了你要阅读源代码的事实。这件事让我知道，我在其他方面做得不够。也许文档可以写得更好，或者我更应该对整体代码结构的做一些改进。

### 暗夜时代

在我计划 Phaser 4 的时候，我就开始结合我写 Phaser 的经历和我工作的经历思考上面的问题。2001年的时候，我加入了一个叫做 [The Game Creators](http://www.thegamecreators.com/) 的公司。当时公司刚刚发布了一个 PC 端项目 [DarkBASIC](https://en.wikipedia.org/wiki/The_Game_Creators#DarkBASIC) ，我很喜欢它。

![darkbasic-box](https://raw.githubusercontent.com/phasercn/phaser4-doc/master/src/assets/blog/%E3%80%90%E5%AE%98%E6%96%B9%E3%80%91%20Phaser%204%20%E5%BC%80%E5%8F%91%E8%BF%9B%E5%B1%95/darkbasic-box.png)

DarkBASIC 实质上就是将 DirectX 包装成一个简单易用的 BASIC 语言子集。它最初是为制作游戏而设计的，并具有许多专门用于游戏开发的功能。下面是一小段 DarkBASIC 代码：

![darkbasic-editor](https://raw.githubusercontent.com/phasercn/phaser4-doc/master/src/assets/blog/%E3%80%90%E5%AE%98%E6%96%B9%E3%80%91%20Phaser%204%20%E5%BC%80%E5%8F%91%E8%BF%9B%E5%B1%95/darkbasic-editor.png)

我相信就算你没用过 DarkBASIC ，也能看得出这段代码实现了什么功能。这个界面就是你开发时需要使用的 IDE 界面， 640 × 480 分辨率。

DarkBASIC 的创作者们有很好的背景，他们曾经工作过的团队是 Amiga 系统（译注：上古时期一个专门用来玩游戏的操作系统）上 [AMOS](http://www.powerprograms.nl/amiga/amiga-all-about-amos.html) （译注：一个 16 位的 BASIC 语言翻译器）的开发团队。他们看到了一块市场上的空白，并迅速填补了空白。了解一下当时技术的大环境对我们来说很必要。在当时，我们现在所说的 GPU 刚刚开始发展起来。 NVIDIA 并不像现在这么牛X，它也只是众多 GPU 生产厂商之中的一家，当时刚刚发布了初代的 [GeForce 256](https://en.wikipedia.org/wiki/GeForce#GeForce_256) 显卡。这是一款很棒的 GPU ，我还记得当时安装并运行[早期 NVIDIA 技术演示](https://www.youtube.com/watch?v=G_xwneiOBuQ)时的激动心情。

那时候大部分电脑都没有独立的 GPU ，所以能提供最新特性，像是硬件层面支持的发光或阴影效果，是很具有突破性的。自从 Windows 95 发布以来，微软的 DirectX 的功能就不断增加，以适应 GPU 支持的新特性，同时发布了 DirectX 7 。 DarkBASIC 就是为了能够在不使用 C++ 的情况下，方便实用 DirectX 而出现的，而且在这方面做得很好。

在 Web 游戏方面，也有着相似的发展过程。当 HTML5 刚出现的时候，我们可以使用的只有 `<canvas>` 标签。浏览器的 GPU 加速功能只支持少量的 CSS 变形，而 WebGL 也需要特殊配置才能获得支持。在当时的技术背景下，你能使用的功能非常有限，这和早期的 DirectX 非常相似。

早期的 HTML5 也有一些和 DarkBASIC 类似的游戏框架，比如 [Impact.js](https://impactjs.com/) ，技术原因这些框架也天生收到限制。它们可以实现的功能非常有限，因此它们提供的方法也大大少于现在的游戏框架。但从另一个角度来说，它们也非常容易学习。

DarkBASIC 的竞争者相继出现，最大的竞争者就是 [Blitz Basic](https://en.wikipedia.org/wiki/Blitz_BASIC) 。它同样受到 Amiga 的原生支持，同样包装了 DirectX ，也同样提供一系列功能强大、简单易用的 BASIC 游戏开发方法。并有大批忠实的追随者。我和其他的开发者一样，会尽最大努力推动开发语言的发展，来创造炫彩斑斓的效果和游戏。整个的技术环境变化得非常快。 GPU 变得越来越普遍且强大。 DirectX 也跟着一起进化，不断增加许多新功能。

作为商业软件， DarkBASIC 和 Blitz Basic 的新版本备受期待。当然它们各自所属的公司也收入颇丰，更重要的是，这是一次随着 DirectX 的发展添加更多更酷的新功能的机会，开发者们也一起学到了很多小技巧。随后，两家公司分别发布了新版本， DarkBASIC 变成了 DarkBASIC 专业版， Blitz 变成了 Blitz 3D 。几年之后， Blitz 重构变成了 Blitz Max 。

![darkbasic-pro](https://raw.githubusercontent.com/phasercn/phaser4-doc/master/src/assets/blog/%E3%80%90%E5%AE%98%E6%96%B9%E3%80%91%20Phaser%204%20%E5%BC%80%E5%8F%91%E8%BF%9B%E5%B1%95/darkbasic-pro.png)

我和 DarkBASIC 的开发者 Lee Bamber 聊了一些关于产品生命周期的话题，他说到：

> 最初这个项目只是我根据爱好做的一个业余项目，这是我第一次尝试将脚本代码转化为字节码，并直接运行在翻译器上，我从中学到了很多很多。我当时是个新手，独立进行开发，但是我很享受整个过程，几乎完成了整个项目。当然这也意味着这个项目没有经过行业的检验，开发效率也非常低。

> DarkBASIC 专业版的开发尝试着做得更好，在早期发布过几个版本。我记得有一次我邀请我的叔叔来帮忙开发编译器，这个编译器是我第一次尝试编写一个能够直接在编译过程生成机器码的编译器。我和我的叔叔 Malc 随着这一过程成长了很多，所以我们也了解到经历这一过程是非常正确的选择。

> 那是很久以前的事了，但是记得当我完成了 DarkBASIC 经典版本后，用户都期待 DarkBASIC 专业版能做的更好。那时应该就是这个项目的萌芽期和成熟期的分界点。在这之前，我写的所有代码都是因为我个人的喜好，也包括一点点因此创业而得的收入。从 DarkBASIC 专业版开始，它变成了一个庞大的项目，并且需要听取很多人的意见。我从来没觉得开发代码及商业化售卖软件的过程是煎熬的，这其中有苦有甜。

Lee 说的这些感受我 100% 认同。 Phaser v1 刚刚发布的时候，我只是作为一个爱好进行开发，但不久就超出我的预料，每发布一个版本都承载着大家很高的期望。

我记得 Phaser 发布的时候，我一直在为 DarkBASIC 专业版的开发和发布工作，并且负责管理 DarkBASIC 专业版的社区论坛及用户支持。我接触过很多对于 DarkBASIC 专业版的抱怨和提问。实话说，真的有 [非](https://forum.thegamecreators.com/thread/424) [常](https://forum.thegamecreators.com/thread/318) [多](https://forum.thegamecreators.com/thread/273) 。

![dbpro-complaint](https://raw.githubusercontent.com/phasercn/phaser4-doc/master/src/assets/blog/%E3%80%90%E5%AE%98%E6%96%B9%E3%80%91%20Phaser%204%20%E5%BC%80%E5%8F%91%E8%BF%9B%E5%B1%95/dbpro-complaint.png)

和 Phaser 3 一样， DarkBASIC 专业版也经历了难产期。期初是几个开发人员的愿景，他们自己试图掌握最新版本的 DirectX 和 GPU 的新功能，同时仍试图新项目尽可能与以前的版本紧密联系。


















