# Syntax
```
tasklist [/s <computer> [/u [<domain>\]<username> [/p <password>]]] [{/m <module> | /svc | /v}] [/fo {table | list | csv}] [/nh] [/fi <filter> [/fi <filter> [ ... ]]]
```

# Examples

To list all tasks with a *process ID greater than 1000*, and display them in csv format, type:
```
tasklist /v /fi "PID gt 1000" /fo csv
```

To list the system processes that are currently running, type:

```
tasklist /fi "USERNAME ne NT AUTHORITY\SYSTEM" /fi "STATUS eq running"
```

To list detailed information for all processes that are currently running, type:
```
tasklist /v /fi "STATUS eq running"
```
To list all the service information for processes on the remote computer *srvmain*, which has a DLL name *beginning with ntdll*, type:

```
tasklist /s srvmain /svc /fi "MODULES eq ntdll*"
```
To list the processes on the remote computer srvmain, using the credentials of your currently logged-on user account, type:
```
tasklist /s srvmain
```
To list the processes on the remote computer srvmain, using the credentials of the user account Hiropln, type:
```
tasklist /s srvmain /u maindom\hiropln /p p@ssW23
```