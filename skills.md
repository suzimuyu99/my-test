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

本文档提供一个可直接使用的“Agent 技能”最小可用方案，覆盖 HTTP/API 调用、文件读写与受控运维自动化三类能力。包含技能元数据（JSON）与 TypeScript 执行骨架，便于扩展参数校验与权限控制。

## 技能清单（JSON 元数据示例）

```json
{
  "skills": [
    {
      "name": "http_fetch",
      "desc": "通过 HTTP 获取 JSON 数据",
      "inputs": { "url": "string", "method": "string", "headers": "record?" },
      "output": "json"
    },
    {
      "name": "file_write",
      "desc": "写入文本文件（UTF-8）",
      "inputs": { "path": "string", "content": "string" },
      "output": "void"
    },
    {
      "name": "shell_exec",
      "desc": "执行受控白名单命令（无管道/重定向）",
      "inputs": { "cmd": "string", "args": "string[]?" },
      "output": "text",
      "safety": { "allow": ["ls", "pwd", "echo"] }
    }
  ]
}
```

## TypeScript 执行骨架（最小实现）

```ts
// skills.ts
// Node.js ≥18（内置 fetch），或自行安装 node-fetch

export interface Skill<I, O> {
  name: string;
  run(input: I): Promise<O>;
}

const registry = new Map<string, Skill<any, any>>();

// HTTP 拉取 JSON
registry.set("http_fetch", {
  name: "http_fetch",
  async run({ url, method = "GET", headers = {} }: { url: string; method?: string; headers?: Record<string, string> }) {
    const res = await fetch(url, { method, headers });
    const ct = res.headers.get("content-type") || "";
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return ct.includes("application/json") ? await res.json() : await res.text();
  },
});

// 写文件
registry.set("file_write", {
  name: "file_write",
  async run({ path, content }: { path: string; content: string }) {
    const fs = await import("node:fs/promises");
    await fs.writeFile(path, content, "utf8");
  },
});

// 受控 Shell（白名单 + execFile）
registry.set("shell_exec", {
  name: "shell_exec",
  async run({ cmd, args = [] }: { cmd: string; args?: string[] }) {
    const allow = new Set(["ls", "pwd", "echo"]);
    if (!allow.has(cmd)) throw new Error("命令不在白名单");
    const { execFile } = await import("node:child_process");
    return new Promise<string>((resolve, reject) => {
      execFile(cmd, args, { encoding: "utf8" }, (err, stdout, stderr) => {
        if (err) return reject(err);
        resolve(stdout || stderr);
      });
    });
  },
});

export async function execSkill(name: string, input: any) {
  const s = registry.get(name);
  if (!s) throw new Error(`未知技能: ${name}`);
  try {
    const data = await s.run(input);
    return { ok: true, data };
  } catch (e: any) {
    return { ok: false, error: e?.message || String(e) };
  }
}
```

## 使用示例

- HTTP 调用：
  ```ts
  await execSkill("http_fetch", { url: "https://api.example.com", method: "GET" });
  ```
- 写文件：
  ```ts
  await execSkill("file_write", { path: "./out.txt", content: "hello" });
  ```
- 受控命令：
  ```ts
  await execSkill("shell_exec", { cmd: "ls", args: ["-la"] });
  ```

## 安全与扩展建议

- 参数校验：为每个技能配 `zod` Schema，执行前 `schema.parse(input)`。
- 权限控制：对敏感技能引入调用方标识与令牌校验；Shell 保持严格白名单，不支持管道与重定向。
- 统一返回：结构化 `{ ok, data?, error? }`，便于上层编排与重试。
- 可插拔：通过 `registry.set(name, skill)` 动态注册新技能；将 JSON 元数据用于生成文档/校验器。
