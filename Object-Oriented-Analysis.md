### Lottery
Responsibilities | Collaborators
-- | --
Possess a waitlist of entrants. | Campsite owners
Be able to have a cap to the number of entrants on the waitlist. | Campsites
Be able to select a defined number of entrants to win the lottery at once. | Entrants
Have a time window over which it opperates. | Admins
Contain an arbitrary number of campsites. | Notices
Be joinable by entrants. | 
Be leavable by entrants. | 
Send notifications to winners and losers | 
Allow the campsite owner to send notifications to members of the waitlist. | 
Be updateable | 


### Campsite
Responsibilities | Collaborators
-- | --
Get a name | Campsite owners
Get a location | Entrants
Get a maximum occupancy | Admins 
Get a price | Lottery
Be updateable for rating |
Get optional promotional images |
Get rules |
Get cancellation policy |
Get availability |
Be reservable by entrants|
Be manageable by campsite owners |
Be regulated by admins |
Track time & date |

### Campsite Owner
Responsibilities   | Collaborators
-- | --
Register a campsite | Campsite
Update campsite details | Campsite  
View a list of owned campsites | Campsite
Create and mange campsite lotteries | Lottery
View lottery waiting lists | Lottery 
Send notifications  to waiting list entrants | Lottery


### Entrant

| Responsibilities | Collaborators |
|---|---|
| Be identified by their device, without a username or password. | Lottery |
| Hold a profile with name, email, optional phone number, and optional profile image. | Campsites |
| Update their profile information. | Reservations |
| Delete their profile. | Notices |
| Search for campsites and filter by location, date, and number of guests. | Campsite owners |
| View campsite details, including by scanning a campsite's QR code. | Admins |
| Join a lottery waiting list. | |
| Leave a lottery waiting list. | |
| Receive notifications when they win or lose a lottery. | |
| Opt out of receiving notifications. | |
| If they win, choose a campsite and an available date to reserve. | |
| Decline a reservation they won. | |
| Confirm they have read the campsite rules and policies before reserving. | |
| View their active and past reservations. | |
| Cancel a reservation. | |
| Receive reservation and cancellation confirmations by notification or CSV. | |
| Rate a campsite. | |
| View the app policy and guidelines. | |



### Notification

| Responsibilities | Collaborators |
|---|---|
| Notify an entrant when they win a lottery | Campsite Owners |
| Notify an entrant when they lose a lottery | Lottery |
| Confirm an entrant's reservation | Admins |
| Confirm an entrant's cancellation | Campsites |
| Notify an entrant when the owner rejects their reservation | Reservations |
| Not be sent to entrants who have opted out | Entrants |
| Be sendable by a campsite owner to entrants on their waitlist | |
| Be viewable in a campsite owner's list of sent notifications | |
| Be logged so admins can review all notifications | |
| Allow a campsite owner to message an entrant who is reserving | |
| Be logged so admins can review entrant messages from owners | |
