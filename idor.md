---
layout: note
title: IDOR (insecure direct object references)
date: 2026-12-01
summary: The app trusts an ID you send it and never checks the thing it points at is actually yours.
---

## In one sentence

An IDOR is when an application uses an identifier from the request to fetch or change an
object, and never checks that the person asking is allowed to touch that object.

## What it is

Almost every app looks things up by ID: `/invoices/1042`, `{"userId": 7}`,
`/download?file=report_1042.pdf`. That's fine on its own. The bug is the missing second
question. The server checks *who you are* (you're logged in) but not *whether this object
belongs to you*. Change `1042` to `1041` and you get someone else's invoice.

OWASP files it under **Broken Access Control** (number one on the Top 10), and the API version
of the list calls it **BOLA**, broken object level authorization. Same bug, different name.

Two flavours:

- **Horizontal:** you reach another user's data at your own privilege level (their invoice,
  their messages, their address).
- **Vertical:** the ID gets you something above your level (an admin-only record, another
  organisation's settings).

It isn't only about reading. The same missing check on `PUT`, `PATCH` or `DELETE` lets you
change or delete other people's things, which is usually worse.

## Why it keeps happening

- **Logged in gets mistaken for allowed.** Authentication answers "who is this?", while
  authorization answers "can they do *this*, to *this* object?". Middleware that checks the
  session makes the endpoint feel protected when only half the job is done.
- **Frameworks make the lookup one line.** `Invoice.findById(req.params.id)` is easy to
  write and reads as correct. The ownership check is an extra step nobody is forced to take.
- **The UI hides the link, so it feels safe.** If there's no button to another user's
  invoice, it's easy to forget the URL can simply be typed.
- **Checks are per endpoint, not per object.** `GET /invoices/:id` gets the check; the
  `DELETE` added later, the CSV export, or the mobile API version doesn't.
- **Random-looking IDs feel like protection.** UUIDs make guessing harder, but IDs leak:
  in URLs, shared links, JavaScript, API responses, logs. An unguessable ID is not a
  permission check.

## How to spot it

- **Use two accounts.** Make account A and account B. Do things as A, then replay A's
  requests with B's session (or the other way round). If B gets A's data, that's the bug.
  Burp's Autorize extension automates the replay.
- **Look for identifiers everywhere,** not just the URL path: query strings, JSON bodies,
  form fields, headers, cookies, GraphQL variables, WebSocket messages.
- **Try every method.** If `GET` is protected, try `PUT`, `PATCH` and `DELETE` on the same
  resource. Try older API versions (`/api/v1/` next to `/api/v2/`).
- **Watch the response, not just the status.** A `200` with an empty body, or a response
  whose length changes with the ID, can tell you an object exists even when it isn't shown.
- **Find IDs you weren't meant to see.** Other users' IDs often turn up in shared links,
  search results, notifications or front-end JavaScript.
- **Stay in scope.** Use your own test accounts, and don't sweep through ranges of real
  users' records. One proven example is enough for a report.

## How to fix it

Check ownership on the server, for every object, on every request. The cleanest way is to make
the lookup itself depend on who's asking, so a missing check can't happen:

```js
// vulnerable: anyone logged in can read any invoice by changing the id
app.get('/invoices/:id', requireLogin, async (req, res) => {
    res.json(await Invoice.findById(req.params.id));
});

// fixed: the query only ever looks inside the current user's invoices
app.get('/invoices/:id', requireLogin, async (req, res) => {
    const invoice = await Invoice.findOne({ _id: req.params.id, owner: req.user.id });
    if (!invoice) return res.sendStatus(404);
    res.json(invoice);
});
```

- **Put the rule in one place.** A shared policy or helper ("can this user do this action on
  this object?") beats remembering a check in fifty handlers.
- **Deny by default.** New endpoints should start locked and be opened deliberately.
- **Return 404 for "not yours" as well as "doesn't exist"** where you can, so the response
  doesn't confirm which IDs are real.
- **Test it like an attacker.** Write tests where user B asks for user A's things, for each
  method, and expect a refusal.
- **Random IDs are a bonus, not the fix.** They slow guessing down. They don't replace the check.

## Checklist

```
[ ] two accounts, replay A's requests as B
[ ] ids in path, query, body, headers, cookies, GraphQL, websockets
[ ] every method on the same resource: GET PUT PATCH DELETE
[ ] older API versions and mobile endpoints
[ ] exports, downloads, attachments, "share" links
[ ] response length/status differences for valid vs invalid ids
```
