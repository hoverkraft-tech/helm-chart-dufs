# dufs

![Version: 0.2.4](https://img.shields.io/badge/Version-0.2.4-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: v0.47.0](https://img.shields.io/badge/AppVersion-v0.47.0-informational?style=flat-square)

A Helm chart for running dufs

**Homepage:** <https://github.com/hoverkraft-tech/helm-chart-dufs>

## Maintainers

| Name      | Email                   | URL |
| --------- | ----------------------- | --- |
| webofmars | <contact@webofmars.com> |     |
| escemi    | <contact@escemi.com>    |     |

## Source Code

- <https://github.com/hoverkraft-tech/helm-chart-dufs>
- <https://github.com/sigoden/dufs>

## Values

| Key                                        | Type   | Default                                                                     | Description                                                                                                                        |
| ------------------------------------------ | ------ | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| "dufs.yaml"                                | string | See the [embedded configuration](values.yaml) for all defaults.             | dufs config file that will be used check the auth section if you want to add some authentication and allow uploads/deletes/patches |
| affinity                                   | object | `{}`                                                                        |                                                                                                                                    |
| assetsZipUrl                               | string | `""`                                                                        | URL of a ZIP file containing assets for the custom UI see <https://github.com/sigoden/dufs/tree/main/assets> for reference         |
| autoscaling.enabled                        | bool   | `false`                                                                     |                                                                                                                                    |
| autoscaling.maxReplicas                    | int    | `100`                                                                       |                                                                                                                                    |
| autoscaling.minReplicas                    | int    | `1`                                                                         |                                                                                                                                    |
| autoscaling.targetCPUUtilizationPercentage | int    | `80`                                                                        |                                                                                                                                    |
| fullnameOverride                           | string | `""`                                                                        |                                                                                                                                    |
| image.digest                               | string | `"sha256:e5152c04e41d5a9d785546278b632bf035c8a08c52d7e8d35f4b59681f5ff35a"` |                                                                                                                                    |
| image.pullPolicy                           | string | `"IfNotPresent"`                                                            |                                                                                                                                    |
| image.registry                             | string | `"docker.io"`                                                               |                                                                                                                                    |
| image.repository                           | string | `"sigoden/dufs"`                                                            |                                                                                                                                    |
| image.tag                                  | string | `""`                                                                        |                                                                                                                                    |
| imagePullSecrets                           | list   | `[]`                                                                        |                                                                                                                                    |
| ingress.annotations                        | object | `{}`                                                                        |                                                                                                                                    |
| ingress.className                          | string | `""`                                                                        |                                                                                                                                    |
| ingress.enabled                            | bool   | `false`                                                                     |                                                                                                                                    |
| ingress.hosts[0].host                      | string | `"chart-example.local"`                                                     |                                                                                                                                    |
| ingress.hosts[0].paths[0].path             | string | `"/"`                                                                       |                                                                                                                                    |
| ingress.hosts[0].paths[0].pathType         | string | `"ImplementationSpecific"`                                                  |                                                                                                                                    |
| ingress.tls                                | list   | `[]`                                                                        |                                                                                                                                    |
| livenessProbe.httpGet.path                 | string | `"/"`                                                                       |                                                                                                                                    |
| livenessProbe.httpGet.port                 | string | `"http"`                                                                    |                                                                                                                                    |
| nameOverride                               | string | `""`                                                                        |                                                                                                                                    |
| nodeSelector                               | object | `{}`                                                                        |                                                                                                                                    |
| podAnnotations                             | object | `{}`                                                                        |                                                                                                                                    |
| podLabels                                  | object | `{}`                                                                        |                                                                                                                                    |
| podSecurityContext.fsGroup                 | int    | `10001`                                                                     |                                                                                                                                    |
| podSecurityContext.runAsGroup              | int    | `10001`                                                                     |                                                                                                                                    |
| podSecurityContext.runAsNonRoot            | bool   | `true`                                                                      |                                                                                                                                    |
| podSecurityContext.runAsUser               | int    | `10001`                                                                     |                                                                                                                                    |
| podSecurityContext.seccompProfile.type     | string | `"RuntimeDefault"`                                                          |                                                                                                                                    |
| readinessProbe.httpGet.path                | string | `"/"`                                                                       |                                                                                                                                    |
| readinessProbe.httpGet.port                | string | `"http"`                                                                    |                                                                                                                                    |
| replicaCount                               | int    | `1`                                                                         |                                                                                                                                    |
| resources.limits.cpu                       | string | `"500m"`                                                                    |                                                                                                                                    |
| resources.limits.memory                    | string | `"128Mi"`                                                                   |                                                                                                                                    |
| resources.requests.cpu                     | string | `"50m"`                                                                     |                                                                                                                                    |
| resources.requests.memory                  | string | `"32Mi"`                                                                    |                                                                                                                                    |
| securityContext.allowPrivilegeEscalation   | bool   | `false`                                                                     |                                                                                                                                    |
| securityContext.capabilities.drop[0]       | string | `"ALL"`                                                                     |                                                                                                                                    |
| securityContext.readOnlyRootFilesystem     | bool   | `true`                                                                      |                                                                                                                                    |
| service.port                               | int    | `5000`                                                                      |                                                                                                                                    |
| service.type                               | string | `"ClusterIP"`                                                               |                                                                                                                                    |
| serviceAccount.annotations                 | object | `{}`                                                                        |                                                                                                                                    |
| serviceAccount.automount                   | bool   | `false`                                                                     |                                                                                                                                    |
| serviceAccount.create                      | bool   | `true`                                                                      |                                                                                                                                    |
| serviceAccount.name                        | string | `""`                                                                        |                                                                                                                                    |
| tolerations                                | list   | `[]`                                                                        |                                                                                                                                    |
| volumeMounts[0].mountPath                  | string | `"/dufs/data"`                                                              |                                                                                                                                    |
| volumeMounts[0].name                       | string | `"data"`                                                                    |                                                                                                                                    |
| volumeMounts[0].readOnly                   | bool   | `false`                                                                     |                                                                                                                                    |
| volumes[0].emptyDir                        | object | `{}`                                                                        |                                                                                                                                    |
| volumes[0].name                            | string | `"data"`                                                                    |                                                                                                                                    |

---

Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
