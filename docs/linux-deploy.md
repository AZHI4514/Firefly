# Linux 自动发布

GitHub 仓库 Settings → Secrets and variables → Actions 中设置两个 Secrets。Variables 可按需覆盖工作流默认值。无需把密钥写入项目。

| 类型 | 名称 | 示例或说明 |
|---|---|---|
| Variables | SITE_URL | https://blog.example.com，使用根域路径 |
| Variables | DEPLOY_HOST | 服务器域名或 IPv4 |
| Variables | DEPLOY_PORT | SSH 端口，默认 22 |
| Variables | DEPLOY_USER | 专用 Linux 部署用户，默认 firefly-deploy |
| Variables | DEPLOY_PATH | /srv/firefly，专用绝对目录，至少两级，目录名用字母、数字、下划线或短横线 |
| Secrets | DEPLOY_SSH_KEY | 部署专用 OpenSSH 私钥全文，对应公钥已在服务器授权 |
| Secrets | DEPLOY_KNOWN_HOSTS | 经服务器控制台核对的完整 known_hosts 条目，非 22 端口使用 [主机]:端口 |

服务器需有 rsync 与 GNU coreutils。预先创建部署根目录，部署用户可写，Web 服务可读取和穿越。将 Nginx 的 root 指向 /srv/firefly/current，按实际 DEPLOY_PATH 替换，current 由工作流创建为符号链接。已有网站请先完成第一次上传再切换 Nginx。不要将 current 创建为实际目录。每次推送 master 都会创建独立的 releases/运行号-尝试号。保留历史版本方便回滚，定期清理不再使用的旧版本，勿删除 current 指向的版本。

首次提交部署工作流后，确认 Actions 已启用。后续本地写好 Markdown 和图片后执行以下命令。图片若在 public 下，另行 git add 对应文件。

```bash
git add src/content
git commit -m "发布新文章"
git push origin master
```

在 Actions → Deploy Firefly to Linux 检查日志。参数补齐后可选择 master 手动运行。服务器只接收 dist 里的静态文件。

首次部署验证（2026-12-19）：手动运行 50494317439 成功。核对部署时，在 Actions 中选择事件为 push 的运行，确认服务器 current 链接指向 releases/运行号-尝试号。
