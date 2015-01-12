# Introduction
The NetAidKit uses various software that will need updating (such as Tor, OpenVPN and the system itself). Because the device is made for non-technical people, instructing them to manually download or flash devices is not an option. 

# Considerations
Updating manually is not an option as discussed earlier, so we will want to update automatically. The question then becomes: _just how automatic_? Simply downloading an update and updating the device whenever available means the user might lose his connection while in the middle of doing something very important. If for whatever reason the update fails and the device is bricked, he doesn't even have an idea about what happened. So we want _some_ form of user interaction while still automating everything for an optimal user experience

# Proposed Implementation
The NetAidKit has captive portal capabilities that are already used during setup. We will utilize this for the update process as well. 

1. NetAidKit connects to the update server @ X interval to see if updates are available
2. NetAidKit downloads update if available and verifies signature 
3. NetAidKit enables captive portal to present the user with a screen, notifying the user that an update is available. 
3.1 User can click 'Update now'
3.1.1 Device is updated
3.2 User can click 'Not now'
3.2.1 Device will notify via captive portal again in an hour

Using this procedure means the user will be notified about the updates automatically but can still choose the actual moment of updating themselves. We will add clear warnings that not updating the device may have serious consequences for security and safety of the user. If users would rather keep hitting 'Not now' every hour for the rest of their lives, that is their prerogative, however unwise.

# Security 
The update system should be hosted on an inconspicuous platform to prevent the use of the device being easily detectable. For example, we'd rather connect to Amazon or Akamai for updates than to updates.netaidkit.net since the latter is trivial to spot.

