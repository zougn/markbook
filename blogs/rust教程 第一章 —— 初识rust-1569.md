---
title: "rust教程 第一章 —— 初识rust"
url: "https://blog.csdn.net/weixin_50964512/article/details/130138973"
bookmark_id: "1569"
captured_at: "2026-12-02T11:40:35.101Z"
---

# rust教程 第一章 —— 初识rust

热衷于分享软件、资源与技术文章

      AI摘要

本文介绍Rust语言的特点、安装方法、项目结构、IDE环境配置及代码运行方式。Rust是一门注重内存安全、具备高效性能和优秀包管理的系统级开发语言。

#### 文章目录

- - [一、前言](https://blog.csdn.net/weixin_50964512/article/details/130138973#_5)
  - [二、Rust简介](https://blog.csdn.net/weixin_50964512/article/details/130138973#Rust_35)
  - [三、安装Rust编译器](https://blog.csdn.net/weixin_50964512/article/details/130138973#Rust_83)
  - [四、第一个Rust程序](https://blog.csdn.net/weixin_50964512/article/details/130138973#Rust_119)
  - [五、 IDE环境](https://blog.csdn.net/weixin_50964512/article/details/130138973#_IDE_197)
  - [六、初识包管理](https://blog.csdn.net/weixin_50964512/article/details/130138973#_248)
  - [七、总结](https://blog.csdn.net/weixin_50964512/article/details/130138973#_294)

展开全部 ![](https://csdnimg.cn/release/blogv2/dist/pc/img/arrowup-line-bot-White.png)

收起 ![](https://csdnimg.cn/release/blogv2/dist/pc/img/arrowup-line-top-White.png)

#### 文章目录

---

本系列文章已升级、转移至我的自建站点中，本章原文为：[初识rust](https://www.kucoding.com/article/99.html)

### []()一、前言

近些年来不断有新的语言崛起，比如当下非常火的go语言，不过相比于C++，go语言确实是非常简单的。

而`rust`作为一名新兴语言，与go又有些许不同，因为它的目标是对标系统级开发，也就是试图动摇C、C++这两位纵横编程界数十年的老大哥位置。

比如我们最常用的`windows`系统，就是用C/C++语言开发的，也正因如此，我们才能用C++在VS中非常方便的调用win API函数。

而同样的，越是涉及到底层，需要控制的细节就会越多，即使是这位试图通过**简便语法**、**便利包管理**、**安全可靠**等良好特性脱颖而出的rust语言，也同样不例外。

目前来看，rust语言最大的缺陷是诞生时间太短，生态还不够完善。

比如当你想要用rust写GUI程序，就很麻烦，因为官方目前还没有推出GUI库。

但这并非是无法解决的，rust同样意识到了这个问题，所以它提供了简便的方式让你可以直接在代码中调用C语言开发的库。

这意味着只要是用C语言开发的库，你就能用rust语言调用它进行开发！

比如你可以使用rust绑定C开发的FLTK、GTK等GUI库就可以进行开发GUI程序了，当然也有正在发展的库，比如egui、iced、tauri等等。

> 个人目前最推荐的是Tauri，不过前提是你需要会web前端：[初识Tauri](https://www.kucoding.com/article/164.html)。

而rust带来的代码安全、便捷的开发又是C语言所无法比拟的，所以我预测要不了多少年，随着Rust生态的不断完善，会取代很大一部分C/C++的份额。

不过想要彻底将C/C++取代，短时间内还是有点不现实的，比如`windows`、`linux`、`mac`三大操作系统以及各种C/C++开源库的代码量是一个非常恐怖的数字，想要彻底替换，绝非一朝一夕之功。

**同时需要注意：学习rust前，你最好对C/C++语言有一定的了解，否则rust里面的很多概念你都可能无法理解。**

对于刚刚入门编程的同学，我依旧建议你先学C/C++语言，学成之后再来学rust：[初识C++](https://www.kucoding.com/article/26.html)。

### []()二、Rust简介

参考百度百科：

> Rust语言在2006年作为 Mozilla 员工 Graydon Hoare 的私人项目出现，而 Mozilla 于 2009 年开始赞助这个项目。第一个有版本号的 Rust 编译器于2012 年 1 月发布。Rust 1.0 是第一个稳定版本，于 2015年5月15日发布。

可以看到，Rust是2015才对外开放稳定版本的，距今不到10年，根据目前程序员对Rust这门语言的普遍评价来说，现在学习Rust，还有机会享受到这门语言在不久的将来可能会带来的福利。

> 事实上现在在国内的招聘市场上，与rust语言相关的岗位已经开始变多了。

那么具体来说，`Rust`能为开发人员带来哪些便利呢？

主要有以下几点：

- **内存安全**：

Rust 中的所有内存访问都经过了编译器的严格检查，并且在运行时不会出现空指针异常或数据竞争等问题。这意味着 Rust代码具有更高的可靠性和安全性，可以避免常见的安全漏洞。

而C/C++中则时常需要担心指针、内存问题，尤其是在大型项目中，非常容易因此出现各种各样的Bug。

- **高效性能**：

Rust具有与 C 和 C++ 相当的性能，并采用了现代语言的特性和设计理念，如智能指针、闭包和模式匹配等。这使得 Rust很适合编写高性能、低延迟的系统级应用程序和库。

- **并发性**：

Rust的所有权系统和借用规则使其易于编写线程安全的代码，即使在多线程环境下也可以保持高效率和可靠性。C/C++中则完全需要自己进行控制。

- **社区支持**：

Rust拥有活跃的[社区](https://www.rust-lang.org/zh-CN/community)，在[crates](https://crates.io/)上提供了许多开源库、工具和框架，可以大幅度提升开发效率。

C/C++虽然学习的人很多，但却几乎没有官方的、活跃的社区可以供大家交流，都是在各搞各的。

- **统一包管理**

C/C++中，最让人诟病的便是包管理了，想要用一个包，还需要自己下载、安装、配置等等。

而Rust则直接提供了一个统一的包管理程序，只需要写一行代码，就能自动为你下载配置好你所需要的一切，并且还提供对应的文档，使用起来非常方便！

综上，你便能看出Rust的优势所在了。

Python语言之所以能火，有很多原因，而其中相当大的一个原因就是Python有一个统一的包管理程序`pip`，可以很方便的下载各种第三方包，而不需要像C/C++那样自己配置。

而一旦学会了Rust，即使是作为较为底层的开发人员，我们同样也能享受到这种便利了！

这是学习C/C++所无法想象的，虽然目前有一个`vcpkg`包管理库很不错，但这毕竟不是标准委员会推出的，而是微软带头组织的一个开源项目，如果不会科学上网，中国几乎也无法使用。

### []()三、安装Rust编译器

与C/C++一样，Rust也是一门编译型语言，也就是说，Rust的代码必须要先编译成为二进制程序之后才能运行。

比如`window`系统中我们最常看到的`.exe`二进制可执行程序。

> 而python则是解释性语言，无需编译，只要有python的解释器，就能一行一行的解释代码然后执行，这同样也是影响python运行速度的一大原因。

一般在浏览器中直接搜索`Rust`，出现的第一个就是Rust的官网了，不过我这里也还是放一下它的官网地址，可以直接点击查看：[Rust](https://www.rust-lang.org/zh-CN/)

然后点击“马上开始”：

![image-20231206193937035](https://img-blog.csdnimg.cn/img_convert/cbf3e0c247554c666804e24fc03ac510.png)

之后就是下载Rust的安装器，由于目前一般都是64位的电脑，所以选择第二个即可：

![image-20231206194027536](https://img-blog.csdnimg.cn/img_convert/2cff3ff6210783d99d882ac7a9c9c814.png)

下载后，点击运行这个程序，等待其安装完毕。

由于我原本就安装了`VS2022`，所以它并没有提示我安装任何东西，如果你没有安装VS，则可能要你安装上方提示的Microsoft C++生成工具，确认安装即可。

安装完成后，运行命令：`cargo --version`

![image-20231206194112051](https://img-blog.csdnimg.cn/img_convert/918f687e14b5372aa7ceeda528be6d1a.png)

能打印出版本则说明安装成功了，不会进入控制台的可以参考文章：[程序员必懂的常识](https://www.kucoding.com/article/95.html)

第一次使用你可能就会觉得有些疑惑，明明安装的是`Rust`，这里怎么是`Cargo`命令呢？

这一点可以看官网说明：

![image-20231206194211413](https://img-blog.csdnimg.cn/img_convert/42ac90f70706d5514fad0dffadc694ad.png)

简单来说就是`Cargo`是Rust语言的包管理软件，后面我们开发`Rust`时，使用的也基本都是这个命令。

### []()四、第一个Rust程序

我们可以通过命令`cargo new projectName`来创建一个Rust项目。

比如运行`cargo new hello-world`：

![image-20231206194316435](https://img-blog.csdnimg.cn/img_convert/58fdf67d55961e77c0fd8450681c6b52.png)

然后它就会为我们在当前目录中生成一个项目文件夹：

![image-20231206194354353](https://img-blog.csdnimg.cn/img_convert/c36b8ecae0998940a7cf6e25c560c883.png)

这里简单对其介绍一下：

- `.git`：这是一个隐藏文件夹，用于`git`软件实现版本管理，学习rust期间一般用不着，不用管。
- `src`：这是存放代码的地方，以后我们写的rust代码就放在这个文件夹里面。
- `.gitignore`：这同样是git使用的，用于忽略哪些类型文件，不进行版本管理，一般同样不用管
- `Cargo.toml` ：这个文件就很重要了，`cargo`作为rust的包管理程序，就是通过这个文件知道你这个项目中需要哪些依赖库的

注意：`git`并不是`rust`的一部分，而是一个所有语言通用的版本控制工具，比如知名的`github`，便是用的git进行版本管理，不会的可以参考[git详解](https://www.kucoding.com/article/225.html)。

用记事本打开`Cargo.toml`，就能看到下面这样的内容：

![image-20231206194452154](https://img-blog.csdnimg.cn/img_convert/86262c9235487bc1d850b59d35ea9d86.png)

对于你想要用到的库，直接写在`[dependencies]`项的下面即可，后面我会再对其进行详细介绍。

然后来到`src`这个存放rust代码的目录里面：

![image-20231206194546688](https://img-blog.csdnimg.cn/img_convert/2123a59f181cd5ef88709ca56552bc90.png)

这里面默认有一个`main.rs`文件，其中后缀`.rs`便是`rust`的简写，这个文件是`rust`项目中不可或缺的，因为它将作为整个项目的入口文件。

注意：不可更改这个文件的名称！否则后面的编译将会直接失败！

同样的，我们仍然可以用记事本打开它：

![image-20231206194609879](https://img-blog.csdnimg.cn/img_convert/8d73797acbdaaeeaaff101d549a6a9fa.png)

这里写的是一个函数：

- `fn`：rust中的关键字，即为`function`的简写，代表后面跟着的是一个函数。
- `main`: 这个函数的名称，这里不可更改！因为这是程序的入口函数，程序将从这个函数开始顺序执行内部的代码。
- `()`：与前面的函数名、`fn`关键字、后面紧跟的`{}`组成一个完整的函数签名，最简单的函数就是：`fn name(){}`
- `{}`：函数体，即这个函数要执行的代码，比如这里填写的是`println!("Hello, world!");`,就是说要打印出 `“hello world”`这个字符串。

`println!`是一个`rust`中的宏，用于简化我们输出一个字符串到控制台的步骤。

如果你学过C/C++、python、java等等其它语言，前期学习过程中可以直接把它当作一个`print`函数即可，只是要注意它的后面先有一个`!`、然后才是`()`。

这里同时要注意，每一个语句的结尾用的英文符号`;`，不用则会报错，这一点和C/C++保持一致。

现在回到控制台，进入这个文件夹，然后来运行这段代码试一试，运行代码的命令为`cargo run`：

![image-20231206194744354](https://img-blog.csdnimg.cn/img_convert/e0b002f24138ca60416c1e380d97864c.png)

然后就可以看到它成功运行并打印出了`Hello World!`字符串。

如果你学过C/C++，会发现到目前为止，`rust`比`C/C++`会稍稍复杂一点，毕竟`C/C++`只需要一个源代码文件就能输出`hello world`了，而`rust`却一上来就给我们生成了这么多文件。

但很快你就会发现rust这样做的好处，尤其是在后面开发项目时。

前面我们说了，rust是一个编译型的语言，所以会编译成二进制后才能运行，我们可以在下面的目录中找到这个生成的`exe`程序：

![image-20231206194829190](https://img-blog.csdnimg.cn/img_convert/00b89b0bd834e000cd90fcdea3405935.png)

不过直接点击它运行是不行的，因为前面的代码中我们只写了一个打印字符串的代码，打印完程序就结束了，所以你只能看到一个黑影闪过，后面我们会想办法解决这个问题。

上面提到的这个`cargo run`命令即为编译并运行当前项目的意思，可如果我只想编译，不运行呢？

那就可以使用命令`cargo build`，其默认构建的是`Debug`版本，即可调试版本，直观的来说就是生成的`exe`程序会稍微比较大。

我们也可以构建`Release`版本，使用命令：`cargo build --release`，直观来说，这个命令生成的可执行文件会较小：

![image-20231206195029894](https://img-blog.csdnimg.cn/img_convert/66a045525680d1ac5aa3145845b354e9.png)

如果你还是觉得它比较大，那么我们还可以使用一些工具来进一步压缩它，可以让它只有`几十kb`，有兴趣的可以了解一下`upx`工具。

### []()五、 IDE环境

从上面我们可以看到，即使是只用记事本，也是可以开发的，但那实在是太麻烦了，所以我们需要一个IDE环境，就像VS那样，有代码提示，可以极大提高我们的开发效率。

个人推荐`VSCode`这款编辑器，它也是目前最受欢迎的一个编辑器。

可以通过以下链接进行前往官网下载：[vs code](https://code.visualstudio.com/Download)

![image-20231206195214739](https://img-blog.csdnimg.cn/img_convert/4e1ad892487c55f2d59ddae7be4f0fba.png)

可以选择自己合适的版本下载安装即可，上图箭头指示的是我安装的版本：`x64 系统安装`

但其实各个版本区别不大，看自己的喜好了。

> 注意：下载安装完成后， 可能需要重启一下电脑才能继续进行下面的步骤。

在控制台中进入这个文件夹，然后输入：`code .`

![image-20231206195258082](https://img-blog.csdnimg.cn/img_convert/114ec4acecbdeacb999d03165d21e04f.png)

这个code命令是`vs code`提供的命令，用于让VSCode这个软件打开一个文件夹。

而后面紧跟的 `.`，指代的就是当前目录，意思就是用VScode打开当前目录，目录相关介绍可以参考文章：[路径详解](https://www.kucoding.com/article/193.html)

然后你就能看到这个rust项目项目文件夹在VSCode中被打开了：

![image-20231206195407399](https://img-blog.csdnimg.cn/img_convert/fc34fb8ed2d3b6726c6ee3f2452a6406.png)

但VScode只是一个编辑器，所以我们还需要安装rust插件，来打造这个编辑器成为一个IDE，方法也很简单。

点击左边的插件选项，然后在上面输入rust进行搜索，然后安装`rust-analyzer`即可：

![image-20231206195605879](https://img-blog.csdnimg.cn/img_convert/0e294f2785daf95b56bd9c17acecc3f0.png)

这样就完成了rust的开发环境的配置，现在当你输出前几个字符时，就会自动弹出代码提示：

![image-20231206195637196](https://img-blog.csdnimg.cn/img_convert/6771a47931b6a5b61ce0e05f54414f57.png)

这时，你只需要按`Enter`键就可以自动帮你填充代码。

并且运行代码的方式也变简单了，只需要点击main函数上面的按钮，就可以直接运行：

![image-20231206195752641](https://img-blog.csdnimg.cn/img_convert/110386fe2c2af216339b6c877bf075fd.png)

同时你也可以直接点击`Debug`进入调试状态：

![image-20240218214704070](https://img-blog.csdnimg.cn/img_convert/283607dd4bd9eb48a1a9cdaef09ba037.png)

不会调试的可以参考文章：[调试](https://www.kucoding.com/article/163.html)。

### []()六、初识包管理

配置好IDE后，我们再来试一下rust官网提供的一个示例，来看看rust的包管理有多好用。

比如我想要在终端打印出下面这个图案：

![image-20231206200441060](https://img-blog.csdnimg.cn/img_convert/614d206c90cdecd1cc43c626bb98aa39.png)

这里就用到了`ferris-says`这个库，首先来到前面提到的`Cargo.toml`文件，然后在`[dependencies]`项添加一下这个库：

![image-20231206200216706](https://img-blog.csdnimg.cn/img_convert/b0981b19532b1fe2ab616ae978c321c6.png)

后面的数字是这个库的版本号，`Ctrl+S`保存后，vscode就会自动给我们拉取这个库包到本地。

你可能也注意到了不知道什么时候，项目文件夹中多了一个`Cargo.lock`文件。

> 这个文件用于记录我们当前项目用到的所有库以及依赖，是由cargo自动管理的，我们无需操心。

现在来到代码中，让我们来使用一下这个库

```
`use ferris_says::say; // from the previous step
use std::io::{stdout, BufWriter};

fn main() {
    let stdout = stdout();
    let message = String::from("Hello https://www.kucoding.com");
    let width = message.chars().count();

    let mut writer = BufWriter::new(stdout.lock());
    say(message.as_bytes(), width, &mut writer).unwrap();
}
`
```

第一次看上去，你可能会感觉怎么有点复杂啊？

因为这一小段代码就涉及到了rust中相当多的概念，所以我暂时并不会讲解这段代码的逻辑，你可以自己随意更改这段代码里面的字符串：`"Hello https://www.kucoding.com"`

然后运行上面这段代码，就能在终端看到输出的图案了。

而这个库的下载安装位置默认为当前用户文件夹的`.Cargo`文件夹中

![image-20231206200659690](https://img-blog.csdnimg.cn/img_convert/4c650f1701adf4eca0388a7977a86fe0.png)

至于库代码上层的这个文件夹，则是代表着仓库名，你的可能是`github`之类的，这个不一定相同。

### []()七、总结

这是该系列教程的第一章，主要介绍了rust的特点、安装、项目结构、IDE环境配置、代码运行。

主要有以下几个命令需要稍微记忆一下：

- `cargo new`：新建一个rust项目
- `cargo run` ：直接运行代码
- `cargo build` ：只编译代码，不运行，默认编译的为`debug`版本
- `cargo build --release`：编译为`release`版本

同时还可以使用upx工具减小最终编译程序的体积。

本系列文章已升级、转移至我的自建站点中，本章原文为：[初识rust](https://www.kucoding.com/article/99.html)
