### Currently under-development in the "theme" branch

The `index.html` uses [grunt-usemin](https://github.com/yeoman/grunt-usemin) to create blocks of scripts, stylesheets or other assests that are replaced within HTML files dynamically with optimized versions. 

The blocks are delimited by html comments that contain annotations for use by `grunt-usemin`:

```
	<!-- build:js scripts/vendor.js -->
	<script src="../../../external/jquery.js"></script>
	<script src="../../../external/lodash.js"></script>
	<script src="../../../external/backbone.js"></script>
	<!-- endbuild -->
```

Define your script and style tags as normal within your `index.html` file within these comments and `grunt` will know to move and optimize them to your final `dist\theme` directory. 
