## 概览

`business-trip-expense` 的修正版本，统一把 WorkBuddy 项目级与用户级目录从 `.codebuddy` 调整为 `.workbuddy`。

这次更新修正了安装后文件的落盘位置，并同步刷新了 README、安装说明、同事说明和团队通知文案。当前推荐安装包为 `business-trip-expense-v1.2.1.zip`。

## 本次发布内容

- 修正 WorkBuddy 项目级目录
- 修正全局安装脚本
- 更新 README、团队安装说明、同事使用说明和团队通知文案
- 新增 `v1.2.1` 发布说明与 Release 正文模板

## 主要变化

- 仓库内的 WorkBuddy 项目级目录改为：
  - `.workbuddy/skills/business-trip-expense`
  - `.workbuddy/commands/出差报销.md`
- 全局安装后，脚本会复制到：
  - `~/.workbuddy/skills/business-trip-expense/`
  - `~/.workbuddy/commands/出差报销.md`
- 安装命令保持不变：

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\install-user.ps1
```

- 仍保持当前云端处理能力：
  - 商旅出差审批 PDF、外出审批 PDF
  - PDF 与图片票据输入
  - 同日多行程智能分配
  - 严格区间优先匹配
  - 合并打车发票去重
  - HOA-002 写入打车和地铁明细

## 安装方式

下载 `business-trip-expense-v1.2.1.zip`，在解压后的根目录执行：

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\install-user.ps1
```

然后在 WorkBuddy 中执行：

```text
/出差报销 "C:\你的文件夹路径"
```

## 运行要求

- 本机可用 `python`
- WorkBuddy 支持项目级 `.workbuddy` 命令与技能
- 本机可以访问 `http://47.111.23.9`

## 已知说明

- 默认不下载 zip 打包文件
- 输出目录默认创建在传入文件夹下，命名为 `expense-output-<session_id>`
- 结果生成依赖远程 API 服务可用性
