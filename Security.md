# Security

## Providers

Talk can provide authorization in one of three ways:

* interface with 3rd party providers (aka, Google, Facebook, Twitter) 
* interface with [existing servers](http://passportjs.org/docs/other-api) (aka, OAuth, SAML, custom APIs)
* act as it's own auth provider out of the box

Talk's auth system is built on [Passport](http://passportjs.org/), which has hundreds of strategies already developed and normalizes the custom integration process.

### Auth via Providers

Extending Talk to integrate with another provider takes about 4 steps. See the existing code as an example. Specific auth knowledge is not required for standard interfaces.

1. Provide any needed keys (generally via environment vars)
1. Implement a [new Passport strategy](https://github.com/coralproject/talk/blob/d9f1c0521683d5f552f0de166ba5bd8104643b69/passport.js#L64)
1. Implement [routes for the redirect and callback](https://github.com/coralproject/talk/blob/ec746f1ba132c0848058e153f0e439483b3e85ac/routes/api/auth/index.js#L82)
1. Implement [front end UI](https://github.com/coralproject/talk/blob/d9f1c0521683d5f552f0de166ba5bd8104643b69/client/coral-sign-in/components/SignInContent.js#L19) and [redux flows](https://github.com/coralproject/talk/blob/9ecb95dc71eff3fa5109f980738bd415118c7dd5/client/coral-framework/constants/auth.js#L15).

### Native Auth

Native auth works out of the box! 


