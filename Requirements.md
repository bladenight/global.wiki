The primary goal of the project is a mobile application for the Bladenight participants (vs. bladeguards, BRK, organizers...). This page lists the high prio requirements toward that goal.

You may also be interested in the [[Low priority requirements]].

## General requirements
  * Main audience: bladenight participants owning a smartphone
  * Keep support effort as low as possible on developers/organizer side
  * Localization: English and German

## Target platform/clients
  * Android phones >=2.2 (90% of Android market share)
  * iPhone iOS >= 5 (90% of iOS market share)

## Map view
Display a map with:
  * My position
  * My friends
  * Zoom on:
    * Me
    * Route
    * Procession
    * Friends
  * Auto zoom (e.g. follow automatically)

### Map framework
Potential map frameworks (we could support several): Google Maps, Openstreetmap [Mapsforge](https://code.google.com/p/mapsforge/)

### Risks
For Mapsforge, we would have to create our own style sheet, because not many people like the default rendering.

The automatic map positioning features are still to be clarified in details. Following use cases could be identified. They may require either continuous zooming (CZ) or continuous positioning (CP):
  * UC1: Visualize myself (like in Google Maps) : CP, no CZ
  * UC2: Visualize route : no CP, no CZ
  * UC3: Visualize procession : CP, CZ
  * UC4: Visualize friends : CZ, CP

### Code reuse
We can reuse code from the both legacy apps, but it's not critical because it's very straight-forward.

## Automatic service start

It should be possible to have the tracking service automatically shortly before the event starts.


## Progress bar view
  * My position
  * My friends
  * Width can represent:
    * Procession
    * Route

### Risks
No risk, feature is pretty straight-forward.

### Code reuse
We can reuse code from Olivier for Android, but it's not critical because it's very straight-forward.

## Data view 
  * Route length
  * Procession length
  * Current linear position on the route (2.4 of 10.6km)
  * Current/average speed

### Risks
Feature is straight-forward on the client, but the server will have to do the work reliably.

This view is useful for admins/devs, and less for normal users. Therefore it could be an option ("expert mode") or a hidden feature.

### Code reuse
We can reuse code from Olivier for Android, but it's not critical because it's very straight-forward.

## Social features
  * Add a friend. Possible media: orally; by SMS; by QR code
  * Find a friend ("Bob is 200m ahead of you")

### Risks
This requires to set up a network first, and therefore a kind of authentication mechanism. On the other hand, we want to keep things as simple as possible, both for the users and for us (reliability, support effort).

Possible process:
  * User clicks on "Add friend"
  * Client connects to the server with a hash of the device id
  * Server sends back a random token (6 digits)
  * User gives this token to his friend (orally, SMS, email...)
  * Friend enters token on his client
  * Friend's client sends confirmation (and device id hash) to the server

Possible addition:
  * Each user gives himself a name (which is not a user ID, just a display name) at the latest the first time he wants to make a connection. It's stored in the app configuration
  * Server dispatches the user names between the (connected) clients
  * Users can still modify the names of the friends locally

This feature could also optionally support integration with:
  * Facebook (auth + import of contacts)
  * Google (auth + import of contacts)
  * OpenAuth
  * OpenID
Following aspects have to be considered:
  * Legal
  * Development effort
  * User friendliness

## Security
  * Identify client software 

### Risks
We have to find the right way to do it. Still to be clarified if we want also to crypt the entire connection.

### Code reuse
Code or concept could be reused from the Bladenight App. It's pretty simple though.

## Administration
  * Set active route to predefined route from mobile client

### Risks
It requires to identify the administrators as such. How ?
  * User-independent master password, sent by the client either at the beginning of the data session, or for each admin command
  * User specific password, admin flag in the user database (it requires then to have usernames/ids)

## Advertisement (see also [[Advertisement]])
  * Support at least one ad network
  * Allow to add specific ads for the sponsors (AOK ?)

### Risks
  * No experience in the team yet
  * Official sponsors and corresponding ad are still unknown

## Privacy
  * Comply with the german Datenschutz

### Risks
  * Requires a lawyer

## Tunnels and bridges
  * Display tunnels/bridges for pedestrians and bikers to cross the bladenight safely

### Risks
  * Data has to be available (potential data sources: Openstreetmap, survey). It's easy to generate it manually though, for every route

## Safety
  * Safety function to avoid people to watch their phones while skating (to be confirmed if required, e.g. by Greencity)

## Logging
  * Log as much as necessary to be able to replay a full bladenight, for testing purpose and also potentially for statistics
  * Log network protocol errors, to detect problems due to the network providers, connections...

## Development
  * Storage: support at least one inline solution (files, sqlite, h2...)
  * It shall be possible to define the server URL manually


