# Service Aggregation Model
## Description
This model relies on other services (like github or bitbucket) for the actual hosting of source, coordinated via meeta-info entries.

### Pros
1. This offloads the problem of storage.
1. The meta-info format might be easily human-readable/-editable.
1. Allows for the leveraging of extant systems. 

### Cons
1. The relied-on services, in general, have no way to ensure the code contained is valid.
1. An outage of the relied-on service invalidates the meta-info, as it is no longer possible to retrive the indicated codee via the method indicated therein.
1. Because of the limitations of the services, additional machinery and/or protocols must be included to compensate for the level of generality. (eg strict version numbering schemees or relyance on other systems/services, such as Jenkens.)

# Database Model
## Description
This model represents a unified service dedicated to storing and serving Ada libraris/programs.

### Pros
1. No invalid code may be inserted into the system.
1. Dependency versioning can be done algorithmiclly, freeeing contributers to use whateve versionin scheeme they wish.
1. Retrieved code will be uniform in styling, which likely will be user-controlled.
1. Not as much work needed for meta-info, as the complete program/library is there.

### Cons
1. More work to implement.
1. Code must be complable (ie valid) to be inserted in the database.
1. Essentially requires its own Ada front-end.
1. Requires more up-front design. 