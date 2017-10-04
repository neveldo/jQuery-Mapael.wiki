Mapael uses JSHint to help maintain a proper code and catch early some small bugs.

Rules are found in `.jshintrc` file.

# Rules justification
More explanation on options can be found here: [http://jshint.com/docs/options](http://jshint.com/docs/options)

### Environment
* **esversion: `3`**    _Legacy ECMAScript version (IE9 and below)_
* **jquery: `true`**    _use jQuery_
* **browser: `true`**   _use browser env_

### Code quality
* **devel: `true`**     _allow console_
* **undef: `true`**     _prohibits the use of explicitly undeclared variables_
* **unused: `true`**    _Warns about declared variable not used_
* **nonbsp: `true`**    _Warns about non-breaking whitespace characters_
* **latedef: `true`**   _Require variables/functions to be defined before being used_
* **noarg: `true`**     _Prohibit use of `arguments.caller` and `arguments.callee`_

* **eqeqeq: `true`**    _enforce strict equality (`===` and `!==`)_

* **forin: `true`**     _requires all for in loops to filter object's items_
* **freeze : `true`**   _prohibits overwriting prototypes of native objects_
* **nocomma : `true`**  _prohibits the use of the comma operator_
* **nonew : `true`**    _prohibits the use of constructor functions for side-effects_

### Relaxing options

* **laxcomma: `true`**  _allow unsafe line breakings_
* **laxbreak: `true`**  _allow comma-first coding style_

### Globals defined (to avoid undefined error message)
* **define: `true`**    _for AMD_
* **require: `true`**   _for CommonJS_
* **module: `true`**    _for CommonJS_
* **exports: `true`**   _for CommonJS_
* **Raphael: `true`**   _for Raphael.js_
