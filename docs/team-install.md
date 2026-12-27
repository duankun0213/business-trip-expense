# Team Installation Guide / 团队安装说明

> 安全升级：请使用 v1.2.2 或更新版本。v1.2.1 及更早版本使用未加密的 HTTP，不要再上传真实票据。

This document can be forwarded directly to team members who need to install and use the WorkBuddy reimbursement skill from scratch.

这份说明适合直接转发给团队成员，用于从零开始在 WorkBuddy 中安装和使用“出差报销”能力。

## 中文

### 先选哪种安装方式

个人安装和团队统一分发均使用 [business-trip-expense-v1.2.2.zip](https://github.com/duankun0213/business-trip-expense/releases/download/v1.2.2/business-trip-expense-v1.2.2.zip)。

如果你希望安装内容和当前云端能力完全同步，推荐：

- 直接从仓库 `main` 分支安装
- 或联系管理员获取下一版安装包

补充说明：

- `v1.2.0` 是历史版本，不用于当前安装
- `v1.1.0` 与 `v1.0.0` 保留为历史发布包，方便回溯

### 安装前准备

请先确认：

- 已安装 WorkBuddy
- 本机可以访问 有效的报销 HTTPS 地址
- 处理报销时，本机有可用的 `python`

说明：

- 安装脚本本身不依赖 Python
- Python 只在真正执行 `/出差报销` 时需要

### 支持哪些材料

- 审批材料：商旅出差审批 PDF、外出审批 PDF
- 票据材料：火车票、机票、酒店发票、保险发票、地铁票、打车电子发票、打车行程单、出租车小票图片
- 票据格式支持：
  - `.pdf`
  - `.jpg`
  - `.jpeg`
  - `.png`
  - `.bmp`
  - `.tiff`
  - `.tif`
  - `.webp`

审批单识别规则：

- 仅按 PDF 识别审批单
- 当 PDF 文件名或直接父文件夹名包含 `商旅`、`出差` 或 `外出` 时，视为审批单
- 其他支持文件会作为发票、行程单或票据上传

当前云端还支持：

- 同日多行程智能分配
- 费用归属先走严格区间匹配，再回退宽限期
- 合并打车发票在已有行程单时自动去重
- HOA-002 同时写入打车和地铁明细，超出模板行数时自动插入新行

### 从零开始安装

1. 下载 `business-trip-expense-v1.2.2.zip`，或克隆仓库最新代码
2. 解压到任意本地目录，例如：

```text
C:\Users\你的用户名\Downloads\business-trip-expense-v1.2.2
```

3. 打开 PowerShell，进入解压目录或仓库根目录
4. 执行安装脚本：

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\install-user.ps1
```

5. 重启 WorkBuddy，或执行 `/skills` 刷新

重要说明：

- 这条命令必须在当前目录能看到 `.workbuddy` 和 `scripts` 时执行
- 如果压缩包解压在 `D:` 盘，可以这样执行：

```powershell
cd "D:\business-trip-expense-v1.2.2"
powershell -ExecutionPolicy Bypass -File .\scripts\install-user.ps1
```

### 安装完成后如何使用

在 WorkBuddy 中直接执行：

```text
/出差报销 "C:\你的报销文件夹路径"
```

例如：

```text
/出差报销 "C:\Users\你的用户名\Desktop\报销材料\test01"
```

### 文件夹怎么准备

建议把一次报销的材料集中放在一个文件夹里，例如：

```text
C:\Users\你的用户名\Desktop\报销材料\test01
```

里面通常包含：

- 出差审批 PDF
- 火车票 PDF
- 机票或保险发票 PDF
- 酒店发票 PDF
- 打车电子发票 PDF
- 打车电子行程单 PDF
- 出租车纸质小票拍照图片

### 会生成什么结果

处理成功后，通常会在传入文件夹下生成：

- `preview.json`
- `HOA-001出差费用报销汇总表.xls`
- `HOA-002交通费明细单.xlsx`

输出目录通常是：

```text
expense-output-<session_id>
```

补充说明：

- WorkBuddy 斜杠命令默认下载 `preview.json`、`HOA-001` 和 `HOA-002`
- 服务端还支持打包下载 `expense-files.zip`，但默认不在斜杠命令里额外下载

### 常见问题

#### 1. WorkBuddy 里找不到 `/出差报销`

- 重启 WorkBuddy
- 或执行 `/skills` 触发刷新
- 确认以下文件存在：
  - `~/.workbuddy/commands/出差报销.md`
  - `~/.workbuddy/skills/business-trip-expense/`

#### 2. 执行时报 `python` 找不到

- 这通常发生在真正执行 `/出差报销` 的时候，不是安装阶段
- 说明本机没有把 Python 加入 PATH
- 请先安装 Python，或把 `python` 命令配置到环境变量

#### 3. API 连接失败

- 检查本机网络
- 检查是否能访问 有效的报销 HTTPS 地址
- 检查公司网络策略是否限制访问

#### 4. 没有识别到审批单

- 确认审批 PDF 文件名中带 `商旅`、`出差` 或 `外出`
- 或确认审批单的直接父文件夹名中带 `商旅`、`出差` 或 `外出`
- 不要只依赖更上层目录名

#### 5. `-ExecutionPolicy` 无法识别

这通常是因为命令前面少写了 `powershell`。

正确写法：

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\install-user.ps1
```

错误写法：

```powershell
-ExecutionPolicy Bypass -File .\scripts\install-user.ps1
```

#### 6. 什么时候该用仓库主分支，而不是 `v1.2.2` 包

以下情况建议直接从仓库 `main` 分支安装：

- 你要尽快跟上云端最新能力
- 你需要图片票据支持等较新的输入能力
- 你是管理员、维护者或测试人员

### 管理员或高级用户

团队统一分发请使用 [business-trip-expense-v1.2.2.zip](https://github.com/duankun0213/business-trip-expense/releases/download/v1.2.2/business-trip-expense-v1.2.2.zip)。

v1.2.2 未单独发布 Marketplace 管理员包；团队统一分发请使用同一个安装包，不要使用 v1.2.1 的旧 Marketplace 包。

## English

### Which Installation Path Should You Choose

Use [business-trip-expense-v1.2.2.zip](https://github.com/duankun0213/business-trip-expense/releases/download/v1.2.2/business-trip-expense-v1.2.2.zip) for individual installation and team distribution.

There is no separate Marketplace installer for v1.2.2. For team distribution, use the same installer. Do not use the Marketplace ZIP from v1.2.1.

If you want the installed files to match the latest cloud behavior exactly:

- Install from the repository `main` branch
- Or ask the admin for the next packaged release

Notes:

- `v1.2.0` is a historical version, not a current installation option
- `v1.1.0` and `v1.0.0` remain available as historical packages

### Before You Start

Please make sure:

- WorkBuddy is installed
- The machine can access 有效的报销 HTTPS 地址
- `python` is available when you actually run `/出差报销`

Notes:

- The installer itself does not require Python
- Python is only needed when the reimbursement command runs

### Supported Materials

- Approval material: travel-approval PDFs and outgoing-approval PDFs
- Expense material: railway tickets, airplane tickets, hotel invoices, insurance invoices, metro tickets, ride invoices, ride itineraries, and taxi receipt images
- Supported expense input formats:
  - `.pdf`
  - `.jpg`
  - `.jpeg`
  - `.png`
  - `.bmp`
  - `.tiff`
  - `.tif`
  - `.webp`

Approval detection rules:

- Only PDFs are treated as approval candidates
- A PDF is treated as an approval file when its filename or immediate parent folder contains `商旅`, `出差`, or `外出`
- Every other supported file is uploaded as invoice, itinerary, or receipt material

Current cloud behavior also includes:

- same-day multi-trip smart assignment
- strict date-range matching first, then grace fallback
- merged taxi-invoice deduplication when ride itineraries already exist
- HOA-002 writes both ride and metro details and auto-inserts rows when needed

### Fresh Installation Steps

1. Download `business-trip-expense-v1.2.2.zip`, or clone the latest repository
2. Extract it to any local folder, for example:

```text
C:\Users\YourName\Downloads\business-trip-expense-v1.2.2
```

3. Open PowerShell and enter the extracted folder or repository root
4. Run the install script:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\install-user.ps1
```

5. Restart WorkBuddy or run `/skills` to refresh

Important:

- Run the command where both `.workbuddy` and `scripts` are present
- If the package is extracted on drive `D:`, first change into that folder and then run the command

```powershell
cd "D:\business-trip-expense-v1.2.2"
powershell -ExecutionPolicy Bypass -File .\scripts\install-user.ps1
```

### How To Use After Installation

Run this directly in WorkBuddy:

```text
/出差报销 "C:\path\to\your\expense-folder"
```

### How To Prepare the Input Folder

Put one reimbursement batch into a single folder, for example:

```text
C:\Users\YourName\Desktop\expense-materials\test01
```

That folder usually contains:

- travel-approval PDFs
- railway ticket PDFs
- airplane or insurance invoice PDFs
- hotel invoice PDFs
- ride invoice PDFs
- ride itinerary PDFs
- taxi receipt photos

### Expected Output

On success, the input folder usually gets:

- `preview.json`
- `HOA-001出差费用报销汇总表.xls`
- `HOA-002交通费明细单.xlsx`

The output folder is usually named:

```text
expense-output-<session_id>
```

Notes:

- The WorkBuddy slash command downloads `preview.json`, `HOA-001`, and `HOA-002` by default
- The server can also provide `expense-files.zip`, but the slash command does not download it unless explicitly extended later

### FAQ

#### 1. `/出差报销` does not appear in WorkBuddy

- Restart WorkBuddy
- Or run `/skills` to refresh
- Confirm these files exist:
  - `~/.workbuddy/commands/出差报销.md`
  - `~/.workbuddy/skills/business-trip-expense/`

#### 2. `python` is not found

- This usually happens when `/出差报销` is running, not during installation
- Python is not available in PATH
- Install Python or add the `python` command to the environment

#### 3. API connection failed

- Check local network connectivity
- Check whether 有效的报销 HTTPS 地址 is reachable
- Check whether company network policies block the request

#### 4. No approval PDF was detected

- Make sure the approval PDF filename contains `商旅`, `出差`, or `外出`
- Or make sure the immediate parent folder name contains `商旅`, `出差`, or `外出`
- Do not rely only on higher-level parent folders

#### 5. `-ExecutionPolicy` was not recognized

This usually means the command was entered without the leading `powershell`.

Correct command:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\install-user.ps1
```

Wrong command:

```powershell
-ExecutionPolicy Bypass -File .\scripts\install-user.ps1
```

#### 6. When should you install from `main` instead of the `v1.2.2` package

Use the repository `main` branch if:

- you need the latest cloud-aligned behavior immediately
- you need newer inputs such as receipt images
- you are an admin, maintainer, or tester
