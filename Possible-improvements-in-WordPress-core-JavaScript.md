This is a list of code smells that could be improved to make the code more readable.

## `src/wp-admin/js/tags.js`

* Callback hell. Solution: Refactor functions into named functions.
* `data.match(/tag_ID=(\d+)/)[1]` should be extracted to a variable called `term_id`.