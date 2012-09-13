To override a template when including CompiledTemplates.js

Option 1:
Override the view and use a different name for the template

Option 2:
Override the compiled template with a new template (possible spot to put these is in AppView.js)
OsciTk.templates['title'] = OsciTk.templateManager.get("aicTitle");