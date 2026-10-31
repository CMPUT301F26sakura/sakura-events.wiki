### Lottery
Responsibilities | Collaborators
-- | --
. | Campsite owners
. | Campsites
Be able to select a defined number of entrants to win the lottery at once. | Entrants
Have a time window over which it opperates. | Admins
Contain an arbitrary number of campsites. | Notices
Be joinable by entrants. | Reservations
Be leavable by entrants. | 
Send notifications to winners and losers | 
Allow the campsite owner to send notifications to members of the waitlist. | 
Be updateable | 


### Campsite
Responsibilities | Collaborators
-- | --
Possess a waitlist of entrants. | 
Be able to have a cap to the number of entrants on the waitlist. | 
Get a name | Campsite owners
Get a location | Entrants
Get a maximum occupancy | Admins 
Get a price | Lottery
Be updateable for rating | Reservations
Get optional promotional images |
Get rules |
Get cancellation policy |
Get availability |
Be reservable by entrants|
Be manageable by campsite owners |
Be regulated by admins |
Track time & date |

### Campsite Owner
Responsibilities | Collaborators
-- | --
Register a campsite | Campsite
Update campsite details | Lottery
View a list of owned campsites | Reservations
Create and mange campsite lotteries | Entrants
View lottery waiting lists | Admins
Send notifications  to waiting list entrants | Notifications


### Entrant

Responsibilities | Collaborators
-- | --
Be identified by their device, without a username or password. | Lottery
Hold a profile with name, email, optional phone number, and optional profile image. | Campsites
Update their profile information. | Reservations
Delete their profile. | Notices
Search for campsites and filter by location, date, and number of guests. | Campsite owners
View campsite details, including by scanning a campsite's QR code. | Admins
Join a lottery waiting list. |
Leave a lottery waiting list. |
Receive notifications when they win or lose a lottery. |
Opt out of receiving notifications. |
If they win, choose a campsite and an available date to reserve. |
Decline a reservation they won. |
Confirm they have read the campsite rules and policies before reserving. |
View their active and past reservations. |
Cancel a reservation. |
Receive reservation and cancellation confirmations by notification or CSV. |
Rate a campsite. |
View the app policy and guidelines. |



### Notification

Responsibilities | Collaborators
-- | --
Notify an entrant when they win a lottery | Campsite Owners
Notify an entrant when they lose a lottery | Lottery
Confirm an entrant's reservation | Admins
Confirm an entrant's cancellation | Reservations
Notify an entrant when the owner rejects their reservation | Entrants
Not be sent to entrants who have opted out | 
Be sendable by a campsite owner to entrants on their waitlist |
Be viewable in a campsite owner's list of sent notifications |
Be logged so admins can review all notifications |
Allow a campsite owner to message an entrant who is reserving |
Be logged so admins can review entrant messages from owners |


### Reservation
Responsibilities | Collaborators
-- | --
Associate a winning entrant with a specific campsite and selected dates. | Entrant
Track and update the lifecycle status of a reservation (active, past, cancelled, declined, or rejected). | Campsite
Enforce entrant confirmation of campsite rules and policies prior to finalizing a reservation. | Campsite Owner
Provide reservation records and cancellation via notifications. | Notification
Facilitate direct messaging between a campsite owner and the reserving entrant. | Admin
Trigger notifications for reservation confirmations, cancellations, and owner rejections. | Lottery
Present valid, available dates to entrants who have won a campsite lottery. | 
Prevent scheduling conflicts by tracking which dates are successfully converted into active reservations. | 

### Admin
Responsibilities | Collaborators
-- | --
Browse and remove registered campsites. | Campsite
Browse and remove user and entrant profiles. | Entrant
Browse and remove uploaded images. | Campsite Owner
Remove campsite owners who violate app policies. | Notification
Review logs of all sent notifications. | Reservation
Review logs of direct messages between campsite owners and entrants. | Lottery
Regulate campsite listings and overall application moderation. | 
Act with dual capabilities as a campsite owner and/or entrant using an admin profile. |
