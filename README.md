# NewsTool

NewsTool 计划从新闻中提取热点词，目前处于设计阶段。仓库提供一个可单独运行的离线 HTML 小样，用来比较两个时段的新闻标题。

[下载 HTML 小样](https://github.com/xuhuijack/NewsTool/raw/refs/heads/main/examples/keyword-trends.html) · [下载仓库 ZIP](https://github.com/xuhuijack/NewsTool/archive/refs/heads/main.zip)

将文件保存为 `keyword-trends.html`，双击用浏览器打开。使用 ZIP 时，解压后打开 [examples/keyword-trends.html](examples/keyword-trends.html) 即可。

每行粘贴一条标题，输入候选词，即可看到两个时段的命中数、占比和百分点变化。示例中「书展」命中标题数从 2 增至 4，占比仍为 50%。所有计算均在本地完成。

[最初的开发计划](readme.txt)分为三步：先实现热点词处理逻辑，再制作界面，最后尝试用机器学习筛选词汇。

[热点词计数示例](docs/keyword-count-example.md)用三条标题演示如何核对同一标题中的重复词。

[时段对比示例](docs/keyword-trend-example.md)说明新闻总量变化时，如何用标题占比判断一个词是否升温。
