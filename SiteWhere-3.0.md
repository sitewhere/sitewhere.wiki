# SiteWhere 3.0
SiteWhere 3.0 is the third major release of the SiteWhere platform which moves from the initial microservice approach introduced in 2.x toward a "Cloud Native" platform more deeply integrated with Kubernetes.

## What Has Changed?
Quite a few aspects of the SiteWhere deployment model and architecture have changed in 3.0. All of the changes are intended to make the system more performant while also making it easier to configure.

### System Lifecycle
SiteWhere 2.x had a single primary Helm chart which bootstrapped both the infrastructure components such as Kakfa and databases as well as the microservices (infrastructure charts were dependencies of the primary chart). This approach meant that all the infrastructure had to be redeployed each time an instance was launched and that multiple instances could not easily share the same infrastructure. 

SiteWhere 3.0 provides two separate Helm charts; one for infrastructure and a separate one for microservices. The infrastructure components are launched at cluster setup time and are rarely updated or shut down. One or more SiteWhere instances may be launched on top of existing infrastructure by executing the microservices Helm chart multiple times with different release names.

### System Configuration
SiteWhere 2.x used its own copy of ZooKeeper (often shared with Kafka) to store system configuration information. While this approach was effective in allowing the configuration to live outside of the microservices, it added to the required infrastructure needs. 

With the move to a cloud native approach, SiteWhere relocates its configuration into Kubernetes custom resources definitions. Kubernetes uses [etcd](https://medium.com/better-programming/a-closer-look-at-etcd-the-brain-of-a-kubernetes-cluster-788c8ea759a5) to store configuration in much the same way that SiteWhere previously used ZooKeeper. As such, the SiteWhere resource hierarchy including both configuration and state, have been moved to Kubernetes. The user provides input in the form of yaml files that configure SiteWhere custom resources and the SiteWhere operator/controller interprets the resources and produces the required Kubernetes resources to realize the configuration.