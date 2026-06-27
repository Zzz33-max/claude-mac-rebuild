---
name: pregnancy-tracker-todo
description: 孕期追踪小程序当前状态——微信审核被拒（AI类目个人不可用），网页版已部署测试，项目暂停
metadata:
  node_type: memory
  type: project
  originSessionId: 705601fe-cd0b-4fa6-9e98-ab8339774eb6
---

# ⏳ 孕期追踪小程序 · 暂停

## 当前状态
**2026-06-08 暂停**

### ✅ 已完成的
- 全部12页面 + 5云函数 + 9集合开发完成
- 角色选择+权限体系+微信号绑定
- AI建议+食谱通知+待办清单
- 本地优先架构（离线可用）
- 代码已提交微信审核（版本1.0.0）
- Obsidian项目文档已建好
- Git已初始化，commit完成
- **网页版已部署至云开发静态托管**
  - 访问地址：https://cloudbase-d5g9lhnm6bca154a3-1440883638.tcloudbaseapp.com
  - 功能：首页/日记/食谱/产检/待办/相册/AI/我的
  - 数据库跟小程序共用

### ❌ 被拒原因
- 微信小程序审核拒了：AI问答属深度合成类目，个人主体不可用
- 网页版用了腾讯云测试域名，有提示页但能正常用
- 若要正式上线：需要绑定自定义域名（需备案）或换平台

### 📦 项目产物清单
| 位置 | 说明 |
|:----|:------|
| C:\Users\MyPC\aica\pregnancy-tracker\ | 小程序源码（12页面+5云函数） |
| C:\Users\MyPC\aica\pregnancy-tracker\webapp\ | 网页版源码（3文件） |
| C:\Users\MyPC\aica\pregnancy-tracker\ONBOARDING.md | 完整上手指南+避坑清单 |
| C:\Users\MyPC\aica\pregnancy-tracker\CLAUDE.md | 项目规则手册 |
| C:\Users\MyPC\aica\pregnancy-tracker\README.md | 项目概览 |
| E:\知识库\脑洞想法\孕期家庭追踪小程序.md | 设计稿 |
| E:\知识库\项目文档\已完成\孕期家庭追踪小程序\ | 项目文档 |
| 云环境 cloudbase-d5g9lhnm6bca154a3 | 5云函数+9集合+1静态托管 |
| AppID wx78be4c11d56256b6 | 微信小程序注册 |

### 🔜 以后想重启
1. 注册企业主体/个体工商户 → 微信小程序AI类目可过
2. 或者绑定自定义域名到云开发静态托管 → 网页版正式用
3. GitHub仓库还没推（需要手动建 repo）
4. 订阅消息模板还没配
