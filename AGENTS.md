# 本仓库是 skill 的发布源，不是使用 skill 的项目

- skill 本体就是根目录的 `SKILL.md` 和 `references/`，编辑它们就是编辑 skill。
- 不要把 skill 安装或复制到本仓库的 `.agents/skills/` 下——那是使用方项目的位置。
- `.agents/skills/writing-for-agents`（及 `skills-lock.json`）是维护本 skill 用的开发工具，与 skill 内容无关，已被 `.gitignore` 排除在仓库外——新 clone 的环境要先 `npx skills add mattpocock/skills` 装回它。
- 改动 `SKILL.md` 时加载 `writing-for-agents` 技能，按它的原则写。
- 改完在别的项目里用 `npx skills@latest add SutraHsing/stop-slop-zh` 安装实测，两种模式（写作、校对）各跑一个真实 prompt。
