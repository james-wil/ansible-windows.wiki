### Setting up OpenSSH Server for Windows Server Core

This setup was done using a virtual box VM and an evaluation addition version of Server.

Links can be found here.
[Server Eval](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022?msockid=23981c5483a665ac045809d382466466)
[Virtual Box](https://www.virtualbox.org/}

#### Virtual Box settings
I used the two following NICs for this setup.

1. NAT
2. Host-only Adapter

The first is used for external communication, this is required to add the windows feature. The second is for host only communication. You could look at setting up a NAT network but this wasn't required for me.

#### Install the OpenSSH capability.

1. Confirm that it isn't installed already.
```powershell
PS C:\WINDOWS\system32> Get-WindowsCapability -online | Where-Object Name -Like 'OpenSSH*'
```

You should get an output like this

```powershell
PS C:\WINDOWS\system32> Get-WindowsCapability -online | Where-Object Name -Like 'OpenSSH*'


Name  : OpenSSH.Client~~~~0.0.1.0
State : Installed

Name  : OpenSSH.Server~~~~0.0.1.0
State : NotPresent
```

2. To install the OpenSSH server capability make sure that you have your VM adapter set to NAT. The VM need external communication capabilities to do this.

```powershell
Add-WindowsCapability -Online -Name "OpenSSH.Server~~~~0.0.1.0"
```
> Be sure to change the name if this is updated in the future. The name will always be what is outputted in step 1.

3. Start the SSH service
```powershell
Start-Service sshd
```
I'd reccomend making this automatic
```powershell
Set-Service -Name sshd -StartupType Automatic
```

4. Connect via ssh
Open up a powershell window on your host machine.
```powershell
 ssh vboxuser@192.168.56.101
```
The username here for me is `vboxuser` yours will be whatever your created at setup.

If you have any issue connecting be sure the confirm the firewall settings on the virtual machine.

The firewall can be quickly turned off by running the following. Then enable again if you require the firewall to be running.
```powershell
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False
```

