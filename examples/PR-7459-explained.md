# PR #7459 — Keep generating ETags when a response sets Transfer-Encoding

| | |
|---|---|
| **Repository area** | Express (Node.js web framework), the `res.send()` method in `lib/response.js` and its test file |
| **Change type** | Bug fix (regression introduced by an earlier fix) |
| **Source → target** | A handler that calls `res.send()` after setting `Transfer-Encoding` → the HTTP response headers the client receives |
| **Status** | Merged. Base `023767fe` on `master`, head `b9d2d1ff`, merge commit `9a34acf0`. One commit, 21 additions, 4 deletions, two files |

> *When a handler sets a `Transfer-Encoding` header and then calls `res.send()`, Express again computes the body length and generates an ETag, while still refusing to add a `Content-Length` header.*

---

<details>
<summary><h2 style="display:inline">1. Concepts you need first</h2></summary>

<details>
<summary><strong>HTTP responses and message framing</strong></summary>

#### The idea

- An HTTP response is a status line, a block of **headers**, and a **body**. Because the connection stays open after the body, the client needs a rule that tells it where the body ends, and HTTP calls that rule **message framing**. The two common framing rules are a `Content-Length` header (the body is exactly this many bytes) and chunked transfer coding (the body arrives in pieces, and a final empty piece marks the end).

#### Why it exists

- Without framing, a client reading from a persistent connection could not tell whether the response had finished or whether more bytes were still on the way. Choosing the framing rule is the server's job, and every response must use one of them, never a contradictory mix.

#### Example

- A server sends `Content-Length: 5` followed by the five bytes `hello`, and the client stops reading after byte five. Another server sends `Transfer-Encoding: chunked` and then `5\r\nhello\r\n0\r\n\r\n`, and the client stops when it reads the zero-length chunk. Notice that the first server had to know the length before sending, while the second did not, and keep that difference in mind for the next sections.

</details>

<br>

<details>
<summary><strong>Content-Length versus Transfer-Encoding</strong></summary>

#### The idea

- **`Content-Length`** announces the exact byte size of the body up front. **`Transfer-Encoding: chunked`** says the size is not known yet, so the body is sent as a series of length-prefixed chunks. The HTTP specification forbids sending both headers in one response, because two framing rules could disagree and that disagreement is a known request-smuggling risk.

#### Why it exists

- Chunked encoding lets a server start sending before it has produced the whole body, which suits streamed or generated output. The length header suits bodies that are already in memory. The rule that you may not combine them protects proxies in the middle from misreading where one response ends and the next begins.

#### Example

- A handler streams a large report and sets `Transfer-Encoding: chunked`. If the framework also added `Content-Length: 5000` and the real body turned out to be 5,200 bytes, a proxy could cut the response at byte 5,000 and treat the last 200 bytes as the start of another response. The fix for this exact danger is the earlier change this PR builds on, and you will meet it in section 3.

</details>

<br>

<details>
<summary><strong>ETags and conditional requests</strong></summary>

#### The idea

- An **ETag** (entity tag) is a short fingerprint of a response body, sent in the `ETag` response header. On the next request the client sends it back in `If-None-Match`, and if the fingerprint still matches, the server answers `304 Not Modified` with no body. A **weak** ETag, written with a `W/` prefix, says "equivalent content" rather than "byte for byte identical".

#### Why it exists

- It saves bandwidth. A browser that already holds the current version of a page does not need to download it again, and the server only has to prove nothing changed. Without ETags, every repeat request would re-send the full body.

#### Example

- Express answers a request for `/` with body `hello` and `ETag: W/"5-qvTGHdzF6KLavt4PO0gs2a6pQ00"`. The `5` is the body length and the rest is a hash of the content. The client repeats the request with `If-None-Match: W/"5-qvTG..."`, the fingerprint matches, and Express replies `304` with an empty body. This is the exact tag the new test in this PR asserts.

</details>

<br>

<details>
<summary><strong>How Express builds a response with res.send()</strong></summary>

#### The idea

- **Express** is the most widely used web framework for Node.js, and `res.send(body)` is the method handlers call to reply. It picks a `Content-Type` for the body, works out the body length, sets `Content-Length`, generates an ETag, checks whether the client's copy is still fresh (answering `304` if so), strips headers that make no sense for `204` and `304` replies, and finally writes the response.

#### Why it exists

- It gives every handler sensible HTTP behavior for free, so a one-line `res.send('hello')` still produces correct framing and caching headers. The cost is that several steps depend on each other, and the order of those steps matters.

#### Example

- You write `res.send('hello')`. Express sets `Content-Type: text/html; charset=utf-8`, computes a length of 5, sets `Content-Length: 5`, and uses that length and the content to produce the `ETag`. The thing to notice is that the ETag step is guarded by whether a length was computed, which is exactly where this PR's bug lived.

</details>

<br>

<details>
<summary><strong>Glossary</strong></summary>

#### The idea

- This table lists the terms from the code and the PR that you will need while reading the rest of the document.

#### Why it exists

- Several of these names are short and look alike, so one place to check avoids guessing which one a sentence means.

#### Example

| Term | Meaning |
|---|---|
| `res.send` | Express method that writes the response body and sets related headers |
| `Content-Length` | Header giving the exact body size in bytes |
| `Transfer-Encoding` | Header naming how the body is transferred, usually `chunked` |
| ETag | Fingerprint of the body used for conditional requests |
| `etagFn` | The app-level function that computes the ETag, set through the `etag fn` setting |
| `generateETag` | Local flag in `res.send` that is true when Express should compute an ETag |
| `len` | Local variable holding the computed body length |
| `req.fresh` | True when the client's cached copy matches the response, so a `304` is enough |
| Weak ETag | An ETag prefixed with `W/` meaning "semantically the same" |
| Chunked | Transfer coding that sends the body in length-prefixed pieces |

</details>

> **<ins>Key point</ins>:** `Content-Length` and `Transfer-Encoding` must never appear together, but the body length is still useful for other work, and in `res.send` the ETag depends on that length.

</details>

---

<details>
<summary><h2 style="display:inline">2. The problem in general terms</h2></summary>

<details>
<summary><strong>The situation</strong></summary>

#### The situation

- You have a function that builds an HTTP response and fills in several headers automatically. Some of those headers are derived from the same intermediate value, such as the size of the body, and each derived header has its own rule for when it may be added.

#### What goes wrong without a plan

- If one rule is implemented by skipping the shared calculation entirely, every other header that depends on the calculation silently disappears too. Nothing fails loudly, the response is simply missing a header.

#### Example

- A function computes `size`, then adds header A if `size` exists and header B only if the caller has not opted out. If you "opt out of B" by skipping the whole block that computes `size`, header A vanishes as well, even though the opt-out was only about B.

</details>

<br>

<details>
<summary><strong>The challenges</strong></summary>

#### Coupled guards

- A condition written to protect one output often wraps code that produces other outputs. For example, an `if (!optedOut)` placed around both the calculation and the header assignment removes the calculation for callers who only wanted to skip the assignment.

#### Silent regressions

- A header that is missing produces no error, only slower behavior later. A response without an ETag still works, but every repeat request now downloads the full body, so the problem shows up in bandwidth graphs and not in test failures.

#### Missing coverage for the combination

- Tests usually check each feature alone. The case where two features meet, such as a length guard plus ETag generation, is exactly the one nobody wrote a test for, so the earlier fix passed its own test and still broke something nearby.

</details>

<br>

<details>
<summary><strong>Common approaches</strong></summary>

#### The idea

| Approach | How it works | Trade-off |
|---|---|---|
| Narrow the guard | Compute the shared value always, and guard only the single output that must be skipped | Smallest change, keeps every other output |
| Split the function | Move the shared calculation into its own helper called by each output | Cleaner, but a bigger refactor for a small bug |
| Duplicate the calculation | Recompute the value inside each branch | Easy to write, easy to let the copies drift apart |
| Add a combination test | Assert the full header set for the case where two features meet | Does not fix anything alone, but stops the bug from returning |

#### Why it exists

- The first and last approaches together give the best return for a small bug, which is what this PR does.

#### Example

- In the narrow-guard approach, the calculation moves outside the condition and only the `set` call stays inside it, so the opt-out affects exactly one header.

</details>

> **<ins>Key point</ins>:** A guard should wrap only the output it protects, never the shared computation that other outputs depend on, and the case where two features meet needs its own test.

</details>

---

<details>
<summary><h2 style="display:inline">3. Description of the PR</h2></summary>

<details>
<summary><strong>Goal of the PR</strong></summary>

#### What it sets out to do

- The PR repairs a regression. An earlier commit, `18e5985b` (from PR #4893), stopped Express from adding `Content-Length` to responses that already had a `Transfer-Encoding` header. That was correct, but it also stopped Express from computing the body length for those responses, and the PR description says this is why they stopped getting an ETag.

#### Why it needed a fix

- The ETag step only runs when a length was computed. Since the earlier fix skipped the length, responses using `Transfer-Encoding` lost automatic ETags and with them the ability to answer repeat requests with `304`.

#### What to expect

- After the PR, those responses again carry an ETag, and still carry no `Content-Length`.

</details>

<br>

<details>
<summary><strong>Always compute the body length</strong></summary>

#### What the change does

- In `res.send`, the length calculation block used to be guarded by `chunk !== undefined && !this.get('Transfer-Encoding')`. The guard is now only `chunk !== undefined`, so the code always measures the body: a Buffer by its size, a small string by its byte length, and anything larger or needing an ETag by converting to a Buffer first.

#### Why it is done this way

- The length is an input to more than one later step, so it must not depend on whether a header will be set. The old guard removed the length for a reason that only concerned one header.

#### Concrete effect

- For `res.send('hello')` with `Transfer-Encoding: chunked`, `len` is now 5 instead of undefined, and because an ETag is wanted the string is converted to a Buffer once, so the ETag function receives it directly.

</details>

<br>

<details>
<summary><strong>Guard only the Content-Length header</strong></summary>

#### What the change does

- The `Transfer-Encoding` check moved down so that it wraps only the line `this.set('Content-Length', len)`. The explanatory comment moved with it, so the reason for the check now sits next to the one line it protects.

#### Why it is done this way

- The specification forbids the two headers together, so the check itself is still needed. Narrowing it keeps that protection exactly as before while removing the side effect on the length.

#### Concrete effect

- A response with `Transfer-Encoding: chunked` still leaves without `Content-Length`, which the new test checks explicitly. A response without that header still gets `Content-Length: 5` as always.

</details>

<br>

<details>
<summary><strong>A regression test for the combination</strong></summary>

#### What the change does

- The PR adds the test `should still generate an ETag` to the `res.send` tests. It sets `Transfer-Encoding: chunked` on the response, calls `send('hello')`, and then asserts four things: no `Content-Length`, a `Transfer-Encoding` header, the exact ETag `W/"5-qvTGHdzF6KLavt4PO0gs2a6pQ00"`, and a `200` response with body `hello`.

#### Why it is done this way

- The earlier fix had a test for the missing `Content-Length` but none for the ETag, so the break went unnoticed. This test covers the place where the two features meet.

#### Concrete effect

- If anyone reintroduces the coupled guard, this test fails on the ETag line, which is the line that would have caught the original regression.

</details>

<br>

<details>
<summary><strong>How the changes work together</strong></summary>

#### The flow

- `res.send` now measures the body first, then decides on each header separately: `Content-Length` only when there is no `Transfer-Encoding`, and the ETag whenever a length exists and none was set by the handler.

#### Why they depend on each other

- The ETag step reads `len`, so the first change feeds it, the second change keeps the framing rule intact, and the test locks both in.

#### What a client notices

- A client of a chunked response sees an `ETag` header again and can use `If-None-Match` to get `304` replies *(inferred from the unchanged freshness check, which runs after the ETag step)*.

</details>

</details>

---

<details>
<summary><h2 style="display:inline">4. What existed, what was missing, and what this PR adds</h2></summary>

<details>
<summary><strong>Automatic ETags for responses with Transfer-Encoding</strong></summary>

#### What exists today

- For every `res.send` call, Express checks whether the handler already set an ETag, and if not and the app has an ETag function, it computes the body length, builds the ETag from the body, and sets the header. This flow is unchanged for ordinary responses.

#### What was missing

- After commit `18e5985b`, a response that already had `Transfer-Encoding` skipped the length block, so `len` stayed undefined and the ETag step, which requires a length, was skipped too. An operator would have noticed that those responses stopped carrying an ETag and that clients re-downloaded them on every request, with no error anywhere.

#### What this PR adds

- It moves the length calculation out of the `Transfer-Encoding` condition, so the ETag step sees a length again. The ETag function, the `etag fn` setting and the freshness check are untouched.

</details>

<br>

<details>
<summary><strong>Not sending Content-Length with Transfer-Encoding</strong></summary>

#### What exists today

- Since `18e5985b`, Express leaves `Content-Length` off any response that has a `Transfer-Encoding` header, to avoid the forbidden header combination.

#### What was missing

- Nothing was missing for this behavior. It was achieved by the wrong mechanism, skipping the entire block, which is what caused the ETag problem.

#### What this PR adds

- The same behavior by a narrower mechanism: the check now wraps only the `set('Content-Length', ...)` call. The observable result for `Content-Length` is identical before and after.

</details>

<br>

<details>
<summary><strong>Who is affected and the core idea</strong></summary>

#### Who is affected

- Applications that set `Transfer-Encoding` themselves before calling `res.send`, for example handlers that proxy or stream-like responses, and their clients and caches. Handlers that never set that header are not affected.

#### The core idea

- A guard belongs on the single output it protects. Here that means the length is always computed and only the `Content-Length` header is conditional.

#### What stays the same

- The rule that the two headers never appear together, ETag generation for other responses, the `304`, `204` and `205` handling, and the `HEAD` behavior.

</details>

</details>

---

<details>
<summary><h2 style="display:inline">5. Before and after</h2></summary>

<details>
<summary><strong>The sample</strong></summary>

#### The scenario

- A handler sets `Transfer-Encoding: chunked` and replies with `res.send('hello')`. This is the case used by the PR's new test *(the header values below are taken from that test)*.

#### The input fields

| Field | Value | Meaning |
|---|---|---|
| Body | `hello` | The text passed to `res.send` |
| `Transfer-Encoding` | `chunked` | Set by the handler before `send` |
| `ETag` set by handler | none | So Express should generate one |
| App `etag fn` | default weak ETag function | Computes the fingerprint |

#### Where the data ends up

- In the response headers of a `200` reply, with the body `hello` sent as chunks.

</details>

<br>

<details>
<summary><strong>Before this PR</strong></summary>

#### What happened

- The `Transfer-Encoding` guard skipped the length block, so `len` stayed undefined, and the ETag step was skipped because it requires a length.

#### The resulting state

```text
HTTP/1.1 200 OK
Transfer-Encoding: chunked
Content-Type: text/html; charset=utf-8
(no Content-Length)
(no ETag)
```

#### What the client saw

- A correct response with no ETag, so a repeat request could never be answered with `304`.

</details>

<br>

<details>
<summary><strong>After this PR</strong></summary>

#### What happens

- `len` is computed as 5, the ETag function runs on the body, and the `Transfer-Encoding` check stops only the `Content-Length` assignment.

#### The resulting state *(constructed from the code and the test)*

```text
HTTP/1.1 200 OK
Transfer-Encoding: chunked
Content-Type: text/html; charset=utf-8
ETag: W/"5-qvTGHdzF6KLavt4PO0gs2a6pQ00"
(no Content-Length)
```

#### Notes

- The ETag value is the one the PR's test asserts. The header list is my reconstruction of the response from the code, not captured output.

</details>

<br>

<details>
<summary><strong>Scenarios</strong></summary>

#### The variants

| Scenario | What changes upstream | What the code does |
|---|---|---|
| No `Transfer-Encoding`, string body | Ordinary reply | Sets `Content-Length` and the ETag, as before |
| `Transfer-Encoding: chunked`, string body | Handler set the header | No `Content-Length`, ETag generated (the fix) |
| `Transfer-Encoding` set, handler also set `ETag` | Handler supplied its own tag | Keeps the handler's ETag, no `Content-Length` |
| `Transfer-Encoding` set, body undefined | `send()` with no body | Skips the length block, no ETag, as before |
| Status 204 or 304 | Empty-body status | Removes `Transfer-Encoding` and `Content-Length` afterwards, as before |

#### Why these matter

- They show that only the combination of `Transfer-Encoding` and a present body changes behavior.

#### Failure case

- If the ETag function returns nothing, no `ETag` header is set, which has always been the case.

</details>

</details>

---

<details>
<summary><h2 style="display:inline">6. Worth knowing</h2></summary>

<details>
<summary><strong>Behavior</strong></summary>

#### Conditional requests

- Responses with `Transfer-Encoding` can now reach the freshness check with an ETag, so a matching `If-None-Match` produces a `304` with the transfer headers removed *(inferred from the code that follows the ETag step)*.

#### Performance

- The body is now measured for these responses too, and a string that needs an ETag is converted to a Buffer. For very large bodies that is extra work, the same work every other `send` call already does.

#### Open question

- The PR does not say which Express release shipped the regression, so I did not state one.

</details>

<br>

<details>
<summary><strong>Configuration</strong></summary>

#### New settings

- The PR adds no settings or flags. It only changes the order of existing steps inside `res.send`.

| Name | Default | Effect |
|---|---|---|
| `etag` / `etag fn` (existing) | weak ETags on | Still decides whether an ETag is generated |

#### Handler-set ETags

- A handler that sets its own `ETag` is unaffected, because the generation flag stays false in that case.

</details>

<br>

<details>
<summary><strong>Deployment and testing</strong></summary>

#### Rollout

- It is a library fix with no migration. The change ships with the next release that includes it *(inferred)*.

#### Test coverage

- One new test in the `res.send` tests covers the case. I did not run the suite, and the PR shows no run output beyond its merged status.

#### Other facts

- The PR touches two files and has a single commit, so reading the net diff is the same as reading the commit.

</details>

</details>
