# EDC Administration API Client

This repository provides a client for usage within [JAD](https://github.com/eclipse-dataspace-hub/jad), that acts
as a proxy between the JAD UI and the EDC runtimes (control plane, identity hub & issuer service). The client forwards
all requests as-is, but performs a
[token exchange](https://github.com/eclipse-dataspace-hub/jad/blob/main/docs/token-exchange.md) before doing so and
uses the exchanged token for forwarding the requests. This allows the JAD UI to use a Keycloak token to access the EDC
runtimes, which are secured by [JWTlet](https://github.com/eclipse-cfm/jwtlet).

# Build & Run

The application is designed to run as part of `JAD`. Therefore, the following instructions focus on deployment within
a Kubernetes cluster.

## Build Docker Image

To build the Docker image for the application, run the following command:

```shell
docker build -t edc-administration-api-client:local .
```

## Deployment

The Helm chart in [`k8s/`](k8s/) targets [JAD](https://github.com/eclipse-dataspace-hub/jad) by default: the
`edc-v` namespace, a Gateway API installation with an `edcv-gateway` Gateway, and running Keycloak and JWTlet instances.
Install it with Helm 3 or later:

```shell
helm upgrade --install edc-administration-api-client ./k8s --namespace edc-v --create-namespace
```

To install a published chart, replace `./k8s` with `oci://ghcr.io/eclipse-dataspace-hub/charts/edc-administration-api-client`
and pass `--version <chart-version>`. The publishing workflow uses the Git tag (without a leading `v`) as the chart
version; manual runs use the version in `k8s/Chart.yaml`.

The chart uses the GHCR application image with the `latest` tag by default. Pin a published commit SHA with
`image.tag` for repeatable deployments. If you built `edc-administration-api-client:local`, load it into your cluster
and add `--set image.repository=edc-administration-api-client --set image.tag=local --set image.pullPolicy=IfNotPresent`
to the Helm command. Use `imagePullSecrets` for a private image.

After installation, the default route is `http://edc-proxy.localhost`. Use a values override file (`-f`) to change
`config` (the Spring application settings) or `httpRoute`; set `httpRoute.enabled=false` for clusters without
Gateway API. See [`k8s/values.yaml`](k8s/values.yaml) for all settings.

**Migrating from Kustomize:** Helm does not automatically adopt existing resources. Remove or rename conflicting
resources and routes before installing. If you change the release name, the service account name also changes;
update any JWTlet policy that references it.

## Debugging

Add `--set debug.enabled=true` to the Helm command to enable JDWP, then forward the port to your local machine:

```shell
kubectl -n edc-v port-forward deployment/edc-administration-api-client 5005:5005
```

## Usage

As the client acts as a proxy between the JAD UI and the EDC runtimes, it is not intended to be used directly. Set
the EDC runtime base URLs under `config.edc.url` in your Helm values. The client accepts EDC API requests under the
sub-paths respective to the runtime:

- `/controlplane/**` for control plane requests
- `/identityhub/**` for identity hub requests
- `/issuerservice/**` for issuer service requests
- `/default/**` for the default API (e.g. health checks)
- `/siglet/**` for Siglet token-proxy requests

It validates the received token against the Keycloak instance and requests a token exchange from JWTlet, both of
which are configured under `config` in your Helm values.
