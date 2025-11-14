# -Role-Based-Access-Control-

# Introduction

This report serves as a proof of concept demonstrating the creation and management of Azure Active 
Directory (Azure AD) users and groups and the application of Role-Based Access Control (RBAC) to 
secure Azure resources. Implementing a robust access control mechanism is fundamental for managing 
permissions effectively within any cloud environment. This exercise specifically focuses on establishing 
three administrative groups Senior Admins, Junior Admins, and Service Desk each populated with a 
designated user account. The core objective is to illustrate how to assign appropriate least-privilege 
permissions by granting the Virtual Machine Contributor built-in role to the Service Desk group using 
various administrative tools: the Azure portal, Azure PowerShell, and the Azure CLI. All resources 
created will be provisioned in the East US region. The successful completion of these steps validates a 
scalable method for controlling who can access specific Azure resources and what actions they can perform.

# Objective

• Exercise 1: Create the Senior Admins group with the user account Joseph Price as its member (the 
Azure portal). 
• Exercise 2: Create the Junior Admins group with the user account Isabel Garcia as its member 
(PowerShell). 
• Exercise 3: Create the Service Desk group with the user Dylan Williams as its member (Azure CLI). 
• Exercise 4: Assign the Virtual Machine Contributor role to the Service Desk group. 

# Skills Learned
- Cloud Security & Concepts	
  -Role-Based Access Control (RBAC) implementation to secure cloud resources.
  -Adhering to the Principle of Least Privilege when granting permissions.
-Understanding of Identity and Access Management (IAM) fundamental to any cloud environment.
-Azure Services	
  -Management of Azure Active Directory (Azure AD) (now Microsoft Entra ID) users and groups.
  -Creation of various security groups: Senior Admins, Junior Admins, and Service Desk.

-Assignment of Azure built-in roles (specifically the Virtual Machine Contributor role) to security groups.
-Configuring access to specific Azure resources (e.g., a Resource Group) to control what actions users can perform.

-Administration & Automation Tools	
  -Azure portal (GUI) for creating user accounts and groups.
  -Azure PowerShell for scripting user and group creation (e.g., New-AzureADUser, New-AzureADGroup, Add-AzADGroupMember).
  -Azure Command-Line Interface (CLI) for administrative tasks (e.g., az ad user create, az ad group create, az ad group member add)
# Tools Used
- Azure PowerShell
  -The following commands were used for creating one of the administrative groups (e.g., the Junior Admins group) and its member (e.g., Isabel Garcia):
-Command,Purpose
  -New-AzureADUser,Creates a new user account in Azure Active Directory.
  -New-AzureADGroup,Creates a new security group in Azure Active Directory.
  -Add-AzADGroupMember,Adds a user or service principal to an Azure AD group.

- Azure Command-Line Interface (CLI)
  -These commands were used for creating another administrative group (e.g., the Service Desk group) and its member (e.g., Dylan Williams):
-Command,Purpose
  -az ad user create,Creates a new user in Azure AD.
  -az ad group create,Creates a new group in Azure AD.
  -az ad group member add,Adds a member (user) to an Azure AD group.

- Role Assignment (Azure Portal / CLI / PowerShell)
  - While the report indicates that role assignment was performed via the Azure portal, the underlying command-line concepts for assigning a role like Virtual Machine Contributor would be:
  - Tool,Command/Concept,Purpose;
  - Azure CLI,az role assignment create,"Assigns an Azure built-in or custom role (e.g., Virtual Machine Contributor) to a user, group, or service principal over a specific scope (e.g., a Resource Group)."
  - Azure PowerShell,New-AzRoleAssignment,Performs the same role assignment action as the CLI command.

-Resource Cleanup
  -The final step of the lab included a cleanup command:
  -Tool,Command,Purpose
Azure PowerShell,"Remove-AzResourceGroup -Name ""AZ500LAB01"" -Force -AsJob","Deletes the entire resource group (AZ500LAB01) and all resources contained within it, ensuring a clean environment after the proof-of-concept."
  
# Steps
Exercise 1: Create the Senior Admins group with the user account Joseph Price as its member. 
Estimated timing: 10 minutes 
In this exercise, you will complete the following tasks: 
• Task 1: Use the Azure portal to create a user account for Joseph Price. 
• Task 2: Use the Azure portal to create a Senior Admins group and add the user account of Joseph 
Price to the group. 
Task 1: Use the Azure portal to create a user account for Joseph Price 
In this task, you will create a user account for Joseph Price. 
1. Start a browser session and sign-in to the Azure portal https://portal.azure.com/.

<img width="1366" height="768" alt="Screenshot (664)" src="https://github.com/user-attachments/assets/478fb779-54ff-4467-9216-0f92bf40557e" />

2. In the Search resources, services, and docs text box at the top of the Azure portal page, 
type Microsoft Entra ID and press the Enter key.

<img width="1366" height="768" alt="Screenshot (665)" src="https://github.com/user-attachments/assets/6dc50b32-f999-41c6-862a-edd602515cc6" />

<img width="1366" height="768" alt="Screenshot (666)" src="https://github.com/user-attachments/assets/3703d5d8-e62b-4705-9b79-8f0aca64450d" />

3. On the Overview blade of the Microsoft Entra ID tenant, in the Manage section, 
select Users, and then select + New user.

<img width="1366" height="768" alt="Screenshot (667)" src="https://github.com/user-attachments/assets/52e2eb7b-4d0a-43e9-aa09-85b826b669b7" />

Steps 3-8 are for reference only, as this user has already been created for you. If you wish, you 
may review them but the New User button will be greyed out. This is expected in 
this Cloudslice lab and you may proceed to Task 2. 

4. On the New User blade, ensure that the Create user option is selected, and specify the 
following settings: 
Setting 
Value 
User name Joseph 
Name 
Joseph Price 
5. Click on the copy icon next to the User name to copy the full user. 
6.Ensure that the Auto-generate password is selected, select the Show password checkbox to 
identify the automatically generated password. You would need to provide this password, along 
with the user name to Joseph. 
7.Click Create. 
8. Refresh the Users | All users blade to verify the new user was created in your Microsoft Entra 
tenant.

Task2: Use the Azure portal to create a Senior Admins group and add the user account of Joseph Price to 
the group. 
In this task, you will create the Senior Admins group, add the user account of Joseph Price to the group, and 
configure it as the group owner. 
1. In the Azure portal, navigate back to the blade displaying your Microsoft Entra ID tenant.

<img width="1366" height="768" alt="Screenshot (668)" src="https://github.com/user-attachments/assets/2ea05d97-489c-404f-a0d2-019ed8ea589f" />

2. In the Manage section, click Groups, and then select + New group.

<img width="1366" height="768" alt="Screenshot (668)" src="https://github.com/user-attachments/assets/4324b916-c37a-4a7e-a387-9e353126e0ae" />

3. On the New Group blade, specify the following settings (leave others with their default 
values):

<img width="1366" height="768" alt="Screenshot (669)" src="https://github.com/user-attachments/assets/d4f63b98-a884-4e88-94f3-ce4ac8fbd6d4" />

4. Click the No owners selected link, on the Add owners blade, select Joseph Price, Joseph
56555262@LODSPRODMCA.onmicrosoft.com and click Select.

<img width="1366" height="768" alt="Screenshot (671)" src="https://github.com/user-attachments/assets/7b15ba19-3f2d-4650-8015-8aced51fe97a" />

5. Click the No members selected link, on the Add members blade, select Joseph 
Price, Joseph-56555262@LODSPRODMCA.onmicrosoft.com and click Select.

<img width="1366" height="768" alt="Screenshot (672)" src="https://github.com/user-attachments/assets/5970ecb6-4409-470a-95c7-b08b78ca0c5c" />

6. Back on the New Group blade, click Create. 
Result: You used the Azure Portal to create a user and a group, and assigned the user to the group.

<img width="1366" height="768" alt="Screenshot (674)" src="https://github.com/user-attachments/assets/deae5425-c927-48d0-909f-2d36feed2802" />

Exercise 2: Create a Junior Admins group containing the user account of Isabel Garcia as its member. 
Estimated timing: 10 minutes 
In this exercise, you will complete the following tasks: 
• Task 1: Use PowerShell to create a user account for Isabel Garcia. 
• Task 2: Use PowerShell to create the Junior Admins group and add the user account of Isabel Garcia 
to the group. 
Task 1: Use PowerShell to create a user account for Isabel Garcia. 
In this task, you will create a user account for Isabel Garcia by using PowerShell. 
1. Open the Cloud Shell by clicking the first icon in the top right of the Azure Portal. If 
prompted, select PowerShell and Create storage.

<img width="1366" height="768" alt="Screenshot (675)" src="https://github.com/user-attachments/assets/bebe98d8-ec2e-4e6f-9809-904a3a96b5ca" />

<img width="1366" height="768" alt="Screenshot (676)" src="https://github.com/user-attachments/assets/00b6dc1c-bf64-4f0d-b4b9-90413069f543" />

2. Ensure PowerShell is selected in the drop-down menu in the upper-left corner of the Cloud 
Shell pane. 
To paste copied text into the Cloud Shell, right-click within the pane window and select Paste. 
Alternatively, you can use the Shift+Insert key combination. 
3. In the PowerShell session within the Cloud Shell pane, run the following to create a password 
profile object: 
powershellTypeCopy 
$passwordProfile = New-Object -TypeName Microsoft.Open.AzureAD.Model.PasswordProfile

<img width="1366" height="768" alt="Screenshot (678)" src="https://github.com/user-attachments/assets/0ebbd199-0e7b-4c85-8e38-9ea727c0f3fc" />

4. In the PowerShell session within the Cloud Shell pane, run the following to set the value of 
the password within the profile object: 
powershellTypeCopy 
$passwordProfile.Password = "Pa55w.rd1234"

<img width="1366" height="768" alt="Screenshot (679)" src="https://github.com/user-attachments/assets/3e7ca07f-0eea-44bb-8968-d21b81fa4309" />

5. In the PowerShell session within the Cloud Shell pane, run the following to connect to 
Microsoft Entra ID: 
powershellTypeCopy

<img width="1366" height="768" alt="Screenshot (680)" src="https://github.com/user-attachments/assets/890d9526-8a64-42c8-96f7-934634ad3474" />

6. In the PowerShell session within the Cloud Shell pane, run the following to identify the name 
of your Microsoft Entra tenant: 
powershellTypeCopy 
$domainName = ((Get-AzureAdTenantDetail).VerifiedDomains)[0].Name

<img width="1366" height="768" alt="Screenshot (681)" src="https://github.com/user-attachments/assets/0cb64c5b-5edc-4b30-9c56-641ec4319f6c" />

7. In the PowerShell session within the Cloud Shell pane, run the following to create a user 
account for Isabel Garcia: 
Step 7 is for reference only, and can be skipped as this user has already been created for you. If 
you wish, you may run the command but you will receive the error New-AzureADUser: Error 
occurred while executing NewUser. This is expected in this Cloudslice lab and you may proceed 
to the next Step. 
powershellTypeCopy 
New-AzureADUser -DisplayName 'Isabel Garcia' -PasswordProfile $passwordProfile 
UserPrincipalName "Isabel@$domainName" -AccountEnabled $true -MailNickName 'Isabel'

<img width="1366" height="768" alt="Screenshot (682)" src="https://github.com/user-attachments/assets/a44a82f4-7ace-4cbb-9ed5-61c5b8036547" />

8. In the PowerShell session within the Cloud Shell pane, run the following to list Microsoft 
Entra ID users (the accounts of Joseph and Isabel should appear on the listed): 
powershellTypeCopy 
Get-AzureADUser -All

<img width="1366" height="768" alt="Screenshot (683)" src="https://github.com/user-attachments/assets/d9643efb-69fd-4954-9dbf-b2cf0cce3c4a" />

Task2: Use PowerShell to create the Junior Admins group and add the user account of Isabel Garcia to the 
group. 
In this task, you will create the Junior Admins group and add the user account of Isabel Garcia to the group 
by using PowerShell. 
1. In the same PowerShell session within the Cloud Shell pane, run the following to create a 
new security group named Junior Admins: 
powershellTypeCopy 
New-AzureADGroup -DisplayName 'Junior Admins56555262' -MailEnabled $false 
SecurityEnabled $true -MailNickName JuniorAdmins

<img width="1366" height="768" alt="Screenshot (684)" src="https://github.com/user-attachments/assets/1d67707f-4cd7-4c9b-aa84-dc124bb72455" />

2. In the PowerShell session within the Cloud Shell pane, run the following to list the groups in 
your Microsoft Entra tenant (the list should include the Senior Admins56555262 and Junior 
Admins56555262 groups): 
powershellTypeCopy 
Get-AzureADGroup

<img width="1366" height="768" alt="Screenshot (685)" src="https://github.com/user-attachments/assets/05d338b3-a788-415a-9398-ddd1b24e3300" />

3. In the PowerShell session within the Cloud Shell pane, run the following to obtain a reference 
to the user account of Isabel Garcia: 
powershellTypeCopy 
$user = Get-AzureADUser -Filter "UserPrincipalName eq 'Isabel
56555262@LODSPRODMCA.onmicrosoft.com'"

<img width="1366" height="768" alt="Screenshot (686)" src="https://github.com/user-attachments/assets/eb9163b9-12cd-4bcf-8a5d-e714f17ce6bb" />

4. In the PowerShell session within the Cloud Shell pane, run the following to add the user 
account of Isabel to the Junior Admins56555262 group: 
powershellTypeCopy 
Add-AzADGroupMember -MemberUserPrincipalName $user.userPrincipalName 
TargetGroupDisplayName "Junior Admins56555262"

<img width="1366" height="768" alt="Screenshot (687)" src="https://github.com/user-attachments/assets/6dd9b6c4-7778-4bae-b3f3-6cf1c92101ed" />

5. In the PowerShell session within the Cloud Shell pane, run the following to verify that the 
Junior Admins56555262 group contains the user account of Isabel: 
powershellTypeCopy 
Get-AzADGroupMember -GroupDisplayName "Junior Admins56555262" 
Result: You used PowerShell to create a user and a group account, and added the user account to the group 
account.

<img width="1366" height="768" alt="Screenshot (688)" src="https://github.com/user-attachments/assets/9a67faa2-fd26-4fbb-ac2a-5bcc8e82613a" />

<img width="1366" height="768" alt="Screenshot (689)" src="https://github.com/user-attachments/assets/a15999e1-a65f-4f97-a936-943211100aa1" />


Exercise 3: Create a Service Desk group containing the user account of Dylan Williams as its member. 
Estimated timing: 10 minutes 
In this exercise, you will complete the following tasks: 
• Task 1: Use Azure CLI to create a user account for Dylan Williams. 
• Task 2: Use Azure CLI to create the Service Desk group and add the user account of Dylan to the 
group. 
Task 1: Use Azure CLI to create a user account for Dylan Williams. 
In this task, you will create a user account for Dylan Williams. 
1. In the drop-down menu in the upper-left corner of the Cloud Shell pane, select Bash, and, 
when prompted, click Confirm.

<img width="1366" height="768" alt="Screenshot (690)" src="https://github.com/user-attachments/assets/7d7008f7-ee26-4246-b701-17c5a95805f7" />

2. In the Bash session within the Cloud Shell pane, run the following to identify the name of 
your Microsoft Entra tenant: 
cliTypeCopy 
DOMAINNAME=$(az ad signed-in-user show --query 'userPrincipalName' | cut -d '@' -f 2 | sed 
's/\"//') 

<img width="1366" height="768" alt="Screenshot (691)" src="https://github.com/user-attachments/assets/a759474d-ca85-409f-8fe5-9fecc9e701fa" />

3. In the Bash session within the Cloud Shell pane, run the following to create a user, Dylan 
Williams. Use yourdomain. 
Step 3 is for reference only, as this user has already been created for you. If you wish, you may 
run the command but you will receive the error Insufficient privileges to complete the 
operation. This is expected in this Cloudslice lab and you may proceed to the next Step. 
cliTypeCopy 
az ad user create --display-name "Dylan Williams" --password "Pa55w.rd1234" --user-principal
name Dylan@$DOMAINNAME

<img width="1366" height="768" alt="Screenshot (692)" src="https://github.com/user-attachments/assets/9b9f74ab-1a2a-46e4-939a-7d9289031c40" />

4. In the Bash session within the Cloud Shell pane, run the following to list Microsoft Entra ID 
user accounts (the list should include user accounts of Joseph, Isabel, and Dylan) 
cliTypeCopy 
az ad user list --output table | grep 56555262

<img width="1366" height="768" alt="Screenshot (693)" src="https://github.com/user-attachments/assets/6f492cea-bcc4-4ef8-a815-87504826f0e7" />

Task 2: Use Azure CLI to create the Service Desk group and add the user account of Dylan to the group. 
In this task, you will create the Service Desk group and assign Dylan to the group. 
1. In the same Bash session within the Cloud Shell pane, run the following to create a new 
security group named Service Desk. 
cliTypeCopy 
az ad group create --display-name "Service Desk56555262" --mail-nickname "ServiceDesk"

<img width="1366" height="768" alt="Screenshot (694)" src="https://github.com/user-attachments/assets/9ea76c80-e8d9-4aea-9dde-816938cbee98" />

2. In the Bash session within the Cloud Shell pane, run the following to list the Microsoft Entra 
ID groups (the list should include Service Desk56555262, Senior Admins56555262, and Junior 
Admins56555262 groups): 
cliTypeCopy 
az ad group list -o table

<img width="1366" height="768" alt="Screenshot (695)" src="https://github.com/user-attachments/assets/07e48e96-e73b-49c2-bbd1-97b65e685912" />

3. In the Bash session within the Cloud Shell pane, run the following to obtain a reference to the 
user account of Dylan Williams: 
cliTypeCopy 
USER=$(az ad user list --filter "UserPrincipalName eq 'Dylan
56555262@LODSPRODMCA.onmicrosoft.com'")

<img width="1366" height="768" alt="Screenshot (696)" src="https://github.com/user-attachments/assets/06b476bb-2f35-44b6-9baa-c5e5faf7577a" />

4. In the Bash session within the Cloud Shell pane, run the following to obtain the objectId 
property of the user account of Dylan Williams: 
cliTypeCopy 
OBJECTID=$(echo $USER | jq '.[].id' | tr -d '"')

<img width="1366" height="768" alt="Screenshot (697)" src="https://github.com/user-attachments/assets/e09b4264-fe49-4802-b5a5-f3bf58808030" />

5. In the Bash session within the Cloud Shell pane, run the following to add the user account of 
Dylan to the Service Desk56555262 group: 
cliTypeCopy 
az ad group member add --group "Service Desk56555262" --member-id $OBJECTID

<img width="1366" height="768" alt="Screenshot (698)" src="https://github.com/user-attachments/assets/298bbc2f-9a92-494e-9ebf-6068095e8a62" />

6. In the Bash session within the Cloud Shell pane, run the following to list members of the 
Service Desk56555262 group and verify that it includes the user account of Dylan: 
cliTypeCopy 
az ad group member list --group "Service Desk56555262"

<img width="1366" height="768" alt="Screenshot (699)" src="https://github.com/user-attachments/assets/83e5cee7-ded1-4331-85ee-0b0e12e07e13" />

7. Close the Cloud Shell pane. 
Result: Using Azure CLI you created a user and a group accounts, and added the user account to the group.

<img width="1366" height="768" alt="Screenshot (700)" src="https://github.com/user-attachments/assets/2dcb35ee-c91f-4fd0-9262-728edcc55739" />

Exercise 4: Assign the Virtual Machine Contributor role to the Service Desk group. 
Estimated timing: 10 minutes 
In this exercise, you will complete the following tasks: 
• Task 1: Create a resource group. 
• Task 2: Assign the Service Desk Virtual Machine Contributor permissions to the resource group. 
Task 1: Create a resource group 
1. In the Azure portal, in the Search resources, services, and docs text box at the top of the 
Azure portal page, type Resource groups and press the Enter key.

<img width="1366" height="768" alt="Screenshot (701)" src="https://github.com/user-attachments/assets/8d2939af-703a-4450-a046-a10f5b48293c" />

2. On the Resource groups blade, click + Create and specify the following settings: 

<img width="1366" height="768" alt="Screenshot (702)" src="https://github.com/user-attachments/assets/e7f2970c-2431-45d2-b3d0-f482dddfe9c0" />

3. Click Review + create and then Create. 
Wait for the resource group to deploy. Use the Notification icon (top right) to track progress of 
the deployment status. 

<img width="1366" height="768" alt="Screenshot (703)" src="https://github.com/user-attachments/assets/09cd9a03-8cc1-4ad3-9a36-341fd5262739" />

<img width="1366" height="768" alt="Screenshot (704)" src="https://github.com/user-attachments/assets/2dbed4d9-dd1e-40cb-960b-a5a38e48abda" />

4. Back on the Resource groups blade, refresh the page and verify your new resource group 
appears in the list of resource groups.

<img width="1366" height="768" alt="Screenshot (705)" src="https://github.com/user-attachments/assets/e67ec2f4-ce31-4f05-97d0-9af52a6fc5f1" />

Task 2: Assign the Service Desk Virtual Machine Contributor permissions. 
1. On the Resource groups blade, click the AZ500LAB01 resource group entry.

<img width="1366" height="768" alt="Screenshot (707)" src="https://github.com/user-attachments/assets/ecb266c8-49eb-455d-a34c-afb25abe1fbc" />

2. On the AZ500Lab01 blade, click Access control (IAM) in the middle pane.

<img width="1366" height="768" alt="Screenshot (708)" src="https://github.com/user-attachments/assets/02432221-4888-4e21-844a-9d11fe94e1a6" />

3. On the AZ500Lab01 | Access control (IAM) blade, click + Add and then, in the drop-down 
menu, click Add role assignment.

<img width="1366" height="768" alt="Screenshot (709)" src="https://github.com/user-attachments/assets/80e09267-290b-4dea-975d-561533bbe3cf" />

4. On the Add role assignment blade, specify the following settings and click Next after each 
step:

<img width="1366" height="768" alt="Screenshot (710)" src="https://github.com/user-attachments/assets/0cf75543-d053-49cf-8187-4825dae34495" />

<img width="1366" height="768" alt="Screenshot (711)" src="https://github.com/user-attachments/assets/911cb8e3-588f-411b-87cb-b934b65239f5" />

5. Click Review + assign twice to create the role assignment.

<img width="1366" height="768" alt="Screenshot (712)" src="https://github.com/user-attachments/assets/9126eaf0-dbe4-4f5d-808a-e250c7ff74cd" />

<img width="1366" height="768" alt="Screenshot (713)" src="https://github.com/user-attachments/assets/663a57fd-2e11-4c96-9ccf-120816ac2a89" />

6. From the Access control (IAM) blade, select Check access.

<img width="1366" height="768" alt="Screenshot (714)" src="https://github.com/user-attachments/assets/fa9e75ff-c3d5-40c4-831f-299caecff85c" />

7. 
name 
On the AZ500Lab01 | Access control (IAM) blade, on the Check access tab, in the Search 
by or email address text 56555262@LODSPRODMCA.onmicrosoft.com.

<img width="1366" height="768" alt="Screenshot (715)" src="https://github.com/user-attachments/assets/7667bfa1-9a31-4786-bd34-1f3c7d715331" />

8. In the list of search results, select the user account of Dylan Williams and, on the Dylan 
Williams assignments - AZ500Lab01 blade, view the newly created assignment.

<img width="1366" height="768" alt="Screenshot (716)" src="https://github.com/user-attachments/assets/0210ae29-d6c0-44f9-966a-d72533b9d800" />

9. Close the Dylan Williams assignments - AZ500Lab01 blade. 
10. Repeat the same last two steps to check access for Joseph
56555262@LODSPRODMCA.onmicrosoft.com. 
Result: You have assigned and checked RBAC permissions.

<img width="1366" height="768" alt="Screenshot (717)" src="https://github.com/user-attachments/assets/8bdc4acb-581e-4fc7-97e4-18b8043da0aa" />

<img width="1366" height="768" alt="Screenshot (718)" src="https://github.com/user-attachments/assets/72c83bb9-9c86-452a-9964-b98fc09af0e6" />

Clean up resources 
Remember to remove any newly created Azure resources that you no longer use. Removing unused 
resources ensures you will not incur unexpected costs. 
1. In the Azure portal, open the Cloud Shell by clicking the first icon in the top right of the Azure 
Portal.
2. In the drop-down menu in the upper-left corner of the Cloud Shell pane, select PowerShell, 
and, when prompted, click Confirm.
3. In the PowerShell session within the Cloud Shell pane, run the following to remove the 
resource group you created in this lab: 
TypeCopy 
Remove-AzResourceGroup -Name "AZ500LAB01" -Force -AsJob

<img width="1366" height="768" alt="Screenshot (721)" src="https://github.com/user-attachments/assets/b8c22a25-1e80-4648-b6cc-68a3092cdf2d" />

4. Close the Cloud Shell pane.

# Conclusion
This proof of concept successfully demonstrated the foundational steps for implementing Role-Based 
Access Control (RBAC) using Azure Active Directory (Azure AD) users and groups across the various 
administrative interfaces. We successfully provisioned the three required groups Senior Admins, Junior 
Admins, and Service Desk each containing their specified user member (Joseph Price, Isabel Garcia, and 
Dylan Williams, respectively). Crucially, the exercise validated the creation methods using the Azure portal 
(GUI), Azure PowerShell, and the Azure CLI, illustrating the flexibility of Azure administration. Finally, 
the Virtual Machine Contributor role was assigned to the Service Desk group, ensuring that this team has 
the necessary permissions to manage virtual machines without inheriting unnecessary privileges, thereby 
adhering to the principle of least privilege. This outcome confirms a solid, multi-faceted approach to 
governing resource access in the Azure environment, which is essential for maintaining security and 
operational efficiency.



























































