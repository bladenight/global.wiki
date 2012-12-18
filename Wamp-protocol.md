## Message types
### Event
  * date : String ; format: "y-M-d H:m"
  * decision : String ; PENDING/CONFIRMED/CANCELLED
  * routeName : String
  * participants : Integer ; valid only if ( date > today and decision = "CONFIRMED")

### EventList
  * Array of Event

## Remote procedure calls (RPC)
### getAllEvents
Input:
  * None

Output:
  * EventList

### getActiveEvent
Input:
  * None

Output:
  * Event

