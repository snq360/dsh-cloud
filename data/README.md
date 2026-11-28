# DSH JXZ 云端数据

仓库即数据库。客户端**只读**（匿名 raw + 镜像轮询，5 分钟节流），写入由管理员在网页提交。

| 文件 | 用途 |
|---|---|
| users.json | 账号表：id / name / role / disabled |
| announcement.json | 公告（标题、正文、级别、时间） |
| version.json | 客户端检查更新（版本号、说明、APK 下载地址） |
| schema.json | 结构版本 |

## 写协议（管理员）
1. 网页打开对应文件 → 编辑 → Commit。
2. 客户端最多 5 分钟后可见（raw 走 Fastly `max-age=300`）。
3. 封禁：把 users 里对应用户 `disabled` 改成 true。
