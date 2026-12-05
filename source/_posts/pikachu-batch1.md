---
title: Pikachu 通关（一）：信息泄露与路径类漏洞
date: 2026-12-05 20:00:00
updated: 2026-12-05 20:00:00
categories:
  - 网络渗透
tags:
  - pikachu
  - 靶场
  - 信息泄露
  - 目录遍历
  - 文件下载
  - URL重定向
cover: /img/cover-ripples.jpg
top_img: /img/cover-ripples.jpg
---

这一篇记录 Pikachu 靶场里四个"看起来不攻击、其实就是攻击"的模块：敏感信息泄露、目录遍历、不安全的文件下载、URL 重定向。它们没有一个花哨的 payload，共同点都是——**程序太信任浏览器传过来的值了**。

## 一、实验目的

1. 理解"看不见"不等于"没传输"，学会从页面源码里找泄露的敏感信息。
2. 掌握目录遍历（../）跳出限定目录的思路。
3. 学会识别不安全文件下载，并知道"看下载面板"才是正确判据。
4. 理解 URL 重定向漏洞的原理与危害。

## 二、实验环境

- 攻击机：Windows 物理机，浏览器访问
- 靶场：Kali，Pikachu 漏洞练习平台
- 访问地址：`http://192.168.23.128/pikachu/`

> 注意：浏览器在 Windows 上，靶场在 Kali，所以要用 Kali 的 IP（`192.168.23.128`），不能写 `127.0.0.1`——在 Windows 上 `127.0.0.1` 指的是 Windows 自己。

## 三、敏感信息泄露（infoleak）

### 3.1 正常流程

打开"敏感信息泄露 → I can see your ABC"，是一个登录框。随便输入 `abc` 登录，提示"您输入的账号错误"。

![infoleak 登录页](/img/infoleak-login.png)

![输入 abc 登录失败](/img/infoleak-wrong.png)

### 3.2 在源码里找到账号

右键查看页面源代码，在表单结尾的 HTML 注释里发现一行：

```html
<p class='notice'>您输入的账号错误</p>
</div><!-- 测试账号:lili/123456-->
```

![源码注释泄露测试账号](/img/infoleak-source.png)

用 `lili / 123456` 登录，成功进入，页面显示《黄金时代》的段落。

![用泄露账号登录成功](/img/infoleak-success.png)

### 3.3 成因分析

HTML 注释（`< !-- -- >`）**会随页面一起下发到浏览器**，只是不显示。开发者把测试账号写进注释，等于把账号公开发给了每个访问者。核心认知：**"看不见"不等于"没传输"**。

## 四、目录遍历（dir）

### 4.1 正常流程

打开"目录遍历"，页面有两个链接。点 `we're jarheads!`，地址栏是 `?title=jarheads.php`，页面显示一首诗歌。

![dir 正常页面](/img/dir-normal.png)

### 4.2 跳出限定目录

把参数改成 `../dir.php`：

```
http://192.168.23.128/pikachu/vul/dir/dir_list.php?title=../dir.php
```

页面读出了 `soup/` 目录**外面**的概述页文字，说明已经跳出了程序限定的目录。

![title=../dir.php 跳出目录](/img/dir-success.png)

> 判据说明：这里的成功标志不是读到 `/etc/passwd`，而是**跳出了 `soup/` 这个限定目录**。用 `../../etc/passwd` 反而会报错，因为路径拼错了层级——这不算失败。

### 4.3 成因分析

服务端直接把用户输入拼进文件路径：

```php
$filename = $_GET['title'];
require('soup/' . $filename);
```

没有过滤 `../`，攻击者就能用相对路径往上跳，读取本不该被访问的文件。

## 五、不安全的文件下载（unsafedownload）

### 5.1 正常流程

打开"不安全的文件下载"，是一个 NBA 1996 黄金一代的页面，点球员名字会下载对应的头像图片。

![unsafedownload 正常页面](/img/download-normal.png)

### 5.2 改参数下载源码

把参数改成 `../down_nba.php`：

```
http://192.168.23.128/pikachu/vul/unsafedownload/down_nba.php?filename=../down_nba.php
```

浏览器下载面板里出现了 `down_nba.php`——把页面自己的 PHP 源码下载下来了。

![下载面板出现 down_nba.php](/img/download-success.png)

> 判据说明：下载类漏洞**页面本身通常不会变化**，不能盯着页面看。正确判据是看**浏览器的下载面板**。

### 5.3 成因分析

下载的文件名由用户参数直接决定，服务端没有做白名单或目录限制：

```php
$filename = $_GET['filename'];
readfile($FILEPATH . $filename);
```

`.php` 文件本不该能被当作下载内容取走，但因为文件名可控，用 `../` 就能跳出目录拿到它。

## 六、URL 重定向（urlredirect）

### 6.1 正常流程

打开"不安全的 url 跳转"，页面是一段文字，没有明显输入点，参数在地址栏里。

![urlredirect 正常页面](/img/redirect-normal.png)

### 6.2 改成外站地址

把 `url` 参数改成百度：

```
http://192.168.23.128/pikachu/vul/urlredirect/urlredirect.php?url=https://www.baidu.com
```

![修改 url 参数](/img/redirect-payload.png)

回车后直接跳转到百度首页。

![跳转到百度](/img/redirect-success.png)

### 6.3 成因分析

跳转目标直接取自用户参数：

```php
$url = $_GET['url'];
header("Location: $url");
```

没有校验目标是不是本站地址。攻击者可以构造一个指向钓鱼站点的链接，用户看到的是自己信任的域名开头，点下去却跳到了假网站——这就是钓鱼攻击的常用手法。

## 七、四个模块的共同成因

把四个模块放一起看，本质上是同一类问题：

| 模块 | 被信任的用户输入 | 导致的后果 |
| --- | --- | --- |
| infoleak | （前端不该有的数据） | 注释里的账号被下发 |
| dir | `title` 参数 | 路径穿越，跳出限定目录 |
| unsafedownload | `filename` 参数 | 下载任意文件（含源码） |
| urlredirect | `url` 参数 | 跳转到任意站点 |

共同点一句话概括：**把客户端传来的值当成可信的"资源定位符 / 路径 / 目标"，既没有白名单，也没有做规范化和边界检查。**

## 八、修复建议

- **信息泄露**：生产环境关闭 debug、清理前端注释和敏感信息，账号密码绝不写进页面。
- **目录遍历 / 文件下载**：不要用原始文件名拼路径。用 id 映射到白名单文件，或 `realpath()` 规范化后校验结果必须落在允许目录内，并拒绝包含 `..` 的输入。
- **URL 重定向**：跳转目标用白名单，或只允许本站相对路径；必须跳外站时校验目标域名。
- **通用原则**：永不信任任何客户端参数，所有输入都要校验；同时遵循最小权限，即使被绕过也拿不到敏感文件。

这一批的四个模块都没有复杂 payload，但把"信任边界"这个道理讲得很清楚。下一批处理越权、CSRF、SSRF、文件包含和文件上传。
