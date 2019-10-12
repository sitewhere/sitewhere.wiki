# SiteWhere 2.3 Kubernetes Integration Plan

SiteWhere 2.3 will move much of the configuration which was previously held in Apache Zookeeper into Kubernetes [custom resource definitions](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/). A SiteWhere Kubernetes [operator](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/) will monitor the resources and configure the Kubernetes internal objects to match the requested system state.

## SiteWhere Custom Resource Definitions

The following custom CRDs will be added in order to mirror the SiteWhere instance topology in Kubernetes.

### `SiteWhereInstance`
The `SiteWhereInstance` CRD represents a instance of SiteWhere running in a Kubernetes cluster. There should only be a single `SiteWhereInstance` resource per Kubernetes namespace. This resource captures any top-level information about the instance.

### `InstanceDatasetTemplate`
Contains scripts used to bootstrap a new instance. This includes the list of default system users to create as well as any default tenants which should be created.

### `SiteWhereTenant`
The `SiteWhereTenant` CRD represents a tenant which belongs to a `SiteWhereInstance`. It contains information such as tenant name, branding information, and pointers to the templates used to initially configure the tenant.

### `TenantConfigurationTemplate`
Contains configuration information which is used to set the default configuration for a newly created tenant. 

### `TenantDatasetTemplate`
Contains scripts which are used to bootstrap tenant data at initialization.

### `SiteWhereMicroservice`
Represents settings for one microservice belonging to a `SiteWhereInstance`. Instances of this resource contain all of the key information that was previously held in the Helm templates for the microservices. Helm is still used to pass high-level configuration parameters to the microservice, but many of the underlying configuration choices will now be made by the operator.

### `TenantEngineConfiguration`
Represents the current configuration of a `SiteWhereMicroservice` for a single `SiteWhereTenant`. The configuration content is specific to the microservice tenant engine being configured.

## Helm Changes

The Helm charts for a SiteWhere instance will now be more condensed since much of the low-level configuration can be handled in the operator. For instance, when deploying a microservice, a single `SiteWhereMicroservice` resource will be translated by the operator into a `Deployment`, `Service`, and any other resources that are required at runtime.

## System Bootstrap Flow

### Bootstrap Instance

An instance is bootstrapped by adding a `SiteWhereInstance` resource along with the list of `SiteWhereMicroservice` resources that represent the microservices used to realize the instance. The microservices can bootstrap based completely on Kubernetes resources and no longer require Zookeeper.

### Instance Management Microservice Goes Away

All of the functionality in the current Instance Management microservice will now be taken care of by the SiteWhere operator. The task of bootstrapping tenants can be launched as `Job` resources which handle the tasks. There is no need to monitor the instance topology any more since that is always reflected by the k8s resources.

### Populate Initial Users/Tenants

Depending on the `InstanceDatasetTemplate` associated with the `SiteWhereInstance`, users and tenants may be automatically bootstrapped into the instance. Each tenant created by the scripts will result in a `SiteWhereTenant` resource being added (the existing APIs will be updated to create k8s resources rather than Zookeeper data). This bootstrap process will probably be moved into a [`Job`](https://kubernetes.io/docs/concepts/workloads/controllers/jobs-run-to-completion/) rather than the current approach of using a Kafka queue feeding updates to the instance management microservice.

When a new `SiteWhereTenant` is detected by the operator, the `TenantConfigurationTemplate` is looked up in order to determine the default configuration for the new tenant. For each `SiteWhereMicroservice` associated with the instance, a new `TenantEngineConfiguration` is created that corresponds to the tenant/microservice combination. The operator realizes the configuration as a [`ConfigMap`](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/) which is made available to the microservice pods at runtime.
