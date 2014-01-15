The app is started by first calling:

app.bootstrap();

The configuration for the instance of the OSCI Toolkit is passed into bootstrap. Refer to devel.html for the configuration options (This will be better documented in the future). 

After calling bootstrap, call the run function to start the app.

app.run();

This method will create a new PackageModel using the packageUrl passed into the bootstrap config object.

PackageModel.js triggers **packageLoaded** after initialization is complete

**packageLoaded** is subscribed to by:

* GlossaryTermsCollection - starts glossary parsing
* NavigationItemsCollection - parses navigation document and creates NavigationItemModels
* TitleView - updates the publication title
* zotero - adds COInS data to the DOM

NavigationItemCollection then triggers **navigationLoaded** after parsing the Nav document

**navigationLoaded** is subscribed to by:

* TocView - renders the TOC

This completes the app initialization and the router takes over.

## User navigates to #section/n

Router triggers **routedToSection**

**routedToSection** is subscribed to by:

* GlossaryTooltipView - removes all tooltips currently created by the glossary view
* NavigationView - sets the current navigation item and triggers **currentNavigationItemChanged**

**currentNavigationItemChanged** is subscribed to by:

* NotesCollection - loads notes for the current section and triggers **notesLoaded**
* SectionView - displays loader, creates sectionModel which triggers **footnotesAvailable**, **figuresAvailable**, **sectionLoaded**, then renders the section triggering **layoutStart**, **layoutComplete**


* **Router** triggers _routedToSection_ 
* **views.Navigation** handles _routedToSection_, triggers _currentNavigationItemChanged_
 * **collections.Notes** handles _currentNavigationItemChanged_, triggers _notesLoaded_
  * **views.InlineNotes** handles _notesLoaded_
 * **views.Toc** handles _currentNavigationItemChanged_ and renders the table of contents
 * **views.Section** handles _currentNavigationItemChanged_
  * Creates a **models.Section** and calls loadContent
   * loadContent triggers _footnotesAvailable_
    * **collections.Footnotes** handles _footnotesAvailable_, triggers _footnotesLoaded_
   * loadContent triggers _figuresAvailable_
    * **collections.Figures** handles _figuresAvailable_, triggers _figuresLoaded_
   * loadContent triggers _sectionLoaded_
  * Triggers _layoutStart_
  * Triggers _layoutComplete_
   * **views.Footnotes** handles _layoutComplete_
   * **views.Navigation** handles _layoutComplete_, triggers _navigate_
    * **views.MultiColumnSection** handles _navigate_, triggers _pageChanged_
     * **views.Navigation** handles _pageChanged_
     * **views.Notes** handles _pageChanged_
