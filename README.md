![cdlogo](https://carefuldata.com/images/cdlogo.png)

# kiamagpie

Kiamagpie is a TLS capable file and web server with built in caching, remote and local content loading,
QUIC protocol support, and hot reloading of certs and keys. Kiamagpie leverages RAM server cache for serving loaded content quickly.

There is a single YAML configuration file, `domains.yaml`, for each instance of kiamagpie.

Kiamagpie can use global listeners or domain specific listeners.
Global listener support was added in version 0.1.3.
The global listeners are especially useful for when there is only one web root
and many/multiple possible domains, or it is just a single regular website.

```
---
kiamagpie:
  name: "TEMPLATE_deploy"
  ram_limit_percent: 50
  redirect_to_https: True
  quic: True
  tls: True
  http: True
  cache_age_seconds: 60
  min_tls_version: 0x0304
  domains_quic:
  - "*":
    - "0.0.0.0:443"
    - cert: /opt/local/TEMPLATE/cert.pem
    - key: /opt/local/TEMPLATE/key.pem
    - web_content: /srv/persist/TEMPLATE/
    - headers:
        Referrer-Policy: "strict-origin-when-cross-origin"
        Cross-Origin-Opener-Policy: "same-origin"
        Cross-Origin-Embedder-Policy: "require-corp"
        Content-Security-Policy: "style-src 'self' 'unsafe-inline' https:;img-src 'self' data: https:;font-src 'self' https:;connect-src 'self' https:;object-src 'none';base-uri 'none';frame-ancestors 'none';form-action 'self';upgrade-insecure-requests;"
        Permissions-Policy: "geolocation=(),camera=(),microphone=(),payment=(),usb=(),fullscreen=(self)"
        Cache-Control: "no-store"
        Strict-Transport-Security: "max-age=63072000; includeSubDomains; preload"
    - rewrites:
        "/": "/index.html"
  domains_tls:
  - "*":
    - "0.0.0.0:443"
    - cert: /opt/local/TEMPLATE/cert.pem
    - key: /opt/local/TEMPLATE/key.pem
    - web_content: /srv/persist/TEMPLATE/
    - headers:
        Referrer-Policy: "strict-origin-when-cross-origin"
        Cross-Origin-Opener-Policy: "same-origin"
        Cross-Origin-Embedder-Policy: "require-corp"
        Content-Security-Policy: "style-src 'self' 'unsafe-inline' https:;img-src 'self' data: https:;font-src 'self' https:;connect-src 'self' https:;object-src 'none';base-uri 'none';frame-ancestors 'none';form-action 'self';upgrade-insecure-requests;"
        Permissions-Policy: "geolocation=(),camera=(),microphone=(),payment=(),usb=(),fullscreen=(self)"
        Cache-Control: "no-store"
        Strict-Transport-Security: "max-age=63072000; includeSubDomains; preload"
    - rewrites:
        "/": "/index.html"
        "/about": "/about.html"
  domains_http:
  - "*":
    - "0.0.0.0:80"
    - web_content: /srv/persist/TEMPLATE/
      rewrites:
        "/": "/index.html"
        "/about": "/about.html"
```

Alternatively to global listeners marked with "*" for the domain, there can be domain specific listeners.
This example config demonstrates using domain specific listeners and default web content if no domain is matched
for traffic on a given listener.

```
---
kiamagpie:
  name: "TEMPLATE_deploy"
  default_web_content: /srv/persist/WHATEVER/
  ram_limit_percent: 50
  redirect_to_https: True
  quic: True
  tls: True
  http: True
  cache_age_seconds: 60
  min_tls_version: 0x0303
  domains_quic:
  - example.com:
    - "127.0.0.1:3443"
    - cert: /opt/local/TEMPLATE/cert.pem
    - key: /opt/local/TEMPLATE/key.pem
    - web_content: /srv/persist/TEMPLATE/
    - headers:
        Content-Security-Policy: "default-src 'self'"
        Referrer-Policy: "strict-origin-when-cross-origin"
        Permissions-Policy: "geolocation=(), camera=()"
        Strict-Transport-Security: "max-age=63072000; includeSubDomains; preload"
    - rewrites:
        "/": "/index.html"
  - www.example.com:
    - "127.0.0.1:3243"
    - cert: /opt/local/TEMPLATE/cert.pem
    - key: /opt/local/TEMPLATE/key.pem
    - web_content: https://example.com/example/bucket/
    - headers:
        Content-Security-Policy: "default-src 'self'"
        Referrer-Policy: "strict-origin-when-cross-origin"
        Permissions-Policy: "geolocation=(), camera=()"
        Strict-Transport-Security: "max-age=63072000; includeSubDomains; preload"
     - rewrites:
        "/": "/index.html"
  domains_tls:
  - another.local.thing.localdomain:
    - "127.0.0.1:3244"
    - cert: /opt/local/ANOTHER/cert.pem
    - key: /opt/local/ANOTHER/key.pem
    - web_content: /srv/persist/ANOTHER/
    - headers:
        Content-Security-Policy: "default-src 'self'"
        Referrer-Policy: "strict-origin-when-cross-origin"
        Permissions-Policy: "geolocation=(), camera=()"
        Strict-Transport-Security: "max-age=63072000; includeSubDomains; preload"
     - rewrites:
        "/": "/index.html"
        "/example"; "/api/foo"
  - local.thing.localdomain:
    - "127.0.0.1:3444"
    - cert: /opt/local/ANOTHER/cert.pem
    - key: /opt/local/ANOTHER/key.pem
    - web_content: /srv/persist/ANOTHER/
      rewrites:
        "/": "/index.html"
  - example.com:
    - "127.0.0.1:3443"
    - cert: /opt/local/TEMPLATE/cert.pem
    - key: /opt/local/TEMPLATE/key.pem
    - web_content: /srv/persist/TEMPLATE/
    - headers:
        Content-Security-Policy: "default-src 'self'"
        Referrer-Policy: "strict-origin-when-cross-origin"
        Permissions-Policy: "geolocation=(), camera=()"
        Strict-Transport-Security: "max-age=63072000; includeSubDomains; preload"
     - rewrites:
        "/": "/index.html"
  - www.example.com:
    - "127.0.0.1:3243"
    - cert: /opt/local/TEMPLATE/cert.pem
    - key: /opt/local/TEMPLATE/key.pem
    - web_content: /srv/persist/TEMPLATE/
    - headers:
        Content-Security-Policy: "default-src 'self'"
        Referrer-Policy: "strict-origin-when-cross-origin"
        Permissions-Policy: "geolocation=(), camera=()"
        Strict-Transport-Security: "max-age=63072000; includeSubDomains; preload"
     - rewrites:
        "/": "/index.html"
  domains_http:
  - www.example.com:
    - "127.0.0.1:3203"
    - web_content: /srv/persist/TEMPLATE/
      rewrites:
        "/": "/index.html"
  - example.com:
    - "127.0.0.1:3003"
    - web_content: /srv/persist/TEMPLATE/
      rewrites:
        "/": "/index.html"
  - local.thing.localdomain:
    - "127.0.0.1:3004"
    - web_content: /srv/persist/ANOTHER/
      rewrites:
        "/": "/index.html"
  - another.local.thing.localdomain:
    - "127.0.0.1:3204"
    - web_content: /srv/persist/ANOTHER/
      rewrites:
        "/": "/index.html"

```
_Note how these listeners are on the loopback interface, so another service such as kiagateway and/or kiaproxy would be expected to route traffic to them._

That last example config routes different domains to different listeners which kiamagie creates, serving the web content at the web_content path configured.
Note how `https://example.com/example/bucket` is used in that example in one place instead of a filesystem path. Remote content over HTTPS can be used
instead of local files, so content can be loaded from S3 buckets or other websites and cached in kiamagpie.

#### Changelog and version notes

QUIC support is available and adoption of the QUIC protocol is making good progress.

Note that only ECDSA NIST curves (minus P256), RSA, and ML-DSA are the support server identity types. RSA support was added in 0.1.1, 0.1.0 does not have RSA support. Version 0.2.7 removes ed25519 and p-256 and adds ML-DSA.


Hybrid PQC with ML-KEM for key exchange is verified and central to the design.

In the 0.1.0 version the route rewrites were not configurable in the YAML and `/` routes to the file `index.html` in the web root of `web_content`. In that version we had to edit the `main.go` and recompile it to configure more routes.
There are some example routes in the 0.1.0 default build for `/art`, `/shows`, `/music`, which each route to art.html and so on. And also `/about`. which routes to index.html as well.

As of 0.1.1 and onward, the route rewrites are configured in the YAML per domain, there are no default route rewrites anymore.

As of 0.1.2 and onward, security headers for all TLS are in place. Further HSTS with a value of "max-age=63072000; includeSubDomains; preload" is available boolean with the `strict_transport_security` config option.

As of 0.1.2 and onward, web content can be loaded from HTTPS network sources instead of from the filesystem. This way the web content of a given domain can be from an S3 bucket or whatnot, and it is stored locally in RAM as much as possible with the cache. To use this feature start the path of web_content with "https", see the example config at the top of this document.

As of 0.1.2 and onward, we can limit the RAM use of the files cache in the config option `ram_limit_percent` as a float. If we set 50, then we use up to 50% of available RAM for the file cache.

As of 0.1.3 and onward, we have "hot reloading" of certificate and key files.

As of 0.1.3 and onward, we have global listeners `"*"` and `default_web_content` features. Note that those features are exclusive - either or neither but not both can be used in the same config, otherwise they would conflict.

Version 0.1.4 is an important fix for 0.1.3 release. The fix is for an HTTP 502 being sent in some valid traffic conditions.

There is a fork of kiamagpie that starts at v0.1.500 that will get more feature development, including some specific to OpenBSD integration of (Pledge so far), for those using [kiamagpie on OpenBSD](https://github.com/jpegleg/paludification_toad/).

Version 0.1.5 includes optional "min_tls_version" configuration value and "client_min_tls_version". The client one is for when kiamagpie acts as a TLS client to fetch remote content, while "min_tls_version" is for kiamagpie TLS server. Using the value 0x0303 (default) is a reasonable choice with cleaned up TLSv1.2 and TLSv1.3, 0x0304 is TLSv1.3 only. Earlier versions of kiamagpie were TLSv1.3 only.

Version 0.1.6 adds the config boolean feature "redirect_to_https". If set to True, HTTP listeners will get redirected to HTTPS (443) via HTTP 301.

Version 0.1.7 adds hot reloading of .well-known (cache bypass) so that kiamagpie can do ACME HTTP challenges.

Version 0.1.8 fixes an issue with hot reloading of certificates and keys when multiple TLS listeners are configured.

Version 0.2.0 adds custom headers per domain, deprecating the previous strict-transport-security boolean config option, and changes the Go version to 1.26.2

Version 0.2.1 updates Go to 1.26.4, pulling latest dependency updates too.

Version 0.2.2 updates Go to 1.26.5.

Version 0.2.3 updates Go to 1.26.6.

Version 0.2.4 updates Go to 1.27.0.

Version 0.2.5 updates Go to 1.27.2.

Version 0.2.6 updates Go to 1.27.4.

Version 0.2.7 updates Go to 1.27.5, pulling latest dependency updates, dropping support for 25519 and p-256 (those two only allowed in hybrid with MLKEM in this version), and adding support for mldsa.


## Why use kiamagpie

If you need a compact and purpose built web server for handling singular or multiple websites, kiamagpie is built for that.

If you need an efficient and secure server for general serving of web content such as HTML, CSS, images, videos, audio, and javascript, kiamagpie is built for that.

If you need a server that provides support for QUIC, HTTP, and HTTPS protocols, kiamagpie is built for that.

If you need a server that enables hybrid post-quantum-cryptography (PQC) for TLS key exchange [see more regarding the spec FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), then kiamagpie is for that.

_Note, the Go crypto library is the source of the cryptographic support for PQC, no cryptography is added in this project._

If you need event correlation across logs and web interactions as correlated JSON events, kiamagpie is built for that.

## Installation

Kiamagpie is available on [github](https://github.com/jpegleg/kiamagpie) and [docker hub](https://hub.docker.com/r/carefuldata/kiamagpie).

The container image is very small and hardened, with only a single statically linked Go binary added to a minimized container "scratch" image.

The v0.1.0 version has port 80 and 443 exposed in the docker image, while the v0.1.1 and newer have 80-9999 for both UDP and TCP exposed in the docker image.

It will need mount points or insertions for the web content, config, and the cert and key pairs. The `domains.yaml` specifies these paths.

Here is an example of pulling the image from docker hub and running via Podman or Docker:

```
podman pull docker.io/carefuldata/kiamagpie:latest
podman run -d -it --network=host -v /opt/local/:/opt/local/:ro \
                                 -v /srv/persist:/srv/persist:ro \
                                 -v /opt/kiamagpie/domains.yaml:/domains.yaml:ro \
                                 -v /etc/ssl:/etc/ssl:ro \
                                 carefuldata/kiamagpie
```

The mount points for all of the files are configurable in the YAML, except for `domains.yaml` which must be in the working directory of kiamagpie, so in the container version `/`.

Because the container image has no CA certificates or trust stores, you will need to supply the trust store or trusted CA bundle files. This can be done by mounting them or
building a new container that adds in the ones you want.

Kiamagpie can listen on any TCP or UDP port. UDP is for QUIC protocol only.

Kiamagpie can also be compiled from source or installed from any precompiled release binaries via github.

Kiamagpie works well in Kubernetes, too, just specify the YAML config in the manifest as a configmap or secret, or mount it.

Kiamagpie is a great alternative to Kubernetes at small scale, when there isn't the need to have many services.
It doesn't replace Kubernetes, but it does the things we need for the web at small and medium scale:

- serve web content
- use best available network protocols
- simple and reliable operations
- solid audit logging and event data (as of v0.1.1 and onward)

  
Kiamagpie is easier to use and generally more secure and cloud native than traditional web servers like NGINX or Apache HTTPD.

Kiamagpie goes well with [kiagateway](https://github.com/jpegleg/kiagateway) and [kiaproxy](https://github.com/jpegleg/kiaproxy/), but can do the job by itself too.

The services combined are the kiastack, and together they can handle the domain routing, fail over, and transport security,
as well as the optimization and ease of serving various websites, html, video, javascript, and beyond.

Kiagateway and kiaproxy do not support UDP so they do not support QUIC. Either use another gateway/lb to support QUIC or expose kiamagpie externally for the QUIC listeners.
Currently doing TLS passthrough for QUIC is not great, so having QUIC protocol terminate on the first point of ingress is much more reasonable.  Kiamagpie can be used as an external QUIC
proxy/server in this way - set a global listener and load the web content from the webserver remotely or locally. While there are some limitations and impacts of such a design,
it is a way to operate with QUIC.

Also see [kiabluejay](https://github.com/jpegleg/kiabluejay), which can be used instead or alongside of kiamagpie as another kiastack webserver. Kiabluejay has different features and greater focus on security and performance. Even though kiabluejay has better TCP connect and TLS, kiamagpie can actually still serve content faster because of the cache design used by kiamagpie. Kiabluejay hot reloads content from the disk. Kiamagpie primarily serves from cache, which goes straight from RAM and is ultimately faster end-to-end for most cases, even with slower TLS than kiabluejay.


## Project promises

This project will never use AI-slop. All code is reviewed, tested, and implemented by a human expert. This repository is carefully managed and protected.

This project will be maintained as best as is reasonable.
