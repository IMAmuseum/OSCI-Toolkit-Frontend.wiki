### OsciTk.Account
### OsciTk.BaseModel
### OsciTk.Config
### OsciTk.Figure
### OsciTk.Footnote
### OsciTk.NavigationItem
### OsciTk.Note

### OsciTk.Package
<a id='package'></a>
Represents data in the package document
* Methods
 * getTitle()
* Triggers
 * packageLoaded { _OsciTk.Package_ }

### OsciTk.Page
### OsciTk.SearchResult

### OsciTk.Section

Represents a section and serves as a container for page content.

* Methods
 * loadContent()
 * removeAllPages()
* Triggers
 * figuresAvailable { _OsciTk.Figures_ }
 * footnotesAvailable { _OsciTk.Footnotes_ }
 * sectionLoaded { _OsciTk.Section_ }