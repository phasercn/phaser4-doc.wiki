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






















