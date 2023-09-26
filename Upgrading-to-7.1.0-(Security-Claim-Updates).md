* Change all "ClaimTypes" to "OltClaimTypes"
* Change UserPrincipalName (Upn) to NameId
* Change AuthenticationType to TokenType
* Change NameIdentifier to PerferredUsername
* For RequirePermissionAttribute, change the Name to NameId (aka UserId)
* Change 
```
"http://schemas.microsoft.com/accesscontrolservice/2010/07/claims/identityprovider", "Local Store"
to 
OltClaimTypes.IdentityProvider, "Local Store"
```
 