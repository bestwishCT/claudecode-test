# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 工作目录用途

这是一个 K8s 运维工具目录，用于管理和操作 Kubernetes 集群，存放运维脚本、配置文件和操作文档。

---

## 集群环境

### K8s 集群节点

| 角色 | 节点名 | IP 地址 |
|------|--------|---------|
| control-plane | control | 192.168.130.26 |
| worker | worker1 | 192.168.130.21 |
| worker | worker2 | 192.168.130.25 |
| worker | worker3 | 192.168.130.24 |

- **K8s 版本**：v1.35.4
- **容器运行时**：containerd 2.2.2
- **操作系统**：Rocky Linux 9.4
- **SSH 用户**：root
- **SSH 入口**：192.168.130.26（control-plane）

### 常用连接命令

```powershell
# SSH 到 control-plane
ssh root@192.168.130.26

# 远程执行 kubectl 命令
ssh -o StrictHostKeyChecking=no root@192.168.130.26 "kubectl get nodes -o wide"
ssh -o StrictHostKeyChecking=no root@192.168.130.26 "kubectl get pods -A"
```

---

## GitHub 仓库

- **用户名**：bestwishCT
- **仓库地址**：https://github.com/bestwishCT/claudecode-test.git
- **默认分支**：main
- **认证方式**：Personal Access Token（HTTPS）

### 常用 Git 命令

```powershell
# 查看状态
git status

# 提交并推送
git add .
git commit -m "描述信息"
git push origin main

# 拉取最新
git pull origin main
```

> Token 不存入文件，推送前通过以下方式临时设置：
> `git remote set-url origin "https://<TOKEN>@github.com/bestwishCT/claudecode-test.git"`

---

## 项目文件说明

| 文件 | 说明 |
|------|------|
| `CLAUDE.md` | Claude Code 项目上下文配置（本文件） |
| `claude-code-best-practices.md` | Claude Code 使用最佳实践文档 |
| `Claude-Code-安装与使用手册.md` | Claude Code 安装与使用手册 |

---

## 操作规范

- 所有 `kubectl delete` 操作执行前必须确认
- 生产变更优先使用 `--dry-run=client` 预览效果
- 涉及存储、网络变更需在非高峰期操作
