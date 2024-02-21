## A note from support in February 2024:

***

With its current workflow, if Payload A is deployed with Payload ID 123, but is then replaced in the same profile with Payload B that has a Payload ID of 890, both payloads would be installed on the device -- instead of Payload A being removed. 

At this time, the only valid workflows to address this are:

[Pre-cache]
Identify that the payload ID is changing and as such, either:
(Option A) Un-assign / Disable / Delete the profile such that a removal command is first generated, before then replacing the mobileconfig and then resaving the profile 
(Option B) Create a new Certificate/Custom profile for the new payload with the different payload ID

[Post-Cache]
Utilize the 'Remove profiles not installed by Mosyle' to clean devices


Both of these workflows are not intuitive and require knowing Mosyle's limitation regarding the tracking of the payload ID for .mobileconfigs. We understand that this is suboptimal. 

***
