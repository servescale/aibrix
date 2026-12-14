# AIBrix Namespace RBAC Baseline — Public Report

| Field | Value |
| --- | --- |
| **Type** | Sanitized test report |
| **Author** | Andrea Abellonio |
| **Test date** | 2026-12-02; evidence timestamps use UTC |
| **Published edition** | 2026-12-14 |
| **Status** | Baseline testing complete; target design untested |
| **Classification** | Public |
| **Canonical URL** | https://github.com/servescale/aibrix/blob/namespace-design/docs/execution/namespace-rbac-baseline/execution-log.md |
| **Scope** | Final report only; raw evidence retained privately |

> **Publication notice** — This edition contains the technical findings approved for public distribution. The original execution record and raw evidence remain private.

This report summarizes tests on a dedicated sandbox with synthetic workloads. Host identifiers, local paths, private document and ticket references, and raw evidence links are omitted. Source revisions, image digests, fixture names, permission failures, and measured outcomes are retained. The linked [gateway discovery design](../../designs/aibrix-gateway-discovery-modes.md) describes the target behavior; this report does not qualify its implementation or the current upstream head.

The raw logs, rendered manifests, scripts, source archives, OCI images, and checksum files are not included. Readers can use the reproduction outline to repeat the methodology, but this report alone is not an exact replay bundle or an independently inspectable copy of the complete evidence.

## Changelog

| Date | Author | Description |
| --- | --- | --- |
| 2026-12-14 | Andrea Abellonio (via Codex) | Prepare the public report; remove host identifiers, local paths, private references, and raw evidence links while preserving technical findings. |

## Result and scope

The new experiment demonstrates enforced namespace-scoped workload permissions. It also demonstrates that neither unchanged deployment provides the complete requested behavior under those permissions.

The current fork initializes gateway discovery in `baseline-install`; stock v0.8.0 attempts global workload discovery, receives `403`, and does not become ready. Both unchanged installations leave Envoy without a data-plane proxy and leave the selected workload controllers unable to reconcile. After three separately recorded Envoy configuration changes, ordinary HTTPRoute forwarding works in both populations. Explicit `least-request` plugin routing works in the fork, but stock returns HTTP `500`. The fork's path without a routing-strategy header still returns HTTP `503` because it looks up the model HTTPRoute in `aibrix-system`.

The fork forwarded 20 additional strategy requests to `baseline-install/baseline-target`. Every response was correlated with an Envoy access record using `original_destination_cluster` and the selected Pod address. A foreign Pod with the same model label remained present. This is measured gateway discovery and forwarding behavior with a CPU mock backend; it is not a GPU or real-model qualification.

All results below come from the December 2 sandbox execution. Earlier preparation records and outcomes are not used as runtime evidence for this execution.

Runtime testing and private evidence verification are complete. The retained evidence is independent of the disposable test host.

## Pinned populations and environment

| Population | Repository and exact commit | Interpretation |
| --- | --- | --- |
| Stock v0.8.0 | `vllm-project/aibrix`, `453ab36db68ac859f86ac94e32d0e02cec4c1505` | Source-built release baseline, not a claim of binary identity with a published release image |
| Current fork | `servescale/aibrix`, `codex/oi-43-fresh`, `0d132f82dc82639fec665468c27a41fbaa519f50` | Exact committed fork; existing namespace and other changes retained |
| Target design | Optional namespace behavior in the gateway discovery design | Not implemented or executed; no target-design result is claimed |

Private source records retain Git trees, archive commands, SHA-256 values, sizes, and the complete committed source archives. Uncommitted checkout changes were excluded. All 2,745 stock and 2,840 fork Git blobs were verified before use and again at the end. The complete stock-to-fork patch includes changes beyond namespaces, so the comparison does not isolate a single patch's effect.

The VM has four CPUs, approximately 8 GiB RAM, Ubuntu 26.04.1, and `linux/amd64`. The run used Docker 29.1.3, Kind 0.33.0, kubectl 1.36.1 with embedded Kustomize 5.8.1, and Kubernetes 1.36.4. The Kind node was pinned to `kindest/node:v1.36.4@sha256:099e049362a1526b2db71494e1947aae99bd16290d7c895f2b7ea312e3cbfaed`. This identifies the experimental platform; support for the AIBrix/Kubernetes version pairing was not qualified.

The fork and stock used independent Kind clusters and node UIDs. Only one test node ran at a time. Their API endpoints were bound to host loopback. Private records retain prerequisite versions, installation commands, source verification, and build logs. Rebuilds produced new image digests; identity with artifacts from earlier campaigns is not claimed.

### Exact application images

These are the OCI manifest digests imported into Kubernetes. The metadata image also runs the GPU optimizer. Private build records retain the distinct Docker build/index digests, config and layer verification, source revision labels, platform, and complete OCI image bytes. These locally built application images are not published as part of this report.

| Population | Component | Runtime OCI manifest digest |
| --- | --- | --- |
| stock-v0.8.0 | controller-manager | `sha256:0c41a64cc45be35af20463d94294b554f96cfdca621ead38b8ef65b8fc49de0b` |
| stock-v0.8.0 | gateway-plugins | `sha256:ec28a392f0c84fca9074a8831c1082f0f104648c307dbbc9ce95cf252f43908c` |
| stock-v0.8.0 | metadata-service | `sha256:d7c87f6784cc6f295e28f6f706e3ea24234c3a1fc7798c40e3a78cda0c0e3659` |
| fork-0d132f82 | controller-manager | `sha256:768b8e25b413f67e5e76869b7ee80022793dd9f945fd4566b7e4fef3af67c9ef` |
| fork-0d132f82 | gateway-plugins | `sha256:b46564b6b900b6badf96aafead5a996b61a81133eb923635101d984de940fbc5` |
| fork-0d132f82 | metadata-service | `sha256:598dd4bd80c87449396dd1d042ef0eca8ee1e53dcc54deb2652289237e0b6f3d` |

### Dependency images

| Original reference | Pinned platform reference |
| --- | --- |
| `aibrix/kuberay-operator:v1.2.1-patch-20250726` | `docker.io/aibrix/kuberay-operator@sha256:c25d48d78d07bfc194f43c9a01c431f6614bcc78a292eee25c5f1cd3d3c8d9aa` |
| `busybox:stable` | `docker.io/library/busybox@sha256:b7f3d86d6e84fc17718c48bcde1450807faa2d56704205c697b4bd5df7b9e29f` |
| `envoyproxy/envoy:v1.33.2` | `docker.io/envoyproxy/envoy@sha256:76b95f99699e19dee39c263bdec895322424e4fc0ac8abafc6a4d0f3b234422a` |
| `envoyproxy/gateway:v1.2.8` | `docker.io/envoyproxy/gateway@sha256:82f3bba274a4ef440461368ea812f6307f909c43c9cc8729db77a7f510d2879a` |
| `python:3.11.11-slim-bookworm` | `docker.io/library/python@sha256:a8e0a3090316aed0b11037aac613aef32fb1747dcc1dcb5c0f6c727a0113a07f` |
| `redis:7.4` | `docker.io/library/redis@sha256:db5f4f7bb77caf012de2902f3b4667ff020a9e6b67e4216a027b58f72ba90eb4` |

Private dependency records retain each immutable image resolution. The preserved Envoy Gateway v1.2.8 installer and the freshly used installer were byte-identical. Original Dockerfiles, base-image pins, build commands, and Dockerfile pinning diffs are retained privately. The preserved OCI artifacts are the exact replay inputs; rebuilding can produce different artifacts.

## Deployment, namespace placement, and arguments

One installation method was used: Kustomize, with each source population's original default, CRD, and dependency inputs. The baseline overlay placed namespaced resources in `baseline-install`, pinned images, selected `--controllers=stormservice-controller`, and replaced broad workload bindings with namespace Roles/RoleBindings. That controller selector registers StormService, RoleSet, and PodSet. Original workload requests, probes, environment, and other Pod settings were preserved; the static check allows only image pins and the controller-selection argument.

Private stock and fork preparation records retain originals, complete rendered manifests, staged apply files, image pins, workload arguments, namespace references, and exact overlay diffs. Neither source tree was corrected.

| Object or component | Actual placement |
| --- | --- |
| Gateway `aibrix-eg`, ordinary HTTPRoute `baseline-http`, shipped AIBrix HTTPRoutes, EnvoyProxy and policies | `baseline-install` |
| AIBrix gateway plugin, selected controller manager, metadata service, optimizer, Redis, KubeRay, Envoy Gateway, certgen Job | `baseline-install` |
| Generated Envoy proxy Pod, Service, and ServiceAccount | Absent in both cold baselines; created in `baseline-install` during Envoy phase 2 |
| Inference mock `baseline-target`, model `baseline-model` | `baseline-install` |
| Inference mock `foreign-match`, also model `baseline-model` | `baseline-foreign` |
| Inference mock `foreign-sentinel`, model `baseline-foreign-only` | `baseline-foreign` |
| StormService `baseline-controller` | `baseline-install`; no generated RoleSet, PodSet, or inference Pod observed |
| GatewayClass, CRDs, admission configurations, narrow ClusterRoles/Bindings | Cluster-scoped |

Private placement records enumerate actual object names per phase. Inference fixtures use `baseline-inference` with token automount disabled. Kubernetes infrastructure dependencies and their accounts are recorded separately for each cluster; their infrastructure privileges are outside the installation-account claim.

| Gateway setting | Stock v0.8.0 | Current fork |
| --- | --- | --- |
| Rendered installation argument | Absent | `--installation-namespace=$(POD_NAMESPACE)` |
| Effective process arguments in the cold baseline | `/gateway-plugins` | `/gateway-plugins --installation-namespace=baseline-install` |
| Effective `POD_NAMESPACE` | `baseline-install` | `baseline-install` |
| CLI behavior visible in preserved source | Upstream discovery behavior retained | Namespace required in Kubernetes mode; empty input rejected |
| Helm input used in these runs | None: Kustomize installer | None: Kustomize installer |
| Helm behavior inspected in source | Preserved reference chart | Empty `gatewayPlugin.installationNamespace` selects `.Release.Namespace` |

Private per-phase records contain rendered Pod container settings, runtime process arguments, `POD_NAMESPACE`, and chart-value declarations for every captured deployment state. Original chart values are preserved for both populations. Certgen's effective arguments and namespace environment were captured before its 30-second cleanup in both fork and stock runs. The target design's optional behavior and changes to forced defaults remain untested follow-up work.

## Effective permissions and explicit exceptions

Five broad workload ClusterRoleBindings were removed from the fork installation, and six from stock; the fork already ships namespace-scoped gateway permissions. Unbound original ClusterRole definitions remain, which alone confer no access. Each population passed 1,573 static additive-permission cases. Before application workloads started, 160 impersonated checks per population denied tested foreign and all-namespace LIST/WATCH operations.

The stronger runtime checks used short-lived tokens bound to the observed component Pods. SelfSubjectReview confirmed their ServiceAccount identity and groups. Administrator credentials only installed fixtures, collected state, and issued those tokens; they did not authorize the measured workload requests. Local LIST/WATCH, HTTPRoute GET, controller-operation access reviews, and certgen Secret access were allowed as required. Metadata's shipped Role grants LIST/GET, not WATCH; the harness preserves that distinction.

Across the two cold runs, 841 actual-identity requests included 784 expected foreign/all-namespace `403` responses. Further checks after each Envoy phase included the generated proxy's actual account. The campaign performed 3,258 requests in these identity-probe batches. An additional three gateway-token HTTPRoute GET controls returned local `200`, `aibrix-system` `403`, and foreign `403`.

Binding audits inspect all RoleBindings and ClusterRoleBindings, matching the ServiceAccount, its user identity, and its actual standard groups, including additive rules from existing/aggregated ClusterRoles. No tested installation account had an applicable workload grant outside `baseline-install` in any captured audit. Exact API request paths, status bodies, identities, Pod UIDs, access-review results, effective grants, and evaluated resource types are retained privately.

| Account in `baseline-install` | Required local use / observed role | Retained cluster-resource exception |
| --- | --- | --- |
| `aibrix-controller-manager` | Workload-controller operations, leases, certificate Secret | LIST/WATCH webhook configurations; GET/UPDATE only the two installed named configurations; GET/LIST CRDs |
| `aibrix-gateway-plugins` | Discovery and HTTPRoute GET | Fork only: GET Namespace `baseline-install` by name |
| `aibrix-aibrix-metadata-service` | Pod LIST/GET | None |
| `aibrix-gpu-optimizer-sa` | Deployment discovery | None |
| `aibrix-kuberay-operator` | Dependency workload and lease operations | GET/LIST/WATCH IngressClasses; runtime necessity not established |
| `envoy-gateway` | Local Gateway API and data-plane management | GET/LIST/WATCH Nodes, Namespaces, GatewayClasses; writes limited to the installed GatewayClass and its status |
| `eg-gateway-helm-certgen` | Local certificate Secrets | None |
| `default` used by Redis | No workload API operation required by this fixture | None |
| `envoy-baseline-install-aibrix-eg-d777e863` | Generated proxy identity; foreign/global reads denied | None |

Private stock and fork permission records retain exact verbs, subjects, and resource names. No experiment restored broad workload access. These metadata and admission permissions, globally scoped admission objects, and ordinary Kubernetes infrastructure privileges mean this experiment does **not** establish complete cluster confinement or minimal privileges.

## Cold baseline results by component

Both cold baselines were captured and checksum-verified on a separate machine before the first configuration change. Private baseline records retain readiness and restarts with raw timestamps; Pod readiness is not treated as proof of cache synchronization.

| Component | Stock result | Fork result | Exact denied operation / symptom |
| --- | --- | --- | --- |
| Gateway plugin | Not ready; repeated startup failures/restarts; direct HTTP port refused connections | Ready; namespace discovery initialized, local model listed | Stock: global LIST `pods`, `modeladapters.model.aibrix.ai`, and `modelclaims.model.aibrix.ai` returned `403`; initial cache synchronization did not complete |
| Selected controller manager | Not ready; no RoleSet/PodSet/Pod produced | Same initial failure | GET `leases.coordination.k8s.io/aibrix-controller-manager` and LIST `secrets` in `aibrix-system` returned `403`; certificate cache timeout and restart |
| Envoy Gateway | Pod ready, no proxy created | Same | Global LIST of Gateway API/Envoy resources returned `403`, including `httproutes.gateway.networking.k8s.io` and `envoyproxies.gateway.envoyproxy.io`; cache retries continued |
| KubeRay | Pod ready, workload cache blocked | Same | Global LIST `pods` returned `403`; informer retries; Ray workload reconciliation not qualified |
| GPU optimizer | Pod running/ready without a readiness probe; discovery failed | Same | Global LIST `deployments.apps` returned `403`; separate fixed Redis FQDN also points outside the installation namespace |
| Metadata service | `/readyz` returned `200`; model handler returned `200` with empty `data` | Same separate metadata handler behavior | On model-list requests, global LIST `pods` returned `403`, logged and converted to an empty model list |
| Redis | Ready; local initialization checks completed | Same | No Kubernetes workload API need established; its account's outside reads were denied |
| Certgen | Succeeded; local Secrets created | Same | Arguments, actual identity and local Secret permission captured before cleanup |
| Envoy data plane | Absent | Absent | No inference request could be sent through a nonexistent proxy endpoint in the unchanged baseline |
| CPU mock backends | Ready; local and foreign HTTP controls returned `200` | Same | Confirms backend reachability independently of discovery and plugin routing |

Private denial records retain representative exact component log lines for each distinct operation and phase. A reflector message saying “failed to watch: failed to list” is recorded as an initial LIST denial; actual WATCH denials were established separately by the token probes. No nonexistent HTTP status is assigned to connection failures or the missing cold proxy.

## Separate Envoy configuration experiments and HTTP results

These phases changed configuration only, after preserving the original baseline. RBAC and application images stayed unchanged. Every phase captured state, arguments, logs, an additive-grant audit, and fresh component identity checks.

| Phase, repeated for stock and fork | Change | Observed result |
| --- | --- | --- |
| 1 | Set Envoy Gateway `provider.kubernetes.watch` to `Namespaces: [baseline-install]` and restart it | Namespace-scoped processing progressed; GatewayClass rejected its parameters because the EnvoyProxy reference still named `aibrix-system` |
| 2 | Change GatewayClass `spec.parametersRef.namespace` to `baseline-install` | Real Envoy Pod and Service created locally; ordinary forwarding worked; EnvoyPatchPolicy reported `ResourceNotFound` for xDS names containing `aibrix-system/` |
| 3 | Replace those xDS namespace references, including map keys, in EnvoyPatchPolicy | Policy became programmed; fork explicit strategy forwarding worked; stock plugin remained unavailable |

The Gateway itself retained `Programmed=False / AddressNotAssigned`: this Kind setup has no external LoadBalancer provider. The listener and internal proxy Service were usable. Requests were sent from a tokenless fixture Pod through that actual Service's ClusterIP; an external/public ingress path was not tested.

| Request through real Envoy after phase 3 | Stock | Fork |
| --- | --- | --- |
| Ordinary `baseline.local` HTTPRoute: health and completion | `200`, local backend | `200`, local backend |
| Plugin path, `Host: routing.baseline.test`, no strategy | `500` | `503`, forbidden GET of `aibrix-system/baseline-model-router` |
| Same plugin path with `routing-strategy: least-request` | `500` | `200`, `target-pod: baseline-target`, local backend identity |
| `baseline.local` plus strategy header, bypass control | `200` | `200`; does not prove plugin routing |
| Public API route `/v1/models` | `200`, empty list through metadata service | `200`, `baseline-model` through gateway plugin |
| Foreign-only model through strategy path | `500`, plugin unavailable; no discovery conclusion from this response | `400`, `model_not_found` |

Stock Envoy access logs report `ext_proc_error_gRPC_error_14` for plugin-path failures. In fork phase 2, explicit strategy requests returned `502` with `upstream_reset_before_response_started{protocol_error}` and the proxy attempted the plugin's gRPC port as upstream. That changed to `200` after the xDS correction, without any permission expansion.

Private request records retain all 85 HTTP attempts, including three connection refusals, complete request parameters, response bodies and headers. Correlation with Envoy access logs verifies all 20 repeated strategy requests against actual proxy destinations. A matching foreign model label alone would be insufficient evidence because model lists may deduplicate names; the foreign-only sentinel, direct foreign network controls, credential checks, and selected-backend records were evaluated separately.

A further fork fixture created `baseline-install/baseline-model-router` with `Accepted=True` and `ResolvedRefs=True`. A token bound to the running gateway Pod could GET that exact local route (`200`), while GETs in `aibrix-system` and `baseline-foreign` returned `403`. The plugin still returned `503` without a strategy. This distinguishes the hard-coded lookup from a missing local fixture or missing local read permission.

## Separate controller diagnostics

Only the fork received these deeper diagnostics; stock's behavior beyond its observed initial block remains untested.

1. Append `--leader-election-namespace=baseline-install`. The new Pod acquired the local Lease and prepared/injected certificates. It then failed webhook setup because `v1alpha1.ModelAdapter` was not registered in the selected scheme. This is a separate controller-selection/webhook configuration failure.
2. Additionally append `--disable-webhook=true` for a bounded diagnostic. StormService, RoleSet, PodSet, and Pod informers attempted global LISTs and received `403`. The caches timed out after approximately 120 seconds and the process restarted. No RoleSet, PodSet, or controller-created inference Pod appeared. Readiness was reported true in sampled states despite the failing caches.
3. Scale the controller to zero, wait for the diagnostic Pod to be deleted, restore the original arguments, and restore one replica. The original image was retained. Envoy configuration experiments remained in place.

Each diagnostic was observed for 180 seconds. Private records retain per-Pod arguments, readiness, restarts, and verified restoration for both diagnostic phases. Disabling webhook registration was a diagnostic step, not a proposed deployment fix.

## Failure classification and demonstrated follow-up needs

| Category | Demonstrated finding | Follow-up justified by this execution |
| --- | --- | --- |
| API permission scope | Stock gateway, selected controller caches, KubeRay and optimizer request global workload lists | Make each required client's request/cache scope compatible with its namespace permissions; do not address this by restoring broad workload bindings |
| Fixed namespace references | Controller Lease/certificate namespace, plugin HTTPRoute lookup, GatewayClass parameters, Envoy xDS names, optimizer Redis FQDN | Resolve these references consistently from the selected installation configuration |
| Deployment configuration | Envoy's watch scope was global; selected controller scheme could not register ModelAdapter webhook | Supply explicit scoped dependency configuration and resolve controller/webhook selection compatibility |
| Error/health behavior | Metadata converted an API denial into `200` with an empty list; several Pods were ready despite blocked caches | Make permission failures and readiness behavior explicit in later work |
| Independent networking | Cross-namespace mock HTTP worked; no NetworkPolicies were installed; valid local DNS resolved | The observed API denials were not a general network-isolation failure |
| DNS / external infrastructure | Optimizer's `aibrix-system` Redis FQDN failed DNS lookup; Kind had no external LoadBalancer address | Treat the fixed DNS reference and external address provisioning separately from RBAC |

The stale KubeRay leader-election RoleBinding also retained a subject in `aibrix-system`; its presence was recorded in the private evidence. The added scoped RoleBinding targets the actual KubeRay account and grants its local lease operations, so no additional runtime failure is attributed to that stale binding alone. Static source observations were recorded separately from runtime proof.

## Acceptance and remaining limits

| Acceptance item | Result and evidence |
| --- | --- |
| Enforced namespace workload RBAC and absence of applicable broad grants | Demonstrated by prestart checks, actual Pod-bound-token requests, and all captured additive-grant audits |
| Per-component works/fails/untested result and exact denied operations | Summarized above; startup snapshots, current/previous logs, and exact denial records retained privately |
| Separate permission, fixed-reference, configuration, and network causes | Recorded by the cold baseline and individual configuration/control experiments |
| Pinned inputs, manifests, commands, logs/status and requests retained privately | Private archive contains source archives, OCI images, rendered manifests, command records, raw observations, and checksums; these are not included in this report |
| Stock/fork distinction and broader-permission exceptions explicit | Separate fresh clusters and images; no broad workload exception introduced; cluster metadata/admission exceptions listed |

This completes baseline evidence collection, not deployment qualification. Untested areas include the target optional namespace design, Helm execution and the wider installer matrix, real GPU/LLM execution, performance/load, other routing strategies and streaming/media workflows, additional AIBrix controller families, Ray workload reconciliation, and external ingress/NetworkPolicy behavior. The mocked completion proves forwarding and target identity only. Existing namespace fixes in the fork must not be attributed to stock v0.8.0.

## Reproduction outline

Use a fresh dedicated Linux/amd64 host with at least the tested four CPUs and approximately 8 GiB RAM. Keep the two Kubernetes populations separate. This outline describes the recorded method; the exact overlays, automation, build inputs, and raw outputs are retained privately and are not supplied here. A new execution must record its own complete manifests, commands, image identities, and observations.

1. Check out the exact stock and fork revisions listed above. Build each population's controller, gateway, and metadata images for `linux/amd64`; record new digests and complete build inputs. A rebuild need not reproduce the locally retained OCI digests. Pin dependency images rather than relying on mutable tags.
2. Create an independent Kind cluster for each population. Prepare the population's original Kustomize inputs with the recorded installation namespace, controller selector, and digest-pinned images. Apply namespace and CRDs, then scoped RBAC, support components, and workloads. Include local and foreign mock backends with the matching and foreign-only labels described above.
3. Remove applicable broad workload bindings. Audit additive grants from every applicable RoleBinding and ClusterRoleBinding, including user and group subjects. Keep only the separately recorded cluster-resource exceptions. Check required local access before startup; use the actual running Pod identities for effective permission probes, including forbidden foreign and all-namespace workload LIST/WATCH requests.
4. Capture effective arguments and environment, startup and cache behavior, certgen before cleanup, object placement, readiness, restarts, and HTTP results. Observe initial startup for 180 seconds. Preserve and checksum-verify each unchanged baseline outside the disposable host before configuration experiments.
5. Apply the three Envoy configuration changes in order, recording each patch, state change, permission audit, and request result. Exercise ordinary routes, plugin requests with and without a strategy, model-list endpoints, and the foreign-only model. Correlate selected Pod identity with Envoy destinations. Record the separate HTTPRoute access controls.
6. On the fork only, repeat the bounded controller diagnostics described above, observe each for 180 seconds, and restore the original controller arguments. Preserve the difference between source inspection and runtime observations; do not infer stock results from fork diagnostics.
7. Collect final state, verify source trees are unchanged, and verify all copied evidence hashes. Exclude administrator kubeconfigs and short-lived tokens from retained artifacts. Do not treat successful direct backend controls as proof that plugin discovery or forwarding works.

## Validation and evidence limits

The separate evidence copy passed SHA-256 verification for all **7,397 files** in the complete VM evidence manifest. Cold baseline copies were verified before configuration experiments. Six OCI builds passed config/layer/platform/source-label checks, and final Git-blob verification confirmed both application source trees unchanged.

The private summary records 13 passing additive-grant audits, 10 actual-identity probe batches, 85 HTTP attempts, and 20 fully correlated strategy requests. These counts describe observations and checks, not 85 successful inference requests. Identity/image cross-checks verified that observed identity groups match the groups considered by the audits and that captured installation/fixture container references are digest-pinned.

No application source changes were made, so application unit tests were not used as a substitute for these runtime observations. The raw evidence and original execution record remain private and unchanged. This publication contains only the sanitized final report; it does not publish credentials, host access details, the private archive, or the exact replay artifacts.
