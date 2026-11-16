---
name: moonshineasr-repo
version: 1.0.0
description: moonshineASR
trigger_conditions:
  - 需要理解、修改或排障 moonshineASR 的代码
  - 在 moonshineASR 里定位入口、数据表、对外契约或构建方式
---

# moonshineASR 仓库技能

> 由仓库实际内容生成的骨架（README/目录/模型定义/契约/构建脚本逐项取证）。新增判断与坑位请直接在下面对应小节补充。

## 定位

**moonshineASR**

[requirements.txt](requirements.txt) list all dependents modules use the following command to install the dependents modules

- 远端：`https://github.com/yumoqing/moonshineASR.git`
- 默认分支：`main`（共 2 个提交）
- 最近提交：2026-11-03 `f0a32ee` chore: 忽略构建/测试临时文件
- 规模：12 个文件；Python 2，JSON 1，Shell 1

## 目录结构

- `app/` — 应用级初始化 / 菜单与页面装配（3 个文件）
- `wwwroot/` — 前端页面与 `.dspy` 契约（服务端渲染入口）（3 个文件）
- `conf/` — 配置（`config.json`；密码为 AES 密文）（2 个文件）
- `script/` — 脚本（1 个文件）
- 根文件：`.gitignore`、`README.md`、`requirements.txt`

## 对外契约（`.dspy`，1 个）

- `wwwroot/api/`：1 个 — index.dspy

## 构建与运行

- `requirements.txt`：3 项（useful-moonshine@git+https://github.com/usefulsensors/moonshine.git、git+https://git.kaiyuancloud.cn/yumoqing/apppublic、git+https://git.kaiyuancloud.cn/yumoqing/ahserver）

## README 要点与注意（摘自 `README.md`）

- 章节：dependents、install moonshine service、make a virtual python environment

## 建议阅读顺序

1. `README.md`
2. `wwwroot/`

