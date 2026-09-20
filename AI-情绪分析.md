# AI 情绪分析

## 接入

1. 到 Google AI Studio 申请 Gemini API Key。
2. （可选但推荐）部署 Cloudflare Worker 反代：见仓库 `docs/cf-gemini-auth-worker.js`，把 Worker 地址填进设置。
3. **设置 → AI** 填入 API Key 并开启。

Key 只存在本机 `user_config.json`，不上传到任何第三方（直连模式下只发往 Google / 你配置的 Worker）。

## 能做什么

- **逐句情感标注**：每句歌词打上情绪标签与情感词染色（霓虹 / 活字 / 桌面歌词的情感词上色来自这里）。
- **高潮段落识别**：PV / 蒙德里安按段落情绪切换构图与配色。
- **构图与运镜建议**：PV 的版式选择、强调字、装饰组合。

## 没配 AI 会怎样

全部功能有内置降级方案：按歌词标点/时长启发式分段、确定性轮换版式。只是构图与配色不贴合歌词情绪。

## 页面地址要求（只针对 Worker 部署）

这个要求只影响**走 Cloudflare Worker 反代**的用户：Worker 按浏览器 `Origin` 校验，页面必须用 `http://localhost:8001` 打开，用 `127.0.0.1` 会 403（反代白名单只放行 localhost）。局域网访问需把 `http://<局域网IP>:8001` 加进 Worker 的 `ALLOWED_ORIGINS`。

直连 Gemini API 的用户不受此限制，任何地址打开都行。
