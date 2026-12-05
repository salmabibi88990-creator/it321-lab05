# IT321 Lab 05

Name: Shagufta Parveen
Registration No: 6128 BSIT F24 B

## Task 1 answer
Adding `document.title = "Hi";` gives "ReferenceError: document is not defined".
Reason: `document` belongs to the browser (DOM). Node.js has no browser, so no document.

## Task 2 answer
Opening /about?x=1 prints `GET /about?x=1` in the terminal.
It gives 404 because req.url is "/about?x=1" (it includes the query string),
and my code only matches exactly "/about".
