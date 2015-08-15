首页的demo一般用来显示最新的几篇文章列表,同时提供翻页没,下面是具体的html代码示例

```html
<!DOCTYPE html>
<html lang="zh-CN">                  // 这里推荐加上语言,可以让chrome浏览器识别提供更准确的翻译

  <head>
  <meta charset="utf-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">     // 建议设置采用最新的ie内核渲染
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <title>Home</title>
  <meta name="description" content="ibrother's blog, powered by jekyll, focus on linux kernel, gentoo linux, programing.
">
  <meta name="keywords" content="blog, gentoo, linux, vim, zsh">        // description和keywords都是seo必备

  <!-- http://t.co/dKP3o1e -->
  <meta name="HandheldFriendly" content="True">
  <meta name="MobileOptimized" content="320">         // 这里告知浏览器已为移端浏览优化

  <!-- Chrome Color -->
  <meta name="theme-color" content="#3372DF">         // 设置andriod 5.0以上版本的chrome选项卡颜色

  <!-- Windows8 Tile -->
  <meta name="msapplication-TileColor" content="#3372DF">     // 设置windows8的磁帖颜色

  <link rel="stylesheet" href="/css/main.css">              // 主样式表
  <link rel="canonical" href="http://blog.ibrother.me/">
  <link rel="alternate" type="application/atom+xml" title="ibrother" href="http://blog.ibrother.me/feed.xml" />                  // 用来让rss阅读器发现服务

  <!-- Icons -->
  
  <link rel="shortcut icon" href="http://ibrother.qiniudn.com/favicon.ico">    // 网站角标
  

</head>


  <body itemscope itemtype="http://schema.org/WebPage">     // 这里给body元素加上了微数据标记

    <div class="container">                                // 用容器包裹
      <header class="main-header" itemscope itemtype="http://schema.org/Organization">  // 使用`header`语义化标签设置网站首部,同时加上了微数据标记
        <h1 class="site-title">                            // 网站标题使用H1标签利于SEO
        <a href="/" title="Home" itemprop="url">ibrother</a>        // 给网站的链接加上微数据标记
        <nav class="navigation">                           // 导航栏采用语义化的`nav`标签
          <ul>                                             // 导航栏的具体链接使用`ul`无序列表以便更好的SEO
            <li><a href="/archive/" rel="bookmark">归档</a></li>

            <li><a href="/categories/" rel="bookmark">分类</a></li>   // 给导航链接设置`bookmark`利于seo
 
            <li><a href="/tags/" rel="bookmark">标签</a></li>

            <li><a href="/project/" rel="bookmark">项目</a></li>

            <li><a href="/guestbook/" rel="bookmark">留言板</a></li>
 
            <li><a href="/about/" rel="bookmark">关于</a></li>
          </ul>
        </nav>
        </h1>
      </header>
      <main>                                           // 使用语义化的`main`标签表示网站的真正主体内容
      <div class="post-list" itemprop="mainContentOfPage">     // 定义一个`div`将首页的文章列表包裹起来,这个非必须,主要是为了配合样式

  <ol>                                                // 文章列表使用`ol`标签
  
    <li class="listing">
  <article class="post">                             // 使用`article`语义化标签
    <h1 class="post-title">                          // 每篇文章标题使用`H1`标签
      <a href="/config/create-your-own-dotfiles" rel="bookmark"> 
        建立一套属于你自己的dotfiles
      </a>
    </h1>

    <time datetime="2015-08-13T00:00:00+08:00" itemprop="datePublished" class="post-date">13 Aug 2015</time>                            // 文章时间采用`time`语义化标签

    
    <p>博主很早就想建立自己的dotfiles,之所以一直没有付诸行动,一方面是因为就一台笔记本,没有跨平台配置同步,操作体验一致的需求,另一方面是常用软件的配置文件就那么多,当然最主要的原因还是因为懒 :cry:</p>

<p>直到博主开始实习,需要给开发机配置环境,只好手动将笔记本上的配置文件拷贝到开发机上面,不得不勤快一点建立自己的dotfiles,为以后的更懒埋下伏笔,这也是博主写作本文的背景.</p>


    
  </article>
</li>
  
    <li class="listing">
  <article class="post">
    <h1 class="post-title">
      <a href="/blog/cloud-jekyll" rel="bookmark">
        靜下來吧
      </a>
    </h1>

    <time datetime="2014-12-22T00:00:00+08:00" itemprop="datePublished" class="post-date">22 Dec 2014</time>

    
    <p>每到了晚上，總是思維和肚子最活躍的時候。都一個大四狗了，腦子裏整天還在天馬行空。</p>


    
  </article>
</li>

  
    <li class="listing">
  <article class="post">
    <h1 class="post-title">
      <a href="/jekyll/introduce-to-jekyll" rel="bookmark">
        jekyll系列教程
      </a>
    </h1>

    <time datetime="2014-12-18T00:00:00+08:00" itemprop="datePublished" class="post-date">18 Dec 2014</time>

    
    <p>除了hexo，jekyll也是一款使用廣泛的靜態博客程序。但是博主在網上檢索資料的時候，要麼是官方冗長的文檔，要麼是直接做好了一個主題，很難找到step by step的教程。於是寫了幾篇原(CHE)創(DAN)的教程放到了<a href="https://coderq.com">碼農圈</a>。</p>


    
  </article>
</li>

  
    <li class="listing">
  <article class="post">
    <h1 class="post-title">
      <a href="/jekyll/new-jekyll-theme" rel="bookmark">
        博客換到jekyll了
      </a>
    </h1>

    <time datetime="2014-12-12T00:00:00+08:00" itemprop="datePublished" class="post-date">12 Dec 2014</time>

    
    <p>貌似博主比較愛折騰，用hexo的時候就不老實，稀飯換主題。這下更是直接換到jekyll.也是到處找模板，直到我看到了這個主题，一見傾心…</p>


    
  </article>
</li>

  
  </ol>

  
  <nav class="pagination">                   // 文章的分页导航同样使用`nav`标签
    <ul>                                     // 具体链接使用`ul`无序列表
      <li><a class="next" href="#next-url">Newer</a></li>
      <li><a class="previous" href="#nprevious-url">Older</a></li>
    </ul>  
  </nav>
  

</div>

      </main>
      
  <footer class="main-footer">          // 网站的页脚
  </footer>
  </div>

                                        // 网站的scripts放在页面底部                                        

  </body>
</html>
```