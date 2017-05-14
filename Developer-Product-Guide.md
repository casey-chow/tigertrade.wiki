> The "developer guide" portion should describe the internal structure of your system in intermediate depth, as though for a professional engineer taking over your project. Help them to understand how the system is put together, in an orderly and compact description, without getting mired in lowest-level details. The document should provide a good working description of the system and its implementation, but not a line-by-line walkthrough of the code. This also is the place where you acknowledge the software systems that you used but did not create.

TigerTrade is implemented as a single page application with you standard frontend and backend connection.

# Developer Installation

We assume that you have installed and configured [Go](golang.org) and [NPM](https://www.npmjs.com), and have access to our repository. (Further, we make no guarantees about operating systems besides macOS and Linux, as our time exclusively used those operating systems.) Then to install, run:

```sh
$ go get github.com/casey-chow/tigertrade          # this downloads the code into the correct directory
$ cd $GOPATH/src/github.com/casey-chow/tigertrade
$ make dev                                         # this prepares a development environment
$ make install
```

From here, make sure that you have a proper `.env` file, either by copying and configuring `.env.example` or by adding one given to you. Then, in one terminal, run:
```sh
$ make serve                                       # this starts an auto-reloading development api server
```
and in another terminal, run:
```sh
$ make serve-client                                # this starts an auto-reloading frontend server
```

From there, your browser should automatically open the main page for development.

## Useful Utilities

The following commands can be run from the project root, and should prove useful to a developer:

**Server**

```
make install                    Install all dependencies
make build                      Builds the server
make serve                      Runs a hot-reloading server for development
make test                       Runs the test suite once
make test-watch                 Runs a pretty testing server for the API code
```

**Client**
```
yarn start                      Runs an auto-reloading dev server for the frontend
yarn build                      Builds and bundles the client code
yarn test                       Runs the test suite for the client
```

**Both**
```
make dev                        Creates a development environment
make clean                      Removes all temporary files
make purge                      Uninstalls all dependencies, removes temp files
```

# Architecture

## Cloud and Service Architecture

We found in practice that one of the most effective ways of reducing code written and app configuration is to smartly employ external hosted services.

**[Heroku](http://heroku.com/)**: This is used to actually host the application (both the frontend and the backend). Our Heroku configuration is set up with a staging and production app for both our staging and production servers (the staging server, with dummy data, is available at [https://stage.tigertra.de][]. Per industry practice, secret information used is stored as environment variables in the platform. Heroku also provides us with managed Postgres databases, of which we have one for staging, and one for production.

**[Cloudflare](http://cloudflare.com)**: We use Cloudflare for speed optimizations and DNS--this allows us to perform over-the-wire compression, asset caching, and content distribution. Cloudflare is set to reset all its caches whenever we deploy a new version of the site to production (see "Building and Deploying").

**[Amazon S3](http://aws.amazon.com)**: Amazon's Simple Storage Service provides a simple way to store user-uploaded images. For security and cost-cutting, we set the service to delete images after a year, which is generally more than enough time for the listing the image is attached to to be sold. Storage is incredibly cheap nowadays, and because of resizing we expect very little cost from this platform.

**[Smartlook](http://smartlook.com)**: To understand usage, we knew that Google Analytics woud largely be useless for such a small user base, so we instead used Smartlook, which allows us to get a screencast of every user's usage of our site.

**[Sentry](sentry.io)**: Sentry is an excellent error handling tool, which is very useful for catching problems in production. We use it to track errors that may occur while running the app.

**[SendGrid](sendgrid.com)**: We use SendGrid to send our emails. Each of the emails we send through the site are done using [Transactional Templates](https://sendgrid.com/solutions/transactional-email-templates/) sent through the backend.

## Project Architecture

The overall project is architected with the following folder structure:



Emails
Photos
CRUD
