# User Scenarios

RapidFTR can be made operational in emergency situations in multiple ways

While RapidFTR can be used as a stand alone mobile application to start registrations in an emergency (without the need for a central server to sync data with); **_the most practical (and likely) way to start would involve having RapidFTR installed on a netbook server (along with an external WAP(wireless access point) attached -** _[NOTE1]_); **along with RapidFTR installed on multiple Android mobile phones._**


_[NOTE1] - The smoothest scenario would involve a rapidFTR server instance being set up and deployed as a webservice, with appropriate DNS entries set up to allow mobile devices to connect to it via wifi/data connections (e.g. http://emergency7.rapidftr.com) -> however in an emergency it is far more likely that there will not be sufficient time for this overhead and instead we will rely on a local deployment to a netbook which will be sent out to the camp. Also, we can't always count on a reliable internet/data connection, so the netbook will have to have an attached WAP so that it can create it's own wireless network that the android devices can use to connect to the server and sync._


Please also refer to the recommended operational guidelines for implementors to understand activities that can be done as part of deciding to use RapidFTR in emergency response. Some of these activities include
* Deciding the hardware, hosting, phones and software environment
* Trying to familiarize yourself with RapidFTR - and review child registration forms (you can configure them), decide on roles and permissions that users will have
* Find a suitable point in time when RapidFTR can be installed on the mobile device, along with languages that will be made available
* Users can be set up in RapidFTR as an initial activity in quick response situation (by users themselves on the mobile, if needed)

The below scenarios try to explain the different ways in which users can sign up in RapidFTR and start registering children (and send registered child information to server)

Please access details of [Security Approach between Server and mobile](https://github.com/rapidftr/RapidFTR---Android/wiki/Security-Approach)

## More likely scenarios
### 1. A _Verified User_ is created by Field Administrator and user _logs in online_
In majority of cases, a field administrator in a camp will create an user, hand over the mobile to the user and ask the user to sync with the server over wifi - to verify that the user can sync to server subsequently.

When the user syncs for the first time with the server, since the User is already set up, the user will be provided with authentication DB KEYS in mobile and marked as _Verified user_

![User Scenario 1](https://minglehosting.thoughtworks.com/rapidftr/projects/rapidftr/attachments/1885)

### 2. _User signs up as UnVerified User_, Field Administrator sets them up in Server before they sync
It may not be possible to make the netbook server become available over wifi or network as part of the initial emergency response every time we want to have a new user. In these cases, users will be able to sign themselves up as an _UnVerified user_.

If the field administrator and users are in touch, administrator can create the user on the server. When the _UnVerified User_ on mobile syncs with server, server validates that the user has been setup and marks the user _Verified_; moving their child registration data from _UnVerified_ database to _Verified_ database and providing them with encryption keys.

The user will be a _Verified User_ from this point in time.

![User Scenario 2](https://minglehosting.thoughtworks.com/rapidftr/projects/rapidftr/attachments/1886)

### 3. _User signs up as UnVerified User_, User has not been set up in server before first sync
The two primary objectives of RapidFTR are to ensure user is able to start registering children at the earliest and to be able to share registered child records. RapidFTR server is the primary medium through which registered child records are shared.

Hence, any _UnVerified User_ must be able to send their registered children records.

In most cases, even if the user started by signing up as an _UnVerified User_, they would have communicated this to the field administrator and the user would have been created on the server.

However, even if they have not been setup, when the _UnVerified User_ first syncs with the server, RapidFTR will create the _UnVerified User_ in the server and accept the child records.

The user and child records will be placed in _UnRegistered Users Queue_ for review. The _UnVerified User_ and child records will be marked _Verified_ on field administrator approval.

The _UnVerified User_ will be sent their authentication DB KEYS and moved to _Verified_ database in mobile the next time they sync with server. Any residual _UnVerified_ Child records on the mobile (registered after the earlier sync) will be moved to the _Verified_ database and sent to server in the next sync.

_Note:_
_All UnVerified Children records_ on the server will be shared with _Verified Users_ through the Search functionality (sync'd with all _Verified Users_)

Scenario implemented via stories [#1494](https://minglehosting.thoughtworks.com/rapidftr/projects/rapidftr/cards/1494) and [#1514](https://minglehosting.thoughtworks.com/rapidftr/projects/rapidftr/cards/1514)

![User Scenario 3](https://minglehosting.thoughtworks.com/rapidftr/projects/rapidftr/attachments/1887)

### 4. _User signs up as UnVerified User,has been set up in Server with a different password; logs in to mobile with server password (online)_

Unlike previous scenarios, it is more likely that when an _UnVerified User_ signs up in mobile and requests the field admin to create an account for them in server - to make them a _Verified User_; the field administrator could create the user with a different password and give the password (outside of RapidFTR) to them.

An _UnVerified User_ who has been provided with a _Verified User_ account can login to the server when online. In these cases, RapidFTR internally moves the registered child records on the mobile to the _Verified_ database and syncs with the server

![User Scenario 4](https://minglehosting.thoughtworks.com/rapidftr/projects/rapidftr/attachments/1888)

## _Plausible, less likely, more complex scenarios_

These scenarios deal with a slightly more hazy operational setup - where user names are likely to be duplicates. As understood during the build of RapidFTR v1 and v2 versions, User Names are less likely to be duplicates.

Operationally, there are organisations involved and they like to be able to identify an User Name to a single user. Hence, in all likelihood, duplicates could come because of exceptions rather than having to be dealt with as the norm.

With these inputs, design of RapidFTR allows an approach to quickly sync child registration information and at the same allows the flexibility to tighten processes to require manual review and acceptance during occurrence of duplicates.

These scenarios may be built as we get more feedback from initial pilots on the field.

### 5. _User signs up as UnVerified User, another Verified User with same user name logs in, before UnVerified User has sync'd even once_

Similar to (4), an _UnVerified User_ signs up on the mobile and registers children. Meanwhile, some other user, chooses the same User Name as the _UnVerified User_ and gets created as a _Verified User_ on the server.

And, gets the mobile that the _UnVerified User_ was using to register children. To add, the _UnVerified User_ never managed to connect to the server (for ex: network was not available until after the _Verified User_ got the phone)

Under these circumstances: _UnVerified User_ having the same user name as _Verified User_ and having child data not sync'd with server..when the _Verified User_ logs in, if we go with the approach in (4), the child records will be attributed to the _Verified User_ who has successfully logged in to server during the login process

To prevent, a solution is, RapidFTR will

+ Verify if there is an _UnVerified User_ with unsynced records
+ And if so, prompt the user to choose if they want to login as the _UnVerified User_ or _Verified User_; check appropriate password and allow them access.

![User Scenario 5](https://minglehosting.thoughtworks.com/rapidftr/projects/rapidftr/attachments/1889)

### 6. _User signs up as UnVerified User, syncs with Server, another user exists with same User Name on Server_

In this case, an _UnVerified User_ who has signed up and registers children find that when they sync, unlike (2) - where the field administrator has already created their _Verified User Name_ with same password; another user has already taken their _User Name_.

RapidFTR will be able to detect this conflict and during the sync, request the _UnVerified User_ to select a different User Name. It is proposed that the list of user names be sent to mobile if this condition occurs - so that uniqueness can be established as much as possible, without back and forth network traffic.

After the _UnVerified User_ selects another user name, RapidFTR will process according to (3). The _UnVerified User_ will be kept in _UnVerified Queue_ pending Field Administrator review.

(This scenario is likely to be developed only after we get additional field input on whether this is actually required)

![User Scenario 6](https://minglehosting.thoughtworks.com/rapidftr/projects/rapidftr/attachments/1890)

## _Plausible, even less likely, even more complex scenarios_


###7. _Users with same User Names exists across Servers. This is found out when servers are sync'd with each other_

In an emergency, RapidFTR may be independently set up across multiple physical locations. Each of these locations could be catering to the same emergency and have affected people and response team moving between them.

RapidFTR v2 will allow child registration data to be sync'd across two different servers in different physical locations.

+ If the servers in two physical location are connected directly over network or connect to a third server over network, data can be replicated.
+ Alternately, a travelling netbook can connect to netbook server in a camp using its wifi access point and replicate all registration data.

At this point in time, the operational assumption is that _Verified User Name_ across these camps will be unique. The data that will make this unique needs to be clearly established - for example, it could be re-confirmed that user name will suffice, or, a different combination, like, User Name/ Full Name and Organisation combination, may be required.

Also, operationally, it will be recommended that RapidFTR field administrators review user names at least once, prior to replicating data between servers. This could be aided by a physical report of users shared across camps, until the servers share data with each other.

RapidFTR proposes to eventually build functionality that will allow administrators to change User Names for existing users. This will let potential conflicts be resolved by changing the User Name for one of the duplicate(s). This change in User Name must also be reflected as part all registered children's history - to allow auditing of child record changes to be effective.

*Note: An alternate solution that was also thought of was to capture all registration data based on User Id - a system generated random number, that is guaranteed to be unique. However, moving to User Id based registration data capture will require changes across many well tested and working parts of the application built over more than two years. The value for introducing this design change is not very clear.

So, as a next step in the future - it may suffice to build a functionality that will let User Name be changed. This functionality is any way required, since, on the field, there have been reported cases of the same user inadvertently having two different identifiers and a need to remove one of the user names and merge with another.*
