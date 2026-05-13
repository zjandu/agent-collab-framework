# Publishing Guide / 发布说明

## English

Publish only this folder:

```text
agent-collab-framework/
```

Do not publish the parent workspace folder.

Before publishing:

1. Review all files.
2. Confirm no private conversations, screenshots, logs, media files, credentials, or local project records are included.
3. Confirm examples use fictional data only.
4. Confirm README links work.

Suggested commands:

```bash
cd agent-collab-framework
git init
git add .
git commit -m "Initial release"
git branch -M main
git remote add origin <your-repository-url>
git push -u origin main
```

Replace `<your-repository-url>` with your GitHub repository URL.

## 中文

只发布这个目录：

```text
agent-collab-framework/
```

不要发布它的上级工作目录。

发布前请确认：

1. 逐个检查所有文件。
2. 确认没有私人对话、截图、日志、媒体文件、凭据或本地项目记录。
3. 确认示例数据都是虚构数据。
4. 确认 README 链接可用。

建议命令：

```bash
cd agent-collab-framework
git init
git add .
git commit -m "Initial release"
git branch -M main
git remote add origin <your-repository-url>
git push -u origin main
```

把 `<your-repository-url>` 替换成你的 GitHub 仓库地址。
