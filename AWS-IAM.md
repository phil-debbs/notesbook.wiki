I assigned both Admin permission and iamreadonly permission to a particular user in my AWS account for testing purposes.
So AWS combined the permissions and the user was still able to perform admin task. Which was not what I expected. 
I was thinking the readonly permission will override the admin permission since it's the least previlage.

My understanding now, is that IAM will combine the permissions in both, allow any allowed operations and deny any denied operations.
So long as the readonly permission does not DENY any operation, the user can perform ALLOWed operations. 

