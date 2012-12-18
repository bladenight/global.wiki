This is a draft for a network protocol based on [WAMP](http://wamp.ws/).

## Examples
### Application started on the sunday to view the route for the monday
  * Client starts
  * Client->Server : RPC getActiveEvent
    * Output: "Nord - kurz"
  * Client->Server : RPC getRoute
    * Output: Route information (see below)
  * Client displays route on the map

### Application started on the monday 8:30pm to participate
  * Client->Server : RPC getActiveEvent
    * Output: "Nord - kurz"
  * Client->Server : RPC getRoute
    * Output: Route information (see below)
  * Client->Server : SUBSCRIBE ActiveRouteChanged
  * Client->Server : SUBSCRIBE RealTimeUpdate
8:55 (5 min before scheduled start) : client starts its GPS, and gets first fix
  * Client->Server : PUBLISH participantUpdate
9:00 server starts broadcasting the information to all connected clients
  * Client<-Server : PUBLISH RealTimeUpdate
  * Client<-Server : PUBLISH RealTimeUpdate
  * Client<-Server : PUBLISH RealTimeUpdate

### Creating of a friend relationship
  * User clicks the button "Invite friend"
  * Client->Server : RPC createFriendshipToken
    * Output: "457059"
  * User communicates token to his friend (orally, SMS, email)
  * Friends clicks the button "Accept friend invitation"
  * Friends enters the token
  * Client->Server : RPC acceptFriendshipToken
    * Input: the token
  * Server creates friendship in its database
    
  
## Remote procedure calls (RPC)
### getAllEvents
Input:
  * None

Output:
  * events : Array of Event's

### getActiveEvent
Input:
  * None

Output:
  * event : Event

### getRoute
Input:
  * routeName : String

Output:
  * a Route

Errors:
  * route doesn't exist

### getAllRoutes
Input:
  * None

Output:
  * Array of Route's

### confRealTimeUpdate
Input:
  * allUsers : Boolean ; can only be set by admins
  * period : Integer ; requested time in second between updates from the server
  
Output:
  * None

### updateCurrentEvent
Can only be called by admins

Input:
  * newRouteName : String ; may be null
  * newDecision : String ; may be null
  
### createFriendShipToken
Input:
  * None
  
Output:
  * token : Integer
  
### acceptFriendshipToken
Input:
  * token : Integer
  
Output:
  * None
  
  
## WAMP events published by clients
### participantUpdate
Published by:
  * Clients

Data:
  * GpsInfo



## WAMP events published by server

### ActiveRouteChanged
Data:
  * newRouteName : String

### RealTimeUpdate
Specific to the client to which it is sent.

Data:
  * data : RealTimeUpdateData



## Message types
### Event
  * date : String ; format: "y-M-d H:m"
  * decision : Decision
  * routeName : String
  * numberOfParticipants : Integer ; valid only if ( date > today and decision = "CONFIRMED")

### GpsInfo
  * latLong : LatLong
  * accuracy : Double
  * speed : Double ; in km/h

### ClientRealTimeInfo
  * clientId : String
  * timestamp : Double ; last life sign from this user
  * latLong : LatLong
  * PointOnRoute : pointOnRoute

### PointOnRoute
  * position : Double
  * speed : Double ; in km/h

### LatLong
  * lat : Double
  * long : Double

### Route
  * name : String
  * length : Double ; in m
  * nodes : Array of LatLong

### RealTimeUpdateData
  * processionHead : PointOnRoute
  * processionHail : PointOnRoute
  * friends : array of ClientRealTimeInfo's
  * userCountTotal : Integer
  * userCountInProcession : Integer
  * allUsers : array of ClientRealTimeInfo's (if confRealTimeUpdate.allUsers = true)
  
### Decision
Enum with values:
   * PENDING
   * CONFIRMED
   * CANCELLED
   
