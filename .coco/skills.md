---
type: skills
schema: v1
skills:
  - name: http_fetch
    desc: 通过 HTTP 获取 JSON 数据
    inputs:
      url: { type: string, required: true }
      method: { type: string, required: false, default: GET }
      headers: { type: record, required: false }
    output: json
  - name: file_write
    desc: 写入文本文件（UTF-8）
    inputs:
      path: { type: string, required: true }
      content: { type: string, required: true }
    output: void
  - name: shell_exec
    desc: 执行受控白名单命令（无管道/重定向）
    inputs:
      cmd: { type: string, required: true }
      args: { type: array, items: string, required: false }
    output: text
    safety:
      allow: ["ls", "pwd", "echo"]
---

# Agent Skills 配置与实现（TypeScript/Node.js）

（与根目录 `skills.md` 内容一致，作为备选加载路径）

