## [ExecutionPolicy error](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_execution_policies)

If you see an error like: `File cannot be loaded because running scripts is disabled on this system. For more information, see about_Execution_Policies at https:/go.microsoft.com/fwlink/?LinkID=135170.`

You need to change the `ExecutionPolicy` of current user scope to `RemoteSigned`

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```