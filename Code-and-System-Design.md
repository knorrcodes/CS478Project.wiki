## System Design

![System Overview Diagram](https://raw.githubusercontent.com/knorrcodes/CS478Project/ef08991e31e93792e99ff03a04bfd8f8eb005618/docs/Overview%20System%20Design.svg)

## Frontend Code Design

![Code Overview Design](https://raw.githubusercontent.com/knorrcodes/CS478Project/develop/docs/CodeDesign.svg)

## Backend Code Design (Packages)

- koala.pos/cmd/koala-pos - Entry package, initializes packages and start server.
- koala.pos/src/auth - Handles application authentication and authorization.
- koala.pos/src/common - Types and functions used in all parts of the application (environment, logging setup, etc.)
- koala.pos/src/db - Initializes database connection and runs table migrations.
- koala.pos/src/graphql - Main API package, resolvers and generated code to handle GraphQL queries and mutations.
- koala.pos/src/models - The struct models of database objects, used in GraphQL resolvers.
- koala.pos/src/models/stores - Interfaces and concrete type data stores for models, can be abstracted during testing.
- koala.pos/src/server - HTTP server and routing.
- koala.pos/src/server/middleware - HTTP middleware used for logging, authentication, panic recovery, and more.

