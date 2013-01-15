<a id='account'></a>
### OsciTk.views.Account
Handles interactions with a user's account
* Methods
 * login() - logs the user in via AJAX
 * logout() - logs the user out via AJAX
 * register() - attempts to register user via AJAX
 * showRegistrationForm()
 * showLoginForm()
 * showProfile()

<a id='app'></a>
### OsciTk.views.App
Instantiates views into app.views based on the app configuration.

<a id='baseview'></a>
### OsciTk.views.BaseView
Provides common functionality for OsciTk views
* Methods
 * addView(view, target) - Adds a sub-view. 
  * view - The view to add.
  * target - selector indicating which DOM element should contain the sub-view (optional).
 * removeAllChildViews()
 * removeView(view, close) - Removes a sub-view.
  * view - The view to remove
  * close - Optional flag indicating whether to call close() on the sub-view
 * getChildViewById(id)
 * getChildViewByIndex(index)
 * getChildViewsByType(type)
 * replaceView(view, target)
 * changeModel(model)
 * close() - Removes all child views, unbinds events, and closes the view.

<a id='citation'></a>
### OsciTk.views.Citation
* Handles the toggleCiteDialog event

<a id='figures'></a>
### OsciTk.views.Figures
Handles interactions with the figure browser.

<a id='font'></a>
### OsciTk.views.Font
Handles font interactions.

<a id='footnotes'></a>
### OsciTk.views.Footnotes
Handles the layoutComplete event and adds qtips.

<a id='inlinenotes'></a>
### OsciTk.views.InlineNotes
* Handles the [toggleNoteDialog](https://github.com/IMAmuseum/OSCI-Toolkit-Frontend/wiki/OsciTk.views#wiki-notes) event
* Handles the [notesLoaded](https://github.com/IMAmuseum/OSCI-Toolkit-Frontend/wiki/OsciTk.collections#wiki-notes) event

<a id='multicolumnfigureimage'></a>
### OsciTk.views.MultiColumnFigureImage
Renders images in multi-column views.

<a id='multicolumnfigurelayeredimage'></a>
### OsciTk.views.MultiColumnFigureLayeredImage
Renders layered images in multi-column views.

<a id='multicolumnfigure'></a>
### OsciTk.views.MultiColumnFigure
Handles display of multi-column figures

<a id='multicolumnpage'></a>
### OsciTk.views.MultiColumnPage
Handles the layout of content on a multi-column page

<a id='multicolumnsection'></a>
### OsciTk.views.MultiColumnSection
Handles the display of pages in a multi-column section
* Handles the windowResized event
* Handles the navigate event
* Triggers
 * pageChanged

<a id='navigation'></a>
### OsciTk.views.Navigation
* Handles the [layoutComplete](https://github.com/IMAmuseum/OSCI-Toolkit-Frontend/wiki/OsciTk.views#wiki-section) event, navigates to the appropriate page, and renders the navigation UI
* Handles the [pageChanged](https://github.com/IMAmuseum/OSCI-Toolkit-Frontend/wiki/OsciTk.views#wiki-multicolumnsection) event by updating the navigation UI
* Handles the [routedToSection](https://github.com/IMAmuseum/OSCI-Toolkit-Frontend/wiki/OsciTk-Namespace#wiki-router) event by navigating to the appropriate section

* Methods
 * getCurrentNavigationItem()
 * setCurrentNavigationItem(section_id)
 * update()

* Triggers
 * currentNavigationItemChanged { _NavigationItem_ }
 * navigate 

<a id='notes'></a>
### OsciTk.views.Notes
Handles interactions with notes
* Triggers
 * navigate { identifier: _id_ }
 * toggleNoteDialog { contentId: _id_ }

<a id='glossary'></a>
### OsciTk.views.Glossary
Handles glossary drawer

<a id='glossary-tooltip'></a>
### OsciTk.views.GlossaryTooltip
Handles glossary tooltips

<a id='page'></a>
### OsciTk.views.Page
Renders a page

* Methods
  * addContent(content)
  * processingComplete()
  * removeAllContent()  
  * bool containsElementId(id)  
  * bool hasContent()
  * bool isPageComplete()
  
<a id='paragraphcontrols'></a>
### OsciTk.views.ParagraphControls
Handles the display of paragraph controls

<a id='searchresults'></a>
### OsciTk.views.SearchResults
Handles the display of search results

<a id='searchresult'></a>
### OsciTk.views.SearchResult
Handles the display of a search result

<a id='search'></a>
### OsciTk.views.Search
Handles search interaction
* Methods
 * search() - invokes the search via an AJAX request to the configured search endpoint

<a id='section'></a>
### OsciTk.views.Section

Handles [currentNavigationItemChanged](https://github.com/IMAmuseum/OSCI-Toolkit-Frontend/wiki/OsciTk.viewss#wiki-navigation) by loading content for the current section and setting the active section model. Manages the display of section content.

* Methods
 * getCurrentPageView()
 * getPageForParagraphId(id)
 * getPageForElementId(id)
 * getPageForProcessing(id, newTarget)
* Triggers
 * layoutStart
 * layoutComplete

<a id='title'></a>
### OsciTk.views.Title
Handles the [packageLoaded](https://github.com/IMAmuseum/OSCI-Toolkit-Frontend/wiki/OsciTk.models#wiki-package) event to extract the publication title. Handles clicks on the title to navigate to the beginning of the publication.

* Events
  * navigate { identifier: 'start' }

<a id='toc'></a>
### OsciTk.views.Toc
Handles the [currentNavigationItemChanged](https://github.com/IMAmuseum/OSCI-Toolkit-Frontend/wiki/Oscitk.views#navigation) event and updates the table of contents. Uses the router to navigate when an item is clicked.

<a id='toolbaritem'></a>
### OsciTk.views.ToolbarItem
Handles interaction with a toolbar item

<a id='toolbar'></a>
### OsciTk.views.Toolbar
Handles the [packageLoaded](https://github.com/IMAmuseum/OSCI-Toolkit-Frontend/wiki/OsciTk.models#wiki-package) event to add the publication title to the toolbar. Populates the toolbar based on settings in app.config.toolbarItems. 

* Methods
  * setActiveToolbarItemView(view) 
  * toggleContentView()
  * contentOpen()
  * updateHeight()
  * contentClose()