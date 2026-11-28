# DSH JXZ 云端数据（仓库即数据库）

客户端**只读**：匿名 raw + 国内镜像轮询，默认 5 分钟，可在设置里改 3/5/10 分钟或手动同步。写入由管理员在网页提交，客户端不持有任何 token。

## 文件
| 文件 | 用途 |
|---|---|
| `data/accounts.json` | 账号表：本机码 code / 名字 / 角色 / status |
| `data/version.json` | 客户端检查更新（版本号、说明、APK 地址） |
| `data/announcement.json` | 公告（备用，客户端暂读 accounts.json 的 notice） |

## 注册流程
1. 客户端：设置 → 云端账号 → 复制本机码 `SNQ-XXXXXX`。
2. 网页打开 `data/accounts.json` → 在 accounts 数组里加一条：
```json
{ "code": "SNQ-XXXXXX", "name": "昵称", "role": "user", "status": "active" }
```
3. Commit。客户端最多 5 分钟后同步到，状态变「已注册」。

## 封禁 / 解封
把对应用户 `status` 改成 `banned`（可加 `note` 写原因），客户端下一次同步后整屏拦截；改回 `active` 即解封。

## 限制（真实存在，不糊弄）
- raw 有 Fastly `max-age=300`，即 5 分钟缓存；客户端带 `?t=` 参数可绕过，但不保证所有节点。
- 客户端只读 → 注册/封禁必须人工提交；想在 App 内直接注册需要写权限，等价于把仓库写权限发给每个用户。
- 公开仓库才能匿名读，仓库地址会暴露；App 界面不显示仓库名，但反编译可见。
