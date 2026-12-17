# 口播剪辑风格 Skill + MCP

AI 直接拿去用，不用在网站学。两种用法：装 Skill 本地用，或连 MCP 远程用。

## AI 接入三步（MCP，推荐）
1. 在 AI 客户端（Claude Code / Codex / 支持远程 MCP 的客户端）加配置：
```json
{ "mcpServers": { "koubo": {
  "url": "https://koubo-mcp.zhenxishuai.workers.dev/mcp",
  "headers": { "Authorization": "Bearer <你的API Key>" } } } }
```
2. 对 AI 说：「列出口播风格，帮我这篇稿匹配一套」——AI 调 `list_styles` / `match_style`。
3. 确认后说「按这套出片」——AI 调 `get_style_manual` 拿说明书、`render_by_style` 下单、`get_render_status` 查成片。

工具：list_styles（8套）/ get_style_manual（说明书全文）/ match_style（按稿匹配主调+变奏）/ render_by_style（下单渲染）/ get_render_status（查成片）。

## 装 Skill 本地用
把本仓库放进 AI 的 skills 目录（如 `~/.claude/skills/koubo-style-forge/`），AI 自动按 SKILL.md 七步打磨新风格：矩阵组合→原创说明书→配故事→独立构图→静帧闸→HyperFrames渲片→验收。

## 内容
- `SKILL.md` 打磨流程与铁律（可改可组合，不精简不忽略细则）
- `styles/` 风格说明书 8+2 套（山水长卷/旧账透光台/同钟对证/等距剖城/粉笔短课/存档人生/绿字机器/铅笔数据账 + 木刻商史/蓝图工厂）
- `templates/style-manual.md` 11维度说明书模板
- `references/cases.md` 标杆与反例
- `examples/` 示例故事稿与调用
- 矩阵：99×11 全拆（7330条规则）飞书表「99x11全拆矩阵」https://fresophy.feishu.cn/base/LC1SbmaIJaJbgbsNXqOcWYBbnBc ，本地文件 dimension-matrix-full-99x11.json（1.4MB，未入仓防臃肿，需要时索取）

## 示例调用（curl）
```bash
curl -X POST https://koubo-mcp.zhenxishuai.workers.dev/mcp \
  -H "Authorization: Bearer <API Key>" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"match_style","arguments":{"script":"你的口播稿全文"}}}'
```

网站（人看）：https://koubo-studio-6yi.pages.dev/ ；后台：https://koubo-admin.pages.dev/
