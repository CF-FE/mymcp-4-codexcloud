# Hindsight 项目记忆插件 · 1.0.2

面向 Mac Codex App 与 Codex CLI。插件包含 Hindsight Skill 1.0.1 和 stdio 启动器。Skill 补充写入去重、关联影响检查及定向重算验收。许可证、MCP 配置和启动器未变。导入基线见 [SOURCE.json](SOURCE.json)，当前 Skill 摘要见[适配记录](skills/hindsight-memory/SOURCE.json)。

## 运行前提

复用已独立部署的 `~/.config/hindsight/client.py`、宿主私有配置、局域网 SSH 和现有 Hindsight 服务。根 [mcp.json](mcp.json) 以 `python3` 启动包内的 `scripts/launch.py`。Mac 兼容清单使用 `/usr/bin/python3`，要求 Python 3.9+。启动器使用同一解释器执行现有客户端。

## 安装与更新

在 `mymcp-4-codexcloud` 仓库根执行。

```sh
codex plugin marketplace add ./plugin
codex plugin add hindsight-memory@cf-fe-hindsight-local
codex plugin list --marketplace cf-fe-hindsight-local --json
```

App 插件页中的来源是「CF-FE Hindsight」。Mac Codex App 与 CLI 共用用户级安装，已有会话在正常刷新或新会话中加载更新。更新时使用 Codex 提供的正常安装流程刷新插件缓存。

需要由其他支持用户级 Skill 的客户端发现时，把该客户端的 `hindsight-memory` Skill 入口指向本包的 `skills/hindsight-memory/`。Mac 现有共享入口为 `~/.agents/skills/hindsight-memory`，目标目录内同时包含许可与来源记录。

以实际加载的插件清单核对 stdio 初始化及 `tools/list`。在已获准项目中，传入明确的 `bank_id` 做一次小范围 `recall`，仅核对该 bank 的返回。Skill 的文件发现、结果读取和业务验收分别取证。

根级清单采用 [OpenAI 插件打包格式](https://developers.openai.com/plugins/build/plugins)。本地 Codex 兼容入口分别为 `.codex-plugin/plugin.json` 和 `.mcp.json`。
