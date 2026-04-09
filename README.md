# SkillWiki
From LLMWiki to SkillWiki
# SkillWiki - 开源技能共享平台（舆情数据分析专版）

[![Stars](https://img.shields.io/github/stars/SkillWikiHub/SkillWiki)](https://github.com/SkillWikiHub/SkillWiki)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**一个由 Hermes 自动生成 + LLM 自动维护的多单位协作技能 Wiki**  
让每个使用「X舆情爬取与分析系统」的单位/个人，都能把实战沉淀的 **Skill（技能）** 贡献出来，共同构建一个**活的、持续进化的舆情智慧库**。

### ✨ 核心价值
- 每个单位用户日常使用系统时 → 自动/一键生成 Skill → 提交到中央 Wiki  
- LLM Agent 自动编译、交叉链接、合并优化  
- **Wiki 反向优化** 所有单位的爬取规则、prompt、过滤逻辑，实现**集体智能自进化**  
- 比 roadmap.sh 更智能，比传统知识库更具执行力

### 🏗️ 系统架构（继承 LLM Wiki 三层结构）
- **Raw 层**：原始任务日志、Hermes 生成的 SKILL.md、执行记录（不可修改，真相来源）
- **Skill Wiki 层**：结构化 Markdown 页面（每个 skill 一个页面/目录）
- **Schema 层**：统一规则 + 合并冲突策略 + 舆情专用 lint 检查

### 🚀 如何贡献 Skill（3步）
1. 在你的舆情系统中完成任务  
2. 点击「一键贡献到 Skill Wiki」（或使用 Hermes 生成 SKILL.md）  
3. 提交 PR 到 `/raw/[单位ID]/` 文件夹  
   → LLM Maintainer Agent 自动生成/更新 Wiki 页面 → 你只需 review

### 📁 目录结构
