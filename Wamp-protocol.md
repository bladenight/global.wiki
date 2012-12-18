## Message types
### Event
  * date : String ; format: "y-M-d H:m"
  * decision : String ; PENDING/CONFIRMED/CANCELLED
  * routeName : String
  * participants : Integer ; valid only if ( date > today and decision = "CONFIRMED")

### EventList
  * events : array of Event

### GpsInfo
  * lat : double
  * long : double
  * accuracy : double
  * speed : double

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

## WAMP events published by clients
### participantUpdate
Published by:
  * Clients

Input:
  * GpsInfo

## WAMP events published by server
