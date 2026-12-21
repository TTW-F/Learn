<div align="center">

<img src="assets/brand/hero.svg" alt="Learn · 学习代码存档" width="100%">

<br>

<img src="https://img.shields.io/badge/Python-%E5%85%A5%E9%97%A8%E7%BB%83%E4%B9%A0-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="入门练习">
<img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="Backend">
<img src="https://img.shields.io/badge/Vue-3%20%2B%20Vite-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" alt="3 + Vite">
<img src="https://img.shields.io/badge/TypeScript-Frontend-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="Frontend">

**从 Python 小练习到全栈学生管理系统：一份按阶段推进的学习代码存档。**

<a href="#内容索引">内容</a> · <a href="#学生管理系统快速开始">学生管理系统</a> · <a href="#目录结构">结构</a>

</div>

---
## 内容索引

| 文件 / 目录 | 主题 | 说明 |
|---|---|---|
| `01.py` | 计算器 | 四则运算练习 |
| `02.py` | 质数判断器 | 循环与条件判断 |
| `03.py` | 水仙花数判断器 | 数位拆解与幂运算 |
| `04.py` | 文本提取工具 | 从文本中提取手机号与邮箱（正则） |
| `05.常见文本标签练习.html` – `08.HTML表单.html` | HTML 基础 | 标签 / 属性 / 区块 / 表单练习 |
| `Student_Management_System/` | 全栈学生管理系统 | FastAPI + SQLAlchemy 风格后端 + Vue 3 + TypeScript 前端 |

## 学生管理系统快速开始

**后端**（`Student_Management_System/`，FastAPI）：

```bash
cd Student_Management_System
pip install -r requirements.txt
# 按 .env 配置数据库连接
uvicorn main:app --reload
```

模块分层：`app/api/`（`auth`、`clazzes`、`courses`、`scores`、`students`）、`app/models/`（`clazz`、`course`、`score`、`student`、`user`）、`app/schemas/`、`database.py`、`main.py`。

**前端**（`Student_Management_System/student-frontend/`，Vue 3 + Vite + TS）：

```bash
cd Student_Management_System/student-frontend
npm install
npm run dev      # 开发
npm run build    # 构建
npm run lint     # 代码检查
```

## 目录结构

```text
Learn/
├── 01.py ~ 04.py                     # Python 入门练习
├── 05 ~ 08 *.html                    # HTML 练习
└── Student_Management_System/
    ├── app/                          # FastAPI 后端（api / models / schemas）
    ├── main.py · database.py · .env
    └── student-frontend/             # Vue 3 + Vite + TypeScript 前端
```

## 说明

本仓库是个人学习过程的代码存档，用于记录练习与阶段性项目。生产使用请自行补齐鉴权、校验与部署配置。

## 支持作者

<div align="center">

如果这个项目对你有帮助，欢迎扫码请作者喝杯咖啡。**完全自愿，不影响开源内容的访问。**

<table>
  <tr>
    <td align="center"><img src="assets/brand/donate/alipay.jpg" alt="支付宝收款码" width="200"><br><b>支付宝</b></td>
    <td align="center"><img src="assets/brand/donate/wechat.png" alt="微信支付收款码" width="200"><br><b>微信支付</b></td>
  </tr>
</table>

</div>

<div align="center">
<br>
<sub>Made with ❤ by <a href="https://github.com/TTW-F">TTW-F</a> · NoobTy · <a href="https://github.com/TTW-F?tab=repositories">更多开源作品 ↗</a></sub>
</div>
