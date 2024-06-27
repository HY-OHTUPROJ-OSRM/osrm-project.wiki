## Preface

In production, this program should be run as Docker containers in a container orchestration platform.

This repository includes a template for deploying to an OpenShift cluster.

## Deployment to OpenShift

The file [osrm-project.yaml](https://github.com/HY-OHTUPROJ-OSRM/osrm-project/blob/master/deployment/osrm-project.yaml) includes a template to deploy the application to a OpenShift cluster.

See the [OpenShift Documentation](https://docs.openshift.com/container-platform/4.15/welcome/index.html) for more info about the application.

### Before deploying

- The [Routes](https://docs.openshift.com/container-platform/4.15/rest_api/network_apis/route-route-openshift-io-v1.html) in osrm-project.yaml are hardcoded to an internal OpenShift cluster of the University of Helsinki. You need to change them to URLs for your own cluster.

- routing-api and routing-front are built into a [Quay.io](https://quay.io/) registry and osrm-project.yaml will pull them there. Adjust the pulled images if necessary.

- You will need to create a [PersistentVolumeClaim](https://kubernetes.io/docs/reference/kubernetes-api/config-and-storage-resources/persistent-volume-claim-v1/) for the PostGIS container called `osrm-data` in your OpenShift cluster manually.

- You will need the [oc](https://docs.openshift.com/container-platform/4.15/cli_reference/openshift_cli/getting-started-cli.html) application.

### Deployment

- Login to your OpenShift cluster with

```sh
oc login
```

todo