A Rapidftr user can be given limited/unlimited access to the system functionality based upon the permission given to the roles which he/she is assigned to. 

## List of Roles and their corresponding Permissions 

## How to create a Role in the Web Application:

1. Login into the application ( you should have permission to create a Role)
2. Navigate to Users -> Roles -> Create Role button -> 
3. Choose a name for the Role and permission for that role 
4. Save the Changes

## Permissions
### Children
The user who has these permission set to his role can do register a child record ,edit a record, export them to pdf/csv/CPIMS/Photowall.
**_Note:_** A person who is given Edit child permission should also be assigned View & Search Permission

### Forms
The user with this permission can create/delete/hide/show/reorder forms & fields that needs to be part of the registration page. This user owns up the responsibility of providing the translations to the respective forms/fields in the respective languages.

### Users
The user with this permission can create/edit/disable/delete users who is assigned to some specific roles. This user is also responsible to approve/block the unverified users.

### Devices
The user with this permission can Blacklist Mobile Devices & Manage the Server to Server sync replications ( configure a server to Sync the data from the other server)

### Reports
The user with this permission can view & download the reports that is been generated every Monday. These reports contains the list of child records based on FTR status/Gender/Protection Status

### Roles
The user with this permission can create/edit/view roles that needs to be part of the Rapidftr application

### System
The user with this permission can add Admin contact information/View System logs/Highlight fields/Manage server Synchronization Users.

## Roles Created as part of Data Feed
Few roles with specific permissions are created in the seed data as specified in the image here [https://minglehosting.thoughtworks.com/rapidftr/attachments/e381d413920d3bee93f1ae3504b3e853/1961/Roles_Permission.jpg](Roles & Permission)

## Roles Framework implementation

Click [here](https://github.com/rapidftr/RapidFTR/wiki/Security#authorization-and-roles-framework) for Roles framework in RapidFTR covered under 'Security'
 


