The primary goal of the project is a mobile application for the Bladenight participants (vs. bladeguards, BRK, organizers...).

## General requirements
  * Main audience: bladenight participant owning a smartphone
  * Keep support effort as low as possible on developers/organizer side

## Target platform/clients
High priority:
  * Android phones >=2.2 (90% of Android market share)
  * iPhone iOS >= 5 (90% of iOS market share)

Low priority:
  * Windows Phone 8
  * Android tablets (>=2.2)
    * No need for optimization, but reasonable look&feel
  * iPad(s)
    * iOS >= 5
    * No need for optimization, but reasonable look&feel
  * Web site

## Web site, integration with the existing web site
Low  priority:
  * See the map and the route in advance
  * Map view in realtime (like on the mobile clients)
  * Statistics in realtime
  * Statistics about past events (number of participants, avg speed...)

## Map view

High priority:

Display a map with:
  * My position
  * My friends
  * Zoom on:
    * Me
    * Route
    * Procession
  * Auto zoom (e.g. follow automatically)

Low priority:
  * "Heat map" of the procession, to see high density areas (e.g. traffic jam)
  * Display users of my groups (at least for Bladeguards)

## Progress bar view
High priority:
  * My position
  * My friends
  * Width can represent:
    * Procession
    * Route

Low priority:
  * Display users of my groups (at least for Bladeguards)

## Data view 
High priority:
  * Route length
  * Procession length
  * Current linear position on the route (2.4 of 10.6km)
  * Current/average speed
Low priority:
  * Width of the progress bar can represent also the displayed map section

## Bladenight event statistics (after the facts)
Low priority:
  * Took place / cancelled
  * Average speed
  * Average procession length
  * Real start/end time
  * Fluidity
  * Heat map showing the traffic jam spots
  * Replay the bladenight (with all features of the client, e.g. heat map...)

## User and groups
Low priority:
  * Users can create an account
  * Users can reset their password
    * With SMS ? Email ? Facebook ? Google ?
  * Users can request to be added to groups (Bladeguard teams, admins...)
  * Group owners can request users to add them to their group
  * Permissions can be set for the different groups (see Administration)

User auth required for:
  * Friends
  * Groups
  * Web site

## Social features
High prio:
  * Add a friend. Possible media: in the app only; by SMS
  * Find a friend ("Bob is 200m ahead of you")

Low prio:
  * Import contacts from:
    * Address book
    * Facebook

## Bladeguard specific features
Low prio:
  * Evaluate time until the procession drove past (to inform waiting car drivers)
  * Call for help (BRK)
  * Message to group

## Security
High prio:
  * Identify client software 
Low prio:
  * Protect against network eavesdropping

## Administration
High prio:
  * Set active route to predefined route from mobile client

Low prio:
  * Allow all administration tasks from mobile clients
  * Allow all administration tasks from web interface
  * Upload new route (GPX, KML..)
  * Modify active and predefined routes
  * Restart remotely the server
  * Manage users, groups, permissions (for instance admin rights)

## Advertisement (see also [[Advertisement]])
High prio:
  * Support at least one ad network
  * Allow to add specific ads for the sponsors (AOK ?)

## Privacy
High prio:
  * Comply with the german Datenschutz

## Other
High prio:
  * Display tunnels/bridges for pedestrians and bikers to cross the bladenight safely
  * Safety function to avoid people to watch their phones while skating

Low prio:
  * Offline modus
  * Save coordinates locally, export as GPX
  * Broadcast message to all participants

## Development
High prio:
  * Storage: support at least one inline solution (files, sqlite, h2...)

