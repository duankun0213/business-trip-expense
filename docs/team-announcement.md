# 团队通知文案

> 安全升级：请使用 v1.2.2 或更新版本。v1.2.1 及更早版本使用未加密的 HTTP，不要再上传真实票据。

这份文档用于直接转发给团队成员，适合发企业微信、微信群、钉钉群或邮件。

## 1. 超短版

```text
出差报销 WorkBuddy 技能已经发布，请直接下载 v1.2.2 安装包：
https://github.com/duankun0213/business-trip-expense/releases/download/v1.2.2/business-trip-expense-v1.2.2.zip

下载 business-trip-expense-v1.2.2.zip，解压后执行：
powershell -ExecutionPolicy Bypass -File .\scripts\install-user.ps1

安装后在 WorkBuddy 里输入：
/出差报销 "你的报销文件夹路径"
```

## 2. 标准版

```text
各位同事，出差报销 WorkBuddy 技能已经更新到推荐版本 v1.2.2。

安装包下载地址：
https://github.com/duankun0213/business-trip-expense/releases/download/v1.2.2/business-trip-expense-v1.2.2.zip

安装步骤：
1. 解压安装包
2. 在解压目录打开 PowerShell
3. 执行：
powershell -ExecutionPolicy Bypass -File .\scripts\install-user.ps1
4. 重启 WorkBuddy 或执行 /skills

使用方式：
/出差报销 "你的报销文件夹路径"

详细说明：
https://github.com/duankun0213/business-trip-expense/blob/main/docs/workbuddy-colleague-guide.md
```

## 3. 完整版

```text
各位同事，出差报销 WorkBuddy 技能已经发布推荐版本 v1.2.2，可用于处理商旅出差审批 PDF、外出审批 PDF、火车票、机票、酒店发票、保险发票、地铁票、打车电子发票、打车行程单，以及出租车小票图片。

Release 页面：
https://github.com/duankun0213/business-trip-expense/releases/tag/v1.2.2

个人安装和团队统一分发使用同一个安装包：
https://github.com/duankun0213/business-trip-expense/releases/download/v1.2.2/business-trip-expense-v1.2.2.zip

v1.2.2 未单独发布 Marketplace 管理员包；团队统一分发请使用同一个安装包，不要使用 v1.2.1 的旧 Marketplace 包。

安装方式：
1. 下载并解压 business-trip-expense-v1.2.2.zip
2. 在解压目录打开 PowerShell
3. 执行：
powershell -ExecutionPolicy Bypass -File .\scripts\install-user.ps1
4. 重启 WorkBuddy 或执行 /skills

使用命令：
/出差报销 "你的报销文件夹路径"

处理完成后，会在原文件夹下生成：
- preview.json
- HOA-001出差费用报销汇总表.xls
- HOA-002交通费明细单.xlsx

从零安装和使用说明：
https://github.com/duankun0213/business-trip-expense/blob/main/docs/workbuddy-colleague-guide.md
```

## 4. 管理员转发版

```text
团队出差报销 WorkBuddy 技能当前推荐版本为 v1.2.2。

仓库地址：
https://github.com/duankun0213/business-trip-expense

Release 地址：
https://github.com/duankun0213/business-trip-expense/releases/tag/v1.2.2

团队统一分发请使用这个安装包：
https://github.com/duankun0213/business-trip-expense/releases/download/v1.2.2/business-trip-expense-v1.2.2.zip

v1.2.2 未单独发布 Marketplace 管理员包；团队统一分发请使用同一个安装包，不要使用 v1.2.1 的旧 Marketplace 包。

团队安装说明：
https://github.com/duankun0213/business-trip-expense/blob/main/docs/team-install.md
```
