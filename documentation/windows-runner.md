# Run the runner as a Windows service

Use a Windows service when workflows need to run after reboot with nobody signed in, or need a particular Windows identity to access files or SQL Server. This guide uses the WorkflowFiesta v0.11.9 headless runner and WinSW 2.12.0. It was tested on Windows Server 2022 x64 with SQL Server 2022 Express.

## Before you start

- Have a Windows administrator install the service and an approved service account with the **Log on as a service** right. For remote SQL Server with Windows Authentication, agree with your DBA on the domain identity and the database permissions it needs.
- Install **Git for Windows** system-wide with Git Bash. Local script jobs use Bash on Windows, including scripts that invoke PowerShell. Install Python only for workflows that use Python.
- Confirm the service account can reach your WorkflowFiesta API over outbound HTTPS and any resources the workflow uses. For SQL, check network access to the configured port and the client’s TLS settings.
- Obtain IT approval for the [WorkflowFiesta v0.11.9 release](https://github.com/fiestatools/workflowfiesta-runner/releases/tag/v0.11.9) and [WinSW 2.12.0](https://github.com/winsw/winsw/releases/tag/v2.12.0). The wrapper used below is `WinSW.NET4.exe` and requires .NET Framework 4.x.

## Prepare the service files

In `C:\Program Files\WorkflowFiesta`, place `workflowfiesta-runner-windows-amd64.exe` and rename `WinSW.NET4.exe` to `WorkflowFiestaService.exe`. Open elevated PowerShell in that directory. Verify the runner download before installation:

```powershell
Get-AuthenticodeSignature .\workflowfiesta-runner-windows-amd64.exe |
    Select-Object Status, @{Name='Publisher'; Expression={$_.SignerCertificate.Subject}}
Get-FileHash .\workflowfiesta-runner-windows-amd64.exe -Algorithm SHA256
```

For the v0.11.9 headless executable, the expected status is `Valid`, the publisher is `Test Fiesta LLC`, and the SHA-256 is `f05092406f529be3c6b9653ee85288af04a2f5c31b78a2f7f58bbef5030aa672`.

Save the following as `WorkflowFiestaService.xml` beside the wrapper. WinSW looks for an XML file with the same base name as its executable.

```xml
<service>
  <id>WorkflowFiestaRunner</id>
  <name>WorkflowFiesta Runner</name>
  <description>Runs jobs for the registered WorkflowFiesta environment.</description>
  <executable>%BASE%\workflowfiesta-runner-windows-amd64.exe</executable>
  <arguments>run-local --headless --config "%BASE%\runner.yaml"</arguments>
  <startmode>Automatic</startmode>
  <logpath>C:\ProgramData\WorkflowFiesta\logs</logpath>
  <log mode="roll"/>
</service>
```

Create `C:\ProgramData\WorkflowFiesta\work` and `C:\ProgramData\WorkflowFiesta\logs`. Give the service account read/execute access to the installation directory and Modify access to the work and log directories. Keep the executable and configuration under administrator control. Save the following as `runner.yaml` beside the wrapper and review the execution policy for your environment:

```yaml
allowed_paths:
  - C:/ProgramData/WorkflowFiesta/work
confirm: destructive
audit_log: C:/ProgramData/WorkflowFiesta/logs/audit.log
```

Jobs that require an interactive approval need an attended session. Choose a read-only job for the first unattended test.

## Register and start

1. In the intended WorkflowFiesta environment, open **Runners → Set up a runner** and get a one-time registration code. Run the following, substituting your code. For a self-hosted instance, add `--api-url` with its API URL.

   ```powershell
   .\workflowfiesta-runner-windows-amd64.exe register --code YOUR_REGISTRATION_CODE
   ```

2. Supply the four returned settings to the **service account**: `WORKFLOWFIESTA_API_URL`, `WORKFLOWFIESTA_TOKEN`, `WORKFLOWFIESTA_RUNNER_ID` and `WORKFLOWFIESTA_RUNNER_NAME`. For an account with a loaded Windows profile, save them as one `KEY=value` per line in `.workflowfiesta\credentials.env` under **that account’s profile directory**. For an account without a loaded profile, use your organization’s service-scoped environment provisioning. Restrict credential access to administrators and the service identity. Registration output contains a secret token.
3. From elevated PowerShell in the installation directory, run `.\WorkflowFiestaService.exe install`. Open **Services → WorkflowFiesta Runner → Properties → Log On**, select the approved account, and apply the change before starting the service.
4. Run `Start-Service WorkflowFiestaRunner` and confirm the runner appears online in the intended WorkflowFiesta environment.

## Verify SQL access after reboot

From a **WorkflowFiesta job** on this runner, connect to the intended SQL Server database using Windows integrated authentication. Run:

```sql
SELECT ORIGINAL_LOGIN() AS connected_as, DB_NAME() AS database_name;
```

Confirm the identity and database with your DBA, then read a known row from a table the workflow needs. Reboot the runner host at an agreed time and repeat the job before anyone signs in. A successful query from the admin’s desktop tests the admin’s credentials. Running it through the workflow tests the service identity.

## Remove the service

From elevated PowerShell in the installation directory:

```powershell
Stop-Service WorkflowFiestaRunner
.\WorkflowFiestaService.exe uninstall
```

If retiring the runner, also retire its WorkflowFiesta registration, credentials, and pilot-specific database grants. For connection, shell, or SQL errors, see [Windows runner troubleshooting](../help-center/troubleshooting/runner.md#windows-runner-problems).
