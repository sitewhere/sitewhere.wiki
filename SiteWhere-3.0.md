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

### No More Spring
SiteWhere 3.0 no longer uses the Spring Framework or Spring Boot due to performance concerns based on its heavy footprint and relatively slow startup performance. Instead, the core codebase has been reworked to use lighter technologies that are compatible with [GraalVM](https://www.graalvm.org/) which supports extremely fast startup time and small memory footprint. 

In particular, the base boostrap has moved to [Quarkus](https://quarkus.io/) which supports many of the same concepts as Spring while offering compatibility with GraalVM. The goal of the transition is to take advantage of the native compilation capabilities of GraalVM to build native images for SiteWhere microservices, allowing them to start up an order of magnitude faster than the previous services and using a much smaller amount of memory.

## How is a SiteWhere Instance Configured?
SiteWhere configuration no longer depends on XML schemas and binary data stored in the ZooKeeper tree. Instead, custom resource definitions make up a hierarchy of configuration which makes it easy to configure a SiteWhere instance directly in Kubernetes without the need for external agents.

### Declare A `SiteWhereInstance` Resource
Each SiteWhere instance has its own namespace and is defined by a `SiteWhereInstance` resource that specifies how the instance is configured. The instance defined below lives in the `sitewhere` namespace and uses the `default` configuration as well as the `default` dataset.

```yaml
apiVersion: sitewhere.io/v1alpha3
kind: SiteWhereInstance
metadata:
  name: sitewhere1
spec:
  instanceNamespace: sitewhere
  configurationTemplate: default
  datasetTemplate: default
```

The `configurationTemplate` points to an `InstanceConfigurationTemplate` custom resource which defines the instance-level (global) settings for the instance:

```yaml
apiVersion: templates.sitewhere.io/v1alpha3
kind: InstanceConfigurationTemplate
metadata:
  name: default
spec:
  configuration:
    persistenceConfigurations:
      rdbConfigurations:
        default:
          hostname: "${mongodb.host:mongodb}"
          port: "${mongodb.port:27017}"
          databaseName: "${mongodb.tenant.prefix:tenant-[[tenant.id]]}"
      influxDbConfigurations:
        default:
          hostname: "${influxdb.host:influxdb}"
          port: "${influxdb.port:8086}"
          databaseName: "${influxdb.database:[[tenant.id]]}"
      cassandraConfigurations:
        default:
          contactPoints: "${cassandra.contact.points:cassandra}"
          keyspace: "${cassandra.keyspace:tenant_[[tenant.id]]}"
```

The `datasetTemplate` property references an `InstanceDatasetTemplate` resource which contains the scripts used to populate the instance-level entities such as tenants and users. The scripts are written in JavaScript and are compiled by the GraalVM runtime to run inline with the core SiteWhere Java code:

```yaml
apiVersion: templates.sitewhere.io/v1alpha3
kind: InstanceDatasetTemplate
metadata:
  name: default
spec:
  datasets:
    tenantManagement: |
      // Create default tenant if does not exist.
      let tenant = tenantBuilder.getTenantByToken('default')
      if (tenant != null) {
      	logger.info('Default tenant already exists.');
      } else {
        tenant = tenantBuilder.newTenant('default', 'Default Tenant', 'sitewhere1234567890',
          'https://s3.amazonaws.com/sitewhere-demo/sitewhere-small.png', 'default', 'construction')
        tenant.withAuthorizedUserId('admin' )
        tenant.withAuthorizedUserId('noadmin')
        tenant = tenantBuilder.persist(tenant)
      
        logger.info(`[Create Tenant] ${tenant.getToken()}`)
      }
    userManagement: |
      let SiteWhereAuthority = Java.type('com.sitewhere.spi.user.SiteWhereAuthority')
      let AccountStatus = Java.type('com.sitewhere.spi.user.AccountStatus')
      
      // Use default system authorities tree.
      let authIds = [];
      let allAuthorities = []
      allAuthorities.push.apply(allAuthorities, SiteWhereAuthority.values());

      allAuthorities.forEach(authority => {
        // Add any authorities not already present.
        if (!userBuilder.hasAuthority(authority.getName())) {
          let newAuth = userBuilder.newGrantedAuthority(authority.getName())
          newAuth.withDescription(authority.getDescription())
          newAuth.withParent(authority.getParent())
          newAuth.makeGroup(authority.isGroup())
          newAuth = userBuilder.persist(newAuth)
          logger.info(`[Create Authority] ${newAuth.getAuthority()}`)
        }
        if (!authority.isGroup()) {
          authIds.push(authority.getName())
        }
      })
      
      // Only add users if no data in system.
      if (!userBuilder.hasUsers()) {
        // Create the primary admin user.
        let adminUser = userBuilder.newUser('admin', 'password', 'Admin', 'User')
        adminUser.withStatus(AccountStatus.Active) 
        authIds.forEach(auth => adminUser.withAuthority(auth))
        adminUser = userBuilder.persist(adminUser)
        logger.info(`[Create User] ${adminUser.getUsername()}`)
        
        
        // Create the default non-admin user.
        let nonAdminUser = userBuilder.newUser('noadmin', 'noadmin', 'Non-Admin', 'User')
        nonAdminUser.withStatus(AccountStatus.Active) 
        authIds.forEach(auth => {
        	if (auth != SiteWhereAuthority.ViewServerInfo.getName() &&
        	    auth != SiteWhereAuthority.AdminTenants.getName() &&
        	    auth != SiteWhereAuthority.AdminUsers.getName()) {
        	  nonAdminUser.withAuthority(auth)
        	}
        })
        nonAdminUser = userBuilder.persist(nonAdminUser)
        logger.info(`[Create User] ${nonAdminUser.getUsername()}`)
      }
```
## How are Tenants Configured?
Tenants are also part of the Kubernetes CRD hierarchy in SiteWhere 3.0. They are no longer stored in the database, though they may still be accessed by the tenant APIs which delegate to the Kubernetes API server. Tenants may be created manually by submitting yaml to the k8s API server or via the SiteWhere APIs (either directly using REST or via the admin UI). Default system tenants may be configured by the `tenantManagement` dataset template as shown in the yaml above.