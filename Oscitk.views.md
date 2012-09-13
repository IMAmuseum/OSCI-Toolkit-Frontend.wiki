### OsciTk.views.Account
TODO

### OsciTk.views.App
Instantiates views into app.views based on the app configuration.

### OsciTk.views.BaseView
TODO

### OsciTk.views.Citation
TODO

### OsciTk.views.Figures
Handles interactions with the figure browser.

### OsciTk.views.Font
Handles font interactions.

### OsciTk.views.Footnotes
Handles the layoutComplete event and adds qtips.

### OsciTk.views.InlineNotes
TODO

### OsciTk.views.MultiColumnFigureImage
Renders images in multi-column views.

### OsciTk.views.MultiColumnFigureLayeredImage
Renders layered images in multi-column views.

### OsciTk.views.MultiColumnFigure
TODO

### OsciTk.views.MultiColumnPage
TODO

### OsciTk.views.MultiColumnSection
TODO

### OsciTk.views.Navigation
* Handles the layoutComplete event, navigates to the appropriate page, and renders the navigation UI
* Handles the pageChanged event by updating the navigation UI
* Handles the routedToSection event by navigating to the appropriate section

* Methods
 * getCurrentNavigationItem()
 * setCurrentNavigationItem(section_id)
 * update()

* Triggers
 * currentNavigationItemChanged { _NavigationItem_ }
 * navigate

### OsciTk.views.Notes
TODO

### OsciTk.views.Page
Renders a page

* Methods
  * addContent(content)
  * processingComplete()
  * removeAllContent()  
  * bool containsElementId(id)  
  * bool hasContent()
  * bool isPageComplete()
  

### OsciTk.views.ParagraphControls
TODO

### OsciTk.views.SearchResults
TODO

### OsciTk.views.SearchResult
TODO

### OsciTk.views.Search
TODO

### OsciTk.views.Section
TODO

### OsciTk.views.Title
Handles the [packageLoaded](https://github.com/IMAmuseum/OSCI-Toolkit-Frontend/wiki/OsciTk.models#wiki-package) event to extract the publication title. Handles clicks on the title to navigate to the beginning of the publication.

* Events
  * navigate { identifier: 'start' }

### OsciTk.views.Toc
Handles the currentNavigationItemChanged event and updates the table of contents. Uses the router to navigate when an item is clicked.


### OsciTk.views.ToolbarItem
TODO

### OsciTk.views.Toolbar
Handles the [packageLoaded](https://github.com/IMAmuseum/OSCI-Toolkit-Frontend/wiki/OsciTk.models#wiki-package) event to add the publication title to the toolbar. Populates the toolbar based on settings in app.config.toolbarItems. 

* Methods
  * setActiveToolbarItemView(view) 
  * toggleContentView()
  * contentOpen()
  * updateHeight()
  * contentClose()