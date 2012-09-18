This is a little guide to help developers follow the events that are triggered when a route is handled.

## User navigates to #section/n

* **Router** triggers _routedToSection_ { section_id: n }
* **NavigationView** handles _routedToSection_, triggers _currentNavigationItemChanged_
 * **NotesCollection** handles _currentNavigationItemChanged_
  * Fetches notes for the section and triggers _notesLoaded_
 * **TocView** handles _currentNavigationItemChanged_ and renders the table of contents
 * **SectionView** handles _currentNavigationItemChanged_
  * Creates a **SectionModel** and calls loadContent
  * Triggers _layoutStart_
  * Triggers _layoutComplete_