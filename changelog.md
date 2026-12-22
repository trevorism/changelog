## 0.5.0

Verify access and session tokens with the shared `TokenVerifier` (micronaut-utility-beans 2.3.0 and micronaut-ui-auth
1.3.0): RS256 tokens signed by a key in auth's published key set are accepted alongside legacy HS512 tokens, which
still need `signingKey`.

Upgrade datastore-client to 4.2.1 and gradle-acceptance-plugin to 3.0.2.

## 0.4.0

Serve the shared auth routes so the header bar can sign people in and out here.

## 0.3.0

Fix security model.

## 0.2.0

The changelog initial list.

## 0.1.0

Initial release