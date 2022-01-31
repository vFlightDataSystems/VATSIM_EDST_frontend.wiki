# vEDST CONTRIBUTORS

If I have missed you, please report an issue or write me to add you to this list.

- [ ] Milan Kroemer
  - Main/Original Author
- [ ] Kyle Sanders
  - Project Manager
  - Advisor
- [ ] Jackson Pfeffer
  - Consultant (Info Tech)
  - General Debugging
- [ ] Nikolas Boling
  - Consultant (Info Tech)
- [ ] Erik Quinn
  - Advisor
- [ ] Dominic Nguyen
  - Advisor
- [ ] John Lewis
  - VCI icon creation



---



# vEDST ROADMAP


The following is a list of features that we are considering or actively working on. These items are placed in somewhat of a priority order but is not strictly held to that order.

- [ ] Create GUI for users to select their ARTCC and sectors.
  - EDST data should only display for selected sectors
  - Only a single person should be allowed to own a sector unless that second person is indicated as a D-Side/Controller Assistant. Data should be identical between these two controllers.
  - TMU or another controller should be able to monitor sector data but not specifics such as specific conflict detection, free text area notes, VCI, Posting area, etc...
  - If an entry is made into the EDST as if the the aircraft was suppose to enter the selected sectors, but now has changed course and altitude and will no longer enter, the entry should grey out.

- [X] `Done` Toggle between actual filed routing vs EDST parsed routing
  - Right Click in the Remarks asterisk box to toggle.
  - VATSIM Icon in the Route Menu to toggle

- [X] `Done. Requires testing.` Easy Copy to Clipboard Routes
  - Once the user amends a routing via either a click on a waypoint, or typing in the route menu and selecting ENTER, or selecting "AMEND" in the plan display, the route string (including FRD should copy to the users computer clipboard so they can then go past it into the routing section of the aircraft in the RADAR client.
  - Right clicking on the FRD in the Route menu will copy only the FRD to the clipboard.

- [X] `Done. Requires testing.` Appropriate Route-Change syncing
  - Check and sync flight plan data (altitude, routing, etc...) every 15 seconds with the VATSIM network data. If user amends any data via vEDST, stop syncing with that aircraft for at least 1min before syncing that flight again. This will give the user time to make the actual change on the network.

- [ ] Window sizing
  - Scaling should remain consistent for a certain monitor size or higher. (This may already be the case)
  - ACL and DEP list should size and move independently.

- [ ] Refreshing of page should have option to keep old data
  - After the user does a lot of work to organize their EDST, putting people in SPA, highlighting, VCI, etc... if the page refreshes by accident or purpose, give the user the ability to keep their current "Settings".

- [ ] Conflict detection R/Y/A
  - Bring Raaj Patel and Mike Evans in as consultants for this one, as they may already have this logic completed for the most part.

- [ ] Boundary Crossing Sorting
  - Ability to sort list by boundary crossing times
  - Also can now change the parameter that decides if an entry is input into the EDST. This should be 30min or less from the boundary.

- [X] Remarks Toggle
  - Asterisk on the left of the route and highlight yellow if a new entry is made to the EDST and they have remarks.
  - Click on asterisk to display remarks instead of route string.
  - Asterisk turns back grey once remarks are viewed.

- [ ] Feature Explanations
  - Should be a toggle that is on by default in the user or display settings.
  - When the user hovers their cursor over a button or area of significance that is not easily interpreted, have a quick explanation pop-up about that button or feature.

**MORE TO ADD LATER**...