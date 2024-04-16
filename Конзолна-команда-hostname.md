# Syntax
```sh
hostname
```
# Parameter

| Parameter | Description  |
| ------ | --- |
| /? | Displays help at the command prompt. |

Any parameter different than ```/?``` produces an error message and sets the errorlevel to 1.

# Notes

- Environment variable ```%COMPUTERNAME%``` usually will print the same string as ```hostname```, but in uppercase.
- If environment variable ```_CLUSTER_NETWORK_NAME_``` is defined, ```hostname``` will print its value.

# Examples

- To display the name of the computer, type:

| shell | 
| ------ |
| hostname | 


- To display the name of the computer in uppercase:

| shell | 
| ------ |
| echo %COMPUTERNAME% | 


- To alter the hostname output:

| shell | 
| ------ |
| set "_CLUSTER_NETWORK_NAME_=Altered Computer Name" hostname | 

