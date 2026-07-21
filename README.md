# Deploy a Cron Job to Backup PostgreSQL to Amazon S3

This repo can be used to deploy a [Cron Job](https://render.com/docs/cronjobs) on [Render](https://render.com) to backup a PostgreSQL instance to Amazon S3.

Fork this repo and click the button below to deploy.

The image is built on `debian:bookworm-slim` and installs the Postgres client
from the official [PostgreSQL apt repository](https://wiki.postgresql.org/wiki/Apt).
Set `POSTGRES_VERSION` to match your database's major version (13-18 supported);
no other version pinning is required.

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy)

See the guide at https://render.com/docs/backup-postgresql-to-s3 for more information.

