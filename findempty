@echo off
echo empty folders:
for /f "delims=" %%D in ('dir /a:d /b /s') do (  
    dir /a /b "%%D" | findstr /r "." >nul
    if errorlevel 1 echo %%D
)
