##How to access
http://*****:9080/SimpleSessionWeb/SimpleServlet


##Preparation
Nothing


##How to invoke
Just access to SimpleServlet


##Expected log output
    [11/17/16 8:15:52:877 PST] 000000fd SystemOut     O request.getSession() >
    [11/17/16 8:15:52:877 PST] 000000fd SystemOut     O request.getSession() <
    [11/17/16 8:15:52:877 PST] 000000fd SystemOut     O request.setAttribute() >
    [11/17/16 8:15:52:877 PST] 000000fd SystemOut     O request.setAttribute() <
    [11/17/16 8:15:52:877 PST] 000000fd SystemOut     O 0
    [11/17/16 8:16:01:127 PST] 000000fd SystemOut     O request.getSession() >
    [11/17/16 8:16:01:127 PST] 000000fd SystemOut     O request.getSession() <
    [11/17/16 8:16:01:127 PST] 000000fd SystemOut     O request.getAttribute() >
    [11/17/16 8:16:01:127 PST] 000000fd SystemOut     O request.getAttribute() <
    [11/17/16 8:16:01:127 PST] 000000fd SystemOut     O request.setAttribute() >
    [11/17/16 8:16:01:127 PST] 000000fd SystemOut     O request.setAttribute() <
    [11/17/16 8:16:01:127 PST] 000000fd SystemOut     O 1


##What needs to be implemented?
SimpleServlet --- set/get a counter to/from HTTP session

