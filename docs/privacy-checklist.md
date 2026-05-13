# Privacy Checklist / 隐私检查清单

## English

Before publishing a repository that uses this framework, check:

- No private conversations are committed.
- No screenshots with private information are committed.
- No API keys, tokens, cookies, or credentials are committed.
- No internal customer data is committed.
- No local logs containing private paths or user data are committed.
- No generated video, audio, or screen recording is committed unless intentionally public.
- `.gitignore` excludes common private files and media files.
- Examples use fictional data only.

Recommended command:

```bash
git status --short
```

Review every file before the first public push.

## 中文

发布使用本框架的仓库前，请检查：

- 没有提交私人对话。
- 没有提交包含隐私信息的截图。
- 没有提交 API key、token、cookie 或凭据。
- 没有提交内部客户数据。
- 没有提交包含私人路径或用户数据的本地日志。
- 没有提交视频、音频或录屏，除非这些内容本来就要公开。
- `.gitignore` 已排除常见隐私文件和媒体文件。
- 示例数据全部是虚构数据。

推荐命令：

```bash
git status --short
```

第一次公开推送前，请逐个检查文件。
