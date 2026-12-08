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

## Collection

The Postman collection with all requests from this repository is
included: [`jsonplaceholder-patch-delete.postman_collection.json`](jsonplaceholder-patch-delete.postman_collection.json).

To use it:
1. Open Postman → Collections → Import.
2. Select the JSON file.
3. All requests (GET, PATCH, DELETE) are ready to run.

## Screenshots

-<img width="3440" height="1440" alt="screenshotsdelete-post-request png" src="https://github.com/user-attachments/assets/619c78a8-10df-48a6-ac06-4e7f5460309c" />

-<img width="3440" height="1440" alt="screenshotsdelete-post-response png" src="https://github.com/user-attachments/assets/102137f8-4fb6-4dda-9285-665fc8f078eb" />

-<img width="3440" height="1440" alt="screenshotsget-post-after-delete png" src="https://github.com/user-attachments/assets/bb7dc12e-a201-4fc0-8fd9-4f9278659a97" />

-<img width="3440" height="1440" alt="screenshotspatch-post-request png" src="https://github.com/user-attachments/assets/bd74a3b1-2df1-483c-a139-9e7d0cd44e2b" />

-<img width="3440" height="1440" alt="screenshotspatch-post-title png" src="https://github.com/user-attachments/assets/c855507b-c220-4640-81e3-f3a01e52d70e" />


## License

MIT
