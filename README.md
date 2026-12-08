# qa-jsonplaceholder-patch-delete
Learning REST API methods: PATCH (partial update) and DELETE on JSONPlaceholder, tested in Postman with screenshots and observations
# PATCH and DELETE Requests: Learning Project

A learning repository for practicing **PATCH** and **DELETE** requests
in REST API. Requests are sent in Postman against the public fake API
JSONPlaceholder, checks are done in the Tests tab, results are captured
in screenshots.

## What PATCH Is

**PATCH** is an HTTP method for a **partial update** of a resource.
Unlike PUT, it sends only the fields that need to change — the rest
of the resource stays untouched:

    PATCH https://jsonplaceholder.typicode.com/posts/1
    Body:
    {
        "title": "обновленная тема поста"
    }

A successful response — **200 OK** with the updated resource.

## What DELETE Is

**DELETE** removes a resource. The request goes to a specific
resource with an id and has **no body**:

    DELETE https://jsonplaceholder.typicode.com/posts/1

A successful response — **200 OK** (in this API: an empty JSON
object in the body).

## Test Cases

| Case | Request | Expected |
|------|---------|----------|
| PATCH /posts/1, title only | `{ "title": "..." }` | 200 OK, title updated, other fields intact |
| DELETE /posts/1 | no body | 200 OK, empty response body |
| GET /posts/1 after DELETE | — | see Observations |

## Observations

- **PATCH updates only what you send.** The request body contained
  only `title`, but the response returned the whole post with the
  original `body` and `id` intact — the server merges the patch
  into the resource instead of replacing it.
- **DELETE returns 200 with an empty object.** No error, no
  "deleted" message — just `{}`. Empty-body success responses are
  common for DELETE operations.
- **The fake API does not persist changes.** A GET request for the
  same post after DELETE still returns the original resource.
  JSONPlaceholder simulates write operations but never modifies its
  data. On a real API the next GET would return 404. This is the
  main limitation of testing against a stub — always verify writes
  with a follow-up read when possible.

## Screenshots

-
-
-
-
-

## License

MIT
