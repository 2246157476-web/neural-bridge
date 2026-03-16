# neural-bridge (神经桥接)

> OpenClaw 技能：TUI 与飞书消息同步 + 记忆自动备份与加载

## 简介

neural-bridge 是一个让 OpenClaw 实现跨平台消息同步和智能记忆管理的技能。

- **消息同步**：TUI 与飞书消息实时双向同步
- **记忆备份**：自动备份对话历史，防止丢失
- **智能加载**：NEW 后自动恢复之前的记忆

## 适用场景

- 想在 TUI 和飞书同时使用 AI 助手
- 担心 NEW 后记忆丢失
- 需要在多设备/多平台同步对话

## 安装步骤

### 步骤1：复制技能文件

将 `neural-bridge` 目录复制到 OpenClaw skills 目录：

```
C:\Users\Administrator\.agents\skills\neural-bridge\
```

### 步骤2：配置飞书插件

确保飞书插件已启用：

```bash
openclaw config get channels.feishu
```

如果未启用，配置飞书应用：
- 飞书应用 ID
- 飞书应用密钥

### 步骤3：配置 AGENTS.md

在 AGENTS.md 中添加记忆加载配置：

```markdown
## Session Startup

Before doing anything else:

1. Read `SOUL.md` — this is who you are
2. Read `USER.md` — this is who you're helping
3. Read `memory/YYYY-MM-DD.md` (today + yesterday) for recent context
4. **If in MAIN SESSION** (direct chat with your human): Also read `MEMORY.md`
5. **IMPORTANT**: After NEW command (new session), ALSO read:
   - `C:\Users\Administrator\memory\conversations\sessions.json` (full conversation history)
   - `C:\Users\Administrator\memory\preferences\kangkang.md` (user preferences)
```

（注意：路径根据实际部署位置调整）

### 步骤4：创建记忆目录

```bash
mkdir C:\Users\Administrator\memory\conversations
mkdir C:\Users\Administrator\memory\preferences
mkdir C:\Users\Administrator\memory\projects
```

## 使用方法

### 1. 开启消息同步

在 TUI 中输入：
```
/deliver on
```

或手动发送消息测试：
```
我：在 TUI 发送消息
AI：会自动同步到飞书
```

### 2. 手动触发记忆备份

每次对话后会自动备份。如需手动备份：

在 TUI 中说："备份当前对话"

### 3. NEW 后自动加载记忆

NEW 命令会创建新会话。配置好 AGENTS.md 后，会自动加载：
- 之前的对话历史
- 用户偏好设置
- 重要配置信息

### 4. 查看备份文件

备份位置：
- `memory/conversations/` - 对话备份
- `Desktop/记忆文件/` - 桌面备份（每2小时）

## 配置说明

### 备份频率

| 备份类型 | 频率 | 位置 |
|---------|------|------|
| 对话备份 | 每分钟 | memory/conversations/ |
| 桌面备份 | 每2小时 | Desktop/记忆文件/ |

### 飞书同步

- 每次 AI 回复会自动发送到飞书
- 飞书收到的消息会显示在 TUI

### 记忆恢复

NEW 后会自动读取以下文件恢复记忆：
1. `sessions.json` - 完整会话历史
2. `MEMORY.md` - 长期记忆
3. `preferences/*.md` - 用户偏好
4. `projects/*.md` - 项目配置

## 故障排除

### 问题1：同步不工作

**检查**：
1. 飞书是否启用：`openclaw config get channels.feishu`
2. 网络是否正常

**解决**：
- 重启 gateway：`openclaw gateway restart`
- 手动发送测试消息

### 问题2：NEW 后记忆丢失

**检查**：
1. AGENTS.md 是否配置正确
2. 备份文件是否存在

**解决**：
- 重启 gateway
- 检查 memory 目录

### 问题3：飞书收不到消息

**检查**：
1. 飞书应用配置
2. 用户 ID 是否正确

## 文件结构

```
neural-bridge/
├── SKILL.md              # 本文件（技能说明）
├── README.md             # 详细使用文档
└── config.json           # 技能配置（可选）
```

## 依赖

- OpenClaw Gateway
- 飞书应用（可选）
- Windows PowerShell（用于备份脚本）

## 更新日志

### v1.0.0 (2026-03-17)
- 初始版本
- TUI ↔ 飞书消息同步
- 自动记忆备份
- NEW 后记忆加载

---

**作者**：康康 & 贾维斯 🤖  
**创建时间**：2026-03-17  
**许可**：MIT
