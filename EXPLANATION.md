# Explanation

## What was the bug?

The `Client.request()` method in `app/http_client.py` failed to refresh the OAuth2 token when `oauth2_token` was a plain dictionary instead of an `OAuth2Token` instance. This caused API requests to be sent without an `Authorization` header.

## Why did it happen?

The refresh condition used `not self.oauth2_token` to detect a missing token. A non-empty dictionary is truthy in Python, so this check evaluates to `False` for dict tokens. The second part of the condition (`isinstance(self.oauth2_token, OAuth2Token) and self.oauth2_token.expired`) also evaluates to `False` because a dict is not an `OAuth2Token` instance. As a result, the entire condition is `False`, the refresh is skipped, and since the dict also fails the `isinstance` check on the header-setting line, no `Authorization` header is added.

## Why does the fix solve it?

Changing `not self.oauth2_token` to `not isinstance(self.oauth2_token, OAuth2Token)` ensures that any value that is not a proper `OAuth2Token` instance — including `None`, dicts, and other unexpected types — triggers a token refresh. This is the smallest possible change (one line) that correctly handles all non-`OAuth2Token` values.

## One realistic edge case the tests don't cover

The tests don't cover network failure during `refresh_oauth2()`. In production, the refresh call could raise a connection error or return an invalid token, leaving `oauth2_token` in a broken state. The current code assumes refresh always succeeds.
