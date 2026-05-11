# Claude Code 最佳实践

## 核心理念

把 Claude Code 当成刚加入团队的高级工程师 — 给足上下文，明确目标，它会自主完成任务。

---

## 一、提问方式

**不推荐：**
> 帮我修bug

**推荐：**
> kubectl apply 报错 "ImagePullBackOff"，Pod 在 default 命名空间，镜像是私有仓库，帮我排查原因并修复

**原则：说清楚目标 + 现状 + 约束条件**

---

## 二、Claude Code 能直接做的事

无需手动操作，Claude Code 可以自主完成：

- 读写本地文件、搜索代码
- 运行 PowerShell 命令
- SSH 到远程机器并执行命令
- 多步骤复杂任务自动完成

---

## 三、常用斜杠命令

| 命令 | 作用 |
|------|------|
| `/help` | 查看所有可用命令 |
| `/clear` | 清空当前对话上下文 |
| `/config` | 修改配置（主题、模型等） |
| `/review` | 审查当前分支代码改动 |
| `/init` | 为项目自动生成 CLAUDE.md 文档 |

---

## 四、记忆系统

Claude Code 有持久记忆，可跨对话记住你的偏好和环境信息。

**示例：**
> 记住：我们的 K8s 集群 control-plane 是 192.168.130.26，worker 节点是 .21/.24/.25

下次只需说"查看 K8s 节点状态"，Claude 会自动知道连接哪台机器。

---

## 五、`!` 前缀 — 自己运行命令

需要在本地执行交互式命令时，在提示框输入 `!` 前缀：

```
! kubectl get pods -A
```

命令输出会直接进入对话上下文，Claude 可以基于输出继续分析。

---

## 六、CLAUDE.md — 项目级配置

在项目根目录放置 `CLAUDE.md`，Claude Code 每次启动会自动读取。

**示例内容：**
```markdown
# 项目说明
- K8s 集群：192.168.130.26（control-plane）
- 生产环境谨慎操作，变更前需确认
- 使用 kubectl 前先执行 dry-run
```

使用 `/init` 命令可自动生成该文件。

---

## 七、安全边界

对于不可逆操作，Claude Code 会主动确认后再执行，包括：

- 删除文件或数据库数据
- `kubectl delete`、`git push --force`
- 重启生产服务

如需加速流程，可明确说"不用确认，直接执行"。

---

## 八、推荐工作流

```
1. 描述问题   → Claude 分析并提出方案
2. 确认方向   → Claude 执行
3. 出现问题   → 直接告知，Claude 继续修复
4. 满意做法   → 告知 Claude，它会记住并沿用
```

---

## 九、本地环境信息（K8s 集群）

| 角色 | 节点名 | IP 地址 | 系统 |
|------|--------|---------|------|
| control-plane | control | 192.168.130.26 | Rocky Linux 9.4 |
| worker | worker1 | 192.168.130.21 | Rocky Linux 9.4 |
| worker | worker2 | 192.168.130.25 | Rocky Linux 9.4 |
| worker | worker3 | 192.168.130.24 | Rocky Linux 9.4 |

- K8s 版本：v1.35.4
- 容器运行时：containerd 2.2.2
- SSH 用户：root
