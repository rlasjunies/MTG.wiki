# back-end

## authentication check
The authentication check is done in a middleware 'authenticationCheck' from the file '\auth\localAuth.ts'.

The authentication checks:
* the correctness of the token ( decoding it )
* if it does not expired
* find the user user profile and attached it to 'req.user'

If the authentication failed, the route chain is stop and an error is returned.

# front-end