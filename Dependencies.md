The Migas server is built atop [FastAPI](https://fastapi.tiangolo.com/), and leverages [Strawberry](https://strawberry.rocks/) for the GraphQL API and [SQLAlchemy](https://www.sqlalchemy.org/) for the ORM.

A [PostgreSQL](https://www.postgresql.org/) database is used for persistent data storage.

A [Redis](https://redis.io/) in-memory database is used for rate limiting and caching.