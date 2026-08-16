# stop-slop-zh

中文写作去AI味。两种用法：

- **写作**：下笔前先攒具体的料（数字、日期、人名、场景、失败、反面例子），带着五条心法（落地、有立场、长短错落、停在实处、像说话）直接写出人类作家的自然风格。
- **校对**：对照五类特征清单（词汇、句式、结构、内容、残留）排查已有文字，逐处三选一——落地、删掉、放过——清掉套话、空转句、表演性结构和助手腔残留。

解药只有一个词：**具体**。AI味的根源是均值回归——模型逐句预测“最可能的下一句”，于是每一处都是最大公约数；具体无法被均值预测。

## 安装

### 任意 coding agent（Claude Code、Codex、Cursor、Gemini CLI、Copilot……）

```bash
npx skills@latest add SutraHsing/stop-slop-zh
```

会进入交互选择：选 `stop-slop-zh`、选目标 agent，默认 symlink 安装到项目的 `<agent>/skills/` 目录（加 `-g` 装到全局）。

### Claude Code 插件

```bash
claude plugin marketplace add SutraHsing/stop-slop-zh
```

然后在会话内：

```
/plugin install stop-slop-zh@stop-slop-zh
```

本仓库是自包含 marketplace（`.claude-plugin/marketplace.json` 的 `source: "./"`），根目录的 `SKILL.md` 会作为单技能插件自动加载。

## 使用

安装后 agent 会自动触发，也可以显式点名：

- 写作：`用 stop-slop-zh 帮我写一篇……` 或直接 `帮我写一篇……`（写中文 prose 时自动生效）
- 校对：`把这段文字的AI味去掉`、`润色得像人写的`

## 仓库结构

```
SKILL.md                            # skill 本体：心法 + 两种模式工作流
references/ai-flavor-checklist.md   # 特征清单（校对模式专用）
.claude-plugin/                     # Claude Code 插件清单
```
