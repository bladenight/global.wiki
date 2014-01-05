Todo together with Greencity:
* Link to github page from BN page
* radio ad for new version

High prio:
* Server connection for announcement feature (see SelectionActivity.openAnnouncement())
* Statistics: Text statistics: number of participants, number of tracked users, route length, average speed of the whole event (lenght/time), duration -> under work (Ben)
-> do we want to save all event statistics directly at event? i suggest not, since it might get a lot and would slow down the selection view -> better: server connection when statistics view is created
* The bar of the "p" of "participants" is hidden on the selection view
* According to a review on the play store, the app cannot download the map file on a Galaxy S3

Mid prio:
* Push notifications for event status change
* Encourage to start tracking service (for instance, show message "Viewer mode", "Zuschauer Modus" on the map)
* Show offline/online on social view live
* Map view: implement time out of the displayed information (1min)
* Warn user if GPS system not available (when starting tracking and the map activity)
* Statistics: graphs (https://code.google.com/p/achartengine/)
* reload of map material if the download got cancelled
* Map: indicate direction of the route


Lower prio:
* Map: color of the route and of the mittlerer Ring are too similar
* Setup continuous integration server
* Graphical redesign (background image...)
* Stop the service automatically when the event is finished
* Stop the service automatically when the battery gets too low
* Automate the release process of the app
* Investigate how to use "Beta versions" of the app as supported by the play store
* Investigate problems with the screen rotation and reenable if possible
* Add visual feedback in case of connectivity issues between client and server (live)
* center view on track or procession?
* Social: add user instructions the first time the social activity is opened
* Map View: change zoom when click on procession bar
* Selection view: Background shall be a simplified map
* Selection view: Route shall be displayed as overlay on top of map
* Social view: add timeout/error handling for server commands
* Global: Notify server when stopping tracking service
* Social View: show how often your friends and you participated
* Social view: show head and tail with a nice design
* Social View: Add friend via SMS
* Social View: Add friend via QR code
* General: add possibility for admins to specify the server URL
* Map view: during download, display amount of data downloaded instead of x/100
* Update help text from server
* Add a class in "bladenightapp-common" to handle merging data from multiple location providers. The current one in bladenightapp-android is rudimentary and has no tests
* Get support directly from the app, including attachment of log files
* Take phone time zone in consideration to find out if an event is started or not
* When the season is over, the selection activity shows the first even instead of the last one

Done:
* Improve application logo
* Dialog to inform about new features on start, when updates are available or about unused features
* Handle properly the case where no SD card is available
* Selection: the globe icon is blurry, to investigate.
* Selection: Make stroke width of the circles density independent
* Splash screen showing branding (aok), logo, etc 
* Selection view: add possibility to define a custom color in addition to the predefined colors (to be finalized)
* Add column titles in the live social view
* track names english/german ?
* inactive friends should not be inflated on social view action 
* Map view: the route is not highlighted enough. Idea: add a thin white line on top of the green thick line
* Social view: Better design for social live (no edit for head and tail, no name change for me, highlight me, tail and head) (Ben) 
* Selection view: optimize current graphical design (Ben)
* Help dialog on first start and on demand (https://developer.android.com/guide/topics/data/data-storage.html#pref)
* Map view: add hint about map file size (ca. 10MB)
* Bug: social -> confirm friend -> send (without having touched the code field) -> crash
* switch from social live to action live does not working properly (e.g. own location is lost)
* Social view: prevent deletion of ME, TAIL and HEAD
* About: add version number of the app
* General: fix problem(s) while rotating the phone -> rotation disabled
* General: move hard-coded strings to XML
* General: translate all strings to german
* Social view: add confirmation dialog before deleting a friend
* Selection view: No traffic light for future events
* Selection view: Add a timeline to visualize the position of the current events in the season
* Social view: Find appropriate colors (dark blue is already used for the procession...)
* Map view: Use friend color in the procession progress bar
* Map view: Use friend color on the map
* Selection view: Sort the events chronologically
* Selection view: Grey out buttons if they are not relevant
* Selection view: Feedback when a button has been pressed
* "About": to implement
* Admin view: allow to change the status
* Selection view: Hide administration activity when relevant
* Server: add persistence of relationships
* Selection view: Save route for offline use
* Social view: remove BN count
* Social view: add "reload" button for offline mode
* Social view: add automatic update online mode
* General: add deletion of friends from client on the server
* General: add caching of the routes received from the server
* Social view: set Android keyboard to numeric by default when entering the code
* Social view: increase readability of the code (123456 -> 12 34 56)
* Map View: make friend positions broader in progress bar
* Social view: show status (pending, active or deleted)
* Server: include date in log entries
* Selection view: display number of participants for past events
* General: find a way to have both productive and development versions on a phone
* General: deploy server and adapt client to connect
* Selection view: fix bug that causes sometimes the view to be empty
* Social view: fix bug in the display of the code (dots "." instead of spaces depending on the locale)
* Social view: proper handling of code timeout
* General: send position accuracy to server and dispatch to friends
* Map view: use marker color also for the accuracy circle
* General: make it possible to download map file from server over SSL
* Admin: sort routes by name
* Tester documentation
 * Map download
 * Add friends
* Server: when a discrepancy is found in a .per file, log appropriately
* Social view: copy code to clipboard automatically + inform user
* Fix: First friend is called Freund2
* Selection view: replace eye by world map symbol
* Selection view: enable the "participate" button only if light is green and less than 30min until start (Olivier)
* Selection view: display traffic light only on the very day of the event (Olivier)
* Selection view: crash when data is retrieved from cache and event dates fetched from the server are different
* Social view: sort users correctly when there is no RealtimeData available
* Selection view: assign a less used colors by default for new friends
* Map view: real text size in the progress bar is currently depending on the resolution 
* Update routes on the server (not yet available from greencity) 
* if you go from social live view to map view, the position bar is not displayed
* functionality for "locate me" button + icon
* General: implement initial handshake between client and server
* General: warn user to install new client version
* Social: friends are not displayed at all if the server is not available
* Modify title of the map activity according to context ("Live" only if really live, otherwise "Preview")
* Click on "service running" notification shall lead to the map activity, not the main activity
* Selection view: improve the page indicator : show past event vs. future events ; show next event
* Contact Greencity about app page
* BUG: default friends name always jumps from friend1 to friend3 to friend5 etc
* Import the traffic lights from the BN web page into the application
* Update "About" page with actual links and addresses
* Update documentation: newest screenshots, hints about the GPS
* Reduce logging
* Update app page on the play store: newest screenshots, link to the official page...
* Social view: investigate if the displayed times are correct / useful
* Server: the parameters for the procession computation shall be stored in the configuration file
* Map: add route name and length in the preview
* Server: write test to verify that server doesn't send coordinates of the users to friends if their tracking is not running
* Selection: rework the animations of the page indicator (grow/shrink circles dynamically instead of moving a circle in the background)
* Map icon in the action bar is much too big
* Display number of participants for past events
* Display number of tracked users
* Menu icons are not visible on some devices


