文章页面也就是首页里点击"阅读更多"之后的页面,和首页不同的是,容器不再是文章列表,而是文章的元数据(标题,日期,作者,分类,标签等信息)以及文章的具体内容,以下为示例代码,为了突出重点,让代码更清晰,这里只展示`<main>`标签包裹的元素,首尾和首页是共用的.

```html
<main>
  <article class="post" itemprop="blogPost" itemscope itemtype="http://schema.org/BlogPosting">  // 对于文章还是使用语义化的`<article>`标签,同时加上了微数据标记
    <header class="post-header">                             // 文章的标题等元数据信息使用`<header>`标签作为w整篇文章的头,为了与整个网页的`<header>`标签区分,这里定义一个`post-header`类

      <h1 class="post-title">愛你,拉拉</h1>                   // 文章标题使用`<h1>`标签
      <section class="post-meta">                            // 文章日期等元数据使用`<section>`标签包裹,并定义一个`post-meta`的类
        <time datetime="2014-10-14T00:00:00+08:00" itemprop="datePublished" class="post-date">14 Oct 2014</time>
      </section>
    </header>

    <section class="post-content">                          // 文章的真正内容也使用`<section>标签包裹`
    <p>拉拉,回來吧,大家都很想你!</p>
    </section>

    <footer class="post-footer">                           // 文章页面的附加内容,使用`<footer>`标签,为了与整个页面的`<footer>`区分,这里定义一个`post-header`类
    </footer>

  </article>

  <nav class="pagination">                                // 文章的前后翻页使用`<nav>`标签
    <a class="pagination-item older" href="/project/blog-hosting-service" title="博客託管服務" rel="bookmark">Older</a>
    <a class="pagination-item newer" href="/vps/vps-choose" title="VPS的選擇" rel="bookmark">Newer</a>    
  </nav>

</main>

```