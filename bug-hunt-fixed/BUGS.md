| # | What I saw | Cause | Fix |
|---|-----------|-------|-----|
| 1 | Every request hangs (no response) | logger never calls next() | Add next() |
| 2 | GET /books returns 404 "Route not found" | 404 handler is before the routes | Move it to the end |
| 3 | GET /books/1 gives "Book not found" | req.params.bookId is undefined (route uses :id) | Use req.params.id |
| 4 | POST /books with {} crashes / "headers already sent" | No return after sending 400 | Add return |
| 5 | POST /books with valid JSON: req.body is undefined, error | express.json() is after the routes | Put app.use(express.json()) before routes |
