# Nebuly Platform (AWS)

Terraform module for provisioning Nebuly Platform resources on AWS.

Available on [Terraform Registry](https://registry.terraform.io/modules/nebuly-ai/nebuly-platform/aws/latest).

## Quickstart

> ⚠️  **Prerequisite**:
> before using this Terraform module, ensure that you have your Nebuly credentials ready. 
> These credentials are necessary to activate your installation and should be provided as input via the `nebuly_credentials` input.

To get started with Nebuly installation on AWS, you can follow the steps below. 

These instructions will guide you through the installation using Nebuly's default standard configuration with the Nebuly Helm Chart.

For specific configurations or assistance, reach out to the Nebuly Slack channel or email [support@nebuly.ai](mailto:support@nebuly.ai).

### 1. Terraform setup

Import Nebuly into your Terraform root module, provide the necessary variables, and apply the changes.

For configuration examples, you can refer to the [Examples](#examples). 

Once the Terraform changes are applied, proceed with the next steps to deploy Nebuly on the provisioned Elastic Kubernetes Service (EKS) cluster.

<details>
<summary>Required IAM Policies</summary>

The following are the IAM policies required by the IAM users used to run the Terraform scripts:
- **AmazonRDSFullAccess**
- **AmazonS3FullAccess:**
- **AmazonEKSClusterPolicy**
- **AmazonEKSServicePolicy**
- **SecretsManagerReadWrite**
- **CloudWatchFullAccess**
- **AmazonVPCFullAccess**
- **AmazonSSMFullAccess**

</details>

<details>
<summary>Required EKS Custom Policy</summary>

```json
  {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ec2:CreateLaunchTemplate",
                "ec2:DeleteLaunchTemplate",
                "ec2:DescribeLaunchTemplates",
                "ec2:DescribeLaunchTemplateVersions",
                "ec2:RunInstances",
                "kms:TagResource",
                "eks:*",
                "kms:CreateKey",
                "kms:CreateAlias",
                "kms:DeleteAlias",
                "iam:CreateRole",
                "iam:DeleteRole",
                "iam:CreatePolicy",
                "iam:DeletePolicy",
                "iam:AttachRolePolicy",
                "iam:PutRolePolicy",
                "iam:GetRolePolicy",
                "iam:DetachRolePolicy",
                "iam:DeleteRolePolicy",
                "iam:ListRolePolicies"
            ],
            "Resource": [
                "*"
            ]
        }
    ]
}
```

</details>

### 2. Connect to the EKS cluster

Prerequisites: install the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

* Fetch the command for retrieving the credentials from the module outputs:

```shell
terraform output eks_cluster_get_credentials
```

* Run the command you got from the previous step

### 3. Create image pull secret

The auto-generated Helm values use the name defined in the k8s_image_pull_secret_name input variable for the Image Pull Secret. If you prefer a custom name, update either the Terraform variable or your Helm values accordingly.
Create a Kubernetes [Image Pull Secret](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/) for 
authenticating with your Docker registry and pulling the Nebuly Docker images.

Example:

```shell
kubectl create secret generic nebuly-docker-pull \
  -n nebuly \    
  --from-file=.dockerconfigjson=dockerconfig.json \
  --type=kubernetes.io/dockerconfigjson
```

### 4. Bootstrap EKS cluster

Retrieve the auto-generated values from the Terraform outputs and save them to a file named `values-bootstrap.yaml`:

```shell
terraform output helm_values_bootstrap
```

Install the bootstrap Helm chart to set up all the dependencies required for installing the Nebuly Platform Helm chart on EKS.

Refer to the [chart documentation](https://github.com/nebuly-ai/helm-charts/tree/main/bootstrap-aws) for all the configuration details.

```shell
helm install oci://ghcr.io/nebuly-ai/helm-charts/bootstrap-aws \
  --namespace nebuly-bootstrap \
  --generate-name \
  --create-namespace \
  -f values-bootstrap.yaml
```


### 5. Create Secret Provider Class
Create a Secret Provider Class to allow EKS to fetch credentials from the provisioned Key Vault.

* Get the Secret Provider Class YAML definition from the Terraform module outputs:
  ```shell
  terraform output secret_provider_class
  ```

* Copy the output of the command into a file named secret-provider-class.yaml.

* Run the following commands to install Nebuly in the Kubernetes namespace nebuly:

  ```shell
  kubectl create ns nebuly
  kubectl apply --server-side -f secret-provider-class.yaml
  ```


### 6. Install nebuly-platform chart

Retrieve the auto-generated values from the Terraform outputs and save them to a file named `values.yaml`:

```shell
terraform output helm_values
```

Install the Nebuly Platform Helm chart. 
Refer to the [chart documentation](https://github.com/nebuly-ai/helm-charts/tree/main/nebuly-platform) for detailed configuration options.

```shell
helm install <your-release-name> oci://ghcr.io/nebuly-ai/helm-charts/nebuly-platform \
  --namespace nebuly \
  -f values.yaml \
  --timeout 30m 
```

> ℹ️  During the initial installation of the chart, all required Nebuly LLMs are uploaded to your model registry. 
> This process can take approximately 5 minutes. If the helm install command appears to be stuck, don't worry: it's simply waiting for the upload to finish.

### 7. Access Nebuly

Retrieve the external Load Balancer DNS name to access the Nebuly Platform:

```shell
kubectl get svc -n nebuly-bootstrap -o jsonpath='{range .items[?(@.status.loadBalancer.ingress)]}{.status.loadBalancer.ingress[0].ip}{"\n"}{end}'
```

You can then register a DNS CNAME record pointing to the Load Balancer DNS name to access Nebuly via the custom domain you provided 
in the input variable `platform_domain`.


## Post-installation
You can upgrade the Nebuly Platform Helm chart by running the following command:

```shell
helm upgrade <your-release-name> oci://ghcr.io/nebuly-ai/helm-charts/nebuly-platform \
  --namespace nebuly \
  -f values.yaml \ 
  -- version=<version> \ 
  --timeout 30m
```

## Examples

You can find examples of code that uses this Terraform module in the [examples](./examples) directory.




## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | ~>6.23.0 |
| <a name="provider_random"></a> [random](#provider\_random) | ~>3.6 |
| <a name="provider_tls"></a> [tls](#provider\_tls) | ~>4.0 |


## Outputs

| Name | Description |
|------|-------------|
| <a name="output_admin_user_password"></a> [admin\_user\_password](#output\_admin\_user\_password) | The password of the initial admin user of the platform. |
| <a name="output_admin_user_password_secret_name"></a> [admin\_user\_password\_secret\_name](#output\_admin\_user\_password\_secret\_name) | The name of the secret containing the password of the initial admin user of the platform. |
| <a name="output_analytics_db"></a> [analytics\_db](#output\_analytics\_db) | Details of the analytics DB hosted on an RDS instance. |
| <a name="output_analytics_db_credentials"></a> [analytics\_db\_credentials](#output\_analytics\_db\_credentials) | Credentials for connecting with the analytics DB. |
| <a name="output_auth_db"></a> [auth\_db](#output\_auth\_db) | Details of the auth DB hosted on an RDS instance. |
| <a name="output_auth_db_credentials"></a> [auth\_db\_credentials](#output\_auth\_db\_credentials) | Credentials for connecting with the auth DB. |
| <a name="output_auth_jwt_key_secret_name"></a> [auth\_jwt\_key\_secret\_name](#output\_auth\_jwt\_key\_secret\_name) | The name of the secret containing the SSL Key used for generating JWTs. |
| <a name="output_eks_cluster_endpoint"></a> [eks\_cluster\_endpoint](#output\_eks\_cluster\_endpoint) | Endpoint for EKS control plane. |
| <a name="output_eks_cluster_get_credentials"></a> [eks\_cluster\_get\_credentials](#output\_eks\_cluster\_get\_credentials) | Command for getting the credentials for accessing the Kubernetes Cluster. |
| <a name="output_eks_cluster_name"></a> [eks\_cluster\_name](#output\_eks\_cluster\_name) | Kubernetes Cluster Name. |
| <a name="output_eks_cluster_security_group_id"></a> [eks\_cluster\_security\_group\_id](#output\_eks\_cluster\_security\_group\_id) | Security group ids attached to the cluster control plane. |
| <a name="output_eks_iam_role_arn"></a> [eks\_iam\_role\_arn](#output\_eks\_iam\_role\_arn) | The ARN of the EKS IAM role. |
| <a name="output_eks_load_balancer_security_group"></a> [eks\_load\_balancer\_security\_group](#output\_eks\_load\_balancer\_security\_group) | The security group linked with the EKS load balancer. |
| <a name="output_eks_service_accounts"></a> [eks\_service\_accounts](#output\_eks\_service\_accounts) | The service accounts that will able to assume the EKS IAM Role. |
| <a name="output_helm_values"></a> [helm\_values](#output\_helm\_values) | The `values.yaml` file for installing Nebuly with Helm.<br/><br/>  The default standard configuration is used, which uses Nginx as ingress controller and exposes the application to the Internet. This configuration can be customized according to specific needs. |
| <a name="output_helm_values_bootstrap"></a> [helm\_values\_bootstrap](#output\_helm\_values\_bootstrap) | The `bootrap.values.yaml` file for installing the Nebuly AWS Boostrap chart with Helm. |
| <a name="output_openai_api_key_secret_name"></a> [openai\_api\_key\_secret\_name](#output\_openai\_api\_key\_secret\_name) | The name of the secret storing the OpenAI API Key. |
| <a name="output_s3_bucket_ai_models"></a> [s3\_bucket\_ai\_models](#output\_s3\_bucket\_ai\_models) | The details of the bucket used as model registry for storing the AI Models |
| <a name="output_secret_provider_class"></a> [secret\_provider\_class](#output\_secret\_provider\_class) | The `secret-provider-class.yaml` file to make Kubernetes reference the secrets stored in the Key Vault. |


## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_acm_certificate_arn"></a> [acm\_certificate\_arn](#input\_acm\_certificate\_arn) | If set, use AWS NLB TLS termination with this ACM cert ARN | `string` | `null` | no |
| <a name="input_allowed_inbound_cidr_blocks"></a> [allowed\_inbound\_cidr\_blocks](#input\_allowed\_inbound\_cidr\_blocks) | CIDR blocks from which inbound connections will be accepted. Use 0.0.0.0/0 for allowing all inbound traffic. | `map(string)` | `{}` | no |
| <a name="input_create_eks_load_balancer_security_group"></a> [create\_eks\_load\_balancer\_security\_group](#input\_create\_eks\_load\_balancer\_security\_group) | If true, the module creates the EKS load balancer security group. If false, the module does not create one and may optionally use a provided security group id. | `bool` | `true` | no |
| <a name="input_create_security_group_rules"></a> [create\_security\_group\_rules](#input\_create\_security\_group\_rules) | If True, add to the specified security group the rules required for allowing connectivity between the provisioned services among all the specified subnets. | `bool` | `false` | no |
| <a name="input_eks_cloudwatch_observability_enabled"></a> [eks\_cloudwatch\_observability\_enabled](#input\_eks\_cloudwatch\_observability\_enabled) | If true, install the CloudWatch Observability add-on.<br/>  The add-on installs the CloudWatch agent to send infrastructure metrics from the cluster, <br/>  installs Fluent Bit to send container logs, and also enables CloudWatch Application Signals <br/>  to send application performance telemetry. | `bool` | `false` | no |
| <a name="input_eks_cluster_admin_arns"></a> [eks\_cluster\_admin\_arns](#input\_eks\_cluster\_admin\_arns) | List of ARNs that will be granted the role of Cluster Admin over EKS | `set(string)` | `[]` | no |
| <a name="input_eks_cluster_endpoint_public_access"></a> [eks\_cluster\_endpoint\_public\_access](#input\_eks\_cluster\_endpoint\_public\_access) | Indicates whether or not the Amazon EKS public API server endpoint is enabled. | `bool` | n/a | yes |
| <a name="input_eks_cluster_security_group_id"></a> [eks\_cluster\_security\_group\_id](#input\_eks\_cluster\_security\_group\_id) | Optional: existing security group id for the EKS control plane (cluster SG). If null, module creates one. | `string` | `null` | no |
| <a name="input_eks_create_node_security_group"></a> [eks\_create\_node\_security\_group](#input\_eks\_create\_node\_security\_group) | If true, the module creates the EKS worker nodes security group. | `bool` | `true` | no |
| <a name="input_eks_create_security_group"></a> [eks\_create\_security\_group](#input\_eks\_create\_security\_group) | If true, the module creates the EKS cluster security group. | `bool` | `true` | no |
| <a name="input_eks_enable_cluster_creator_admin_permissions"></a> [eks\_enable\_cluster\_creator\_admin\_permissions](#input\_eks\_enable\_cluster\_creator\_admin\_permissions) | Indicates whether or not to add the cluster creator (the identity used by Terraform) as an administrator via access entry. | `bool` | `true` | no |
| <a name="input_eks_enable_prefix_delegation"></a> [eks\_enable\_prefix\_delegation](#input\_eks\_enable\_prefix\_delegation) | If true, enable the prefix delegation for the EKS cluster to increase the <br/>  number of available IP addresses for the pods.<br/><br/>  This should be enabled only if the cluster subnet have limited IP addresses available.<br/><br/>  For more information, see: https://docs.aws.amazon.com/eks/latest/userguide/cni-increase-ip-addresses.html. | `bool` | `false` | no |
| <a name="input_eks_kubernetes_version"></a> [eks\_kubernetes\_version](#input\_eks\_kubernetes\_version) | Specify which Kubernetes release to use. | `string` | n/a | yes |
| <a name="input_eks_managed_node_groups"></a> [eks\_managed\_node\_groups](#input\_eks\_managed\_node\_groups) | The managed node groups of the EKS cluster. | <pre>map(object({<br/>    instance_types = set(string)<br/>    min_size       = number<br/>    max_size       = number<br/>    desired_size   = optional(number)<br/>    subnet_ids     = optional(list(string), null)<br/>    ami_type       = optional(string, "AL2023_x86_64_STANDARD")<br/>    block_device_mappings = optional(map(object({<br/>      device_name = optional(string, "/dev/xvda")<br/>      ebs = optional(object({<br/>        delete_on_termination = optional(bool)<br/>        encrypted             = optional(bool, true)<br/>        volume_size           = optional(number, 128)<br/>        volume_type           = optional(string, "gp3")<br/>      }))<br/>    })))<br/>    disk_size_gb               = optional(number, 128)<br/>    tags                       = optional(map(string), {})<br/>    use_custom_launch_template = optional(bool, true)<br/>    labels                     = optional(map(string), {})<br/>    taints = optional(map(object({<br/>      key    = string<br/>      value  = optional(string)<br/>      effect = string<br/>    })))<br/>    network_interfaces = optional(list(object({<br/>      associate_public_ip_address = bool<br/>    })), null)<br/>    use_ecr = optional(bool, false)<br/>  }))</pre> | <pre>{<br/>  "ch-01": {<br/>    "ami_type": "AL2023_ARM_64_STANDARD",<br/>    "block_device_mappings": {<br/>      "sdc": {<br/>        "device_name": "/dev/xvda",<br/>        "ebs": {<br/>          "delete_on_termination": true,<br/>          "encrypted": true,<br/>          "volume_size": 128,<br/>          "volume_type": "gp3"<br/>        }<br/>      }<br/>    },<br/>    "desired_size": 1,<br/>    "instance_types": [<br/>      "r7g.xlarge"<br/>    ],<br/>    "labels": {<br/>      "nebuly.com/reserved": "clickhouse"<br/>    },<br/>    "max_size": 1,<br/>    "min_size": 1,<br/>    "taints": {<br/>      "clickhouse": {<br/>        "effect": "NO_SCHEDULE",<br/>        "key": "nebuly.com/reserved",<br/>        "value": "clickhouse"<br/>      }<br/>    }<br/>  },<br/>  "gpu-a10": {<br/>    "ami_type": "AL2023_x86_64_NVIDIA",<br/>    "block_device_mappings": {<br/>      "sdc": {<br/>        "device_name": "/dev/xvda",<br/>        "ebs": {<br/>          "delete_on_termination": true,<br/>          "encrypted": true,<br/>          "volume_size": 128,<br/>          "volume_type": "gp3"<br/>        }<br/>      }<br/>    },<br/>    "desired_size": 0,<br/>    "disk_size_gb": 128,<br/>    "instance_types": [<br/>      "g5.12xlarge"<br/>    ],<br/>    "labels": {<br/>      "nebuly.com/accelerator": "nvidia-ampere-a10",<br/>      "nvidia.com/gpu.present": "true"<br/>    },<br/>    "max_size": 1,<br/>    "min_size": 0,<br/>    "tags": {<br/>      "k8s.io/cluster-autoscaler/enabled": "true"<br/>    },<br/>    "taints": {<br/>      "gpu": {<br/>        "effect": "NO_SCHEDULE",<br/>        "key": "nvidia.com/gpu"<br/>      }<br/>    }<br/>  },<br/>  "workers": {<br/>    "block_device_mappings": {<br/>      "sdc": {<br/>        "device_name": "/dev/xvda",<br/>        "ebs": {<br/>          "delete_on_termination": true,<br/>          "encrypted": true,<br/>          "volume_size": 128,<br/>          "volume_type": "gp3"<br/>        }<br/>      }<br/>    },<br/>    "desired_size": 1,<br/>    "instance_types": [<br/>      "r5.xlarge"<br/>    ],<br/>    "max_size": 1,<br/>    "min_size": 1<br/>  }<br/>}</pre> | no |
| <a name="input_eks_node_security_group_id"></a> [eks\_node\_security\_group\_id](#input\_eks\_node\_security\_group\_id) | Optional: existing security group id for EKS worker nodes (shared node SG). If null, module creates one. | `string` | `null` | no |
| <a name="input_eks_service_accounts"></a> [eks\_service\_accounts](#input\_eks\_service\_accounts) | The service accounts that will able to assume the EKS IAM Role. | <pre>list(object({<br/>    name : string<br/>    namespace : string<br/>  }))</pre> | <pre>[<br/>  {<br/>    "name": "aws-load-balancer-controller",<br/>    "namespace": "kube-system"<br/>  },<br/>  {<br/>    "name": "cluster-autoscaler",<br/>    "namespace": "kube-system"<br/>  },<br/>  {<br/>    "name": "cluster-autoscaler",<br/>    "namespace": "nebuly"<br/>  },<br/>  {<br/>    "name": "cluster-autoscaler",<br/>    "namespace": "nebuly-bootstrap"<br/>  },<br/>  {<br/>    "name": "aws-load-balancer-controller",<br/>    "namespace": "nebuly"<br/>  },<br/>  {<br/>    "name": "nebuly",<br/>    "namespace": "nebuly"<br/>  },<br/>  {<br/>    "name": "nebuly",<br/>    "namespace": "default"<br/>  }<br/>]</pre> | no |
| <a name="input_google_sso"></a> [google\_sso](#input\_google\_sso) | Settings for configuring the Google SSO integration. | <pre>object({<br/>    client_id : string<br/>    client_secret : string<br/>    role_mapping : map(string)<br/>  })</pre> | `null` | no |
| <a name="input_k8s_image_pull_secret_name"></a> [k8s\_image\_pull\_secret\_name](#input\_k8s\_image\_pull\_secret\_name) | The name of the Kubernetes Image Pull Secret to use. <br/>  This value will be used to auto-generate the values.yaml file for installing the Nebuly Platform Helm chart. | `string` | `"nebuly-docker-pull"` | no |
| <a name="input_microsoft_sso"></a> [microsoft\_sso](#input\_microsoft\_sso) | Settings for configuring the Microsoft SSO integration. | <pre>object({<br/>    tenant_id : string<br/>    client_id : string<br/>    client_secret : string<br/>    role_mapping : map(string)<br/>  })</pre> | `null` | no |
| <a name="input_nebuly_credentials"></a> [nebuly\_credentials](#input\_nebuly\_credentials) | The credentials provided by Nebuly are required for activating your platform installation. <br/>  If you haven't received your credentials or have lost them, please contact support@nebuly.ai. | <pre>object({<br/>    client_id : string<br/>    client_secret : string<br/>  })</pre> | n/a | yes |
| <a name="input_okta_sso"></a> [okta\_sso](#input\_okta\_sso) | Settings for configuring the Okta SSO integration. | <pre>object({<br/>    issuer : string<br/>    client_id : string<br/>    client_secret : string<br/>  })</pre> | `null` | no |
| <a name="input_openai_api_key"></a> [openai\_api\_key](#input\_openai\_api\_key) | The API Key used for authenticating with OpenAI. | `string` | `null` | no |
| <a name="input_openai_api_key_secret_arn"></a> [openai\_api\_key\_secret\_arn](#input\_openai\_api\_key\_secret\_arn) | ARN of an existing Secrets Manager secret containing the OpenAI API key. Mutually exclusive with openai\_api\_key. | `string` | `null` | no |
| <a name="input_openai_endpoint"></a> [openai\_endpoint](#input\_openai\_endpoint) | The endpoint of the OpenAI API. | `string` | n/a | yes |
| <a name="input_openai_tier1_model_deployment_name"></a> [openai\_tier1\_model\_deployment\_name](#input\_openai\_tier1\_model\_deployment\_name) | The name of the deployment to use for tier 1 model workloads. | `string` | `"gpt-5.6-sol"` | no |
| <a name="input_openai_tier2_model_deployment_name"></a> [openai\_tier2\_model\_deployment\_name](#input\_openai\_tier2\_model\_deployment\_name) | The name of the deployment to use for tier 2 model workloads. | `string` | `"gpt-5.6-terra"` | no |
| <a name="input_openai_tier3_model_deployment_name"></a> [openai\_tier3\_model\_deployment\_name](#input\_openai\_tier3\_model\_deployment\_name) | The name of the deployment to use for tier 3 model workloads. | `string` | `"gpt-5.6-luna"` | no |
| <a name="input_platform_domain"></a> [platform\_domain](#input\_platform\_domain) | The domain on which the deployed Nebuly platform is made accessible. | `string` | n/a | yes |
| <a name="input_rds_analytics_instance_type"></a> [rds\_analytics\_instance\_type](#input\_rds\_analytics\_instance\_type) | The instance type of the RDS instance hosting the analytics DB. | `string` | `"db.m7g.xlarge"` | no |
| <a name="input_rds_analytics_storage"></a> [rds\_analytics\_storage](#input\_rds\_analytics\_storage) | Storage settings of the analytics DB. | <pre>object({<br/>    allocated_gb : number<br/>    max_allocated_gb : number<br/>    type : string<br/>    iops : optional(number, null)<br/>  })</pre> | <pre>{<br/>  "allocated_gb": 32,<br/>  "max_allocated_gb": 128,<br/>  "type": "gp3"<br/>}</pre> | no |
| <a name="input_rds_auth_instance_type"></a> [rds\_auth\_instance\_type](#input\_rds\_auth\_instance\_type) | The instance type of the RDS instance hosting the auth DB. | `string` | `"db.t4g.small"` | no |
| <a name="input_rds_auth_storage"></a> [rds\_auth\_storage](#input\_rds\_auth\_storage) | Storage settings of the auth DB. | <pre>object({<br/>    allocated_gb : number<br/>    max_allocated_gb : number<br/>    type : string<br/>    iops : optional(number, null)<br/>  })</pre> | <pre>{<br/>  "allocated_gb": 20,<br/>  "max_allocated_gb": 32,<br/>  "type": "gp2"<br/>}</pre> | no |
| <a name="input_rds_availability_zone"></a> [rds\_availability\_zone](#input\_rds\_availability\_zone) | The availabilty zone of the RDS instances. | `string` | `null` | no |
| <a name="input_rds_backup_retention_period"></a> [rds\_backup\_retention\_period](#input\_rds\_backup\_retention\_period) | The retention period, in days, of the daily backups. | `number` | `14` | no |
| <a name="input_rds_backup_window"></a> [rds\_backup\_window](#input\_rds\_backup\_window) | Description: The daily time range (in UTC) during which automated backups are created if they are enabled. Example: '09:46-10:16'. Must not overlap with maintenance\_window. | `string` | `"03:00-06:00"` | no |
| <a name="input_rds_create_db_subnet_group"></a> [rds\_create\_db\_subnet\_group](#input\_rds\_create\_db\_subnet\_group) | n/a | `bool` | `true` | no |
| <a name="input_rds_db_username"></a> [rds\_db\_username](#input\_rds\_db\_username) | The username to connect with the Postgres RDS databases. | `string` | `"nebulyadmin"` | no |
| <a name="input_rds_deletion_protection"></a> [rds\_deletion\_protection](#input\_rds\_deletion\_protection) | If True, enable the deletion protection on the RDS istances. | `bool` | `true` | no |
| <a name="input_rds_maintenance_window"></a> [rds\_maintenance\_window](#input\_rds\_maintenance\_window) | The window to perform maintenance in. Syntax: 'ddd:hh24:mi-ddd:hh24:mi'. Eg: 'Mon:00:00-Mon:03:00'. | `string` | `"Mon:00:00-Mon:03:00"` | no |
| <a name="input_rds_multi_availability_zone_enabled"></a> [rds\_multi\_availability\_zone\_enabled](#input\_rds\_multi\_availability\_zone\_enabled) | If True, provision the RDS instances on multiple availability zones. | `bool` | `true` | no |
| <a name="input_rds_postgres_family"></a> [rds\_postgres\_family](#input\_rds\_postgres\_family) | The PostgreSQL family to use for the RDS instances. | `string` | `"postgres16"` | no |
| <a name="input_rds_postgres_version"></a> [rds\_postgres\_version](#input\_rds\_postgres\_version) | The PostgreSQL version to use for the RDS instances. | `string` | `"16"` | no |
| <a name="input_region"></a> [region](#input\_region) | The region where to provision the resources. | `string` | n/a | yes |
| <a name="input_resource_prefix"></a> [resource\_prefix](#input\_resource\_prefix) | The prefix that will be used for generating resource names. | `string` | n/a | yes |
| <a name="input_secrets_suffix"></a> [secrets\_suffix](#input\_secrets\_suffix) | The suffix that will be appended to the secrets created in AWS Secrets Store. Useful to avoid <br/>  name collisions. <br/><br/>  If null, an auto-generated random suffix will be used.<br/>  If empty string, no suffix will be used. | `string` | `null` | no |
| <a name="input_security_group"></a> [security\_group](#input\_security\_group) | The security group to use. | <pre>object({<br/>    name = string<br/>    id   = string<br/>  })</pre> | n/a | yes |
| <a name="input_subnet_ids"></a> [subnet\_ids](#input\_subnet\_ids) | The IDs of the subnets to attach to the Platform resources. | `set(string)` | n/a | yes |
| <a name="input_tags"></a> [tags](#input\_tags) | Common tags that will be applied to all resources. | `map(string)` | `{}` | no |
| <a name="input_vpc_id"></a> [vpc\_id](#input\_vpc\_id) | The ID of the VPC to use. | `string` | n/a | yes |

## Resources


- resource.aws_iam_role.ebs_csi (/terraform-docs/main.tf#607)
- resource.aws_iam_role_policy_attachment.ai_models__eks_access (/terraform-docs/main.tf#630)
- resource.aws_iam_role_policy_attachment.backups__eks_access (/terraform-docs/main.tf#638)
- resource.aws_iam_role_policy_attachment.ebs_csi_attach (/terraform-docs/main.tf#620)
- resource.aws_s3_bucket.ai_models (/terraform-docs/main.tf#626)
- resource.aws_s3_bucket.backups (/terraform-docs/main.tf#634)
- resource.aws_secretsmanager_secret.admin_user_password (/terraform-docs/main.tf#420)
- resource.aws_secretsmanager_secret.auth_jwt_key (/terraform-docs/main.tf#403)
- resource.aws_secretsmanager_secret.google_sso_credentials (/terraform-docs/main.tf#584)
- resource.aws_secretsmanager_secret.microsoft_sso_credentials (/terraform-docs/main.tf#544)
- resource.aws_secretsmanager_secret.nebuly_credentials (/terraform-docs/main.tf#528)
- resource.aws_secretsmanager_secret.okta_sso_credentials (/terraform-docs/main.tf#564)
- resource.aws_secretsmanager_secret.openai_api_key (/terraform-docs/main.tf#515)
- resource.aws_secretsmanager_secret.rds_analytics_credentials (/terraform-docs/main.tf#141)
- resource.aws_secretsmanager_secret.rds_auth_credentials (/terraform-docs/main.tf#230)
- resource.aws_secretsmanager_secret_version.admin_user_password (/terraform-docs/main.tf#428)
- resource.aws_secretsmanager_secret_version.auth_jwt_key (/terraform-docs/main.tf#411)
- resource.aws_secretsmanager_secret_version.google_sso_credentials (/terraform-docs/main.tf#593)
- resource.aws_secretsmanager_secret_version.microsoft_sso_credentials (/terraform-docs/main.tf#553)
- resource.aws_secretsmanager_secret_version.nebuly_credentials (/terraform-docs/main.tf#535)
- resource.aws_secretsmanager_secret_version.okta_sso_credentials (/terraform-docs/main.tf#573)
- resource.aws_secretsmanager_secret_version.openai_api_key (/terraform-docs/main.tf#523)
- resource.aws_secretsmanager_secret_version.rds_analytics_password (/terraform-docs/main.tf#148)
- resource.aws_secretsmanager_secret_version.rds_auth_password (/terraform-docs/main.tf#237)
- resource.aws_security_group.eks_load_balancer (/terraform-docs/main.tf#436)
- resource.aws_security_group_rule.allow_all_inbound_within_vpc (/terraform-docs/main.tf#475)
- resource.aws_security_group_rule.allow_all_outbound_within_vpc (/terraform-docs/main.tf#486)
- resource.aws_vpc_security_group_ingress_rule.eks_load_balancer_allow_http (/terraform-docs/main.tf#464)
- resource.aws_vpc_security_group_ingress_rule.eks_load_balancer_allow_https (/terraform-docs/main.tf#455)
- resource.random_password.admin_user_password (/terraform-docs/main.tf#416)
- resource.random_password.rds_analytics (/terraform-docs/main.tf#136)
- resource.random_password.rds_auth (/terraform-docs/main.tf#225)
- resource.random_string.secrets_suffix (/terraform-docs/main.tf#26)
- resource.tls_private_key.auth_jwt (/terraform-docs/main.tf#399)
- data source.aws_partition.current (/terraform-docs/main.tf#19)
- data source.aws_subnet.subnets (/terraform-docs/main.tf#20)
