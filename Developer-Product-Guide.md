> The "developer guide" portion should describe the internal structure of your system in intermediate depth, as though for a professional engineer taking over your project. Help them to understand how the system is put together, in an orderly and compact description, without getting mired in lowest-level details. The document should provide a good working description of the system and its implementation, but not a line-by-line walkthrough of the code. This also is the place where you acknowledge the software systems that you used but did not create.

TigerTrade is implemented as a single page application with standard frontend and backend connection.

# Developer Installation

We assume that you have installed and configured [Go](golang.org) and [NPM](https://www.npmjs.com), and have access to our repository. (Further, we make no guarantees about operating systems besides macOS and Linux, as our team exclusively used those operating systems.) Then to install, run:

```sh
$ go get github.com/casey-chow/tigertrade          # this downloads the code into the correct directory
$ cd $GOPATH/src/github.com/casey-chow/tigertrade
$ make dev                                         # prepare a development environment
$ make install                                     # install all dependencies
```

From here, make sure that you have a proper `.env` file, either by copying and configuring `.env.example` or by adding one given to you. Then, in one terminal, run:
```sh
$ make serve                 # this starts an auto-reloading development api server
```
and in another terminal, run:
```sh
$ make serve-client          # this starts an auto-reloading frontend server
```

From there, your browser should automatically open the main page for development.

## Useful Utilities

The following commands can be run from the project root, and should prove useful to a developer:

**Server**

```
make install       Install all dependencies
make build         Builds the server
make docs          Starts a server for docs
make serve         Runs a hot-reloading server for development
make test          Runs the test suite once
make test-watch    Runs a pretty testing server for the API code
```

**Client**
```
yarn start         Runs an auto-reloading dev server for the frontend
yarn build         Builds and bundles the client code
yarn test          Runs the test suite for the client
```

**Both**
```
make dev           Creates a development environment
make clean         Removes all temporary files
make purge         Uninstalls all dependencies, removes temp files
```

# Architecture

## Service Architecture

We found in practice that one of the most effective ways of reducing code written and app configuration is to smartly employ external hosted services.

**[Heroku](http://heroku.com/)**: This is used to actually host the application (both the frontend and the backend). Our Heroku configuration is set up with a staging and production app for both our staging and production servers (the staging server, with dummy data, is available at [https://stage.tigertra.de](https://stage.tigertra.de)). Per industry practice, secret information used is stored as environment variables in the platform. Heroku also provides us with managed Postgres databases, of which we have one for staging, and one for production.

**[Cloudflare](http://cloudflare.com)**: We use Cloudflare for speed optimizations and DNS--this allows us to perform over-the-wire compression, asset caching, and content distribution. Cloudflare is set to reset all its caches whenever we deploy a new version of the site to production (see "Building and Deploying").

**[Amazon S3](http://aws.amazon.com)**: Amazon's Simple Storage Service provides a simple way to store user-uploaded images. For security and cost-cutting, we set the service to delete images after a year, which is generally more than enough time for the listing the image is attached to to be sold. Storage is incredibly cheap nowadays, and because of resizing we expect very little cost from this platform.

**[Smartlook](http://smartlook.com)**: To understand usage, we knew that Google Analytics woud largely be useless for such a small user base, so we instead used Smartlook, which allows us to get a screencast of every user's usage of our site.

**[Sentry](sentry.io)**: Sentry is an excellent error handling tool, which is very useful for catching problems in production. We use it to track errors that may occur while running the app.

**[SendGrid](sendgrid.com)**: We use SendGrid to send our emails. Each of the emails we send through the site are done using [Transactional Templates](https://sendgrid.com/solutions/transactional-email-templates/) sent through the backend.

## Database Architecture

Our database consists of the following tables:

TK PERRY

## Repository Architecture

The project repository itself is architected with the following folder structure:

```
client/src/         client application code
server/             server code
hooks/              useful development hooks, installed using make dev
node_modules/       Javascript dependencies
vendor/             Go dependencies
```

We found that we are able to keep both client and server in the same repository, and thus sync any changes to them in revision control, by deploying to Heroku with different configurations for frontend and backend servers--essentially, the frontend server will ignore backend code and vice versa, allowing both of them to play together nicely. 

## Security

We aim for Security by Simplicity--that is, taking simple approaches to development that make it as obvious as possible whether we have security issues. Here, we detail our defenses against common attacks on web applications.

**Cross-Site Scripting**: Our architecture does no server-side HTML rendering, and since React doesn't ever parse the data it receives as HTML, our site is inherently XSS-resistant as long as everything we do is rendered using React (which we believe it is).

**Cross-Site Request Forgery**: We prevent CSRF attacks using the [Origin and referrer headers](https://www.owasp.org/index.php/Cross-Site_Request_Forgery_(CSRF)_Prevention_Cheat_Sheet#Verifying_Same_Origin_with_Standard_Headers), which both easy to implement in a RESTful API and effective against these attacks. This check is implemented as a [middleware](https://github.com/casey-chow/tigertrade/blob/master/server/main.go#L73) in our server and so is taken care of automatically for any request the server receives. Put simply, the middleware checks whether the origin header is valid, then if the referrer header is valid, and rejects the request with a `403 Forbidden` if both are invalid. (It does allow the request if there are no such headers, however. This runs against the OWASP guidelines but is useful for debugging, and at if a user's browser can be hijacked such that it wouldn't send the mandatory Origin and Referer headers, which cannot be modified by Javascript, period, we assume that the user's system is too compromised for _any_ server-side logic to filter out invalid requests without CAPTCHAs or risk analysis.)

**SQL Injection**: We prevent SQL injection by using [prepared statements](https://en.wikipedia.org/wiki/Prepared_statement) in our SQL queries. This is handled automatically by our SQL generation library, Squirrel. At no point do we string concatenate or interpolate SQL off of user-provided values, and so there should be no vulnerability (at least in our code) to SQL injection.

**Resource Overload**: This is not an issue for client-side since we don't pay for the client resources and a single client being slow doesn't affect other users. On the server, since Go is an inherently fast language, and Cloudflare offers DoS protection, attempting to perform any abuse of our site to take it down would likely fail. Further, users can only add content once authenticated and their identities on the site are linked with real identities, disincentivizing such attacks. 

Finally, rather than trying to secure the system against abusive use for images, we decided to set up our storage to log who uploads what image and delete images after a year. We have notifications set up if the amount
stored exceeds a certain threshold, and can restrict photo uploads from there. We also reduce photo usage by resizing and compressing all photos. Additionally, we validate the filetypes of the uploaded images by magic number rather than by extension, and modify the images before storing them, so sending poisoned photos would be very difficult.

## Frontend-Backend Communication

We expose a simple [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) API for our frontend to consume. Importantly, our frontend and backend servers are separate--the frontend server simply sends bundled frontend code, while the backend server simply serves an API. This allows us to use CAS, which is whitelisted for `*.herokuapp.com`, without exposing an ugly Heroku subdomain as our site URL, and simplifies our backend.

This, however, means that we need to enable [cross origin resource sharing](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing), a technology used to work around the [same origin policy](https://en.wikipedia.org/wiki/Same-origin_policy). The URL for the server and client to communicate with one another are encoded in environment variables in their Heroku configurations, so that the client knows where to send its requests, and the server knows what client origins to expect.

## Backend Architecture

Our architecture is built in Go using the default [net/http](https://golang.org/pkg/net/http/) package and [httprouter](https://github.com/julienschmidt/httprouter), a high-performance router for net/http. We use [Negroni](https://github.com/urfave/negroni) for middleware, which allows us to modify the request and responses for all handlers, say, for example, to block potential CSRF attacks. On the data end, rather than relying on an ORM we make manual requests to the database using the [pq](https://github.com/lib/pq) driver for Postgres and the [Squirrel](https://github.com/Masterminds/squirrel) SQL generator. (Data validation largely occurs at the database level, rather than at the application server.) For authentication, we manually forked and modified an existing [CAS library](https://github.com/TheGuyWithTheFace/cas) for our needs.

In general, our architecture favors composition of small, stable packages rather than any monolithic framework. 

The server code is organized loosely in the [MVC pattern](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller), without the views, since the frontend takes care of the view, so we can just render out the data as JSON. More applicably, every (non-helper) function in the folder represents the handler for a path that is dispatched by the router as necessary.

```
database.sql       a dump of the database schema, used to track the database schema to the code that expects it
emails.go          hooks for sending emails
helpers.go         useful heleprs for controllers
listings.go        CRUD operations and starring for listings
main.go            entrypoint, includes initializers and middleware
photos.go          http handler for uploading photos
router.go          route to controller mappings
savedsearches.go   CRUD operations for watched searches
seeks.go           CRUD operations for seeks
users.go           user login, logout, and login check
```

Each non-helpers file in `server` has a corresponding file in `server/models` that handles making requests to the database and web services, with the exception of `photos.go`, where the upload logic was simple enough as not to warrant a model.

### CRUD Handlers

Each of the main datatypes have some subset of the create-read-update-delete operation handlers, as defined and named below. All handlers should return HTTP-compliant [response status codes](https://tools.ietf.org/html/rfc7231#section-6), and further descriptions are available. 

- `ReadDatatypes`: read multiple of the datatype, potentially filtered by query parameters
- `ReadDatatype`: reads the specified datum
- `CreateDatatype`: creates the specified datum, and return it
- `UpdateDatatype`: updates the specified datum
- `DeleteDatatype`: deletes the specified datum

### Custom Handlers

We try to avoid custom handlers and push for resourceful routing whenever possible to reduce the number of design decisions we need to make. Here are important custom handlers that handle key functionality:

`CreatePhoto` in `photos.go` receives a photo, resizes it (using the [imaging](https://github.com/disintegration/imaging) library), uploads to S3, and returns the URL of the uploaded photo. Note that it stores the user that uploaded the photo in the object name in S3, for accountability reasons.

`ContactListing` and `ContactSeek` in `emails.go` sends a contact email to the owner of a listing or seek, and notifies the user of this email. The template is set using Sendgrid transactional templates.

`UpdateListingStar` in `listings.go` sets whether the user favorited a listing. This is implemented by adding or removing a row to the `listings-stars` gerund table. 

`GetCurrentUser` in `users.go` returns with the profile of the current user. Creates the user if they do not yet exist. (This is secure because we are using CAS as our source of truth, not the user.)

`RedirectUser` in `users.go` does one of two things:
    - If logged in, redirects back to the given redirect URL (sanitizing for validity and correct host origin).
    - Otherwise, redirects to CAS login with the proper parameters.

`LogoutUser` in `users.go` does one of two things:
    - If logged out, redirects to the root of the page.
    - Otherwise, redirects to CAS logout with the proper parameters.

### Middleware

All middleware is defined in `server/main.go`. Below is a brief summary of what each middleware does:

- `casMiddleware`: enables CAS authentication in handlers
- `sentryMiddleware`: reports any handler panics to Sentry
- `logMiddleware`: logs http requests to the console
- `corsMiddleware`: sends CORS headers as appropriate
- `csrfMiddleware`: blocks potential cross-site request forgery, as outlined below in "Security"

### Search Alerting

After any user creates or updates a listing, we dispatch a goroutine to check


## Frontend Architecture

Our frontend is written using [React](https://facebook.github.io/react/) and [Redux](http://redux.js.org/) architectures primarily, with the [Material UI](material-ui.com) component library and various other supporting libraries--like our backend, we favored composition of the pieces we need over a monolithic solution. For dispatch, we made heavy use of the [thunks](https://github.com/gaearon/redux-thunk), which is a middleware for Redux that allows for easier asynchronous state updates. Since frontend development for React's ecosystem is extremely well-documented, we tried as much as possible to adhere to convention so that new developers can rely on the established community documentation and support systems for React+Redux as well as the documenation we provide. 

```
config          configuration, provided by create-react-app
public          static files that do not to be processed by Babel
scripts         useful development utilities, called through yarn
src             application source code
src/actions     action creators, per http://redux.js.org/docs/basics/Actions.html#action-creators
src/components  dumb components, per https://goo.gl/xDiV6C
src/containers  smart containers, per https://goo.gl/xDiV6C
src/helpers     useful helper functions
src/middleware  redux middleware, per http://redux.js.org/docs/advanced/Middleware.html
src/reducers    redux reducers, per http://redux.js.org/docs/basics/Reducers.html
```

### Containers

In general, a container represents a "page" in our application, such as the listings view or the watched searches view. These are meant to be the primary holders of the state, and then pass that state as props through their child components. 

### Components

Components are reusable UI elements, such as a card for displaying a listing's information. These are meant to be "dumb" -- making minimal direct use of the state, instead receiving the data they are meant to display via props passed by their parent containers.