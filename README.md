# AI管理学 Skills

> 把管理经验变成 AI Agent 可执行的 skill。

源自《AI管理学》方法论（147张方法卡），提炼为 3 个 agent 可直接使用的 skill。

## Skills

| Skill | 用途 | 触发场景 |
|-------|------|---------|
| [ai-management-delegation](skills/ai-management-delegation/) | 委派五格法 + 闭环六步法 | 复杂任务委派、验收产出、返工时 |
| [ai-management-execution](skills/ai-management-execution/) | 对外才停、对内直接做 | 判断是否请示、任务卡住升级 |
| [ai-management-ops](skills/ai-management-ops/) | 上下文卫生 + 上线检查 + 5次一致 | 响应变慢、流程上线、扩规模 |

## 安装

```bash
# OpenClaw
openclaw skills install ai-management-delegation
openclaw skills install ai-management-execution
openclaw skills install ai-management-ops

# 或直接复制 SKILL.md 到你的 agent skills 目录
```

## 核心理念

- **委派不是写 prompt** — 是打包一个可管理、可接力、可验收的任务封包
- **审批边界在对外** — 内部默认直接执行，只有发/付/说/承诺才停
- **稳定先于功能** — 连续5次一致才算通过，SOP先行再扩规模

## 来源

[《AI管理学》电子书](https://ctbzai.com) — Kevin 的 AI 管理方法论

## License

MIT
