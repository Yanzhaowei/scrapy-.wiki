#### scrapy_redis
1. 分布式爬虫
2. 对爬去的url去重，暂停恢复爬虫

#### 实现这需求才有scrapy_redis 
#### 源码链接：git://github.com/rolando/scrapy-redis3,
1. connection.py: 负责根据setting中配置实例化redis连接。被dupefilter和scheduler调用，总之涉及到redis存取的都要使用到这个模块
2. dupefilter.py: 负责执行requst的去重，实现的很有技巧性，使用redis的set数据结构。但是注意scheduler并不使用其中用于在这个模块中实现的dupefilter键做request的调度，而是使用queue.py模块中实现的queue。
当request不重复时，将其存入到queue中，调度时将其弹出。
3. queue.py: 正如在2中说的那样，但是queue实现了三种方式：FIFO的SpiderQueue，SpiderPriorityQueue，以及LIFI的SpiderStack。默认使用的是第二中，SpiderPriorityQueue.
4. pipelines.py: 实现分布式处理，将Item 存储在redis中实现分布式.
5. schduler.py: 此扩展是对scrapy中自带的scheduler的替代（在settings的SCHEDULER变量中指出），正是利用此扩展实现crawler的分布式调度。其利用的数据结构来自于queue中实现的数据结构。scrapy-redis所实现的两种分布式：爬虫分布式以及item处理分布式就是由模块scheduler和模块pipelines实现。上述其它模块作为为二者辅助的功能模块.
6. spider.py: 从redis中读取要爬去的url，然后爬去，当返回很多url时就一直爬去，知道所有的quests完成。然后从redis重新读取url，再继续爬取，重复这个循环。
