<a id='account'></a>
### OsciTk.Account
Represents a user account
* Methods
 * getSessionState() - asynchronously updates the model with session info

### OsciTk.BaseModel

### OsciTk.Config

<a id='figure'></a>
### OsciTk.Figure
Represents a figure

<a id='footnote'></a>
### OsciTk.Footnote
Represents a footnote

<a id='navigationitem'></a>
### OsciTk.NavigationItem
Represents an item in a navigational structure

<a id='note'></a>
### OsciTk.Note
Represents a note, handling CRUD operations

<a id='glossary-term'></a>
### OsciTk.GlossaryTerm
Represents a glossary term

<a id='package'></a>
### OsciTk.Package
Represents data in the package document
* Methods
 * getTitle()
* Triggers
 * packageLoaded { _OsciTk.Package_ }

<a id='page'></a>
### OsciTk.Page
Represents a page
* Methods
 * addContent(content)
 * removeContentAt(index)
 * removeAllContent()
 * contentLength()

<a id='searchresult'></a>
### OsciTk.SearchResult
Represents a single search result

<a id='section'></a>
### OsciTk.Section
Represents a section and serves as a container for page content.

* Methods
 * loadContent() - normally called by a [SectionView](https://github.com/IMAmuseum/OSCI-Toolkit-Frontend/wiki/OsciTk.views#wiki-section)
 * removeAllPages()
* Triggers
 * figuresAvailable { _OsciTk.Figures_ }
 * footnotesAvailable { _OsciTk.Footnotes_ }
 * sectionLoaded { _OsciTk.Section_ }