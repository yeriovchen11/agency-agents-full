# Agency Agents · 完整原版（Codex / GPT 用）

完整收录 [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)（MIT）的全部 **283 个 AI 专家人格**，给 Codex / 其他 GPT 系 agent 工具使用。

和另一个仓库 `agency-workbuddy-skills` 的区别：

| | 本项目（完整原版） | WorkBuddy 专用版 |
|---|---|---|
| 数量 | 283 个（全量） | 27 个（业务精选） |
| 格式 | 原始 md + Codex TOML | WorkBuddy SKILL.md |
| 用途 | Codex / GPT 系工具 | WorkBuddy 直接加载 |
| 场景 | 全领域、备用池 | CHEERAIR / GaleTime 日常 |

## 目录

- `agents/<division>/*.md` — 283 个原始 agent（完整 18 个 division）
- `codex-agents/*.toml` — 官方转换的 Codex 格式（283 个）
- `install.sh` / `convert.sh` / `lib.sh` — 官方脚本（可重新生成转换结果）
- `LICENSE` — MIT

## 用法一：Codex（推荐）

```bash
git clone <本仓库地址> ~/.agency-codex-full
mkdir -p ~/.codex/agents
cp ~/.agency-codex-full/codex-agents/*.toml ~/.codex/agents/
```

然后重启 Codex，用 `/agent` 或对话里点名调用，例如 "use the tiktok-strategist agent"。

## 用法二：Claude Code / Cursor 等

仓库自带官方安装脚本，可装到任意支持的工具：

```bash
cd ~/.agency-codex-full
bash scripts/install.sh --tool claude-code    # 或 cursor / gemini-cli / copilot ...
bash scripts/install.sh --list teams          # 先看有哪些团队
```

## 用法三：当人格库参考

`agents/` 下是按领域分类的完整原文，可直接读、复制、二次加工成你自己的人设。

## 更新

上游仓库更新后，重新 clone 即可。要重新生成 Codex 格式：

```bash
bash scripts/convert.sh --tool codex
```

## 注意

- 上游 283 个 agent 里有大量工程/医疗/学术/游戏类，和你业务无关的是正常的——这个仓库的定位就是"全量备用池"，日常用请去 WorkBuddy 精选版。
- OpenCode 工具有 ~119 个 agent 的注册上限，全量装会静默丢弃多余的（上游 bug #27988）。
