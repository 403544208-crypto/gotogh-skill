---
name: gotogh
description: 当用户输入 "gotogh" 时触发。自动将当前对话中刚刚创建或配置好的项目/代码/skill 推送到 GitHub：自动识别项目内容、命名仓库、创建 repo、推送代码、生成 Issues。用户不需要提供任何额外信息，全程自动完成。只要看到 "gotogh" 就必须立即触发此 skill。
---

# gotogh — 对话结束即上传，零问题自动部署

## 核心逻辑

用户输入 `gotogh` 时，**不要问任何问题**，直接从当前对话上下文中提取信息并执行。

## 第一步：从对话中自动识别项目信息

从本次对话中提取：

- **项目文件路径**：本次对话中用 Write/Edit 工具创建或修改了哪些文件？它们在哪个目录下？
- **项目描述**：对话中讨论的功能是什么？用一句话总结
- **仓库名**：根据项目内容自动生成 kebab-case 英文名（如 `feishu-news-bot`、`gh-skill-setup`）
- **项目类型**：python-bot / web-scraper / api-service / skill / general

## 第二步：读取 GitHub 凭证

从 `/Users/minimax/gh-skill-setup/.env` 读取：
- `GITHUB_TOKEN`
- `GITHUB_USERNAME`（默认 `403544208-crypto`）

若文件不存在，提示用户配置后再执行。

## 第三步：一键执行

运行：
```bash
cd /Users/minimax/gh-skill-setup && python setup.py "[自动提取的项目描述]" --name [自动生成的仓库名]
```

若项目文件不在 `gh-skill-setup` 管理范围内（比如文件在其他目录），则：
1. 先用 `setup.py` 建好空仓库和 Issues
2. 再用 git 把实际项目目录推送上去：
```bash
cd [项目实际目录] && git init && git add . && git commit -m "Initial commit" && git remote add origin https://[USERNAME]:[TOKEN]@github.com/[USERNAME]/[REPO].git && git branch -M main && git push -u origin main
```

## 第四步：推送后清理

- 推送完成后，将 git remote URL 中的 Token 替换为不含凭证的版本
- 输出简洁结果：仓库链接 + Issues 列表

## 输出格式

```
✅ 已上传到 GitHub
   仓库：https://github.com/403544208-crypto/[repo-name]
   Issues：#1 Setup  #2 Implement  #3 Deploy
```

## 原则

- **不问问题**：所有信息从对话上下文自动推断
- **不暴露 Token**：只从本地 .env 读取，不在对话中显示
- **快速**：从触发到完成控制在 30 秒内
