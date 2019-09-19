So you've completed the Go Tour, now what?

This is a list of common questions and answers or pointers to resources that many people have after taking the tour.

### Is there a registry for Go like Node has?  For searching for packages?  (similar to npmjs.org, but for go?)

Not exactly, but there is:

* https://godoc.org
* https://github.com/avelino/awesome-go
* https://index.golang.org/index
* https://github.com/search?l=&p=1&q=language%3AGo+stars%3A%3E1000&ref=advsearch&type=Repositories&utf8=✓

### What do I use for route handling?

Use net/http. 

Seriously. 

It is fine and great for most things, and it is trivial to extend yourself.

If you find that you absolutely must have something a little more, e.g. it is common to want something which routes based on HTTP Verb, https://github.com/julienschmidt/httprouter is very nice and small.  https://github.com/gorilla/mux is also light and popular.

### Which web framework should I use?

net/http.

Seriously.

The patterns and interfaces in net/http are powerful and applicable in any good 3rd party web framework for Go. What you learn will be applicable to other frameworks should you be forced to adopt one in the future.

There is a great talk by Mat Ryer from GopherCon 2019 [[How I Write HTTP Web Services after Eight Years|https://www.youtube.com/watch?v=rWBSMsLG8po]]