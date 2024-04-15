## Command Prompt
```sh
sc create <име на услугата> binPath= "<път до изпълнимия файл>" - създаване на нова услуга
sc start <име на услуга> - стартиране на услуга
sc stop <име на услуга> - спиране на услуга
sc delete <име на услуга> - изтриване на услуга
```
```sh
**Net Start** и **Net Stop**
- net start <име на услуга> - стартиране на услуга
- net stop <име на услуга> - спиране на услуга
```
# PowerShell
###  PowerShell предоставя по-мощни възможности за управление на услуги чрез cmdlet-и като Get-Service, Start-Service, Stop-Service, и New-Service.
```sh
- Get-Service - показване на всички услуги
- Start-Service -Name <име на услуга> - спиране на услуга
- New-Service -Name "<име на услуга>" -BinaryPathName "<път до изпълнимия файл>" -DisplayName "<показано име>" -Description "<описание>" - създаване на нова услуга.
```sh





