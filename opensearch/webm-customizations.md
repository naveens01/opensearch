# Opensearch chart Customizations

This contains details on the customisations done on the actual opensource **opensearch chart**

## Addition of Secret 

- The Cert secret contains encoded value of certificates generated for opensearch. This is generated with the helper function `opensearch.gen-certs` that is added in `opensearch\templates\_helpers.tpl`

- It renders when `.Values.securityConfig.createCert` is set to `true`

## Automount Secret

- The secret created for opensearch certificates is automounted if `.Values.securityConfig.createCert` is set to `true`

## Master Service

- The value of `masterService` is set to "" (empty) as the value of it will be based on the `clusterName` field. 
For example, if the value of `clusterName` is `apigw-core-os-ffe`, the master Service would be `apigw-core-os-ffe-master`

## Labels

- The label `app.kubernetes.io/name` was set to `opensearch`. This has been updated to the name of the corresponding opensearch node. For example, app.kubernetes.io/name: devportal-core-es-ffe-master

- The helper function `opensearch.selectorLabels` has also been updated with the above change and also an additional label `app.kubernetes.io/component: opensearch` has been included as pod selector label.

## Support Autoscaling

- To support autoscaling of the data nodes, a variable `hpaStatus` is set to `enabled` to avoid static replica count that can restrict autoscaling. In the statefulset, a condition is added in such a way that the `replicas` parameter is considered only when `hpaStatus` is set to `disabled`

## Major Version of opensearch

- The helper function `{{- define "opensearch.majorVersion" -}}` is updated in order to handle image tags with digest. 
(Example: 2.18.0@sha256:1e0e07c77250ca89c4e188dba1b08fb50e1aa7dd6c5f60b98614f15e73459c2c)

- For fetching the major version for opensearch, it is using semver which expects valid string like "2.18.0". Since we have the tag along with the digest for imageTag (2.18.0@sha), semver considers it as an invalid string and is throwing error. If we use split, then it would be splitting the tag and considers index 0 (i.e. 2 in 2.18.0). This does not cause any issue even if we have the imageTag with the digest.