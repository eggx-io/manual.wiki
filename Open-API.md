# Using the eggX Open API

This wiki page will guide you through using the open API to most eggX resources. This API is "open" in a non-general way; the API is only accessibly by current or past eggX members.

## Gearing up to connect to the API

To connect to the API, you will need at least 1 of the following:

- a server with an assigned machine-to-machine API key
- Both of the following:
  1. your eggX ID
  2. a browser capable of storing cookies

### Obtaining an API key

In most use cases with the eggX API, you'll be making your requests from a browser application but in some cases you might need a server to act as a middleman between the eggX servers and yourself. To obtain an API key, send an email to security@eggx.io detailing exactly why you want to use the Open API via a server (don't forget to include your full name and eggX ID in the email).

If your request is accepted, you will be given an API key that is tied to your eggX ID. That key will have a scope granting you access to as many resources as we choose to grant to you. If your request is denied, not to worry. It's likely that your intended use of our resources didn't properly align with our policies. You're free to change your approach and try again.

#### Things to note

- _The likelihood of successfully receiving an API key is slim_
- We try to keep tight grips on how our resources are used. If you're unable to receive an API key, try another approach that doesn't require a server endpoint.
- Your API key will expire after 8 months. This is by design, you will be notified prior to the expiration date when you can submit a new request.

### Caveats using the Open API

- You will not be able to post anything through the API. That is, you will not be able to alter our resources in any way
- Each connection is rate-limited, which means that you will only be able to make a certain number of requests each minute
- Vulnerable information (including names, addresses, contact URLs) is redacted from all requests
- Requests go through a proxy that monitors which requests are made and by whom
- Search requests for data are capped at an arbitrary amount

## Connecting to the Open API

...

## API Reference

### /open/fetch

This entrypoint is for retrieving individual documents using [ObjectIds](https://docs.mongodb.com/manual/reference/method/ObjectId).

| endpoint | resource | description |
|----------|----------|-------------|
| `/domain/:id` | Domain | [Domains](https://github.com/eggx-io/manual#project-domains) are used in projects to categorize them |
| `/draft/:id` |
| `/event/:id` |
| `/group/:id` |
| `/draft/:id` |
| `/draft/:id` |


