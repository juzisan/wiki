---
description: 批处理编辑知识
---

##  批处理编辑知识，注意编码格式，中文

### 1.  cmd

```cmd
chcp 65001

rd /s /q "C:\Program Files (x86)\Kingsoft\office6"
REM 删除指定文件夹

xcopy 模板.xls 1月\朱凯.xls*
xcopy 模板.xls 1月\刘涛.xls*



xcopy 1月 2月\
xcopy 1月 3月\
xcopy 1月 4月\
xcopy 1月 5月\
xcopy 1月 6月\
xcopy 1月 7月\
xcopy 1月 8月\
xcopy 1月 9月\
xcopy 1月 10月\
xcopy 1月 11月\
xcopy 1月 12月\
```

chcp 解决中文问题，windows系统编码会出现中文错误。

xcopy 文件后面`\ 和 *`用来确认文件夹和文件

### 2. 关机重启


```cmd
shutdown -p
REM 关机
```
```cmd
shutdown -r -t 0
REM 重启
```
```cmd
rundll32.exe powrprof.dll,SetSuspendState 0,1,0 
REM 睡眠
```



### 3.启用禁用有线网卡

```bat
@echo off
chcp 936 >nul

:: 自动申请管理员权限
:: 转换为ANSI/GBK编码
net session >nul 2>&1
if %errorlevel% neq 0 (
    echo 正在请求管理员权限...
    powershell -NoProfile -Command "Start-Process -FilePath '\"%~f0\"' -Verb RunAs"
    exit /b 0
)

:menu
cls
echo 当前有线物理网卡状态：
powershell -NoProfile -Command "Get-NetAdapter -Physical | Where-Object { $_.MediaType -eq '802.3' } | Format-Table Name, Status, LinkSpeed -AutoSize"
echo ---------------------------------------------------
echo   [1] 禁用所有有线网卡
echo   [2] 启用所有有线网卡
echo   [3] 立即刷新状态
echo   [0] 退出
echo ---------------------------------------------------
choice /c 1230 /n /m "请选择: "
if errorlevel 4 goto :eof
if errorlevel 3 goto menu
if errorlevel 2 goto enable_ps
if errorlevel 1 goto disable_ps
goto menu

:disable_ps
echo.
echo --正在禁用有线网卡...
powershell -NoProfile -Command "Get-NetAdapter -Physical | Where-Object { $_.MediaType -eq '802.3' -and $_.Status -ne 'Disabled' } | Disable-NetAdapter -Confirm:$false"
goto done

:enable_ps
echo.
echo --正在启用有线网卡...
powershell -NoProfile -Command "Get-NetAdapter -Physical | Where-Object { $_.MediaType -eq '802.3' -and $_.Status -eq 'Disabled' } | Enable-NetAdapter -Confirm:$false"
goto done

:done
echo.
echo --操作完成，2 秒后自动清屏刷新...
timeout /t 2 /nobreak >nul
goto menu
```

