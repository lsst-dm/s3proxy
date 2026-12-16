# Change log

s3proxy is versioned with [semver](https://semver.org/).
Dependencies are updated to the latest available version during each release, and aren't noted here.

Find changes for the upcoming release in the project's [changelog.d directory](https://github.com/lsst-dm/s3proxy/tree/main/changelog.d/).

<!-- scriv-insert-here -->

<a id='changelog-2.0.2'></a>
## 2.0.2 (2026-12-16)

### New features

- Filter S3 objects by MIME type. Only objects whose guessed MIME type is in the configured allow list (`S3PROXY_ACCEPT_MIMETYPES` plus `S3PROXY_ALSO_ALLOW_MIMETYPES`, minus `S3PROXY_DISALLOW_MIMETYPES`) are served; other requests are rejected with HTTP 415.

### Bug fixes

- Allow HiPS metadata and astronomy file types blocked by the MIME filter in 2.0.0: extensionless `properties` files, FITS (`.fits`, `.fits.fz`), XML metadata, and VOTable (`.vot`).
- Make extensionless-basename and suffix MIME mappings configurable via `S3PROXY_EXTENSIONLESS_MIMETYPES` and `S3PROXY_SUFFIX_MIMETYPES`.

- Stream S3 object contents instead of buffering entire objects in memory before responding, improving concurrency for workloads such as HiPS tile serving.
- Add optional `Cache-Control` headers for image MIME types via `S3PROXY_CACHE_MAX_AGE`.
- Log object transfer duration and byte counts for S3 GET requests.

### Other changes

- Run uvicorn with uvloop and httptools in the container image.
- Reduce per-request log noise by logging S3 fetch details at debug level only.

- Update all pinned dependencies to clear open Dependabot security alerts, including safir 16, cryptography 50, and PyJWT 2.15.
- Update the base image to Python 3.14.11 and the uv used in the image build to 0.13.16.
- Update `actions/setup-python` to v7.
