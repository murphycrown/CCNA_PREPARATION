ACL functions as a packet filter, instructing the router to permit or discard specific traffic. ACL can filter based on source/destination IP , source/destination Layer 4 ports, etc.
- Configuring an ACL in global config mode will not make the ACL take effect.The ACL must be applied to an interface.
- ACLs are applied either inbound or outbound.
- ACLs are made up of one or more ACEs (Access Control Entries) .
- There is an **Implicit Deny** at the end of the every ACL. If the ACL doesn't match with any other entries the router simply drops it.

ACL types:
1. Standard ACLs: 
	- Match based on the **Source IP address only**.
	- It has two types:
		1. Standard Numbered ACLs.
		2. Standard Named ACLS.
2. Extended ACLs:
	- Match based on **Source/Destination IP and Source/Destination Port, etc.**
	- It has two types:
		1. Extended Numbered ACLs.
		2. Extended Named ACLs.

## Standard ACLs

- Standard ACLs much traffic based only on the **Source IP Address only**.
- Numbered ACLs are defined with a number ( ie. ACL 1, ACL 2, etc ) .
- Different Types of ACLs have a different range of numbers that can be used
	- Standard ACLs can use 1-99 and 1300-1999
- Standard ACLs should be applied to the destination as close as possible.



## ACL Configuration
### Standard Numbered ACLs
- `access-list` *number* ` {deny| permit}`  *ip  wildcard-mask*     to configure single ACE in ACL.
- `access-list` *number* `deny` `host` *ip*   to deny a single host.
- `access-list` *number*  `permit any` to permit any host.
- `access-list` *number* `remark [## Something ##]` to add a description.
- `show access-list` to display every ACL in the router.
- `ip access-group` *number* `{in | out}` to apply the ACL to the interface.
### Standard Named ACLs
- Standard named ACLs configured by entering the **Standard Named ACL config mode**
- `ip access-list standard` *acl-name*  to enter the **Standard Named ACL config mode**
- `[entry-number] {deny | permit }` *ip* *wildcard-mask* to specify ACEs. It is optional to specify entry-number.
- `remark [## description ##]` to add description
- `interface {interface-name}` to specify an interface
- `ip access-group` *acl-name* `in` to apply the ACLs to the interface.