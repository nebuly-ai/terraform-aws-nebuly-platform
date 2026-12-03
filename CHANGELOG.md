# Changelog

## v0.15.9

- Remove the Loki `minio` values, required by nebuly-platform chart v1.114.0 and later: its Loki chart no longer bundles MinIO and rejects the `minio` key. Loki keeps logs on its `gp3-csi` volume.

## v.0.15.8

- Configure OpenAI deployment names for each model tier, retaining the shared deployment name as a fallback.

## v0.15.7

- Enable the MCP server by default and configure its `/mcp` endpoint and ingress route.
- Refresh examples for module v0.15.7, AWS provider 6.23, EKS 1.34, and the OpenAI API endpoint.

## v0.15.6

- Configure the VPC CNI add-on to install before compute nodes, independently of prefix delegation.

## v0.15.5

- Update the basic example to module v0.15.5 and EKS 1.34, including explicit worker and GPU node group configuration.

## v0.15.4

- Set `gp3-csi` as the persistence storage class for Loki and MinIO.

## v0.15.3

- Normalize Secrets Manager OpenAI key ARNs by trimming whitespace and removing the generated six-character suffix from the secret name.

## v0.15.2

- Complete Microsoft SSO authentication by storing client credentials in Secrets Manager and exposing them through the SecretProviderClass.
- Update the Microsoft SSO documentation.

## v0.15.1

- Add the `use_ecr` option to managed node groups and attach the ECR read-only policy when enabled.

## v0.15.0

- Configure Kafka to run in KRaft mode.

## v0.14.2

- Remove validation rules that incorrectly rejected valid OpenAI secret, load balancer CIDR, and existing EKS security group configurations.

## v0.14.1

- Allow managed node groups to customize network interfaces.

## v0.14.0

- Add options to create or reuse EKS cluster and node security groups, and to control creation of the load balancer security group.
- Support an existing Secrets Manager ARN for the OpenAI API key and add Microsoft SSO configuration.
- Expand the accepted EKS Kubernetes versions through 1.34 and update examples.

## v0.13.0

- Allow using existing ACM certificates instead of Let's Encrypt.

## v0.12.0

- Upgrade EKS node groups to Amazon Linux 2023 (AL2023). \
This moves all managed node groups off Amazon Linux 2, aligning with AWS’s current, supported EKS AMI track. \
**Note**: The upgrade requires node group replacement, so instances are rolled in a blue/green fashion via new Auto Scaling Groups.
- `managed_group_defaults` is no longer a standalone variable.
It has been moved under `managed_groups` and should now be configured inline per managed group.

## v0.11.0

- ClickHouse backups S3 bucket

## v0.10.0

- Google SSO
- ClickHouse

## v0.9.0

- Update generated `values.yaml` for Nebuly Platform Helm chart to version 1.27.0
- Remove NVIDIA T4 Node Pool (not needed anymore from Nebuly version 1.27.0)
- Add Kubernetes and RDS versions validation

## v0.8.0

- Add optional EKS prefix delegation (variable `eks_enable_prefix_delegation`)
- Update default Kubernetes version used in examples to 1.31

## v0.7.0

- New Helm templates

## v0.6.2

- Default resource limits for lion linguist service

## v0.6.1

- Use gpt3-csi as default storage class

## v0.6.0

- Use gp3 for EBS volumes of EKS nodes.
- Encrypt EBS volumes of EKS nodes.

## v0.5.1

### Minor fixes

- Missing ClusterIssuer in Helm values default configuration.

## v0.5.0

### Features

- Okta SSO integration

## v0.4.4

### Fixes

- Run Actions Processsing job on multiple GPUs.

## v0.4.3

### Fixes

- Fix missing `awsRegion` param in generated `values-bootstrap.yaml` file.

## v0.4.0

### Features

- Automatic generation of `values.yaml` for the installation of [Nebuly Platform](https://github.com/nebuly-ai/helm-charts/tree/main/nebuly-platform) Helm chart.
- Automatic generation of `values-bootsrap.yaml` for the installation of [Bootstrap AWS](https://github.com/nebuly-ai/helm-charts/tree/main/bootstrap-aws) Helm chart.
- Automatic generation of the Kubernetes Secret Provider Class manifest.

### Breaking Changes

New required variables:

- `k8s_image_pull_secret_name`: The name of the Kubernetes Image Pull Secret to use.
  This value will be used to auto-generate the values.yaml file for installing the Nebuly Platform Helm chart.
- `nebuly_credentials`: The credentials provided by Nebuly are required for activating your platform installation.
  If you haven't received your credentials or have lost them, please contact support@nebuly.ai.
- `platform_domain`: The domain on which the deployed Nebuly platform is made accessible.
- `openai_endpoint`: The endpoint of the OpenAI API.
- `openai_gpt4_deployment_name`: The name of the deployment to use for the GPT-4 model.