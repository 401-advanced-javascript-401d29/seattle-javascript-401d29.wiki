# Role Based Access Controls
Resource - [Role Based Access Control Video (RBAC)](https://www.youtube.com/watch?v=C4NP8Eon3cA)
Resource - [5 Steps of RBAC](https://www.csoonline.com/article/3060780/5-steps-to-simple-role-based-access-control.html)

## What is RBAC?
RBAC is nothing more than the idea of assigning system access to users based on their role within an organization. The system needs of a given workforce are analyzed, with users grouped into roles based on common job responsibilities and system access needs. Access is then assigned to each person based strictly on their role assignment. With tight adherence to access requirements established for each role, access management becomes much easier.

## RBAC vs. ABAC vs. ACL
There are some alternatives for/variations of RBAC, including:

### Access control lists (ACL) — An ACL is a means of defining access rights by a given user or user group, to a specific object, such as a document.  As a simple example, an ACL could be used to allow users from one department to make changes to a document, while only allowing users from other departments to read the document.

### Attribute-based access control (ABAC) — ABAC, sometimes known as policy-based access control, can use a variety of attributes, including user department, time of day, location of access, type of access required, etc. to determine whether a user’s access request should be granted.

Both of these options provide additional granularity of controls beyond the basic concept of RBAC, but can also greatly expand the effort required to create and maintain the necessary permissions.  RBAC arguably offers a more simplified and manageable approach, given that the privileges of a user in a given position are granted with a simple effort, to all others in the same role.  These methods can, however, be used in tandem to increase control.

Resource - [RBAC at Rackspace](https://support.rackspace.com/how-to/overview-role-based-access-control-rbac/)

## What is a role?
The term role describes the level of access that is associated with a user’s account. RBAC limits risk by ensuring that users do not have access to features that extend beyond their areas of expertise or responsibility.

A role can grant access to all of the resources relating to a single product or to multiple products. RBAC does not restrict access to specific files, directories, or servers.
Resource - [Role Based Access Control Wiki](https://en.wikipedia.org/wiki/Role-based_access_control)
