## **1: Scenario**  
In this project, I have created a simulated environment for a company featuring multiple employees and departments. This company uses Entra ID for its cloud directory services including user authentication services access permissions. This project uses Entra ID to create users, groups, assign roles according to department and job responsibilities using least privilege, set up MFA, and conditional access. I also document the lifecycle of a user from onboarding to offboarding.

## **2: Business Problem and Risks**  
When identity management and access assignments are done manually, several security risks can result. The first is that we need to create a framework for the lifecycle management of users. One risk is the possibility of outdated or excessive user access privileges. Since the granting and revoking of privileges is done by an administrator, it is possible that old privileges might be retained after a role change. This could increase the impact of an account compromise by giving an attacker excessive permissions that were not required for the employee's role. By limiting user privileges and access to resources, we can reduce the possible damage that can be done. Another risk is the security of individual accounts, specifically those with higher privileges. Since admins are responsible for setting and enforcing authentication policies, it is important to choose strong policies that protect user accounts without impacting productivity. Since authentication acts as the first line of defense in IAM, it is critical that this risk is addressed with proper policies that are enforced on highly privileged users. The goal of this project is to use Entra ID to solve the problems of user management and authorization as well as secure authentication practices.

## **3: Documentation**

### **3.1. Group Creation**  
In our simulated company, we have already created 2 security groups categorized by departments. Creating groups is the first step toward managing user identities, and can be used to assign roles and permissions to a group. Role-assignable groups allow for roles to be inherited to any users assigned within that group, making permission management and auditing simpler. For this project, we will be using group level permissions for easier access control.

![Existing Security Groups](Images/groups.png)  

While creating our new groups, we will name it after the department title to make user management easier. This is also where we can assign baseline permissions to any users in that department, allowing users within that security group to inherit those permissions. 

![Creating new security group](Images/group_creation.png)

### **3.2. User Creation**  
The first part of the user management lifecycle is creating new users. In this project we will create new users using our given domain but it is also possible to invite external users for b2b collaboration. 

![Create new user](Images/create_user.png)

This is also where we can give properties to an identity for easier management.  

![Adjust user properties](Images/user_properties.png)

We also have the ability to assign a user to a group while creating the user, so we will select the group we created earlier. We also have the ability to assign a role to the user upon creation, however we can also update or assign new roles later.

![Assign user roles](Images/user_roles.png)

### **3.3. Role Assignment**

Since our user in this scenario is a billing administrator, we should only give roles with permissions that are strictly needed for their job. For us this would include roles regarding billing as seen in the screenshot below. The purpose of Role-Based Access Control is to assign permissions based on the user's title and responsibilities. By following the principle of least privilege, users would receive the bare minimum permissions needed to complete their work. This is meant to limit the scope of damage that can be caused in the event of an account breach. This is the first major step in enforcing authorization and is one of the key components of IAM.

![Role assignment](Images/role_assignment.png)

### **3.4. Enforcing MFA**  
One of the steps we can take to mitigate the risk of authentication security is enabling MFA for users. By adding an extra layer of security, we can reduce the likelihood of an account compromise through a standard password. One of the better options is the Microsoft authenticator app. To do this for specific users, we can use the per-user MFA option. To set this up we can check any accounts that we want to enable MFA for and configure any settings before enabling MFA.

![Create a new MFA policy](Images/MFA_policy.png)
  
Now when we attempt to sign in with this user's account, we will get a prompt to download and use the Microsoft authenticator app, which is the standard default and recommended method. Although this method of enforcing MFA is helpful in providing an extra layer of security, conditional access is more efficient.

![Test the new policy](Images/MFA_test.png)


### **3.5. Conditional Access**  
Conditional access offers greater control compared to per-user MFA since it allows assignment to users or groups, as well as granular control over what conditions require MFA for specific resources. We can start by creating a conditional access policy limited to the Finance group we created earlier. This way, only users within this security group will be included in this policy.

![Set conditional access policy members](Images/conditional_access_groups.png)
  
Next we can decide which resources and applications will require MFA, as opposed to per-user MFA being enforced across the board. In this example, we will require MFA for Office.

![Set resources](Images/conditional_access_resources.png)
  
We can also decide which conditions will require MFA, specifically locations and networks. If a company wanted to create a policy requiring remote workers to use MFA while employees on premises did not, we can choose to include all network locations before excluding, or whitelisting the on premises location. In this policy we will require Conditional Access regardless of the network location.

![Set networks and locations](Images/conditional_access_locations.png)
  
We can also choose to whitelist specific devices from this policy through filters, although we will not configure this section in order to enforce this policy across all devices.

![Set conditions](Images/conditional_access_conditions.png)
  
Here is where we can choose which action will grant access. In this case we will set up an MFA policy as shown below.

![Conditional access grant requirements](Images/conditional_access_grant.png)
  
One additional feature that we can configure is the frequency of the MFA requirement. We can set the policy to require re-authentication every 24 hours, enhancing security without creating too much of an inconvenience for workers.

![Set authentication session length](Images/conditional_access_sessions.png)
  
Below is an image of the finalized policy. The major difference between per-user MFA and conditional access is the granularity, specifically the scope of resources affected, easier group enforcement, location restrictions, and frequency.

![Finalized policy](Images/conditional_access_overview.png)


### **3.6. Role Change + Access Audit**  
When a user changes roles it is important to not only provide them with the privileges needed for their new job, but to also remove any old privileges that are no longer needed. This is an important step of the user management lifecycle that helps reduce the risk of excessive privileges as outlined earlier. In this example, when the employee moves from the finance department to IT, we need to first remove any old privileges related to application development. Since we used group assigned roles, moving our user to a different security group will remove the roles they inherited from their old group while inheriting roles belonging ti the new group. One problem however, is that some users will need privileges above the baseline meaning they must be assigned at the user level. Roles assigned at the user level can easily be forgotten and maintained during role changes, which is why access audits become important for detecting any outstanding privileges.

Here we can see our user's group assignment for the old role, which will need to be changed.

![Old group assignment](Images/old_group.png)  

Next we can add our new group, and have our user inherit the roles assigned with that group.

![Group update](Images/group_update.png)

Finally we can remove the user from the old group, as well as any roles assigned with it.

![Group removal](Images/group_removal.png)

Now when we look at the user's assigned roles, we have updated any privileges needed for the new role while removing any old one, using least privilege to increase security in our directory environment. As said earlier, it is important to check for any privileges assigned at the user level, since they will need to be manually removed.

![Updated roles](Images/updated_roles.png)

### **3.7. Offboarding**  
The last step of user management is offboarding. Once a user leaves, it is important to disable the user account to prevent logins while also removing all privileges given to the account either at the group or user level. It is also important to avoid deleting the account since the logs and compliance data related to it might be needed later. By disabling the account, we can prevent further sign ins from former employees or attackers utilizing idle accounts. Administrators should also revoke active sessions to prevent continued account usage through existing authenticated sessions.

![Offboarding](Images/offboarding.png)

## **4: Recommendations**   
One of the major recommendations is the use of conditional access. While MFA is helpful as an added layer of security during authentication, it could also become an impediment. Although MFA offers greater security, requiring it in every scenario can impede user productivity. This is why conditional access is helpful since it allows for flexible policies of when MFA should be required, such as when signing in from a new device or when outside the standard geo-zone. 

Another recommendation is for frequent access and permission audits. It is a regular occurrence for employees to be promoted or switch roles, gaining new permissions while no longer needing old ones. For this reason it is normal for old and outdated permissions to be left on accounts, creating new vulnerabilities. It is important that audits be performed on a regular basis, such as when users leave or switch roles. This helps to identify excessive permissions before they become a risk. 

## **5: Differences in a production environment**   
Although this project helps discuss and remediate some business problems, it does not represent a full IAM solution. Most companies have additional resources and applications that they must manage user access for. Although this project discusses a solution for user management, it does not cover application access or permissions.

Another challenge in a production environment is the introduction of new policies. When introducing new policies such as conditional access, there is always a chance that something can go wrong. Although this project gives experience on how to set up and enforce authentication policies, it does not match the nuance of a real environment. Other factors need to be considered such as when a policy is implemented as well as on what scale. For example, it is helpful to test a conditional access policy on an experiment groups to ensure it does not cause any unexpected issues.

## **6: Conclusion**  
This project provided hands-on experience with IAM within Entra ID. Through a simulated environment, I was able to explore, user lifecycle management, Role Based Access Control, Least Privilege, and Conditional Access in order to protect cloud resources. This project also highlights the importance of access and permissions audits, and discusses some of the challenges that might be faced in a production environment.


