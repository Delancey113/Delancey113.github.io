---
title: Pikachu 通关（三）：命令执行、反序列化与 XXE
date: 2026-12-05 22:00:00
updated: 2026-12-05 22:00:00
categories:
  - 网络渗透
tags:
  - pikachu
  - 靶场
  - RCE
  - 反序列化
  - XXE
cover: /img/cover-ripples.jpg
top_img: /img/cover-ripples.jpg
---

最后一篇记录 Pikachu 的三个模块：远程命令执行、反序列化、XXE。三关的共同点是——**用户输入被当成"代码"或"指令"执行了**，而不只是当成普通数据。

## 一、实验目的

1. 掌握命令注入的原理与常见连接符（`;` `&&` `|`）。
2. 理解 PHP 反序列化漏洞的成因和危害。
3. 掌握 XXE 利用外部实体读取本地文件的方法。

## 二、实验环境

- 靶场：Kali，Pikachu 漏洞练习平台，地址 `http://192.168.23.128/pikachu/`
- 在 Kali 本机浏览器里用 `127.0.0.1` 访问也可

## 三、远程命令执行（RCE）

### 3.1 ping 命令注入

正常流程：输入 `127.0.0.1` 点 ping，返回 4 个包的 ping 统计。

![正常 ping](/img/rce-normal.png)

在 IP 后面用英文分号拼接一条命令：

```
127.0.0.1; whoami
```

ping 结果下面多出一行 `www-data`，说明 `whoami` 被执行了。

![命令执行成功](/img/rce-success.png)

**成因**：服务端把用户输入直接拼进系统命令交给 shell 执行。

```php
$cmd = 'ping -c 4 ' . $_POST['ip'];
shell_exec($cmd);   // 没有过滤 ; && | 等命令分隔符
```

### 3.2 eval 代码执行

`exec "eval"` 子模块更直接：输入一段 PHP 代码，服务端直接 `eval`。

输入：

```php
system('ip a');
```

![提交 eval 代码](/img/rce-eval-code.png)

返回了完整网卡信息。

![eval 执行结果](/img/rce-eval-result.png)

**成因**：把用户输入当 PHP 代码执行。

```php
eval($_POST['code']);
```

## 四、反序列化（unserilization）

### 4.1 正常流程

这个靶场是直接提交序列化数据的 API，页面给一个输入框。

![反序列化正常页](/img/unserilization-normal.png)

### 4.2 构造恶意对象

提交一段带 XSS 的序列化对象：

```
O:1:"S":1:{s:4:"test";s:29:"<script>alert('xss')</script>";}
```

页面弹出 `xss` 警告框，说明对象里的 JS 被执行了。

**成因**：`unserialize()` 直接处理用户输入，不对反序列化的类做限制，对象属性被构造成可执行内容。

```php
$obj = unserialize($_POST['o']);   // 没有 allowed_classes 限制
echo $obj->test;
```

> 说明：本关实操已确认弹窗成功，但当时未留存截图；报告中的成功图待补。

## 五、XXE（XML 外部实体注入）

### 5.1 正常流程

页面接收 XML 数据，提交后显示 `hello xxe`。

![XXE 正常页](/img/xxe-normal.png)

### 5.2 外部实体读文件

提交一段带外部实体的 XML：

```xml
<?xml version="1.0"?>
<!DOCTYPE foo [
<!ENTITY xxe SYSTEM "file:///etc/passwd">
]>
<foo>&xxe;</foo>
```

页面读出了 `/etc/passwd` 的完整内容，`root:x:0:0` 开头。

![读到 /etc/passwd](/img/xxe-success.png)

**成因**：XML 解析器允许解析外部实体，攻击者用 `file://` 协议读取服务器本地文件。

```php
$xml = simplexml_load_string($_POST['xml']);  // 未禁用外部实体
```

**补充说明**：本靶场一开始报 `Call to undefined function simplexml_load_string()` 错误，是 PHP 缺 `simplexml` 扩展。在 Kali 里执行 `sudo apt-get install php-xml -y && sudo systemctl restart apache2` 后恢复。

## 六、三个模块的共同成因

| 模块 | 输入被当成什么 | 后果 |
| --- | --- | --- |
| RCE | 系统命令 / PHP 代码 | 执行任意命令 |
| 反序列化 | 对象数据 | 触发恶意代码 |
| XXE | XML 文档 | 读取本地文件 |

共同点一句话：**用户输入跨越了"数据"和"代码"的边界**——本该是普通数据的输入，被程序当成指令或可执行对象处理了。

## 七、修复建议

- **命令执行**：不要用用户输入拼系统命令；必须拼时用白名单（只允许 IP、数字等固定格式），并对特殊字符转义。
- **eval**：绝对不要把用户输入放进 `eval()`，没有例外。
- **反序列化**：尽量不要反序列化不可信数据；如必须用，给 `unserialize()` 传 `allowed_classes` 限制类，并升级有已知 gadget 的组件。
- **XXE**：禁用 XML 外部实体解析（如 `LIBXML_NONET` + 不加载 DTD），或改用 JSON 等更安全的格式。
- **通用原则**：**数据和代码要严格分离**——用户输入永远是数据，永远不能被当成代码执行。
