---
title: 'Pikachu 靶场实战：XSS 七关通关报告'
date: 2026-12-06 00:15:00
updated: 2026-12-06 00:15:00
categories:
  - 网络渗透
tags:
  - XSS
  - 皮卡丘靶场
  - Web安全
description: 记录 Pikachu 增强版 XSS 模块已打通的七关：反射型 GET、存储型、DOM 型、盲打、过滤、href 输出、js 输出。每关给出 payload、成功判据与成因，最后统一归因到输出上下文。
cover: /img/index-banner.jpg
top_img: /img/index-banner.jpg
---

> Pikachu 的 XSS 模块一共 10 关，目前已经打通 7 关。这一篇把已经打过的关卡整理成一份完整报告：前 3 关是三种经典类型（反射 / 存储 / DOM），后 4 关是过滤绕过和输出位置的变形。
>
> 每关统一按「正常状态 → payload → 成功判据 → 成因」四步写。分析从简，证据为主。

### 目录

- [一、反射型 XSS（GET）](#一、反射型-XSS（GET）)
- [二、存储型 XSS](#二、存储型-XSS)
- [三、DOM 型 XSS](#三、DOM-型-XSS)
- [四、盲打](#四、盲打)
- [五、过滤](#五、过滤)
- [六、href 输出](#六、href-输出)
- [七、js 输出](#七、js-输出)
- [八、成因与修复](#八、成因与修复)

---

## 一、反射型 XSS（GET）

### 1.1 正常状态

打开 `http://192.168.23.128/pikachu/vul/xss/xss_reflected_get.php`，输入 `kobe` 提交，页面回显「愿你和 kobe 一样，永远年轻，永远热血沸腾！」。

![输入 kobe 的正常回显](/img/pikachu-vul-01-reflected-normal.png)

这一步必须做，后面 payload 生效时才能一眼看出「多出来的东西」是哪来的。

### 1.2 payload：绕过 maxlength

输入框有 `maxlength="20"`，而 `<script>alert('xss')</script>` 有 29 个字符，直接输会被截断。表单是 GET，参数本来就在 URL 上，直接拼 URL 绕开长度限制：

```
http://192.168.23.128/pikachu/vul/xss/xss_reflected_get.php?message=<script>alert('xss')</script>&submit=submit
```

![地址栏拼 payload，弹窗执行](/img/pikachu-vul-02-reflected-alert.png)

地址栏里 `<` `'` 会被浏览器自动编码成 `%3C` `%27`，但 PHP 收到后自动解码回原字符。**编码不是防护，只是传输格式。**

### 1.3 成功判据

F12 → Elements，找到 `<p class="notice">`，`<script>alert('xss')</script>` 是**彩色的元素节点**，不是灰色文字。

![payload 在 DOM 里是独立的 script 节点](/img/pikachu-vul-03-reflected-dom.png)

判定标准只有一条：元素节点 = 被当代码解析 = 漏洞成立；一串 `&lt;script&gt;` 文字 = 被转义 = 安全。

### 1.4 成因

```php
$html .= "<p class='notice'>who is {$_GET['message']},i don't care!</p>";
```

`$_GET['message']` 被**直接拼接**进 HTML 字符串再 echo。浏览器没有能力区分「这是用户输入」还是「这是页面代码」，看到 `<script>` 就执行。

反射型的特征是**一次性**：payload 只在这一次响应里存在，不落库，靠构造链接诱导别人点击。

---

## 二、存储型 XSS

### 2.1 正常状态

打开 `http://192.168.23.128/pikachu/vul/xss/xss_stored.php`，先提交一句 `hello`。

![留言板正常状态](/img/pikachu-vul-04-stored-normal.png)

这里用的是 `<textarea>`，没有 maxlength，可以随便输多长。

### 2.2 payload

在 textarea 里输入：

```
<script>alert('xss')</script>
```

提交后页面重新加载留言列表，弹窗出现。

![存储型 XSS 弹窗](/img/pikachu-vul-05-stored-alert.png)

### 2.3 成功判据：证明它真的「存下来」了

弹窗只弹一次说明不了什么，反射型也弹。要证明「存储」，做三件事：

1. **F5 刷新** → 又弹
2. **关掉浏览器重新打开** → 还弹
3. **换一个浏览器访问同一个 URL** → 还是弹

三条都成立，因为 payload 现在躺在 MySQL 的 message 表里，每次查询都会被取出来重新渲染。

### 2.4 最反直觉的一幕：页面上什么都没有

![三条留言看起来是空白的](/img/pikachu-vul-06-stored-invisible.png)

留言列表里 `hello` 看得见，后面三条**什么都没有**，只有三个「删除」链接孤零零地挂着。不是没存进去，而是 `<script>` 标签不产生任何可见内容——浏览器执行它，但不画它。

这正是存储型 XSS 的危险之处：**可见的字符会引起怀疑，不可见的执行不会。**

### 2.5 成因

存进去之前，代码确实做了一件事：

```php
$message = escape($link, $_POST['message']);
$query = "insert into message(content,time) values('$message',now())";
```

而 `escape()` 内部是 `mysqli_real_escape_string()`，它只转义 `'` `"` `\` 和空字节——这些字符在 **SQL 字符串**里有特殊含义。`<` `>` 在 SQL 语法里毫无意义，原样放行。

> **SQL 转义防的是「进数据库的那条路」，XSS 防的是「从数据库出到浏览器页面的那条路」。两个方向、两种上下文，用一个函数去管，注定漏一边。**

这种「半防御」比完全不防更危险——它让代码审查者看到 `escape()` 就以为「这里处理过了」。

---

## 三、DOM 型 XSS

### 3.1 正常状态

`http://192.168.23.128/pikachu/vul/xss/xss_dom.php`，输入 `hello` 点 **click me!**，页面出现一个链接 `what do you see?`。

![点击后生成一个链接](/img/pikachu-vul-08-dom-normal.png)

### 3.2 payload 一：闭合属性，注入事件

```
' onclick="alert('xss')">
```

点 **click me!**，再点生成的链接，弹窗。

![点击链接触发弹窗](/img/pikachu-vul-09-dom-onclick.png)

拼接结果是：

```html
<a href='' onclick="alert('xss')">'>what do you see?</a>
```

`href` 用单引号包裹，payload 第一个字符就是 `'`，先闭合属性，再塞一个 `onclick` 进去——这是**属性上下文**的逃逸。

### 3.3 payload 二：闭合标签，无需点击

```
'><img src=x onerror=alert('xss')>
```

点 **click me!**，**不用再点链接**，弹窗直接弹。

![图片加载失败触发 onerror](/img/pikachu-vul-10-dom-onerror.png)

```html
<a href=''><img src=x onerror=alert('xss')>'>what do you see?</a>
```

`'` 闭合 href，`>` 闭合 `<a>` 标签本身，`<img>` 成为独立元素。`src=x` 必然加载失败，触发 `onerror`——**被动执行，受害者什么都不用点**，比上一种更狠。

### 3.4 成因：服务器全程不知情

```javascript
function domxss(){
    var str = document.getElementById("text").value;
    document.getElementById("dom").innerHTML = "<a href='"+str+"'>what do you see?</a>";
}
```

```html
<input id="button" type="button" value="click me!" onclick="domxss()" />
```

注意 `type="button"`，**不是 `type="submit"`**。点它只执行 JS，不提交表单。整条链路在浏览器内存里跑完，没有任何 HTTP 请求。后端那几行更能说明问题：

```php
if(isset($_GET['text'])){
    $haha = "这里是后台的处理逻辑";   // 取了个变量，然后就扔了
}
```

后端唯一做的事是把 `$_GET['text']` 赋给一个变量，然后什么都不输出。

| | 反射型 | 存储型 | **DOM 型** |
|---|---|---|---|
| 服务器收到 payload 吗 | 收到 | 收到 | **收不到** |
| WAF 能拦吗 | 能 | 能 | **不能**（看不到流量） |
| 服务器日志有痕迹吗 | 有 | 有 | **没有** |

**结论：服务端怎么做防护都没用。** 加 WAF、加输入过滤、加日志审计全部落空，因为 payload 一次都没离开过浏览器。修复只能改前端：把 `innerHTML` 换成 `textContent`。

![修复后 payload 变成纯文字](/img/pikachu-vul-12-dom-fixed.png)

---

## 四、盲打

### 4.1 场景

打开 `http://192.168.23.128/pikachu/vul/xss/xssblind/xss_blind.php`。这一关的特别之处在于：**前端提交后看不到任何结果**，留言要登录后台才能看到。

### 4.2 payload

在留言框里输入 `<script>alert('xss')</script>`，大名填 `11`，提交。

![提交 payload，名字 11](/img/xss-blind-submit.png)

### 4.3 成功判据：去后台验证

前端看不到效果，必须换到管理员视角：

1. 登录后打开后台 `admin.php` 的意见列表，看到刚提交的记录（编号 7 / 姓名 11）
2. 后台页面弹出 `xss` 警告框

![后台意见列表出现刚提交的留言](/img/xss-blind-admin-list.png)

![后台弹出 xss 警告框](/img/xss-blind-admin-alert.png)

后台弹窗 = payload 在管理员页面执行 = 漏洞成立。

### 4.4 成因

留言内容入库时不校验、管理员页面读出后直接 innerHTML/echo 渲染，没有做 HTML 编码。攻击者自己看不到效果，但**管理员一打开后台就中招**。盲打的意义就在于把「看不见」变成武器——攻击者不需要看到结果，只要埋进去就行。

---

## 五、过滤

### 5.1 payload

打开 `http://192.168.23.128/pikachu/vul/xss/xss_01.php`，这一关会过滤关键词。输入大小写混合的：

```
<ScRipt>alert(1)</ScRipt>
```

![大小写混合绕过](/img/xss-filter-submit.png)

### 5.2 成功判据

提交后弹窗显示 `1`。

![弹窗 1](/img/xss-filter-alert.png)

### 5.3 成因

过滤逻辑是黑名单，只匹配小写的 `<script>`。HTML 标签名**大小写不敏感**，`<ScRipt>` 和 `<script>` 对浏览器完全等价，但绕过了大小写敏感的关键词匹配。

> 黑名单永远列不全：拦了 `<script>`，还有 `<img onerror>`、`<svg onload>`、`javascript:`。这次七关用的 payload 没有一个是同一个形状。真正的防护不是猜攻击者会写什么，而是**在输出时按上下文编码**。

---

## 六、href 输出

### 6.1 payload

打开 `http://192.168.23.128/pikachu/vul/xss/xss_03.php`，这一关把输入拼进 `<a href>`。输入：

```
javascript:alert(1)
```

提交后生成链接，**点一下**链接，弹窗 `1`。

![javascript 伪协议，点击后弹窗](/img/xss-href-input.png)

### 6.2 成因

用户可控的值被拼进 `<a href="...">`，而 `javascript:` 是浏览器支持的**伪协议**——点链接时浏览器会把它当 JS 执行，而不是当网址访问。

```html
<a href="javascript:alert(1)">...</a>
```

这一关的上下文是 **URL / 属性**，不是 HTML 文本。用 `htmlspecialchars` 转义 `<` `>` 在这里没用，因为 payload 里根本没有尖括号。正确做法是**协议白名单**：只允许 `http:` `https:` `mailto:`，其余一律拒绝。

---

## 七、js 输出

### 7.1 payload

打开 `http://192.168.23.128/pikachu/vul/xss/xss_04.php`，这一关把输入拼进一段 `<script>` 里的字符串。输入：

```
';alert(1);//
```

![闭合引号注入 JS](/img/xss-js-input.png)

提交后直接弹窗 `1`。

![js 输出弹窗](/img/xss-js-alert.png)

### 7.2 成因

假设服务端拼出来是这样：

```javascript
var name = '$_GET["message"]';
```

输入 `';alert(1);//` 后变成：

```javascript
var name = '';alert(1);//';
```

第一个 `'` 闭合原字符串，`;` 结束语句，`alert(1)` 是注入的新语句，最后 `//` 把剩下的引号注释掉。

这一关的上下文是 **JavaScript 字符串**，需要用 JS 转义（`\'`）而不是 HTML 转义。用 `htmlspecialchars` 把 `'` 变成 `&#39;`，在 `<script>` 里它仍然是 `'`——**四种上下文编码不能混用**。

---

## 八、成因与修复

### 8.1 七关填进同一张表

| 关卡 | Source | Sink | 上下文 | 闭合方式 |
|---|---|---|---|---|
| 反射型 GET | `$_GET['message']` | `echo` | HTML 文本 | 无需闭合 |
| 存储型 | `$_POST['message']` | `echo` | HTML 文本 | 无需闭合 |
| DOM 型 | `input.value` | `innerHTML` | HTML 片段 | `'` / `'>` |
| 盲打 | `$_POST` | 后台 `echo` | HTML 文本 | 无需闭合 |
| 过滤 | `$_GET` | `echo` | HTML 文本 | 大小写变换 |
| href 输出 | `$_GET` | `<a href>` | URL 属性 | 伪协议 |
| js 输出 | `$_GET` | `<script>` 内 | JS 字符串 | `'` + `;` |

七种 payload 形状完全不同，但共同点只有一句：**数据被放进了错误的上下文，被当成了代码。**

### 8.2 修复四层

| 层 | 做什么 | 代码 |
|---|---|---|
| **① 输出编码（必须）** | 按上下文选编码器 | HTML：`htmlspecialchars($s, ENT_QUOTES, 'UTF-8')`；DOM：`textContent`；URL：`rawurlencode` + 协议白名单；JS：`json_encode` |
| **② 根本（结构性）** | 统一输出层，别每个页面各写各的 echo | 模板引擎默认转义 |
| **③ 纵深（辅助）** | 输入校验白名单、CSP 头 | `Content-Security-Policy` |
| **④ 兜底（运维）** | Cookie 加 `HttpOnly`、`display_errors=Off` | 降低被利用后的损失 |

顺序不能颠倒：输入校验只能降低概率，因为黑名单永远列不全；**防护发生在出口，不发生在入口。**

---

*全部实验在本机隔离靶场完成。对非授权目标使用上述技术属违法行为。*
