---
name: interview-review
version: 1.4.0
description: "面试复盘工作流：从飞书妙记文字稿自动生成面试全景复盘报告，存入知识库。触发词：帮我整理一下这个文件稿、帮我做面试复盘、整理一下这个面试、面试复盘。"
---

# 面试复盘工作流

从飞书妙记的录音文字稿自动生成结构化面试复盘报告，并存入飞书知识库。

## 前置条件

- 已完成 `lark-cli auth login`（user 身份）

## 完整流程

### Step 1: 确定 minute_token

按优先级：
1. 用户提供了飞书妙记 URL → 从 URL 末尾提取 token（格式：`https://*.feishu.cn/minutes/<minute_token>`）
2. 用户直接给出 token → 直接使用
3. 用户未提供链接（如「帮我整理一下新上传的妙记」）→ 搜索最近的妙记：

```bash
lark-cli minutes +search --owner-ids me --format json
```

从返回结果中取最新一条的 `token`。若有多条，列出让用户确认。

### Step 2: 获取文字稿

```bash
# 获取纪要产物，拿到 verbatim_doc_token
lark-cli vc +notes --minute-tokens <minute_token> --format json

# 用 verbatim_doc_token 拉取完整逐字稿
lark-cli docs +fetch --api-version v2 --doc <verbatim_doc_token> --doc-format markdown
```

### Step 3: 生成复盘报告

读取 [`references/prompt.md`](references/prompt.md) 中的 Prompt 模板，将文字稿全文作为输入，按模板生成面试全景复盘报告。

### Step 4: 提取元信息

从复盘报告的「基础信息与溯源」部分提取：
- 公司名
- 部门名
- 岗位名

### Step 5: 创建知识库文档

在知识库「面试记录」节点下创建文档：

```bash
lark-cli wiki +node-create --parent-node-token <your-parent-node-token> --title "面试复盘-{公司}-{部门}-{岗位}" --as user
```

记录返回的 `obj_token`。

### Step 6: 写入内容

内容必须以 `<title>` 标签开头，确保飞书文档正文有大标题：

```bash
lark-cli docs +update --api-version v2 \
  --doc "<obj_token>" \
  --command overwrite \
  --doc-format markdown \
  --content '<title>面试复盘-{公司}-{部门}-{岗位}</title>

<复盘报告正文，从 ## 1. 开始>'
```

### Step 7: 返回结果

告知用户文档已创建，附上飞书文档链接。

## 知识库配置

安装后需将以下占位符替换为自己的飞书知识库信息：

| 项目 | 值 |
|------|-----|
| Wiki Space ID | `<your-space-id>` |
| 面试记录父节点 | `<your-parent-node-token>` |
