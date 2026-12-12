# 同一段笔记，为什么能分开追问？
## How does a conversation branch?

[打开这个例子 · Try this example](https://alt-s25.github.io/zhixu-showcase/#map)

读到「下游服务响应变慢」时，我可能既想看 Java 代码，又想听一个好记的比方。如果把这两个问题都塞在同一条聊天记录里，第三句「那为什么不能一直重试？」指的是哪段回答？

When a service slows down, I might want both the Java code and a simple analogy. In one long chat, a follow-up like “Why not just retry?” can be ambiguous. A branch makes the reference explicit.

```mermaid
flowchart TD
    N["笔记 · Cascading failures"]
    N --> A["A · Java 请求超时 / Timeout"]
    N --> B["B · 食堂出票机 / Ticket printer"]
    B --> C["C · 一直重试会怎样？ / Retries"]
```

**从 B 继续提问时，C 的父节点是 B。** 拖动卡片只改变布局，问题跟谁有关由父节点决定。试试把 C 拖到 A 旁边，观察它与 B 的连线。

**C is a follow-up to B.** Drag C next to A. Its connection to B stays intact because layout and parentage are stored separately.

### 正式版如何选择上下文 · Context in the full application

1. 新问题记录所选回答的 `parentId`。后端从这个节点向上回溯，检查节点属于当前对话、已完成、未删除，并检测循环。

   Each question records a parent. The backend walks that path, checks that each turn is valid for the conversation, and guards against cycles.
2. 系统在长度预算内保留最多四轮历史，按时间顺序排列，再结合笔记摘录和新问题。示例中的 C 会带上 B 的对话，旁边的 A 留在自己的分支。

   The server orders up to four prior turns within a size budget, then combines them with the excerpt and new question. C uses B’s history. A stays on its own branch.
3. 如果路径上有用户确认的合并摘要，系统把摘要作为学习资料，并在这里停止向前追溯。

   A confirmed merge summary acts as a checkpoint. The server uses it as study material and stops walking back.

### 动手验证 · Try it

打开[公开演示](https://alt-s25.github.io/zhixu-showcase/#map)，在同一张图中切换回答、拖动卡片、从已有回答继续追问。公开版使用预设回答，适合观察分支和布局。上面的上下文选择逻辑运行在正式版服务端。

Switch answers, move a card, and ask a follow-up from an existing answer. The public demo shows how the map behaves with scripted replies. The full application handles context selection on its server.

[返回项目 · Back to Zhixu](README.md)
