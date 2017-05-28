### A Tcl distribution for Webassembly or Javascript

This is a Tcl distribution for WebAssembly (webassembly.org). It enables Web developers to embed a Tcl interpreter in the browser and integrate Tcl with JavaScript. It enables Tcl developers to use their tools and language of choice to create client side web applications. It enables all developers to reuse a great and (over decades) grown code base of useful packages and scripts, such as Tcllib, to be used in web browsers.

It is an extension of the Emtcl project from Aidan Hobsen, which can be found [here](https://aidanhs.github.io/emtcl/). But Wacl takes things a few steps further: it integrates a fully featured Tcl interpreter into the webpage and adds the following features:

* A main tclsh interpreter and capability to get it via JavaScript
* An event loop to process all Tcl events (timer events, fileevents, custom events)
* Client sockets. The socket -async ... command connects to websocket servers with the binary protocol. The resulting handle can be used to transmit binary data as with normal TCP sockets.
* The Tcl library: modules and packages in the Emscripten virtual filesystem. You can add your own packages!
* Proper initialization via Tcl_Init()
* An extension to call javascript functions from Tcl
* various useful extensions (see below for a list and comments)

The original illustrative dom command has been moved to the "wasmtcl" namespace in the package of same name, which is available right at startup. This package contains also a command ::wasmtcl::jscall to call javascript functions from Tcl which have been registered before via the jswrap() module function.

The code compiles fine with Emscripten 1.37.9 to JavaScript and WebAssembly. The latter is the preferred format: WebAssembly is only half the size of the JavaScript "asm.js" output (~1.4MB vs. 2.9MB) and at least twice as fast! However, that could induce incompatibilities with older browsers, which don't (yet) support WebAssembly.

### Extensions
The following extensions are included in Wacl

* wacl native extension with commands wacl::dom and wacl::jscall
* [tDOM](https://tdom.github.io/) for parsing and creating XML and HTML content
* [json](http://core.tcl.tk/tcllib/doc/tcllib-1-18/embedded/www/tcllib/files/modules/json/json.html) and [json::write](http://core.tcl.tk/tcllib/doc/tcllib-1-18/embedded/www/tcllib/files/modules/json/json_write.html) from tcllib
* [html](http://core.tcl.tk/tcllib/doc/tcllib-1-18/embedded/www/tcllib/files/modules/html/html.html) from tcllib
* [javascript](http://core.tcl.tk/tcllib/doc/tcllib-1-18/embedded/www/tcllib/files/modules/javascript/javascript.html) from tcllib
* [ncgi](http://core.tcl.tk/tcllib/doc/tcllib-1-18/embedded/www/tcllib/files/modules/ncgi/ncgi.html) as dependency for html
* [r_json](https://github.com/RubyLane/rl_json/) A Tcl_Obj type for efficient JSON parsing and generation

More extensions can easily be included and used. C extensions can be compiled with Emscripten (with USE_TCL_STUBS disabled and statically initialized via waclAppInit()) and Tcl extensions can be included in the library virtual filesystem.

But be aware that including extensions is a tradeoff: for the additional functionality you pay with a larger download size. The really useful tDOM extension for instance increases the Wacl distribution by not less than 400kB, which must be downloaded  to the users client when (s)he wants to run a wacl based application, and this can be painful with lower bandwidth. Thus it is better to limit the number of packages to what is necessary rather than to build a batteries included distribution which contains everything.
