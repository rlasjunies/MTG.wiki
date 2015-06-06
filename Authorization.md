# back-end
The authorization is controlled by roles and handled as a middleware.

## roles
The are defined in a JSON file `\api\authorization\roles.json`

## user
The roles of the user are defined in the property 'user.allowedRoles'

## middleware
The middleware to check is the user has got the role required to execute a route  'hasRole(role:string)' in the file '\api\authorization\authorization.ts'.
