I have a few questions about the assignment, to avoid risks of over-engineering.

* how often should we check for updates? right now querying API upon app start. updating user info with latest result if any changes.
  - could instead have a "Refresh members" button to manually query for updates

* if checking for updates, what happens if a user is no longer returned -- delete from device?

* should the member list be sorted in any particular order?