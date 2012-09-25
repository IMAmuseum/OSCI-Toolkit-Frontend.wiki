This is a little guide to help developers follow the events that are triggered when a route is handled.

## User navigates to #section/n

* **Router** triggers _routedToSection_ { section_id: n }
* **views.Navigation** handles _routedToSection_, triggers _currentNavigationItemChanged_
 * **collections.Notes** handles _currentNavigationItemChanged_, triggers _notesLoaded_
  * **views.InlineNotes** handles _notesLoaded_
 * **views.Toc** handles _currentNavigationItemChanged_ and renders the table of contents
 * **views.Section** handles _currentNavigationItemChanged_
  * Creates a **models.Section** and calls loadContent
   * loadContent triggers _footnotesAvailable_
    * **collections.Footnotes** handles _footnotesAvailable_, triggers _footnotesLoaded_
   * loadContent triggers _figuresAvailable_
    * **collections.Figures** handles _figuresAvailable, triggers _figuresLoaded_
   * loadContent triggers _sectionLoaded_
  * Triggers _layoutStart_
  * Triggers _layoutComplete_
   * **views.Footnotes** handles _layoutComplete_
   * **views.Navigation** handles _layoutComplete_, triggers _navigate_
    * **views.MultiColumnSection** handles _navigate, triggers _pageChanged_
     * **views.Navigation** handles _pageChanged_
     * **views.Notes** handles _pageChanged_
