#Security Ontology
The security ontology models all the security concepts needed in universAAL for Authentication, Authorisation, Session Management, and many more.

![Security ontology](https://raw.githubusercontent.com/wiki/universAAL/ontology/ont.security.png)

##SecuritySubprofile
	The main container for all security tokens for an individual; part of the subprofiles for a user.
	

##Credentials
	Representation of the credentials used to _Authenticate_ a user. Its hierarchy includes the definition of the different factor types for multi factor authentication, as well as some standard authentication methods such as **UserPassword**
	
##Role
	Used for _Authorising_ the user to access certain [Assets](#Asset). The authorisation is role base authorisation, Roles can be defined in a hierarchical manner. Each role will have different [AccessRights](#AccessRight)s.

##AccessRight
	Defines the [type of access](#AccessType) to a particular [Asset](#Asset) described as a [TypeExpression](https://github.com/universAAL/middleware/wiki/Data-Representation#Type_expression); this provides the posibility of setting a set of individuals (through an enumeration), or through restrictions, describe the set of rules which individuals must comply in order to apply the access right. 

##AccessType
	Defines if the access right is read only, add (creating new instances), change (modify instances), or remove (delete instance).

##Asset 
	is the concept of something that is protected by the authorisation mechanism.
	
##DelegationForm
	This form enables authoriser (a user) to securely delegate some of its own Roles, or some special Role to a delegate (another user) so that the delegate can access information protected by the authorisation mechanism.

