##Prerequisites
* Running unsigned PowerShell scripts from remote computers requires changing the execution policy for PowerShell. To determine the current execution policy setting, launch a PowerShell window and at the prompt enter get-executionpolicy -list to identify the current execution policy setting.
  
---

##Instructions
1. Launch a Windows PowerShell window run as an administrator.

2. Navigate to the location where the reactivateUsers.ps1 is located on the central node.  
![1](https://github.com/eapowertools/GovernedMetricsService/blob/master/img/wiki/serviceconfpowershell/5.png)


3. Update the PowerShell execution policy on the system to allow the script to run.  In the PowerShell window, enter `set-executionpolicy unrestricted`.  The system will prompt to confirm the change.  Enter the letter Y or press the enter key to change the execution policy setting.  
![4](https://github.com/eapowertools/GovernedMetricsService/blob/master/img/wiki/serviceconfpowershell/4.png)  
__PowerShell's execution policy settings dictate what PowerShell scripts can be run on a Windows system. To run the reactivateUsers script, the execution policy needs to be changed.__


4. Run the PowerShell script `reactivateUsers.ps1`.  PowerShell requires specifying a path with the script in order to run.  If the PowerShell window is in the current directory of the script __.\__ can be used for specifying the current path.  Assuming the PowerShell window is in the directory where reactivateUsers.ps1, enter `.\reactivateUsers.ps1` to run the script.  
![3](https://github.com/eapowertools/GovernedMetricsService/blob/master/img/wiki/serviceconfpowershell/3.png)  


6. Set the execution policy back to the value it was before running the script using the `set-executionpolicy commandlet`.  
![5](https://github.com/eapowertools/GovernedMetricsService/blob/master/img/wiki/serviceconfpowershell/1.png)  


7. And you're done!