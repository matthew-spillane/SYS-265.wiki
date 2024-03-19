Managing Active Directory (AD) using PowerShell. These tasks include creating and deleting organizational units (OUs), moving items between OUs, and searching the Event Log.

Creating an Organizational Unit (OU)

An OU is a container within Active Directory that can hold users, groups, computers, and other OUs. Creating an OU can help organize your network's resources.

To create an OU named "Software Deploy":


New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=yourdomain,DC=com"


Replace `"DC=yourdomain,DC=com"` with the distinguished name of the domain where you want to create the OU.

Deleting an Organizational Unit (OU)

Deleting an OU is straightforward but exercise caution. Make sure it doesn't contain any objects you want to keep unless you're using the `-Recursive` parameter, which deletes the OU and all its contents.

To delete an OU named "Test":


Remove-ADOrganizationalUnit -Identity "OU=Test,DC=yourdomain,DC=com" -Confirm:$false


If the OU contains objects and you're sure you want to delete everything, add `-Recursive`.

Moving Items to a New OU

You can move various objects (like user accounts or computers) to a different OU. This organization can reflect changes in your company's structure, roles, or policies.

To move a computer named WKS01 and a user account to "Software Deploy":


Move-ADObject -Identity "CN=WKS01,OU=CurrentOU,DC=yourdomain,DC=com" -TargetPath "OU=Software Deploy,DC=yourdomain,DC=com"
Move-ADObject -Identity "CN=yourUserName,OU=CurrentOU,DC=yourdomain,DC=com" -TargetPath "OU=Software Deploy,DC=yourdomain,DC=com"


Ensure to replace the paths with the correct ones for your AD structure.

Searching the Event Log

PowerShell can query Windows Event Logs to help you troubleshoot or monitor system activities. Here's how to find specific events, such as login attempts


Get-EventLog -LogName Security | Where-Object {$_.EventID -eq 4624} | Select-Object -First 10


This command gets the first 10 security logs where the event ID is 4624, indicating a successful logon event.