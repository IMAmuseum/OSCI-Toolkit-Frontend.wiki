
### Global app object

The toolkit defines a global app object, which contains instances of views, models, and connections as well as other objects that are accessed throughout the toolkit codebase:

    {
        dispatcher : <assigned in bootstrap>,
        router : <assigned in bootstrap>,
        config : <assigned in bootstrap>,
        views : {},
        models : {},
        collections : {},
    }

### Functions defined by the toolkit:
* app.bootstrap - initializes components (can be overridden for customization)
* app.run - starts the event chain