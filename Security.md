# Security

Security is a top level requirement for us. 

## Auth

Authentication (who can access) and authorization (what they can access) is a core part of secure software. In order to achieve both high security and the flexibility to integrate into many environments we have invested heavily in our auth infrastructure.

### Authentication Strategies

Talk can provide authorization in one of three ways:

* interface with 3rd party providers (aka, Google, Facebook, Twitter) 
* interface with [existing servers](http://passportjs.org/docs/other-api) (aka, OAuth, SAML, custom APIs)
* act as it's own auth provider out of the box

Talk's auth system is built on [Passport](http://passportjs.org/), which has hundreds of strategies already developed and normalizes the custom integration process.

#### Auth via Providers

Extending Talk to integrate with another provider takes about 4 steps. See the existing code as an example. Specific auth knowledge is not required for standard interfaces.

1. Provide any needed keys (generally via environment vars)
1. Implement a [new Passport strategy](https://github.com/coralproject/talk/blob/d9f1c0521683d5f552f0de166ba5bd8104643b69/passport.js#L64)
1. Implement [routes for the redirect and callback](https://github.com/coralproject/talk/blob/ec746f1ba132c0848058e153f0e439483b3e85ac/routes/api/auth/index.js#L82)
1. Implement [front end UI](https://github.com/coralproject/talk/blob/d9f1c0521683d5f552f0de166ba5bd8104643b69/client/coral-sign-in/components/SignInContent.js#L19) and [redux flows](https://github.com/coralproject/talk/blob/9ecb95dc71eff3fa5109f980738bd415118c7dd5/client/coral-framework/constants/auth.js#L15).

#### Native Auth

Native auth works out of the box! 

### Authorization Roles

Talk is built on a role-based authorization architecture. 

The roles system is simple to extend. Roles are simply strings, so new roles can be created on the fly and used to secure individual or modular groups of endpoints.

Roles are stored in mongo with local user records. Redis is use to cache auth lookups.

All authorization occurs in Express Middleware, which runs before any Handlers or Models do. This ensures that unauthorized requests never make it to sensitive code.

## Data security

All sensitive information is hashed using bcrypt and salted before being stored.



