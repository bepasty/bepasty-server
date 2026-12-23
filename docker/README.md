# bepasty Docker image

A Docker image that provides very basic configuration via environment variables.

The published image is `ghcr.io/bepasty/bepasty-server`. Available tags are:

* `master`: updated on pushes to the master branch.
* Release versions, such as `1.3.0rc1`: updated when each release is published.
* `latest`: updated when a release is published, including prereleases; it
  does not necessarily mean the newest stable version.

## Notes

* For a more advanced configuration mount a custom configuration to
  `/etc/bepasty.conf`.
* All data will be owned by UID 17357, to change this you can use the
  `--user <uid>` option from `docker run`.
* Uploads are stored in `/app/data`, so mount a directory there to keep them.
  The user the container runs as must be able to write to it, otherwise the
  container exits at startup.
* A custom configuration does not get this default: set
  `STORAGE_FILESYSTEM_DIRECTORY = '/app/data'` in it.

## Quickstart

```sh
# pull the published image (or replace latest with a specific release tag)
docker pull ghcr.io/bepasty/bepasty-server:latest

# create datadir
mkdir data
sudo chown 17357:0 data

# generate a secret once and keep this file private; reuse it for future runs
umask 077
printf 'BEPASTY_SECRET_KEY=%s\n' "$(openssl rand -hex 16)" > bepasty.env

# run
docker run -it \
   -p 8000:8000 \
   -v $PWD/data:/app/data \
   --env-file bepasty.env \
   -e BEPASTY_SITENAME=localhost \
   ghcr.io/bepasty/bepasty-server:latest

# visit http://localhost:8000
```

To build locally instead, run `docker build -f docker/Dockerfile -t bepasty .`
from the repository root and use `bepasty` as the image name in `docker run`.

## Docker image environment variables

* `WORKERS`: Number of Gunicorn workers (default: `4`)
* `LISTEN`: IP and address to listen on (default: `0.0.0.0:8000`)
* `BEPASTY_CONFIG`: Path to bepasty configuration (default: `/etc/bepasty.conf`)

## Bepasty environment variables

These match the bepasty options described in the [bepasty quickstart configuration docs][1].

* `BEPASTY_SITENAME` (**required**)
* `BEPASTY_APP_BASE_PATH`
* `BEPASTY_STORAGE_FILESYSTEM_DIRECTORY` (default: `/app/data`)
* `BEPASTY_DEFAULT_PERMISSIONS`
* `BEPASTY_PERMISSIONS`: JSON mapping secrets to permissions, e.g.
  `{"mysecret": "admin,list,create,modify,read,delete"}`
* `BEPASTY_SECRET_KEY`
* `BEPASTY_MAX_ALLOWED_FILE_SIZE`
* `BEPASTY_MAX_BODY_SIZE`

[1]: https://bepasty-server.readthedocs.io/en/latest/quickstart.html#configuring-bepasty
