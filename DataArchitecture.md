== Church

== Theory

MongoDB uses a document structure - a database consists of collections of documents. Each document can be thought of like a RDBMS row, as the document can have many fields/values. However, the fields can be arbitrarily set per document, and can consist of any type, size, or nested structure. 

For VLCB, our collections and documents are semi-structured.


Seems like the right thing to do is put values like "note" and "pics", which
are really related to just one thing (a church or brass) into their enclosing doc
(the church doc or brass doc). But that makes updating cumbersome - when changing
a picture's owner, e.g. a church, you need to update the old owner and the new owner
doc. By separting into a quasi-"normal" form, you can update in just one place.