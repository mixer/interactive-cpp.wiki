Authorization to Mixer is different depending on where your game is running.

The C++ SDK takes an authorization token as a parameter to the `interactive_open_session` function. You are free to supply either of these tokens:
* An Xbox Live token
* A Mixer OAuth token in the bearer header format, e.g. `"Bearer <token>"`

If you want to obtain a Mixer [OAuth](https://oauth.net/2/) token you can do so using the provided authorization helper functions. At a high level the order of operations to do this are as follows.
1. Using your Client ID (obtained [here](https://mixer.com/lab/oauth)), request a `shortCode` from Mixer using the `interactive_auth_get_short_code` function.
2. If you are on a platform where you can open a web browser or your engine has an embedded browser you can open `https://www.mixer.com/go?code=<shortCode>` which will allow them to either deny or approve the request. Meanwhile your code can wait on this response using the `interactive_auth_wait_short_code` function.
3. If the function succeeds, the populated buffer is now a json blob that can be used to refresh access when necessary. Consider this blob a user secret and if you are going to store it please encrypt it whether you are storing it locally or remotely.
4. Now the authorization header string that should be passed to `interactive_open_session` can be parsed from the json blob using the `interactive_auth_parse_refresh_token` function. For future sessions, your code should check if the token needs to be refreshed using the `interactive_auth_is_token_stale` function and if so, call `interactive_auth_refresh_token` to get a new json blob that replaces the previous one.