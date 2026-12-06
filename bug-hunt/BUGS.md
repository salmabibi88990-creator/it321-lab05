# Bug Hunt Notes

## Bug 1: Request never finishes
-     What I saw: GET /books kept loading. No response came.
-     Cause: The logger middleware did not call next(), so the request stopped there.
-     Fix: Added next(); inside the logger after console.log.

## Bug 2: Every route gives 404
-     What I saw: GET /books returned 404 "Route not found".
-     Cause: The 404 handler was written before the routes. Express reads code from top to bottom, so it stopped at the 404 handler.
-     Fix: Moved the 404 handler to the end of the file, before app.listen.

## Bug 3: Book not found for a valid id
-     What I saw: GET /books/1 returned 404 "Book not found".
-     Cause: The route uses :id, but the code used req.params.bookId, which is undefined.
-     Fix: Changed it to req.params.id.

## Bug 4: Server error on POST
-     What I saw: POST /books with a title gave a 500 error. Terminal said req.body is undefined.
-     Cause: express.json() was written after the routes, so the JSON body was never read.
-     Fix: Moved app.use(express.json()) above the routes.

## Bug 5: Book saved without a title
-     What I saw: POST /books with {} gave 400, but the terminal showed "headers already sent". GET /books then showed a book with no title.
-     Cause: There was no return after sending the 400 response, so the code kept running.
-     Fix: Added return before res.status(400).json(...).