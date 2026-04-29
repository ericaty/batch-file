# 批量文件生成器

基于模板批量生成文件的 Web 工具，支持部署到 Cloudflare Workers。

## 功能

- 在模板中用 `{{变量名}}` 定义占位符
- 变量数据支持 **JSON** 和 **CSV** 两种格式
- 单条数据直接下载文件，多条数据自动打包为 ZIP
- 支持预览生成结果

## 模板语法

```
你好，{{name}}！
你的邮箱是：{{email}}
```

`{{index}}` 为内置变量，自动填入行号（从 1 开始），可用于文件名。

## 数据格式

**JSON**（使用变量名引用）：

```json
[
  {"name": "张三", "email": "zhang@example.com"},
  {"name": "李四", "email": "li@example.com"}
]
```

**CSV**（用 `{{0}}`、`{{1}}` 按列索引引用，无需表头）：

```
张三,zhang@example.com
李四,li@example.com
```

## 本地使用

直接用浏览器打开 `index.html` 即可，无需任何服务器。

## 部署到 Cloudflare Workers

1. 安装 [Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/install-and-update/)：

   ```bash
   npm install -g wrangler
   ```

2. 登录：

   ```bash
   wrangler login
   ```

3. 部署：

   ```bash
   wrangler deploy
   ```
