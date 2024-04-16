# Syntax

```
systeminfo [/s <computer> [/u <domain>\<username> [/p <password>]]] [/fo {TABLE | LIST | CSV}] [/nh]
```

# Parameters

| Parameter |  Description |
| ------ | ------ |
| /s ```<computer>``` | Specifies the name or IP address of a remote computer (do not use backslashes). The default is the local computer. |
| /u ```<domain>\``` ```<username>``` | Runs the command with the account permissions of the specified user account. If /u is not specified, this command uses the permissions of the user who is currently logged on to the computer that is issuing the command. |
| /p ```<password>``` | Specifies the password of the user account that is specified in the /u parameter. |
| /nh | Displays the user groups to which the current user belongs. |
| /? | Displays the security privileges of the current user. |

# Examples

To view configuration information for a computer named *Srvmain*, type:
```
systeminfo /s srvmain
```
To remotely view configuration information for a computer named Srvmain2 that is located on the Maindom domain, type:
```
systeminfo /s srvmain2 /u maindom\hiropln
```

To remotely view configuration information (in list format) for a computer named *Srvmain2* that is located on the *Maindom* domain, type:
```
systeminfo /s srvmain2 /u maindom\hiropln /p p@ssW23 /fo list
```