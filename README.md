# Claude Code 动态工作流（Dynamic Workflows）使用调研

[![在线阅读](https://img.shields.io/badge/▶_在线阅读-cc--dynamic--workflows.pages.dev-6d4aff?logo=cloudflare&logoColor=white)](https://cc-dynamic-workflows.pages.dev/)
[![License: MIT](https://img.shields.io/github/license/cclank/cc-dynamic-workflows?color=brightgreen)](LICENSE)
[![Cloudflare Pages](https://img.shields.io/badge/deploy-Cloudflare_Pages-F38020?logo=cloudflarepages&logoColor=white)](https://cc-dynamic-workflows.pages.dev/)
[![Built with Claude Code](https://img.shields.io/badge/built_with-Claude_Code-d97757?logo=anthropic&logoColor=white)](https://claude.com/claude-code)
[![Single file · No build](https://img.shields.io/badge/single_file-no_build-555)](index.html)
[![Last commit](https://img.shields.io/github/last-commit/cclank/cc-dynamic-workflows)](https://github.com/cclank/cc-dynamic-workflows/commits)

> 一份交互式单页 HTML 报告，讲清 Claude Code **Dynamic Workflows**（2026-05-28 随 Claude Opus 4.8 发布的研究预览功能）**怎么用**：定义、执行模型、触发与上手、监控成本、限制、脚本 API、编排模式、真实案例。

**🔗 在线阅读：<https://cc-dynamic-workflows.pages.dev/>**

## ✨ 特点

- **单文件**：纯 `index.html`，零依赖、零构建（仅 mermaid 走 CDN）
- **交互式**：侧栏导航 + 滚动高亮、明/暗主题切换、可搜索/筛选的编排模式表、可折叠区块、mermaid 图
- **可追溯**：14 条核心论断均带来源链接；脚本 API 精确签名已标注来自运行时规范
- **已核查**：内容经独立多源交叉验证（见「方法论」）

## 📖 报告涵盖（14 节）

概览速读 · 它是什么 · 执行模型 · 如何触发与上手 · 监控/成本/控制 · 限制与可用性 · 脚本 API 参考 · `pipeline` vs `parallel` · 编排模式 · 何时用/别用 · 真实案例 · 完整实战示例 · 注意事项 · 来源

## 🚀 本地预览

```bash
open index.html                 # 直接打开
# 或起个静态服务器
python3 -m http.server 8080     # 然后访问 http://localhost:8080
```

## ☁️ 部署（Cloudflare Pages）

```bash
wrangler pages deploy . --project-name cc-dynamic-workflows --branch main
```

## 🔬 方法论

本报告本身就是用一个 Claude Code **dynamic workflow** 调研生成的：并行域 agent 抓取官方文档 / 博客 / 发布说明 → 结构化提取 → 多源对抗验证关键事实；之后再用一轮独立 fact-check 工作流对 14 条载重论断逐条交叉核对（全部 confirmed）。主要来源：

- 官方文档：<https://code.claude.com/docs/en/workflows>
- 官方博客：<https://claude.com/blog/introducing-dynamic-workflows-in-claude-code>
- 发布说明：<https://www.anthropic.com/news/claude-opus-4-8>

## ⚖️ License

[MIT](LICENSE) © 2026 lanshu

> 本报告是对公开功能的技术调研整理，非 Anthropic 官方文档。功能处于 research preview，细节可能变化。
