## Conversation (re)starter.

### Seth's thoughts

_Piazza is designed to be a cluster of components that are platform agnostic._

  1. A piazza **component** is `n` number of initialized applications (app instances, ex: `pz-logger`).
  1. A piazza **domain** (or runtime) is a collection of pointers to running components.
  1. The platform and orchestration tools (Jenkins + CF right now) are responsible for managing multiple app instances and placing apps into the cluster.
  1. Each app instance targets a domain and references components in the domain.
    - Apps adapt to any runtime domain (i.e. don't use hardcoded domains).
      - e.g. `pz-logger.dev.cf.piazzageo.io`, `pz-logger.prod.cf.piazzageo.io`, `pz-logger.aws.piazzageo.io`, `pz-logger.openshift.piazzageo.io`
    - An app instance looks for counterpart components in pre-defined locations within a domain (e.g. `<component-name>.$DOMAIN`).
    - If a counterpart is not found in an expected location, an app instance must gracefully wait for the counterpart to appear (i.e. don't fail).
  1. But a running app instance is agnostic to it's place in the domain
    - Platform + orchestration worries about placement.
    - Therefore, an app running locally can utilize a cluster, but the cluster will not reciprocate.


#### *Running Locally*: local component vs local cluster.

  - a component may have a special mode for running localy (e.g. I want to listen on `localhost:12345` locally, but `:$PORT` in the cloud).
  - to accomplish standing up the entire cluster on your local machine, you'd switch to a port config (e.g. kafka is running on `localhost:9092` vs `pz-kafka.$DOMAIN`).
  - OR you'd use `/etc/hosts` to maintain the `$DOMAIN` convention (e.g. `DOMAIN=my-piazza.local` or something)

#### Sample pattern

Here is a sample configuration pattern in Javascript:

```javascript
  function appConfig(islocal) {
    if (islocal)
      return { listenAddress: "127.0.0.1:12345" }
    else
      return { listenAddress: ":" + process.env.PORT }
  }

  funciton clusterConfig(domain) {
    return {
      addresses: {
        component1: "pz-component1." + domain,
        component2: "pz-component2." + domain
      }
    }
  }

  function main(args) {
    var cluster, app, handler

    app = appConfig(args.islocal)

    cluster = clusterConfig(args.clusterDomain)

    handler = function (request, response) {
      // Utilize an external component
      http.get(cluster.addresses.component1 + "/do/work")

      // Do some work
      db.update(request)

      // Generate a response.
      response.write("Operation complete!")
    }

    // Run a web server.
    server.create(handler).listen(app.listenAddress)
  }

  main({
    islocal: cli.parse('--local') ? true : false,
    clusterDomain: cli.parse('--domain') || process.env.DOMAIN || "my-fallback-domain.com"
  })
```