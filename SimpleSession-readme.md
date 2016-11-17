##How to access
http://*****:9080/SimpleSessionWeb


##Preparation
Nothing


##How to invoke
Click "Go"


##Expected log output
[11/17/16 1:52:03:597 PST] 0000007b SystemOut     O simple.mvc.SimpleServlet.doGet()>
[11/17/16 1:52:03:597 PST] 0000007b SystemOut     O test
[11/17/16 1:52:03:597 PST] 0000007b SystemOut     O simple.mvc.SimpleServlet.doGet()<


##What needs to be implemented?
index.html --- send a GET request to SimpleServelt with a text message.

SimpleServlet --- forward the request to result.jsp

result.jsp --- display the text message.

