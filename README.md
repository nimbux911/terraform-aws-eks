# AWS Elastic Kubernetes Service Terraform module

Terraform module which creates EKS Cluster and dependent resources on AWS.

## Notice
#### This module install several Helm charts with limited inputs for their configuration, in order to keep it easy and simple. For a more accurate configuration we recommend to read their documentation and make your own installation of your desired Helm charts:
- [Metrics Server Helm chart](https://github.com/bitnami/charts/tree/master/bitnami/metrics-server/#installing-the-chart)
- [Ingress NGINX Helm Chart](https://github.com/kubernetes/ingress-nginx/tree/main/charts/ingress-nginx)
- [Cluster Autoscaler Helm Chart](https://github.com/kubernetes/autoscaler/tree/master/charts/cluster-autoscaler)
- [Cert Manager Helm Chart](https://github.com/cert-manager/cert-manager/tree/master/deploy/charts/cert-manager)
- [Kube Prometheus Stack Helm Chart](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
- [Loki Distributed Helm Chart](https://github.com/grafana/helm-charts/tree/main/charts/loki-distributed)
- [Fluent Bit Helm Chart](https://github.com/fluent/helm-charts/tree/main/charts/fluent-bit)
- [Tempo Distributed Helm Chart](https://github.com/grafana/helm-charts/tree/main/charts/tempo-distributed)
- [Grafana Helm Chart](https://github.com/grafana/helm-charts/tree/main/charts/grafana)
- [Grafana Beyla Helm Chart](https://github.com/grafana/beyla/tree/main/charts/beyla)

## Usage

#### Terraform required version >= 1.5.7
#### EKS required version >= 1.31

### Envoy Gateway replicas and autoscaling

`envoy_gateway_replicas` controls the Envoy Gateway controller, not the proxies
that handle application traffic. Configure fixed proxy replica counts separately:

```hcl
envoy_gateway_replicas                = 2
envoy_gateway_proxy_replicas          = 2
envoy_internal_gateway_proxy_replicas = 2
```

Both proxy replica counts default to `1`. Autoscaling is disabled by default.

To enable CPU-based autoscaling independently for both proxies:

```hcl
envoy_gateway_proxy_hpa = {
  min_replicas               = 2
  max_replicas               = 5
  cpu_utilization_percentage = 70
}
envoy_internal_gateway_proxy_hpa = {
  min_replicas               = 2
  max_replicas               = 5
  cpu_utilization_percentage = 70
}
```

Setting either HPA input to `{}` enables these defaults. Set it to `null` to
use the corresponding fixed replica count instead. When HPA is enabled, the
module omits `envoyDeployment.replicas` so that Envoy Gateway and Terraform do
not compete with the autoscaler.

Envoy Gateway creates and manages the HPA through `EnvoyProxy.spec.provider.kubernetes.envoyHpa`.
The CPU target is a percentage of pod CPU requests, not node CPU capacity.
The cluster must provide resource metrics, and every proxy pod container must
have a CPU request. Envoy Gateway v1.7.1 provides CPU requests for the default
Envoy and shutdown-manager containers.

### Envoy Proxy resource requests and limits

Use `envoy_gateway_proxy_resources` and `envoy_internal_gateway_proxy_resources`
to configure the `envoy` and `shutdown-manager` containers independently for each
proxy. Both inputs default to `{}`, preserving Envoy Gateway's resource defaults.

```hcl
envoy_gateway_proxy_resources = {
  envoy = {
    requests = { cpu = "100m", memory = "512Mi" }
    limits   = { cpu = "1000m", memory = "1Gi" }
  }
  shutdown-manager = {
    requests = { cpu = "10m", memory = "32Mi" }
    limits   = { cpu = "100m", memory = "128Mi" }
  }
}
```

The internal proxy accepts the same configuration through
`envoy_internal_gateway_proxy_resources`. Requests and limits are specified
together to avoid unintentionally changing CPU requests, which determine the
CPU-based HPA utilization percentage. Container overrides are applied through
an EnvoyDeployment strategic merge patch and do not set a fixed replica count
when HPA is enabled.

Changing these resources updates the pod template and triggers a rolling
deployment update. Check available capacity, readiness, graceful shutdown,
and the deployment's rolling update strategy before applying to live traffic.

### Monitoring HTTPRoutes and legacy Ingresses

With the internal Envoy Gateway and the corresponding monitoring service
enabled, use `loki_gateway_httproute_enabled` or `prometheus_httproute_enabled`
to manage each `HTTPRoute` independently of its chart's Kubernetes Ingress.
Both inputs default to `null`, which follows the corresponding Ingress flag
and preserves existing behavior.

For example, to keep Loki on Envoy while leaving its legacy Ingress disabled:

```hcl
loki_gateway_ingress_enabled   = false
loki_gateway_httproute_enabled = true
```

Use `prometheus_ingress_enabled` and `prometheus_httproute_enabled` the same way
for Prometheus. Both routes reuse their existing Ingress hostname inputs.

### Prometheus scrape filters

Use `prometheus_metric_drop_regexes` to discard samples by metric name before
ingestion when `helm_prometheus_enabled = true`. Each key configures a separate
ServiceMonitor endpoint: `apiserver` for the Kubernetes API server, `cadvisor`
for kubelet `/metrics/cadvisor`, and `probes` for kubelet `/metrics/probes`.
Omitted keys and empty lists add no filters.

```hcl
prometheus_metric_drop_regexes = {
  apiserver = ["apiserver_request_body_size_bytes_(bucket|sum|count)"]
  cadvisor  = ["container_tasks_state"]
  probes    = ["prober_probe_duration_seconds_bucket"]
}
```

Prometheus matches each regex against the full metric name (`__name__`).
These rules do not change the exporters, existing historical data, or other
scrapes such as Envoy and Beyla. Dropping a histogram's `_bucket` series prevents
calculating new percentiles for it, even if `_sum` and `_count` are retained.

### Grafana Beyla

Set `helm_beyla_enabled = true` to deploy Beyla. By default it selects applications
in all Kubernetes namespaces, subject to Beyla's built-in exclusions. The module
adds no workload exclusions or metric allowlist by default.

Use `beyla_discovery_instrument` to restrict selection and
`beyla_discovery_exclude_instrument` to add client-specific exclusions.
Selectors use Beyla's glob matching and actual Kubernetes metadata, not exported
`service_namespace` labels. Infrastructure installed in other namespaces must
be added to the exclusion list.

Use `beyla_prometheus_metric_names` to retain exact metric names in Beyla's
ServiceMonitor. An empty list retains all exported metrics. For example:

```hcl
beyla_discovery_exclude_instrument = [
  { k8s_namespace = "monitoring" },
  { k8s_namespace = "ingress-nginx" },
]
beyla_prometheus_metric_names = [
  "http_server_request_duration_seconds_bucket",
  "http_server_request_duration_seconds_sum",
  "http_server_request_duration_seconds_count",
]
```

This example supports request rates, average latency, error rates, and histogram
percentiles. Other metrics are discarded before Prometheus ingestion; this filter
does not prevent their generation in Beyla. Attributes, pod identity, and bucket
boundaries are preserved. These settings affect only Beyla instrumentation and
its scrape, not other exporters or ServiceMonitors.

For service-level HTTP dashboards, reduce sparse time series by excluding the route
attribute before Beyla aggregates observations and retaining inactive metrics longer:

```hcl
beyla_http_server_duration_excluded_attributes = ["http.route"]
beyla_prometheus_ttl                          = "30m"
```

Both settings are opt-in and apply to all instrumented services in this release.
Excluding `http.route` removes per-route breakdowns from the HTTP server duration
histogram, including its buckets, sum, and count. Pod, method, and status attributes
remain available. Do not drop the route label using Prometheus metric relabeling:
that does not aggregate observations and can create duplicate samples.
Longer retention reduces series recreation but does not guarantee exact request
counts with `rate` or `increase`, particularly for newly created series.

To retain Beyla's diagnostic metrics and exclude health checks from application
telemetry:

```hcl
beyla_internal_metrics_enabled = true
beyla_ignored_http_routes      = ["/health", "/healthcheck"]
```

Internal metrics are served on port `6060` at `/internal/metrics`. The chart adds
the container and Service ports and a separate ServiceMonitor endpoint with a
`30s` interval. The application metric allowlist does not apply to that endpoint.
The avoided-services diagnostic is disabled to preserve the previous production
configuration. Internal metrics remain disabled by default.

Ignored paths use Beyla's `routes.ignored_patterns` with `ignore_mode = "all"`.
They match the original URL path before heuristic route normalization, excluding
both application metrics and traces even when `http.route` is not exported.
Other paths retain heuristic route normalization. Do not use a filter on
`http.route` for health checks: `/health` may have been normalized to `/*`.
An empty list leaves the routes configuration unchanged.

## Elastic Kubernetes Service

EKS Cluster with ELB:

```hcl
locals {
  configmap_roles = [
    {
      "role_arn" = aws_iam_role.jobs_runner.arn
      "k8s_user" = "jobs-runner"
      "k8s_groups" = [
        "system:masters"
        ]
      }
    ]

  configmap_users = [
    {
      "user_arn" = "arn:aws:iam::123456789123:user/demo"
      "k8s_user" = "demo"
      "k8s_groups" = [
        "system:masters",
        "system:developers"
        ]
      }
    ]

  prometheus_additional_scrape_configs = file("${path.root}/${var.prometheus_additional_scrape_configs_path}")
}


module "eks_main" {
  source                                      = "github.com/nimbux911/terraform-aws-eks.git"
  environment                                 = "dev"
  cluster_name                                = "dev-eks-main"
  cluster_version                             = "1.23"
  vpc_id                                      = "vpc-abcd1234"
  subnets_ids                                 = ["subnet-abc1234", "subnet-efgh5678"]
  eks_api_private                             = true
  enabled_cluster_log_types                   = ["api", "audit", "authenticator", "controllerManager", "scheduler"]
  aws_auth_ignore_changes                     = false
  add_configmap_roles                         = local.configmap_roles
  target_group_arns                           = local.tg_arns
  eks_tags                                    = var.eks_tags
  health_check_type                           = "ELB"

  # Example for ingress-nginx log format in logfmt using real source ip as client_ip
  ingress_custom_configuration                = "log-format-upstream: timestamp=$time_iso8601 client_ip=$http_x_forwarded_for method=$request_method uri=$request_uri status=$status http_user_agent=$http_user_agent request_length=$request_length request_time=$request_time proxy_upstream_name=$proxy_upstream_name upstream_addr=$upstream_addr upstream_response_length=$upstream_response_length upstream_response_time=$upstream_response_time upstream_status=$upstream_status req_id=$req_id"

  managed_node_groups = [
    {
      name    = "monitoring-${var.cluster_name}"
      values  = {
        ami_id            = var.eks_worker_ami_id,
        instance_type     = "m6a.large",
        asg_min           = 3,
        asg_max           = 4,
        subnets_ids       = ["subnet-abc1234", "subnet-efgh5678"],
        volume_type       = "gp3",
        volume_size       = 100,
        volume_iops       = 4000,
        k8s_labels        = {
          nodegroup       = "monitoring-${var.cluster_name}"
        }
      }
    }
  ]

  custom_node_groups = [
    {
      name    = "${var.environment}-${var.cluster_name}"
      values  = {
        ami_id            = var.eks_worker_ami_id,
        instance_type     = "t3.medium",
        asg_min           = 4,
        asg_max           = 8,
        subnets_ids       = ["subnet-abc1234", "subnet-efgh5678"],
        volume_type       = "gp2",
        volume_size       = 100,
        asg_tags          = var.asg_tags
        k8s_labels        = {
          nodegroup       = "${var.environment}-${var.cluster_name}"
        spot_nodes_enabled = true, // Just for custom node groups on Launch templates: https://docs.aws.amazon.com/eks/latest/APIReference/API_LaunchTemplateSpecification.html
        spot_options       = {
          max_price  = "0.0416" # t3.medium on-demand price
        }
      }
    }
  ]

  helm_ingress_nginx_enabled           = true
  helm_cluster_autoscaler_enabled      = true
  cluster_autoscaler_extra_helm_values = file("${path.root}/resources/helm/values/cluster-autoscaler.yaml")
  helm_metrics_server_enabled          = true
  helm_cert_manager_enabled            = true
  ingress_node_affinity                = {
    enabled     = true,
    label_key   = "nodegroup",
    label_value = "${var.env}-eks-spot"
  }
  ingress_extra_args = {
    "default-backend-service" = "ingress-nginx/default-http-backend"
  }

  create_ebs_csi_role = true

  eks_addons = {
    vpc-cni = {
      version              = "v1.12.6-eksbuild.1"
      configuration_values = {
        env = {
          ENABLE_PREFIX_DELEGATION = "true"
        }
      }
    },
    coredns = {
      version = "v1.8.7-eksbuild.4"
    },
    kube-proxy = {
      version = "v1.22.17-eksbuild.2"
    },
    aws-ebs-csi-driver = {
      version = "v1.17.0-eksbuild.1"
      service_account_role_arn = "arn:aws:iam::${var.current_account_id}:role/test-eks-main-eks-ebs-csi-controller"
    }
  }

# ================== loki-distributed ================= #
  helm_loki_enabled                     = true
  loki_storage_s3_bucket                = "my-bucket-loki-logs"
  loki_s3_bucket_region                 = "us-east-1"
  loki_ingester_replicas                = 3
  loki_ingester_node_selector           = { "eks\\.amazonaws\\.com/nodegroup" = "monitoring-${var.cluster_name}" }
  loki_distributor_min_replicas         = 2
  loki_distributor_node_selector        = { "eks\\.amazonaws\\.com/nodegroup" = "monitoring-${var.cluster_name}" }
  loki_distributor_max_replicas         = 4
  loki_querier_min_replicas             = 2
  loki_querier_max_replicas             = 4
  loki_querier_node_selector            = { "eks\\.amazonaws\\.com/nodegroup" = "monitoring-${var.cluster_name}" }
  loki_query_frontend_min_replicas      = 2
  loki_query_frontend_max_replicas      = 4
  loki_query_frontend_node_selector     = { "eks\\.amazonaws\\.com/nodegroup" = "monitoring-${var.cluster_name}" }
  loki_gateway_enabled                  = true
  loki_gateway_min_replicas             = 2
  loki_gateway_max_replicas             = 4
  loki_gateway_node_selector            = { "eks\\.amazonaws\\.com/nodegroup" = "monitoring-${var.cluster_name}" }
  loki_gateway_ingress_enabled          = true
  loki_gateway_ingress_host             = "loki.example.com"
  loki_compactor_enabled                = true
  loki_compactor_node_selector          = { "eks\\.amazonaws\\.com/nodegroup" = "monitoring-${var.cluster_name}" }
  loki_index_gateway_enabled            = true
  loki_index_gateway_replicas           = 1
  loki_index_gateway_node_selector      = { "eks\\.amazonaws\\.com/nodegroup" = "monitoring-${var.cluster_name}" }

# ================== fluent-bit ================== #
  helm_fluent_bit_enabled = true

# ================== prometheus ================== #
  helm_prometheus_enabled               = true
  prometheus_replicas                   = 2
  prometheus_ingress_enabled            = true
  prometheus_ingress_host               = "prometheus.example.com"
  prometheus_requests_cpu               = "200m"
  prometheus_requests_memory            = "1024Mi"
  prometheus_limits_cpu                 = "500m"
  prometheus_limits_memory              = "2048Mi"
  prometheus_node_selector              = { "eks\\.amazonaws\\.com/nodegroup" = "monitoring-${var.cluster_name}" }
  prometheus_additional_scrape_configs  = local.prometheus_additional_scrape_configs

# ================== tempo ================== #
  helm_tempo_enabled            = true
  tempo_storage_s3_bucket       = "my-bucket-tempo-traces"
  tempo_s3_bucket_region        = "us-east-1"
  tempo_gateway_enabled         = true
  tempo_gateway_ingress_enabled = true
  tempo_gateway_ingress_host    = "tempo.example.com"

# open-telemetry
  k8s_opentelemetry_enabled = true

# =================== grafana ================== #
  helm_grafana_enabled    = true
  grafana_ingress_enabled = true
  grafana_ingress_host    = "grafana.example.com"


}

```

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| environment | Environment name of the resources. | `string` | `""` | yes |
| cluster\_name | Cluster name | `string` | `""` | yes |
| cluster\_version | Kubernetes version of the cluster. | `string` | `""` | yes |
| managed\_node\_groups | AWS managed node groups configurations | `object(...)` | `null` | no |
| custom\_node\_groups | Custom node groups configurations | `object(...)` | `null` | no |
| cpu\_credits | CPU credits specification for T class EC2 instances | `string` | `unlimited` | no |
| k8s\_auth\_api | Kubernetes authentication API for Terraform providers. | `string` | `client.authentication.k8s.io/v1beta1` | no |
| vpc\_id | VPC ID where cluster will be deployed. | `string` | `""` | yes |
| subnets\_ids | Subnets ids from the VPC ID where the workers will be deployed. They must be, at least, from 2 differents AZs. | `list[string]` | `[]` | yes |
| max\_pods\_per\_node | Max pods per Kubernetes worker node. | `string` | `"100"` | no |
| target\_group\_arns | ARNs of the target groups for using the worker nodes behind of ELB | `list[string]` | `[]` | no |
| health\_check\_type | Health check type for the worker nodes. | `string` | `"EC2"` | no |
| on\_demand\_percentage\_above\_base\_capacity | Percentage split between on-demand and Spot instances above the base on-demand capacity. | `number` | `100` | no |
| spot\_allocation\_strategy |  | `string` | `"capacity-optimized"` | no |
| spot\_instance\_pools | Number of Spot pools per availability zone to allocate capacity. EC2 Auto Scaling selects the cheapest Spot pools and evenly allocates Spot capacity across the number of Spot pools that you specify. | `number` | `2` | no |
| eks\_tags | Tags to add to all resources except the autoscaling group. | `map` | `{}` | no |
| eks\_api\_private | Defines it the Kubernetes API will be private or public. | `bool` | `false` | no |
| eks\_addons | Adds EKS addons. | `map(map(string))` | `{}` | no |
| enable\_irsa | Determines whether to create an OpenID Connect Provider for EKS to enable IRSA. | `bool` | `true` | no |
| openid\_connect\_audiences | List of OpenID Connect audience client IDs to add to the IRSA provider. | `list[string]` | `[]` | no |
| custom\_oidc\_thumbprints | Additional list of server certificate thumbprints for the OpenID Connect (OIDC) identity provider's server certificate(s). | `list[string]` | `[]` | no |
| create\_ebs\_csi\_role | Indicates whether or not to create an IAM assumable role with oidc for EKS ebs-csi-controller. If true, the role will be created with the following name: `<cluster_name>-ebs-csi-controller`| `bool` | `false` | no |
| add\_configmap\_roles | List of maps with the information of the IAM roles to be added to aws-auth configmap. | `list[map]` | `[]` | no |
| add\_configmap\_users | List of maps with the information of the IAM users to be added to aws-auth configmap. | `list[map]` | `[]` | no |
| aws\_auth\_ignore\_changes | Set if aws-auth configmap will be managed by Terraform or ignored. | `bool` | `true` | no |
| eks\_worker\_max\_pods\_enabled | Enable --max-pods flag in workers bootstrap | `bool` | `false` | no |
| eks\_worker\_ssh\_cidrs | Add SSH ingress rule to eks workers | `list` | `[]` | no |
| enabled\_cluster\_log\_types | Enable CloudWatch Logs for control plane components | `list[string]` | `[]` | no |
| helm\_ingress\_nginx\_enabled | Set if ingress-nginx Helm chart will be installed on the cluster. | `bool` | `false` | no |
| ingress\_chart\_version | Set the version for the chart | `string` | `4.0.18` | no |
| ingress\_custom\_configuration | Add custom configuration options (see example above in module call inputs and https://github.com/kubernetes/ingress-nginx/blob/main/charts/ingress-nginx/values.yaml#L52) | `string` | `null` | no |
| ingress\_http\_nodeport | Set port for ingress http nodePort | `int` | `32080` | no |
| ingress\_https\_nodeport | Set port for ingress https nodePort | `int` | `32443` | no |
| ingress\_https\_traffic\_enabled | Set https traffic for ingress | `bool` | `false` | no |
| ingress\_node\_affinity | Set nodeAffinity for ingress | `map` | `{ enabled = false, label_key = null, label_value = null}` | no |
| ingress\_requests\_cpu | Set how much cpu will be assigned to the request | `string` | `100m` | no |
| ingress\_requests\_memory | Set how much memory will be assigned to the request | `string` | `90Mi` | no |
| ingress\_service\_monitor\_enabled | Enable serviceMonitor for ingress-nginx helm chart | `bool` | `false` | no |
| ingress\_priority\_class\_name | allows you to set a priority class | `string` | `""` | no |
| ingress\_replicacount | Minimum Replicas count of ingress | `number` | `"1"` | no |
| ingress\_extra\_args | ExtraArgs for Ingress release | `string` | `""` | no |
| helm\_ingress\_nginx\_additional\_enabled | Set if additional ingress-nginx Helm chart will be installed on the cluster. | `bool` | `false` | no |
| ingress\_additional\_chart\_version | Set the version for the chart | `string` | `4.0.18` | no |
| ingress\_additional\_http\_nodeport | Set port for additional ingress http nodePort | `int` | `31080` | no |
| ingress\_additional\_https\_nodeport | Set port for additional ingress https nodePort | `int` | `31443` | no |
| ingress\_additional\_https\_traffic\_enabled | Set https traffic for additional ingress | `bool` | `false` | no |
| ingress\_additional\_requests\_cpu | Set how much cpu will be assigned to the request | `string` | `100m` | no |
| ingress\_additional\_requests\_memory | Set how much memory will be assigned to the request | `string` | `90Mi` | no |
| ingress\_additional\_priority\_class\_name | allows you to set a priority class | `string` | `""` | no |
| ingress\_additional\_replicacount | Minimum Replicas count of ingress additional | `number` | `"1"` | no |
| ingress\_additional\_extra\_args | ExtraArgs for Ingress release | `string` | `""` | no |
| helm\_cluster\_autoscaler\_enabled | Set if cluster-autoscaler Helm chart will be installed on the cluster. | `bool` | `false` | no |
| cluster\_autoscaler\_chart\_version | Set the version for the chart | `string` | `9.16.1` | no |
| cluster\_autoscaler\_priority\_class\_name | allows you to set a priority class | `string` | `""` | no |
| cluster\_autoscaler\_extra\_helm\_values | Raw YAML containing additional cluster-autoscaler Helm values | `string` | `""` | no |
| helm\_metrics\_server\_enabled | Set if metrics-server Helm chart will be installed on the cluster. | `bool` | `false` | no |
| metrics\_server\_chart\_version | Set the version for the chart | `string` | `1.6.1` | no |
| metrics\_server\_priority\_class\_name | allows you to set a priority class | `string` | `""` | no |
| helm\_cert\_manager\_enabled | Set if cert-manager helm chart will be installed on the cluster | `bool` | `false` | no |
| cert\_manager\_chart\_version | Set the version for the chart | `string` | `6.0.5` | no |
| cert\_manager\_priority\_class\_name | allows you to set a priority class | `string` | `""` | no |
| helm\_loki\_enabled | Set if loki-stack Helm chart will be installed on the cluster. | `bool` | `false` | no |
| loki\_chart\_version | Set the version for the chart | `string` | `0.48.3` | no |
| loki\_storage\_s3\_bucket | s3 bucket for loki logs | `string` | `""` | yes |
| loki\_s3\_bucket\_region | s3 bucket for loki logs region | `string` | `""` | yes |
| loki\_logs\_retention\_enabled | Enable logs retention. If s3 storage never stop growing | `bool` | `false` | no |
| loki\_logs\_retention | Set logs retention period | `string` | `744h` | no |
| loki\_ingester\_replicas | Loki ingester replicas | `int` | `1` | no |
| loki\_ingester\_node\_selector | Loki ingester nodeSelector | `map{}` | `null` | no |
| loki\_ingester\_storage\_class | storageClass for ingesters pv | `string` | `gp2` | no |
| loki\_ingester\_storage\_size | size of ingesters pv | `string` | `10Gi` | no |
| loki\_ingester\_requests\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| loki\_ingester\_requests\_memory | resources config for kubernetes pod | `string` | `null` | no |
| loki\_ingester\_limits\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| loki\_ingester\_limits\_memory | resources config for kubernetes pod | `string` | `null` | no |
| loki\_distributor\_node\_selector | Loki distributor nodeSelector | `map{}` | `null` | no |
| loki\_distributor\_min\_replicas | loki distributor hpa min replicas | `int` | `1` | no |
| loki\_distributor\_requests\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| loki\_distributor\_requests\_memory | resources config for kubernetes pod | `string` | `null` | no |
| loki\_distributor\_limits\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| loki\_distributor\_limits\_memory | resources config for kubernetes pod | `string` | `null` | no |
| loki\_distributor\_max\_replicas | loki distributor hpa max replicas | `int` | `1` | no |
| loki\_querier\_node\_selector | Loki querier nodeSelector | `map{}` | `null` | no |
| loki\_querier\_min\_replicas | loki querier hpa min replicas | `int` | `1` | no |
| loki\_querier\_max\_replicas | loki querier hpa max replicas | `int` | `1` | no |
| loki\_querier\_requests\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| loki\_querier\_requests\_memory | resources config for kubernetes pod | `string` | `null` | no |
| loki\_querier\_limits\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| loki\_querier\_limits\_memory | resources config for kubernetes pod | `string` | `null` | no |
| loki\_query\_frontend\_node\_selector | Loki query-frontend nodeSelector | `map{}` | `null` | no |
| loki\_query\_frontend\_min\_replicas | loki query-frontend hpa min replicas | `int` | `1` | no |
| loki\_query\_frontend\_max\_replicas | loki query-frontend hpa max replicas | `int` | `1` | no |
| loki\_query\_frontend\_requests\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| loki\_query\_frontend\_requests\_memory | resources config for kubernetes pod | `string` | `null` | no |
| loki\_query\_frontend\_limits\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| loki\_query\_frontend\_limits\_memory | resources config for kubernetes pod | `string` | `null` | no |
| loki\_max\_query\_length | The limit to length of chunk store queries | `string` | `721h` | no |
| loki\_gateway\_enabled | Enable loki gateway | `bool` | `false` | no |
| loki\_gateway\_node\_selector | Loki gateway nodeSelector | `map{}` | `null` | no |
| loki\_gateway\_min\_replicas | loki gateway hpa min replicas | `int` | `1` | no |
| loki\_gateway\_max\_replicas | loki gateway hpa max replicas | `int` | `1` | no |
| loki\_gateway\_ingress\_enabled | Enable ingress for loki gateway | `bool` | `false` | no |
| loki\_gateway\_ingress\_host | Host for ingress rule | `string` | `""` | no |
| loki\_gateway\_ingress\_path | Path for ingress rule | `string` | `/` | no |
| loki\_gateway\_ingress\_path\_type | Path type for ingress rule  | `string` | `Prefix` | no |
| loki\_gateway\_ingress\_class\_name | Set ingress class name | `string` | `nginx` | no |
| loki\_gateway\_requests\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| loki\_gateway\_requests\_memory | resources config for kubernetes pod | `string` | `null` | no |
| loki\_gateway\_limits\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| loki\_gateway\_limits\_memory | resources config for kubernetes pod | `string` | `null` | no |
| loki\_compactor\_enabled | Enable loki compactor | `bool` | `false` | no |
| loki\_compactor\_node\_selector | Loki compactor nodeSelector | `map{}` | `null` | no |
| loki\_compactor\_requests\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| loki\_compactor\_requests\_memory | resources config for kubernetes pod | `string` | `null` | no |
| loki\_compactor\_limits\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| loki\_compactor\_limits\_memory | resources config for kubernetes pod | `string` | `null` | no |
| loki\_index\_gateway\_enabled | Enable loki index gateway | `bool` | `false` | no |
| loki\_index\_gateway\_node\_selector | Loki _index gateway nodeSelector | `map{}` | `null` | no |
| loki\_index\_gateway\_replicas | Set loki index gateway replicas | `int` | `1` | no |
| loki\_index\_gateway\_storage\_class | storageClass for index gateway pv | `string` | `gp2` | no |
| loki\_index\_gateway\_storage\_size | storage size for index gateway pv | `string` | `10Gi` | no |
| loki\_index\_gateway\_requests\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| loki\_index\_gateway\_requests\_memory | resources config for kubernetes pod | `string` | `null` | no |
| loki\_index\_gateway\_limits\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| loki\_index\_gateway\_limits\_memory | resources config for kubernetes pod | `string` | `null` | no |
| loki\_priority\_class\_name | allows you to set a priority class | `string` | `""` | no |
| helm\_fluent\_bit\_enabled | install fluent-bit helm chart | `bool` | `false` | no |
| fluent\_bit\_chart\_version | Set the version for the chart | `string` | `0.19.24` | no |
| fluent\_bit\_priority\_class\_name | allows you to set a priority class | `string` | `""` | no |
| k8s\_opentelemetry\_enabled | install opentelemetry manifests | `bool` | `false` | no |
| helm\_prometheus\_enabled | install kube-prometheus-stack helm chart | `bool` | `false` | no |
| prometheus\_chart\_version | Set the version for the chart | `string` | `35.0.3` | no |
| prometheus\_node\_selector | Prometheus components nodeSelector | `map{}` | `null` | no |
| prometheus\_replicas | prometheus server replicas | `int` | `1` | no |
| prometheus\_requests\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| prometheus\_requests\_memory | resources config for kubernetes pod | `string` | `null` | no |
| prometheus\_limits\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| prometheus\_limits\_memory | resources config for kubernetes pod | `string` | `null` | no |
| prometheus\_ingress\_enabled | Enable ingress for prometheus server | `bool` | `false` | no |
| prometheus\_ingress\_host | Host for ingress rule | `string` | `""` | no |
| prometheus\_ingress\_path | Path for ingress rule | `string` | `/` | no |
| prometheus\_ingress\_path\_type | Path type for ingress rule | `string` | `Prefix` | no |
| prometheus\_ingress\_class\_name | Prometheus Ingress className | `string` | `nginx` | no |
| prometheus\_storage\_class\_name | Prometheus storage className for pv | `string` | `gp2` | no |
| prometheus\_storage\_size | Prometheus storage size | `string` | `20Gi` | no |
| prometheus\_metrics\_retention | Prometheus metrics period retention | `string` | `14d` | no |
| prometheus\_metric\_drop\_regexes | Metric name regexes to drop from the API server, kubelet cAdvisor, and kubelet probes scrapes | `object({ apiserver = optional(list(string), []), cadvisor = optional(list(string), []), probes = optional(list(string), []) })` | `{}` | no |
| prometheus\_priority\_class\_name | allows you to set a priority class | `string` | `""` | no |
| prometheus\_additional_scrape_configs | allows you to set a additional scrape config | `string` | `""` | no |
| helm\_tempo\_enabled | Install tempo-distributed helm chart | `bool` | `false` | no |
| tempo\_chart\_version | Set the version for the chart | `string` | `0.17.1` | no |
| tempo\_compactor\_requests\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_compactor\_requests\_memory | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_compactor\_limits\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_compactor\_limits\_memory | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_distributor\_requests\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_distributor\_requests\_memory | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_distributor\_limits\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_distributor\_limits\_memory | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_storage\_s3\_bucket | s3 bucket for tempo traces | `string` | `""` | no |
| tempo\_s3\_bucket\_region | s3 bucket regino for tempo traces | `string` | `""` | no |
| tempo\_ingester\_requests\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_ingester\_requests\_memory | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_ingester\_limits\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_ingester\_limits\_memory | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_querier\_requests\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_querier\_requests\_memory | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_querier\_limits\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_querier\_limits\_memory | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_query\_frontend\_requests\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_query\_frontend\_requests\_memory | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_query\_frontend\_limits\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_query\_frontend\_limits\_memory | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_gateway\_enabled | enable tempo gateway | `bool` | `false` | no |
| tempo\_gateway\_requests\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_gateway\_requests\_memory | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_gateway\_limits\_cpu | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_gateway\_limits\_memory | resources config for kubernetes pod | `string` | `null` | no |
| tempo\_gateway\_ingress\_enabled | Enable ingress for tempo gateway | `bool` | `false` | no |
| tempo\_gateway\_ingress\_host | Host for ingress rule | `string` | `""` | no |
| tempo\_gateway\_ingress\_path | Path for ingress rule | `string` | `/` | no |
| tempo\_ingress\_path\_type | Path type for ingress rule | `string` | `Prefix` | no |
| tempo\_ingress\_class\_name | ingress className | `string` | `nginx` | no |
| tempo\_priority\_class\_name | allows you to set a priority class | `string` | `""` | no |
| helm\_grafana\_enabled | install grafana helm chart | `bool` | `false` | no |
| grafana\_chart\_version | Set the version for the chart | `string` | `6.45.0` | no |
| grafana\_ingress\_enabled | Enable ingress for grafana | `bool` | `false` | no |
| grafana\_ingress\_host | Host for ingress rule | `string` | `""` | no |
| grafana\_ingress\_path | Path for ingress rule | `string` | `/` | no |
| grafana\_ingress\_path\_type | Path type for ingress rule | `string` | `Prefix` | no |
| grafana\_ingress\_class\_name | ingress className | `string` | `nginx` | no |
| grafana\_persistence\_enabled | Persistent volume | `bool` | `false` | no |
| grafana\_priority\_class\_name | allows you to set a priority class | `string` | `""` | no |
| k8s\_image\_registry | Kubernetes image registry. | `string` | `registry.k8s.io` | no |
| on\_demand\_percentage\_above\_base\_capacity | Percentage of on-demand EC2 instances in ASG over spot. | `number` | `100` | no |
| spot\_allocation\_strategy | Spot instances allocation strategy. | `string` | `capacity-optimized` | no |
| spot\_instance\_pools | Spot instance pools. | `number` | `0` | no |

## Outputs

| Name | Description |
|------|-------------|
| security\_group\_worker\_arn | The ARN of the workers security group. |
| worker\_role\_arn | The ARN of the workers IAM Role. |
| worker\_role\_id | The ID of the workers IAM Role. |
| asg\_name | Name of the of the workers Autoscaling Group. |
| eks\_certificate\_authority | Cluster's certificate authority. |
| eks\_endpoint | Cluster's endpoint. |
| eks\_managed\_node\_groups\_autoscaling\_group\_names | List of the autoscaling group names created by EKS managed node groups. |
| oidc\_provider | The OpenID Connect identity provider (issuer URL without leading `https://`). |
| oidc\_provider\_arn | The ARN of the OIDC Provider if `enable_irsa = true`. |
| cluster\_tls\_certificate\_sha1\_fingerprint | The SHA1 fingerprint of the public key of the cluster's certificate. |
| ebs\_csi\_iam\_role\_arn | The arn of the role created for ebs csi driver. |
