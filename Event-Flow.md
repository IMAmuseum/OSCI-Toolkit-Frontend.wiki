This is a little guide to help developers follow the events that are triggered when a route is handled.

## User navigates to #section/n

* **Router** triggers _routedToSection_ { section_id: n }
* **views.Navigation** handles _routedToSection_, triggers _currentNavigationItemChanged_
 * **collections.Notes** handles _currentNavigationItemChanged_
  * Fetches notes for the section and triggers _notesLoaded_
   * **views.InlineNotes** handles _notesLoaded_
 * **views.Toc** handles _currentNavigationItemChanged_ and renders the table of contents
 * **views.Section** handles _currentNavigationItemChanged_
  * Creates a **models.Section** and calls loadContent
  * Triggers _layoutStart_
  * Triggers _layoutComplete_