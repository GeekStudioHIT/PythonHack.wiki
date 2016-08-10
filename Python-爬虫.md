- 下载器 urllib2 三种方法
    - urllib2.urlopen(url)
    - 添加 data、header
        - urllib2.Request 获取一个 request
        - 给 request 添加一个 header or data
        - urllib2.urlopen(request)
    - 特殊情景处理器
        - handler 
            - HTTPCookieProcessor
            - ProxyHandler
            - HTTPSHandler
            - HTTPRedirectHandler
        - opener = urllib2.build_opener(handler)
        - urllib2.install_opener(opener)
        - urllib2.urlopen(url)

- BeautifulSoup 使用方法
    - BeautifulSoup(html_doc, parser, from_encoding) 得到一个 BeautifulSoup 对象。
    - find_all or find 方法
    