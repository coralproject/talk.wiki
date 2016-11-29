Talk is designed to be extended. 

Our goal is that working in Talk will be familiar to those with experience with the underlying technologies and a broadly useful and smooth learning experience for those new to them.

## Front End

Talk's FE footprint consists of an Admin Interface (SPA) and Embeds that are dropped into clients' sites.

### Package Architecture

All source files for client apps live under the [/client](https://github.com/coralproject/talk/tree/master/client).

In this folder you will see a series of folders with the following convention:

`[author]-[admin|embed|plugin]-[?name]`

* Apps - standalone experiences, aka the Moderation Application (coral-admin)
* Embeds - elements designed to be delivered into other pages, Comment Stream (coral-embed-stream)
* Plugins - individual components use in Apps and Embeds

There is also a single coral-framework folder that contains functionality shared between other components, including _data transfer_, _auth bindings_ and _monitoring_.

### Extending Coral FE

Updating the standard coral components can be achieved by: 

1. copying them to a different namespace (aka: yourbrand-plugin-commentbox) 
1. changing the include to use your component at the top of the plugin or app file
1. updating the component

To create a new component, create a new folder and begin writing. Talk FE architecture puts no restrictions on coding style. Even using the libraries and frameworks of the Coral Components isn't necessary. We invite members of different communities to port Apps and Embeds into different frameworks.

If you would prefer, components can be published outside of the Talk repo and installed via package managers like any other package.

### Development flow: Linting, Testing, Building

* Natural development flow, all apps and embed bundles rebuilt and tested each time.
* At load time, decide which features we want to include. Easy to load custom features based on settings or at section/article/journalist/user levels.
* Easy to override coral’s default components or add new ones (through npm or in the repo).

#### npm commands


`npm build-watch` Build in "development mode", watch for changes and rebuild.

`npm build` Build all packages into the /dist directory for deployment.

`npm lint` Lint all files (both FE and Server).

`npm test` Run unit tests (both FE and Server).

### Deployment

The build process [creates bundles for each app and embed](https://github.com/coralproject/talk/blob/00858e467b7a5397eafec965ea9ae46899863c3d/webpack.config.dev.js#L9).

Talk Server [serves Embeds*](https://github.com/coralproject/talk/tree/master/routes/embed) and [apps](https://github.com/coralproject/talk/tree/master/routes/admin).* Updates are available upon refresh after each build.

Bundles can also be pushed to static file servers / CDNs for scale with minor adjustments.

(* - we have decided to serve static assets through our app server as it allows us to pre-populate our front ends with data. In the future we will render html server-side.)