# pumi-hub · AI 工具作品集

我把网页设计和测试中反复要做的事，做成可以用一句话调用的 **Codex Skills**。

## 精选工具　[Mobile HTML Export ↗](https://github.com/pumi-hub/mobile-html-export)

`Codex Skill`　`Playwright`　`Node.js`

想在改版前留一份能滚动、能点开的手机页面？给出网址和宽度，就能把从首屏到页脚的内容保存为一个 HTML 文件，方便离线查看和前后对比。

| 使用场景 | 工具会做什么 |
| --- | --- |
| 检查移动端排版 | 模拟触屏，按指定宽度滚动加载整页 |
| 留存动态效果 | 尝试嵌入视频、保留动画，恢复常见标签页和轮播交互 |
| 核对离线结果 | 检查图片缺失、媒体加载和页脚，输出检查结果 |

**安装后，在 Codex 里试一句**

> 用 `$mobile-html-export` 把 https://example.com 按 400px 手机宽度导出为完整 HTML，尽量保留视频和交互，保存到桌面。

[安装与使用](https://github.com/pumi-hub/mobile-html-export#安装)　·　[下载 ZIP](https://github.com/pumi-hub/mobile-html-export/archive/refs/heads/main.zip)　·　[查看源码](https://github.com/pumi-hub/mobile-html-export/blob/main/scripts/export.cjs)　·　[反馈问题](https://github.com/pumi-hub/mobile-html-export/issues)

离线快照适合查看布局和演示常见交互。登录、直播和依赖服务器的功能仍需访问原站。
