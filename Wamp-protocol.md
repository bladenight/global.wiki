## Message types
### Event
  * date : String ; format: "y-M-d H:m"
  * decision : String ; PENDING/CONFIRMED/CANCELLED
  * routeName : String
  * participants : Integer ; valid only if ( date > today and decision = "CONFIRMED")

