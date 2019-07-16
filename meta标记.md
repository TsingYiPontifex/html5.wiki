## meta标记

### meta.name 

- name 标记着这是一个什么样的信息

```html
<meta name="author" content="作者"/><!--作者-->
<meta name="description" content="HTML5基础知识学习"/><!--描述-->
<meta name="keyword" conttent="html,html,seo,关键字"/><!--关键字-->
```

### meta.http-equiv

- http-equiv:设定网页头信息，可以用于设置http协议传输时的头信息，也可以设定一些网页的行为

```html
<!--网页300秒后自动刷新 -->
<meta http-equiv="refresh" content="300" />
<!--网页30秒后跳转到other.html-->
<meta http-equiv="refresh" content="30;URL=other.html" />
```

### meta.content

- content：和name ，http-equiv 等属性配合使用来记载属性描述的内容

### 特殊属性

* content-type :内容属性
* default-style：设置样式单
* refresh：刷新

| 属性名        | 属性描述                          |
| ------------- | --------------------------------- |
| content-type  | 指定http头部信息的文字编码        |
| default-style | 指定优先使用的样式单（stylesheet) |
| refresh       | 用于网页自动刷新或者页面跳转      |

### meta.charset

charset:指定网页文字编码，大部分网站使用utf-8编码

## 综合例

为搜索引擎抓取机器人准备一些信息

```html
<meta name="robots" content="noindex,nofollow"/>
```




