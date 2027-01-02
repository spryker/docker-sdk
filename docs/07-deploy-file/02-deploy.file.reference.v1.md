# Deploy file reference — version 1



This reference page describes version 1 of the Deploy file format. This is the newest version.
<div class="bg-section">
<h2> Glossary</h2>
<dl>
 <dt>Deploy file</dt>
 <dd>A YAML file defining Spryker infrastructure and services for Spryker tools used to deploy Spryker applications in different environments.</dd>

 <dt>Region</dt>
 <dd>Defines one or more isolated instances of Spryker applications that have only one persistent database to work with; limits the visibility of a project's <i>Stores</i> to operate only with the <i>Stores</i> that belong to a <i>Region</i>; refers to geographical terms like data centers, regions and continents in the real world.</dd>

 <dt>Group</dt>
 <dd>Defines a group of Spryker applications within a <i>Region</i> that is scaled separately from other groups; can be assumed as an auto scaling group in the Cloud.</dd>

 <dt>Store</dt>
 <dd>A store related context a request is processed in.</dd>

 <dt>Application</dt>
 <dd>A Spryker application, like Backoffice(Zed), Backend-Gateway, Yves, GlueStorefront(Glue), GlueBackend or MerchantPortal.</dd>

 <dt>Service</dt>
 <dd>An external storage or utility service. Represents service type and configuration. The configuration can be defined on different levels: project-wide, region-wide, store-specific or endpoint-specific with limitations based on the service type.</dd>

 <dt>Endpoint</dt>
 <dd>A point of access to <i>Application</i> or <i>Service</i>. The key format is <code>domain[:port]</code>. By default, the port for HTTP endpoints is 80 . Port is mandatory for TCP endpoints.</dd>

</dl>
</div>

## Deploy file structure

The topics below are organized alphabetically for top-level keys and sub-level keys to describe the hierarchy.

You can use the extended YAML syntax according to [YAML™ Version 1.2](https://yaml.org/spec/1.2/spec.html).
Find B2B and B2C deploy file examples for [development](../06-installation/02-installation-guides/01-choosing-an-installation-mode#development-mode) and [demo](../06-installation/02-installation-guides/01-choosing-an-installation-mode#demo-mode) environments in the table:

| Development mode | Demo mode |
| --- | --- |
| [B2C Demo Shop deploy file](https://github.com/spryker-shop/b2c-demo-shop/blob/master/deploy.dev.yml) | [B2C Demo Shop deploy file](https://github.com/spryker-shop/b2c-demo-shop/blob/master/deploy.yml) |
| [B2B Demo Shop deploy file](https://github.com/spryker-shop/b2b-demo-shop/blob/master/deploy.dev.yml) | [B2B Demo Shop deploy file](https://github.com/spryker-shop/b2b-demo-shop/blob/master/deploy.yml) |


***
### version:

Defines the version of the Deploy file format.

This reference page describes the Deploy file format for versions 1.*.

This variable is optional. If not specified, the default value applies: `version: "0.1"`.

```yaml
version: 1.0

namespace: spryker-demo
...
```




***

### namespace:

Defines the namespace to separate different deployments in a single environment.

For example, Docker images, containers and volume names start with a `namespace:` to avoid intersections between different deployments on a single host machine.

This variable is optional. If not specified, the default value applies: `namespace: spryker`.

```yaml
version: 1.0
namespace: spryker-demo
```

***

### pipeline:

Defines the installation recipe for the Spryker applications to the specific configuration file from the `config/install/` directory.

This variable is optional. If not specified, the default value applies: `pipeline: 'docker'`. Installation recipe configuration file: `config/install/docker.yml`.

***

### tag:

Defines a tag to separate different boots for a single deployment.

By default, the tag is a randomly generated, unique value.

For example, Docker images and volumes are tagged with a `tag:` to avoid intersections between different boots for a signle deployment on a single host machine. The tag can be set directly in the deploy file to ensure that all the boots of a deployment run with the same images and volumes.

This variable is optional. If not specified, the default value applies: `tag: '1.0'`.


:::

```yaml
version: 1.0

tag: '1.0'
```
```yaml
version: 1.0

tag: 'custom-one'
```


***

### environment:

Defines the environment name for Spryker applications mainly to point to specific configuration files, namely `config/Shared/config-default_{environment_name}_{store}.php`.

The `APPLICATION_ENV` environment variable is set for all the corresponding Spryker applications.

This variable is optional. If not specified, the default value applies: `environment: 'docker'`.

```yaml
version: 1.0

environment: 'docker'
```


***

### imports:

Defines any of the following:

* Imports of additional deploy files to be included into a build. Supports imports of the same deploy file multiple times. To define a deploy file and dynamic parameters for this type of import, see [imports: {import_name}:](#imports-importname).
```yaml
imports:
    {import_name}:
        template: {deploy_file_name}
    {import_name}:
        template: {deploy_file_name}
```

* An array of additional deploy files to be included into a build. Supports imports of the same deploy file multiple times. To define dynamic parameters for this type of import, see [imports: parameters:](#imports-parameters)
```yaml
imports:
    - template: {deploy_file_name}
    - template: {deploy_file_name}
```

The files must exist on a [project or base layer](/docs/scos/dev/the-docker-sdk/{{page.version}}/deploy-file/deploy-file.html).



{% info_block infoBox "Merged deploy files" %}

If you include a deploy file, the included deploy file is merged with the original one. The final deploy file is used to build the application. To check how the final deploy file looks without stopping containers, run `docker config {DEPLOY_FILE_NAME}`. For example, if your main deploy file is `deploy.dev.yml`, run `docker config deploy.dev.yml`. The command parses the included deploy files and returns the merged file and validation errors, if any.

{% endinfo_block %}


***

### imports: parameters:

Defines the [dynamic parameters](/docs/scos/dev/the-docker-sdk/{{page.version}}/deploy-file/deploy-file.html#dynamic-parameters) to be used when parsing the included deploy file. In the included deploy file, the parameter name should be wrapped in `%`.

```yaml
imports:
  - template: {deploy_file_name}
    parameters:
      {dynamic_parameter_name}: '{dynamic_parameter_value}'
      {dynamic_parameter_name}: '{dynamic_parameter_value}'
```

Example:
```yaml
imports:
  - template: deploy.porject.yml
    parameters:
      env-name: 'dev'
      locale: 'en'
```

{% info_block warningBox "" %}

Affects the included deploy file that it follows in an array of included deploy files. To learn how you can add dynamic parameters for other types of imports, see [imports: {import_name}:](#imports-importname) and [imports: {deploy_file_name}:](#imports-deployfilename).

{% endinfo_block %}

***


### imports: {import_name}:

Defines the configuration of the import:
* `{import_name}: template:` — defines the deploy file to be included into a build  as part of this import.
* `{import_name}: parameters:` - defines the [dynamic parameters](/docs/scos/dev/the-docker-sdk/{{page.version}}/deploy-file/deploy-file.html#dynamic-parameters) to be used when parsing the included deploy file. In the included deploy file, the parameter name should be wrapped in `%`.

```yaml
imports:
    {import_name}:
        template: {deploy_file_name}
        parameters:
          {dynamic_parameter_name}: '{dynamic_parameter_value}'
          {dynamic_parameter_name}: '{dynamic_parameter_value}'
```
Example:
```yaml
imports:
    base:
        template: deploy.base.template.yml
        parameters:
          env_name: 'dev'
          locale: 'en'
```

***


***

### image:

Defines the Docker image configuraion to run Spryker applications in.

***
### image:tag

Defines the image tag according to the `spryker/php` images located at [Docker Hub](https://hub.docker.com/r/spryker/php/tags).


This variable is optional. If not specified, the default value applies: `image: spryker/php:8.3`.

```yaml
version: 1.0

image:
    tag: spryker/php:8.3
```



***
### image: environment:

Defines additional environment variables for Spryker applications.

```yaml
version: 1.0

image:
  environment:
        {env_variable}: {env_variable_value}
```

#### PHP-FPM access log and process control

The following environment variables configure the PHP-FPM access log and `process_control_timeout` of Spryker applications. PHP-FPM reads them when it starts:
* Values defined in `image: environment:` are built into the application images, so a change requires the images to be rebuilt.
* Values passed to the application containers at runtime take effect after the containers are restarted.

* `PHP_FPM_ACCESS_LOG` - enables the PHP-FPM access log, including the peak memory allocated by PHP for the request. Possible values are `off` and `on`. The default value is `off`, which keeps the access log disabled. Any other value, including `true` and `ON`, also keeps the access log disabled, and PHP-FPM logs a `Nothing matches the include pattern` warning on start.
* `PHP_FPM_ACCESS_LOG_PATH` - defines where the access log is written when it is enabled. The default value is `/proc/self/fd/2`, which writes to the container's stderr together with the other application logs. If the path is empty or not writable, PHP-FPM does not start. Do not use `/proc/self/fd/1`: PHP-FPM redirects its stdout to `/dev/null`, so the log is discarded.
* `PHP_FPM_PROCESS_CONTROL_TIMEOUT` - defines `process_control_timeout`: how long PHP-FPM waits for workers to finish their current requests on a graceful stop (`SIGQUIT`, the stop signal of the application images) or a graceful reload (`SIGUSR2`) before terminating them. New requests are not served while PHP-FPM waits. The default value is `0`: in-flight requests are terminated immediately. Keep the value below the container stop timeout. On `SIGTERM`, in-flight requests are terminated regardless of this value. Supported values are integers with an optional `s`, `m`, `h`, or `d` unit; without a unit, seconds are used. If the value is empty or invalid, PHP-FPM does not start.

The access log is written as one JSON line per request with the `"log_type":"fpm_access"` marker, which separates it from the other logs of the container:

```json
{"log_type":"fpm_access","time":"2026-10-01T13:17:53+0000","pool":"worker","pid":57,"method":"GET","status":200,"duration_ms":187.412,"cpu_pct":42.71,"mem_peak_bytes":18874368,"uri":"/en/cart?page=2"}
```

| Field | Description |
|---|---|
| `time` | The time when the request finished. |
| `pool` | The PHP-FPM pool. |
| `pid` | The PHP-FPM worker process ID. |
| `method` | The HTTP method. |
| `status` | The HTTP response status code. |
| `duration_ms` | The request duration in PHP-FPM, in milliseconds. |
| `cpu_pct` | The CPU usage of the request, in percent. |
| `mem_peak_bytes` | The peak memory allocated by PHP for the request, in bytes. |
| `uri` | The request URI, including the query string, as sent by the client. |

:::(Warning) (Lines that are not valid JSON)
PHP-FPM does not escape the logged values, and on PHP 8.4 and older it cuts each line at 1024 bytes. A line is not valid JSON if the URI contains a raw `"` or `\` character, or if it is longer than about 800 bytes. The `uri` field is the last one, so the other fields of such lines stay intact. To include these lines, search for the marker in the raw message, for example, `filter @message like /"log_type":"fpm_access"/` in CloudWatch Logs Insights, instead of relying on the parsed fields only. Treat `uri` as untrusted client input.
:::

```yaml
image:
  environment:
    PHP_FPM_ACCESS_LOG: 'on'
    PHP_FPM_PROCESS_CONTROL_TIMEOUT: 10s
```

:::(Info) ()
* The access log adds one line per request, which increases log volume and log ingestion costs.
* `mem_peak_bytes` reports the peak memory allocated by PHP, not the memory of the operating system process.
* Requests terminated by `request_terminate_timeout` are not logged. Status requests of monitoring agents are logged with `"uri":"-"`.
* The access log covers the PHP-FPM pool of the application; the Xdebug pool of the debug mode is not covered.
:::
***

### image: node:

Defines Node.js settings.

* `image: node: version:` - defines a Node.js version. Supports only major versions that are greater than the default one. The default version is `12`.
* `image: node: npm` - defines an NPM version. Supports only major versions that are  greater than the default one. The default version is `6`.
* `image: node: distro:` - defines a Linux distribution for the Node Docker image. Should be equal to your base PHP image. Possible values are `alpine` and `debian`. This variable is optional with the default value of `alpine`.

```yaml
image:
    ...
    node:
        version: 18
        distro: alpine
        npm: 8
```
***


### image: php:

Defines PHP settings for Spryker applications.

* `image: php: ini:` - defines `php.ini` configuration.
* `image: php: enabled-extensions` - defines enabled PHP extensions. The following extensions are allowed:
  * `blackfire`
  * `newrelic`
  * `pcov`
  * `tideways`
  * `xhprof`
  * `otel` - enables `opentelemetry`, `grpc`, and `protobuf`.
  * `excimer`
  * `imagick`
  * `xlswriter`
  * `xsl`
  * `protobuf` - enables only `protobuf`. Use it when the application needs Protocol Buffers without OpenTelemetry.

```yaml
image:
    ...
    php:
        ini:
            memory_limit: 2048M
        enabled-extensions:
            - blackfire
            - newrelic
            - tideways
            - xhprof
            - otel
            - excimer
            - imagick
            - xlswriter
            - xsl
            - protobuf
```

***

### image: system-packages:

Defines additional Alpine Linux packages that are installed into the application image with `apk add --no-cache`. Use it for command-line tools that the application calls, for example `poppler-utils` for `pdftotext`.

* Each value must be a valid Alpine package name: lowercase letters, digits, `.`, `_`, `+`, and `-`.
* The packages are installed into every application container: the CLI, the web applications, and the scheduler workers.

```yaml
image:
    ...
    system-packages:
        - poppler-utils
```
***

### assets:

Defines the setting of *Assets*.
* `assets: image:` - defines a docker image for a front-end container. If not specified, the default value applies:
`assets: image: nginx:alpine`.
* `assets: mode:` - defines a mode for running a static build section from the install recipe. Possible values are `production` and `development`. This variable is optional with the default value of `development`.
* `assets: compression:` - defines an engine for static compressions. Possible values are `gzip` and `brotli`.
* `assets: compression: engine: static:` - defines a comression mode. Allowed values are `only`, `true`, and `false`.
* `assets: compression: engine: level:` - defines a compression level. Allowed range is from `1` to `9`.
* `assets: compression: engine: types:` - defines additional MIME types to be compressed.
* `assets: cache:` - defines the assets cache used by the `ecr2` image export. The cache is enabled by default: without any `cache` configuration, the export watches the default inputs below and rebuilds assets only when one of them changes; otherwise, the previously built assets are reused. Default inputs: `package.json`, `package-lock.json`, `composer.lock`, `.npmrc`, `.browserslistrc`, `nx.json`, `project.json`, `tsconfig*.json`, `frontend/`, `config/Yves/`, `config/install/`, every `Theme`, `assets` and `Presentation/Components` directory under `src/` (any namespace), the assets mode, the pipeline, the PHP platform image, and the Node.js and npm versions. `node_modules` directories are ignored, and default inputs missing in a project are skipped. `assets: cache: false` is a shorthand for `assets: cache: enabled: false`.
* `assets: cache: enabled:` - defines whether the assets cache is used. Possible values are `true` and `false`. This variable is optional with the default value of `true`. Set to `false` to rebuild assets on every export. The `SPRYKER_ASSETS_CACHE` environment variable overrides it: `0` disables the cache and `1` enables it.
* `assets: cache: paths:` - defines files or directories, relative to the project root, that are watched in addition to the default inputs. Use it for front-end sources outside the default locations, so their changes trigger a rebuild. Wildcards, such as `*.config.js`, are expanded; quote an entry that starts with `*`, because YAML reads a leading `*` as an alias. An entry that matches no file or directory is reported as a warning in the build output and is not watched.

```yaml
assets:
  mode: production
  cache:
    enabled: true
    paths:
      - src/Acme/Yves
      - frontend-custom
      - "*.config.js"
```

***

### regions:

Defines the list of *Regions*.

<a name="regions-services"></a>
* `regions: services:` - defines settings for *Region*-specific `services:`. Only `database:` and `mail: sender:` are allowed here.
	* `regions: services: database:` - see [database:](#database-).
	* `regions: services: mail: sender:` - defines the mail sender configuration. Possible values are `name:` and `email:`.
* `regions: stores:` - defines the list of *Stores*.
<a name="regions-stores-services"></a>
* `regions: stores: services:` - defines application-wide, *Store*-specific settings for *Services*. Only `broker:`, `key_value_store:` and `search:` are currently allowed here. See [services:](#services-) to learn more.

```yaml
version: "1.0"

regions:
  REGION-1:
    services:
      # Region-specific services settings

    stores:
      STORE-1:
        services:
          # Store-specific services settings
      STORE-2:
        services:
          # Store-specific services settings

 ```

***

### groups:

Defines the list of *Groups*.

* `groups: region:` - defines the relation to a *Region* by key.
* `groups: applications:` - defines the list of *Applications*. See [groups: applications:](#groups-applications-) to learn more.

```yaml
version: "1.0"

groups:
  BACKEND-1:
    region: REGION-1
    applications:
      backoffice_1:
        application: backoffice
        endpoints:
          backoffice.store1.spryker.local:
            store: STORE-1
            services:
              # Application-Store-specific services settings
          backoffice.store2.spryker.local:
            store: STORE-2
            services:
              # Application-Store-specific services settings
      merchant_portal_1:
        application: merchant-portal
        endpoints:
          mp.store1.spryker.local:
            store: STORE-1
            services:
              # Application-Store-specific services settings
          mp.store2.spryker.local:
            store: STORE-2
            services:
              # Application-Store-specific services settings
  STOREFRONT-1:
    region: REGION-1
    applications:
      yves_1:
        application: yves
        endpoints:
          yves.store1.spryker.local:
            store: STORE-1
            services:
              # Application-Store-specific services settings
          yves.store2.spryker.local:
            store: STORE-2
            services:
              # Application-Store-specific services settings
      glue_1:
        application: glue
        endpoints:
          glue.store1.spryker.local:
            store: STORE-1
          glue.store2.spryker.local:
            store: STORE-2

 ```

Applications can be defined as *Store*-agnostic, as in the example above. Also, applications can be defined as *Store*-specific by leaving a single endpoint pointing to each application. You can see it in the example below. You can use both approaches to scale applications separately by *Store*.
```yaml
version: "1.0"

groups:
  BACKEND-1:
    region: REGION-1
    applications:
      backoffice_store_1:
        application: backoffice
        endpoints:
          backoffice.store1.spryker.local:
            store: STORE-1
      backoffice_store_2:
        application: backoffice
        endpoints:
          backoffice.store2.spryker.local:
            store: STORE-2

 ```

***

### groups: applications:

Defines the list of *Applications*.

The key must be project-wide unique.

Obligatory parameters for `application:`:

* `groups: applications: application:` - defines the type of *Application*. Possible values are `backoffice`, `backend-gateway`, `zed`, `yves`, `glue-storefront`, `glue-backend`,`glue` and `merchant-portal`.
* `groups: applications: endpoints:` - defines the list of *Endpoints* to access the *Application*. See [groups: applications: endpoints:](#groups-applications-endpoints-) to learn more.

Optional parameters for `application:`:
* `groups: applications: application: application:` - defines if the application is static. Only `static` is allowed here.
* `groups: applications: application: endpoints: endpoint: entry-point:` - defines an entry-point, the path to the index directory of the application.
* `groups: applications: application: endpoints: endpoint: redirect:` - defines redirect rules.
* `groups: applications: application: endpoints: endpoint: redirect: code` - defines an HTTP code for a redirect. Allowed values are `301` and `302`.
* `groups: applications: application: endpoints: endpoint: redirect: url` - defines a URL to redirect to.
* `groups: applications: application: endpoints: endpoint: redirect: request-uri` - preserves or ignores request-uri due to redirect. Allowed values are `true` or `false`.

* `groups: applications: application: endpoints: real-ip: from:` - defines gateway IP addresses to fetch the real IP address.
* `groups: applications: application: endpoints: real-ip: header:` - defines the request header to fetch the real IP address from. The default value is `X-Forwarded-For`. Set a CDN client IP header, like `True-Client-IP` for Akamai, to make the endpoint accept requests only from the `real-ip: from:` addresses. See [[CLOUD] Use a CDN client IP header](#cloud-use-a-cdn-client-ip-header).
* `groups: applications: application: endpoints: auth:` - defines the basic auth.
* `groups: applications: application: endpoints: auth: engine:` - defines an engine for the basic auth. Only one of the following is allowed per an endpoint: `basic` or `whitelist`.
  * Basic auth variables:
    * `groups: applications: application: endpoints: auth: users:` - defines user credentials for basic auth.
    	* `groups: applications: application: endpoints: auth: users: username:` - defines a username for basic auth.
	    * `groups: applications: application: endpoints: auth: users: password:` - defines a password for basic auth.
    * `groups: applications: application: endpoints: auth: exclude:` - defines the IPs from which clients can access the endpoint bypassing the basic auth.
  * Whitelist auth variables:
    * `groups: applications: application: endpoints: auth: include:` - defines the IPs to allow access from.

* `groups: applications: application: endpoints: primal:` - defines if a ZED endpoint is primal for a store. Yves and Glue applications send Zed RPC calls to the primal endpoint. This variable is optional with the default value of `false`. If no endpoint is defined as primal for a store, the first endpoint in descending order is considered primal.
* `groups: applications: application: http: max-request-body-size:` - defines the maximum allowed size of the request body that can be sent to the application, in MB. If not specified, the default values apply:
	* `backoffice` - `10m`
    * `merchant-portal` - `10m`
	* `glue-storefront` - `10m`
	* `glue-backend` - `10m`
	* `glue` - `2m`
	* `yves` - `1m`

```yaml
...
    applications:
      backoffice:
        application: backoffice
        http:
          max-request-body-size: 20m
        endpoints:
          backoffice.store1.spryker.local:
            store: STORE-1
 ```

* `groups: applications: application: http: timeout` - define a common timeout for proxy_connect_timeout, proxy_read_timeout, proxy_send_timeout, fastcgi_send_timeout, fastcgi_read_timeout, client_body_timeout, client_header_timeout, send_timeout, keepalive_timeout. If not specified, the default values apply:
    * `backoffice` - `1m`
    * `merchant-portal` - `1m`
    * `glue-storefront` - `1m`
    * `glue-backend` - `1m`
    * `glue` - `1m`
    * `yves` - `1m`
```yaml
...
    applications:
        yves:
        application: yves
        http:
            timeout: 5m
        ...
```

* `groups: applications: application: http: buffer` - defines how the server handles buffering of responses from FastCGI processes. The following parameters are configurable: `fastcgi_buffer_size`, `fastcgi_buffers` and `fastcgi_busy_buffers_size`. If these values are not explicitly defined, Nginx uses its default settings.

```yaml
...
yves_eu:
    application: yves
    endpoints:
        yves.eu.spryker.local:
            region: EU
            http:
                buffer:
                    buffer_size: 8k
                    buffers: 128 128k
                    busy_buffers_size: 256k
...
```

* `groups: applications: application: endpoints: redirects:` - defines http redirects for the specific configuration.
* `groups: applications: application: endpoints: redirects: redirect: code` - defines an HTTP code for a redirect. Allowed values are `301` and `302`. The default values is `302`.
* `groups: applications: application: endpoints: redirects: redirect: url` - defines a URL to redirect to.
* `groups: applications: application: endpoints: redirects: redirect: request-uri` - preserves or ignores request-uri due to redirect. Allowed values are `true` or `false`. The default value is `false`.
* `groups: applications: application: endpoints: redirects: redirect: preserve-host` - preserves or ignores schema and host due to redirect. Allowed values are `true` or `false`. The default value is `false`.

```yaml
...
yves_eu:
    application: yves
    endpoints:
        yves.eu.spryker.local:
            region: EU
            redirects:
                ~* /product-comparison:
                    url: "/login"
                    code: 302
                    preserve-host: true
                ~* /computer:
                    url: "https://www.google.com/"
                    code: 301
...
```

* `groups: applications: application: endpoints: proxy:` - defines locations that Nginx forwards to an external upstream instead of the application, for example, a CDN, a blog, or a headless CMS. Available for all applications except `static`. Each key is an Nginx `location`, for example, `/blog/` or `~* ^/legacy/`. Each value is either the URL of the upstream or a map with the following parameters:
* `groups: applications: application: endpoints: proxy: location: url` - defines the URL of the upstream. Required when the value is a map.
* `groups: applications: application: endpoints: proxy: location: host` - defines the `Host` header sent to the upstream. Accepts an Nginx variable or a hostname. The default value is `$http_host`.
    * `$http_host` - the host requested by the client. Use it for upstreams that serve your domain.
    * `$proxy_host` - the host and port from `url`. The port is omitted if it's the default port of the scheme. Use it for upstreams that accept only their own hostname, such as Amazon CloudFront distributions and other CDNs. With `$http_host`, these upstreams respond with `403 Forbidden`.
    * A hostname, for example, `cdn.example.com` - a fixed host, such as an alternate domain name configured on the upstream.

```yaml
...
yves_eu:
    application: yves
    endpoints:
        yves.eu.spryker.local:
            region: EU
            proxy:
                /blog/: "https://blog.example.com"
                /de/smoke-test/:
                    url: "https://d111111abcdef8.cloudfront.net"
                    host: "$proxy_host"
...
```

:::(Info) ()
* A URL string is equivalent to a map with only `url`, so the host requested by the client is forwarded. Existing configurations work without changes.
* For HTTPS upstreams, the TLS server name (SNI) is always the host from `url`, regardless of `host`.
* Nginx also sends the `X-Real-IP`, `X-Forwarded-For`, and `X-Forwarded-Proto` headers to the upstream.
:::

* `groups: applications: application: limits: workers` - defines the maximum number of concurrent child processes a process manager can serve simultaneously. Setting this option switches the PHP-FPM process manager of the application to `static` mode with the defined number of child processes. If not specified, the process manager stays in `dynamic` mode with up to 4 child processes.
> Note: This option isn’t available in Spryker Cloud because we automatically detect and apply the optimal PHP-FPM configuration for each application.

```yaml
...
    applications:
      backoffice:
        application: backoffice
        limits:
            workers: 4
...
```

:::(Info) ()
To disable the validation of request body size against this parameter, set it to `0`. We do not recommended disabling it.
:::

* `groups: applications: application: limits: request-terminate-timeout` - define the timeout for serving a single request after which the worker process will be killed. This option does not change the process manager mode. If not specified, the default values apply:
    * `backoffice` - `1m`
    * `merchant-portal` - `1m`
    * `glue-storefront` - `1m`
    * `glue-backend` - `1m`
    * `glue` - `1m`
    * `yves` - `1m`
```yaml
...
    applications:
        yves:
        application: yves
        limits:
            request-terminate-timeout: 10m
        ...
```



***

### services:

Defines the list of *Services* and their project-wide settings.

Each service has its own set of settings to be defined. See [Services](#services) to learn more.

Find common settings for all services below:

* `engine:` - defines a third-party application supported by Spryker that does the job specific for the *Service*. For example, you can currently set `database:engine:` to `postgres` or `mysql`.
* `endpoints:` - defines the list of *Endpoints* that point to the *Service* web interface or port.
* `version:` - defines the version of the service to be installed. If `database:engine:` is set to `mysql`, also defines if MySQL or MariaDB is used according to the [version](https://github.com/spryker/docker-sdk#supported-services). See [Database](https://documentation.spryker.com/docs/services#database) for detailed configuration instructions.
This variable is optional. If not specified, the [default version](https://github.com/spryker/docker-sdk#supported-services) applies.

```yaml
services:
    database:
        engine: postgres
        version: 17
        root:
            username: "root"
            password: "secret"

    broker:
        engine: rabbitmq
        api:
            username: "root"
            password: "secret"
        endpoints:
            queue.spryker.local:

  session:
    engine: redis
    version: 5.0

  key_value_store:
    engine: redis

  search:
    engine: elastic
    version: 6.8

  scheduler:
    engine: jenkins
    version: 2.176
    number-of-executors: 4
    endpoints:
      scheduler.spryker.local:

  mail_catcher:
    engine: mailpit
    endpoints:
      mail.spryker.local:
 ```
:::(Warning)
After changing a service version, make sure to re-import demo data:
1. Remove all Spryker volumes:
```shell
docker/sdk clean-data
```

2. Populate Spryker demo data:
```shell
docker/sdk demo-data
```
:::
You can extend service settings on other levels for specific contexts. See [regions: services:](#regions-), [regions: stores: services:](#regions-) and [groups: applications: endpoints: services:](#groups-applications-endpoints-) to learn more.

***

### groups: applications: endpoints:

Defines the list of *Endpoints* to access the *Application*.

The format of the key  is `domain[:port]`. The key must be project-wide unique.
* `groups: applications: endpoints: store:` defines the *Store* as context to process requests within.
* `groups: applications: endpoints: code-bucket:` defines the *CodeBucket* as context to process requests within.
* `groups: applications: endpoints: services:` defines the *Store*-specific settings for services. Only `session:` is currently allowed here. See [Services](#services) to learn more.
* `groups: applications: endpoints: cors-allow-origin:` defines a [CORS header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Origin). It is allowed for `glue` application only. Possible values are:
  * Single domain as a string
  * `*` – allows all domains
  :::(Info) (Allowing all domains)
  For security reasons, we recommend allowing all domains only as a temporary workaround. As a permanent solution:
  * Define the desired domains as separate endpoints with separate CORS headers.
  * Define the desired domains on the application level
  :::

### services: endpoints:
Defines the list of *Endpoints* to access a *Service* for development or monitoring needs. The format of the key  is `domain[:port]`. The key must be project-wide unique.
* `services: endpoints: protocol:` defines the protocol. Possible values are: `tcp`and `http`. The default one is `http`.

A port must be defined if protocol is set to `tcp`. The TCP port must be project-wide unique.

***

### docker:

Defines the settings for Spryker Docker SDK tools to make deployment based on Docker containers.
```yaml
version: 1.0

docker:

  ssl:
    enabled: true

  testing:
    store: STORE-1

  mount:
    baked:

 ```

***


### docker: newrelic:

Defines the [New Relic](https://documentation.spryker.com/docs/services#new-relic) configuration.

* `docker: newrelic: license:` - defines a New Relic license. Aquire it from [New Relic](https://www.newrelic.com/).
* `docker: newrelic: appname:` - defines a New Relic application name. This variable is optional and does not have a default value.
* `docker: newrelic: enabled:` - defines if Newrelic is enabled. Possible values are `true` and `false`. This variable is optional with the default value of `true`.
* `docker: newrelic: distributed-tracing: enabled` - defines if [New Relic distributed tracing](https://docs.newrelic.com/docs/agents/php-agent/features/distributed-tracing-php-agent/) is enabled. Possible values are `true` and `false`.
* `docker: newrelic: distributed-tracing: exclude-newrelic-header` - defines if New Relic distributed tracing headers are enabled. Possible values are `true` and `false`. For information about the headers, see [How trace context is passed between applications](https://docs.newrelic.com/docs/distributed-tracing/concepts/how-new-relic-distributed-tracing-works/#headers).
* `docker: newrelic: transaction-tracer: threshold` - defines the New Relic transaction tracer threshold. Accepts numeric values starting from `0`. For information about the threshold, see [Configure transaction traces](https://docs.newrelic.com/docs/apm/transactions/transaction-traces/configure-transaction-traces/).

```yaml
docker:
    newrelic:
        license: eu01xxaa7460e1ea3abdfbbbd34e85c10cd0NRAL
```

***

### docker: ssl:

Defines configuration for SSL module in Spryker Docker SDK.

If `docker: ssl: enabled:` is set to `true`, all endpoints use HTTPS.

This variable is optional. If not specified, the default value applies: `enabled: false`.

```yaml
version: 1.0

docker:
  ssl:
    enabled: true

 ```
:::(Info) ()
To enable secure connection in your browser, register the self-signed CA certificate from `./docker/generator/openssl/default.crt` in your system.
:::




***

### docker: debug:

Defines the configuration for debugging.

If `docker: debug: enabled:` is set to `true`, all applications work in debugging mode.
```yaml
version: 1.0

docker:
  debug:
    enabled: true

 ```
* `docker: debug: xdebug: enabled:` - defines if Xdebug is enabled.
* `docker: debug: xdebug: custom_host_ip:` - defines the custom host IP. It can be set as `host.docker.internal` when working in Windows environment with WSL2.


### docker: maintenance:

Maintenance mode configuration.

If `docker: maintenance: enabled:` is set to `true`, all applications work in maintenance mode. The default value is `false`.
```yaml
version: 1.0

docker:
    maintenance:
        enabled: true

 ```


### docker: maintenance: whitelist: ips:

When you enable maintenance mode for an application, visitors see a maintenance page and can't access the application. To enable access to an application in maintenance mode, you can allowlist IP addresses as follows.

#### [CLOUD] Define gateway IP addresses

Note: it's necessary to define gateway IP addresses for AWS to fetch the real IP for `all` defined applications.

```yaml
x-real-ip: &real-ip
    real-ip:
        from:
            - 10.0.0.0/8 # AWS VPC network

x-frontend-auth: &frontend-auth
    <<: *real-ip

groups:
    EU:
        region: EU
        applications:
            boffice:
                application: backoffice
                endpoints:
                    backoffice.de.spryker.com:
                        store: DE
                        primal: true
                        <<: *frontend-auth
                    backoffice.at.spryker,com:
                        store: AT
                        <<: *frontend-auth
            Yves:
                application: yves
                endpoints:
                    www.de.spryker.com:
                        store: DE
                        <<: *frontend-auth
                    www.at.spryker.com:
                        store: AT
                        <<: *frontend-auth
            ...
```

#### [CLOUD] Use a CDN client IP header

When a CDN with several tiers, like Akamai with Site Shield, is in front of an endpoint, `X-Forwarded-For` also contains the addresses of the CDN servers between the tiers. They are not published, so they can't be added to `real-ip: from:`, and the application receives a CDN address instead of the client's. In this case, take the real IP address from the header the CDN sets for the origin, like `True-Client-IP` for Akamai.

Unlike `X-Forwarded-For`, such a header contains only one address, and the load balancer forwards it from any client. To prevent spoofing, an endpoint with `real-ip: header:` accepts requests only if the load balancer received them from a `real-ip: from:` address. Other requests are rejected with `403`. Therefore, `real-ip: from:` must contain both of the following:
* The AWS VPC network of the load balancer.
* All addresses the CDN connects to the origin from, like the Akamai Site Shield map.

```yaml
x-real-ip-akamai: &real-ip-akamai
    real-ip:
        header: True-Client-IP
        from:
            - 10.0.0.0/8 # AWS VPC network
            - { Akamai Site Shield map CIDR 1 }
            - { Akamai Site Shield map CIDR 2 }

groups:
    EU:
        region: EU
        applications:
            Yves:
                application: yves
                endpoints:
                    www.de.spryker.com:
                        store: DE
                        <<: *real-ip-akamai
```

Apply the header only to the endpoints that are served through the CDN. Other endpoints keep the default `X-Forwarded-For` behavior described in [[CLOUD] Define gateway IP addresses](#cloud-define-gateway-ip-addresses).

#### Define allowlisted IP addresses

* `docker: maintenance: whitelist: ips:` - defines the allowlisted IP addresses or a CIDR IP from which the applications in the maintenance mode can be accessed.

```yaml
version: 1.0

docker:
    maintenance:
        enabled: true
        whitelist:
          ips:
              - { IP address 1 }
              - { IP address 2 }
              ...
 ```
Now you can access the applications from the `{ IP address 1 }` and `{ IP address 2 }` IP addresses.


### Per-store and per-region maintenance pages

By default, all endpoints of an application share the same maintenance page located at `public/{application}/maintenance/index.html` (e.g., `public/Yves/maintenance/index.html`).

You can customize the maintenance page per store or per region by placing an `index.html` file in a subdirectory named after the store or region code:

```
public/Yves/maintenance/
├── index.html          # Default maintenance page (fallback)
├── EU/
│   └── index.html      # Maintenance page for EU region
├── US/
│   └── index.html      # Maintenance page for US region
├── DE/
│   └── index.html      # Maintenance page for DE store (legacy store mode)
└── AT/
    └── index.html      # Maintenance page for AT store (legacy store mode)
```

The same structure applies to all applications (`Backoffice`, `MerchantPortal`, `Zed`, etc.).

Nginx resolves the maintenance page using the following fallback order:

**Dynamic store mode** (region-based endpoints):
1. `maintenance/{region}/index.html` — region-specific page
2. `maintenance/index.html` — default page

**Legacy store mode** (store-based endpoints):
1. `maintenance/{store}/index.html` — store-specific page
2. `maintenance/{region}/index.html` — region-specific page
3. `maintenance/index.html` — default page

If no store-specific or region-specific page exists, the default `maintenance/index.html` is served. The default maintenance page is required and must always be present.

#### Testing maintenance pages locally

To verify a maintenance page locally without changing the deploy file, follow these steps:

1. Boot the environment with your deploy file:
```bash
docker/sdk boot {deploy file name}
```

2. Open the generated `docker/deployment/default/docker-compose.yml` and add the `SPRYKER_MAINTENANCE_MODE_ENABLED` environment variable to the `frontend` service:
```yaml
services:
  frontend:
    image: ...
    environment:
      SPRYKER_MAINTENANCE_MODE_ENABLED: 1
```

3. Start the environment:
```bash
docker/sdk up
```

4. Open Yves in a browser — the maintenance page should be displayed.

> **Note:** `docker/deployment/default/docker-compose.yml` is a generated file and will be overwritten the next time `docker/sdk boot` is run. This approach is intended for temporary local testing only. Do not commit this change.


### docker: logs:
* `docker: logs: path:` defines the path to the directory with Docker logs. This variable is optional. If not specified, the default value applies: `path: '/var/log/spryker`.


***
### docker: testing:

Defines the configuration for testing.

* `docker: testing: store:` defines a *Store* as the context for running tests using specific console commands, like `docker/sdk console code:test`. This variable is optional. If not specified, the default value applies: `store: DE`.

* `docker: testing: stores:` defines a comma-separated list of *Stores* for running tests across multiple stores. When specified, you can select which store to use for testing by setting the `APPLICATION_STORE` environment variable. This variable is optional. If both `store:` and `stores:` are specified, `store:` takes precedence for backward compatibility.

Example:
```yaml
docker:
    testing:
        stores: DE,AT
```

:::
***

### docker: mount:

Defines the mode for mounting source files into application containers.

1. `baked:`- source files are copied into the image, so they cannot be changed from host machine. This variable is optional. If not specified, the default value applies: `baked:baked`.
2. `native:`- source files are mounted from host machine into containers directly. We recommend using it Linux.
3. `docker-sync:`- source files are synced from host machine into containers during runtime. Use it as a workaround solution with MacOS and Windows.
4.  `mutagen:`- source files are synced from the host machine into running containers. Use it as a workaround for MacOS and Windows.

`As mount:` is a platform-specific setting. You can define multiple mount modes. Use the`platforms:` list to define a mount mode for a platform. Possible platforms are `windows`, `macos`, and `linux`.

The first mount mode matching the host platform is selected by default.
```yaml
version: 1.0

docker:
  mount:
    native:
      platforms:
        - linux
        mutagen:
            platforms:
                - macos
    docker-sync:
      platforms:
        - windows

 ```
 ***

### docker: compose:

#### docker: compose: yamls:

Defines additional Docker Compose YAML files.

If you define `docker: compose: yamls:`, the listed files are passed to `docker compose` as extra arguments in the order specified. This lets you plug in project-specific or CI-specific services (for example, Robot tests) without changing the generated file.

**Example**

```yaml
version: 1.0

docker:
    compose:
        yamls:
            - .robot/docker-compose.robot.yml
```

### composer:

Defines the composer settings to be used during deployment.

1. `mode:` - defines whether packages should be installed from the  `require` or `require-dev` section of `composer.json`. Possible values are `--no-dev` and `-dev`. This variable is optional. If not specified, the default values apply:
	* [Development mode]: `mode: --dev`
	* [Demo mode]: `mode: --no-dev`
2. `autoload:` - defines composer autoload options. Possible values are `--optimize` and `--classmap-authoritative`. This variable is optional. If not specified, the default values apply:
	* Development mode: `autoload: --optimize`
	* Demo mode: `autoload: --classmap-authoritative`
3. `verbose:` - defines composer verbose mode. The default values is `-vvv`. Possible values are:
    * `-q` (Do not output any message).
    * `-v`, `-vv` and `-vvv`
***

## Services

You can configure and use external tools that are shipped with Spryker in Docker as services.
If a service has a dedicated configuration, it is configured and run when the current environment is set up and executed.


The following services are supported:

*     blackfire
*     broker
*     dashboard
*     database
*     key_value_store
*     kibana
*     mail_catcher
*     redis-gui
*     scheduler
*     search
*     session
*     swagger
*     tideways
*     webdriver

***
### blackfire:
An application profiler *Service* used for testing and debugging.
* Project-wide
    - `blackfire: engine:` - possible value is `blackfire`.
    - `blackfire: server-id:` - defines the server id used to authenticate with Blackfire. Use it only if you have a shared agent between multiple environments.
    - `blackfire: server-token:` - defines the server token used to authenticate with Blackfire. Use it only if you have a shared agent between multiple environments.
    - `blackfire: client-id:` - defines the client ID from the Client ID/Client Token credentials pair.
    - `blackfire: client-token:` - defines the client Token from the Client ID/Client Token credentials pair.
***
### broker:

A message broker *Service*.

* Project-wide

  - `broker: engine:` - possible values is `rabbitmq`.
  - `broker: api: username`, `database: api: password:` - defines the credentails for the message broker's API.
  - `broker: endpoints:` - defines the service's port or/and web-interface that can be accessed via given endpoints.

* Store-specific

  - `broker: namespace:` - defines a namespace (virtual host).
  - `broker: username:`, `broker: password:` - defines the credentials to access the namespace (virtual host) defined by `broker: namespace:`.


***
### dashboard:

A real-time log monitoring *Service*.

* Project-wide

  - `dashboard: engine:` - possible value is `dashboard`.
  - `dashboard: endpoints:` - defines the service's port and web interface that can be accessed via given endpoints.
***

### database:

An SQL database management system *Service*.

* Project-wide

  - `database: engine:` - possible values are `postgres`and `mysql`.
  - `database: version:` - defines the version of the database engine. If `database:engine:` is set to `mysql`, also defines if MySQL or MariaDB is used according to the [version](https://github.com/spryker/docker-sdk#supported-services). See [Database](https://documentation.spryker.com/docs/services#database) for detailed configuration instructions.
  - `database: root: username:`, `database: root: password:` - defines the user with root privileges.
  - `database: endpoints:` - defines the service's port that can be accessed via given endpoints.

* Region-specific

  - `database: database:` - defines database name.
  - `database: username:`, `database: password:` - defines database credentials.

* Store-specific

  - `databases:` - defines the list of required store-specific databases.
  - `databases: database-1: username:`,`databases: database-1: password:` - defines database credentials. The default value: `spryker` and `secret`
  - `databases: database-1: collate:` - defines collation for the database. If not specified, the default value applies: `utf8_general_ci`.
  - `databases: database-1: character-set` - defines character set for the database. If not specified, the default value applies: `utf8`.

```yaml
version: "1.0"

regions:
  REGION-1:
    services:
      `databases`:
          database-1:
            collate: 'collate'
            character-set: 'character-set'
          database-2:
          database-n:
 ```
***

### key_value_store:

A key-value store *Service* for storing business data.

* Project-wide

  * `key_value_store: engine:` - possible value are: `redis` and `valkey`.
  * `key_value_store: replicas: number:` - defines the number of replicas. The default value is `0`.
  * `session: endpoints:` - defines the service's port that can be accessed via given endpoints.

* Store-specific

  * `key_value_store: namespace:` - defines a namespace (number for Redis).


***

### kibana:

A *Service* to visualize Elasticsearch data and navigate the Elastic Stack.

* Project-wide
    * `kibana: engine:` - possible value is: `kibana`.
    * `kibana: endpoints:` - defines the service's port and web interface that can be accessed via given endpoints.


***

### mail_catcher:

A mail catcher *Service* used to catch all outgoing emails for development or testing needs.

* Project-wide

     - `mail_catcher: engine:` - possible values are `mailpit` or `mailhog`.
     - `mail_catcher: endpoints:`- defines the service's port and web interface that can be accessed via given endpoints.




***
### redis-gui:

A **Service** that provides a graphical user interface to access Redis databases.


* Project-wide
     - `redis-gui: engine:` - possible value is `redis-commander`.
     - `redis-gui: endpoints:`- defines the service's port and web interface that can be accessed via given endpoints.


***



### scheduler:

A scheduler *Service* used to run application-specific jobs periodically in the background.

* Project-wide
  * `scheduler: engine:` - possible value is `jenkins`.
  * `scheduler: number-of-executors:` - defines the number of executors for the Jenkins instance. The minimum supported Jenkins version is 2.516.3. This property is relevant only for local development and does not affect the Cloud setup.
  * `scheduler: endpoints:` - defines the service's port and web interface that can be accessed via given endpoints.


***
### search:

A search *Service* that provides a distributed, multi-tenant capable full-text search engine.

* Project-wide
  * `search: engine:` - possible value is `elastic` or `opensearch`.
  * `search: endpoints:` - defines the service's port and web interface that can be accessed via given endpoints.
***

### session:

A key-value store *Service* for storing session data.

* Project-wide

  - `session: engine:` - possible values are: `redis` and `valkey`.
  - `session: endpoints:` - defines the service's port that can be accessed via given endpoints.

* Endpoint-specific

  - `session: namespace:` - defines a namespace (number for Redis).





***
### swagger:

The swagger-ui *Service* used to run Swagger UI to develop API endpoints.

* Project-wide
    * `swagger: engine:`- possible value is `swagger-ui`.
    * `swagger-ui: endpoints:` - defines the service's port or/and web interface that can be accessed via given endpoints.

***
### tideways:
An application profiler *Service* for testing and debugging.
* Project-wide
  - `tideways: apikey:` - defines the api-key to authenticate with Tideways.
  - `tideways: environment-name:` - defines the environment name of your environment on Tideways. This variable is optional with the default value of `production`.
  - `tideways: cli-enabled:` - defines if profilling of CLI script is enabled. This variable is optional with the default value of `false`.


***

### webdriver:

A **Service** to control user agents.

* Project-wide
    * `webdriver: engine:` - possible values are `chromedriver,` `phantomjs`. This variable is optional with the default value of `phantomjs`.

***

## Change log

* Initial reference document is introduced.
