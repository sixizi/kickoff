# Kickoff

**Kickoff** 是一套轻量、模块化、可扩展的企业内部工作台，由 CTO 从零构建，用于统一管理公司内部的：

- 用户、组织、权限（IAM）
- 流程审批（Workflow）
- 内部工单（Tickets）
- 通知与待办（Notifications）

它的目标是：

> **成为公司数字化体系的起点，一个真正的 Kickoff。**

---

## ✨ Features

### 🔐 统一账号体系（IAM）
- 用户、角色、部门
- 基于角色的权限控制（RBAC）
- 部门/角色的数据权限

### 🧾 通用工单系统（Tickets）
- 工单提交、处理、完成
- IT 工单、权限申请、资产申请等都可承载
- 支持自定义字段（未来可扩展为动态表单）

### 🔄 简化流程引擎（Workflow）
- 固定流程 + 条件分支
- 审批/驳回/转交/撤回
- 流程记录、审批日志、操作审计

### 🔔 通知与待办（Notifications）
- 站内消息
- 邮件通知
- 我的待办 / 我发起的

### 📦 模块化、可扩展架构
- 基于 Django + DRF
- 每个功能以独立 app 形式存在
- 未来可扩展前端工作台（React / Vue）

---

## 🛠 Tech Stack

### Backend
- **Python 3.x**
- **Django**
- **Django Rest Framework**
- **MySQL**

### Deployment
- 虚机（不依赖 Docker）
- Nginx + Gunicorn
- Python venv 虚拟环境
- Supervisor / systemd 进程管理

---

## 📁 Project Structure (建议)
kickoff/
│
├── backend/
│   ├── kickoff/           # Django 项目配置
│   ├── apps/
│   │   ├── accounts/      # 用户、角色、部门
│   │   ├── workflow/      # 流程引擎
│   │   ├── tickets/       # 工单系统
│   │   ├── notifications/ # 通知/待办
│   ├── manage.py
│
├── frontend/              # （未来）前端项目
│   └── kickoff-web/
│
├── docs/
│   ├── architecture.md
│   ├── api-design.md
│   ├── roadmap.md
│
├── scripts/               # 运维脚本、部署脚本
│
└── README.md

---

## 🚀 Roadmap（V1）

### Phase 1：基础能力
- [ ] 项目骨架（Django + DRF）
- [ ] 账号体系：用户 / 部门 / 角色
- [ ] 登录、权限校验

### Phase 2：内部工单系统
- [ ] IT 工单模块
- [ ] 工单处理流
- [ ] 工单列表、详情、操作日志

### Phase 3：流程引擎 V1
- [ ] 固定流程（主管审批 → IT → 完成）
- [ ] 流程实例、流程日志
- [ ] 我的待办

### Phase 4：通知系统
- [ ] 站内消息
- [ ] 邮件通知

### Phase 5：扩展场景
- [ ] 权限申请流程
- [ ] 资产领用流程
- [ ] 入职/离职 IT 流程

---

## 📜 License
（可选：MIT、Apache-2.0，或你自己选择）

---

## 🤝 Contributing
本项目作为公司内部系统，由 CTO 主导开发。  
未来可逐步开放部分模块给团队成员参与。

---

## 🙌 About

Kickoff 的愿景是：

> **成为公司内部统一的数字化基础平台，从轻量启动，持续演进。**

如果你正在阅读源代码，那么恭喜：你已经是 Kickoff 的一部分。