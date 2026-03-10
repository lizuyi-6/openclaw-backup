# OpenClaw 备份

> 自动备份记忆数据、Skills 和配置文件

## 📦 备份内容

| 文件/目录 | 说明 |
|-----------|------|
| `MEMORY.md` | 长期记忆 |
| `memory/` | 每日记忆 |
| `PROMISE-TRACKER.md` | 承诺追踪 |
| `HEARTBEAT.md` | 定时任务配置 |
| `IDENTITY.md` | 身份配置 |
| `SOUL.md` | 灵魂配置 |
| `USER.md` | 用户信息 |
| `AGENTS.md` | Agent 配置 |
| `TOOLS.md` | 工具配置 |
| `skills/` | 自定义 Skills |

## 📅 备份时间

- **自动备份**: 每天 00:00
- **手动备份**: 更换服务器前

## 🚀 恢复方法

```bash
# 1. 克隆备份仓库
git clone https://github.com/lizuyi-6/openclaw-backup.git

# 2. 解压备份
tar -xzvf openclaw-backup-*.tar.gz

# 3. 复制到 OpenClaw 目录
cp -r backup/* ~/.openclaw/
```

## 🔒 安全说明

- 备份文件包含敏感配置（API Keys）
- 建议设置私有仓库
- 定期清理旧备份

---

*最后备份: 2026-03-10 22:21*
