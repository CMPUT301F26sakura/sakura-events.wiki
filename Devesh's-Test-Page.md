This is Devesh's test page to practice the creation of a wiki page. [Home](https://github.com/CMPUT301F26sakura/sakura-events/wiki)

### Reservation
Responsibilities | Collaborators
-- | --
Associate a winning entrant with a specific campsite and selected dates. | Entrants
Track and update the lifecycle status of a reservation (active, past, cancelled, declined, or rejected). | Campsites
Enforce entrant confirmation of campsite rules and policies prior to finalizing a reservation. | Campsite Owner
Provide reservation records and cancellation via notifications. | Notification
Facilitate direct messaging between a campsite owner and the reserving entrant. | Booking
Trigger notifications for reservation confirmations, cancellations, and owner rejections. | 

### Booking
Responsibilities | Collaborators
-- | --
Track and enforce the specific booking periods set by the campsite owner. | Campsites
Maintain the active calendar of currently booked and available dates for a specific campsite. | Campsite Owner
Present valid, available dates to entrants who have won a campsite lottery. | Reservation
Prevent scheduling conflicts by tracking which dates are successfully converted into active reservations. | Lottery
