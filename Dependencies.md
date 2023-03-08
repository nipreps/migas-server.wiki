The Migas server is built atop [FastAPI](https://fastapi.tiangolo.com/), and leverages [Strawberry](https://strawberry.rocks/) for the GraphQL API and [SQLAlchemy](https://www.sqlalchemy.org/) for the ORM.

A [PostgreSQL](https://www.postgresql.org/) database is used for persistent data storage.

A [Redis](https://redis.io/) in-memory database is used for rate limiting and caching.

Migas uses the following Environmental Variables to locate each dependency.

| Service | Environmental Variable | Alternatives | Required |
| ------- | ---------------------- | -------------| -------- |
| redis | `REDIS_TLS_URI`, `MIGAS_REDIS_URI` | n/a | At least one
| postgres | `DATABASE_URL` | `DATABASE_USER`, `DATABASE_PASSWORD`, `DATABASE_NAME` | Yes


Additionally, when connecting to the database with sqlalchemy, you can set the `MIGAS_DEBUG` variable to display the SQL queries being carried out when using the ORM.