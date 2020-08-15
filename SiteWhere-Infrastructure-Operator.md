# SiteWhere Infrastructure Operator Requirements

This is a high-level overview of the motivations for the infra operator and a general direction in terms of initial requirements and design ideas.

## Motivation
The infrastructure operator will be used to control deployment of the SiteWhere infrastructure components such as Kafka, various databases, MQTT brokers, and other core components used by the microservices. It will allow the infrastructure of the system to be easily tailored for various use cases such as simple deployments or more complex HA production scenarios.

## Target Users
The user audience targeted by the operator is the operations team that deploys SiteWhere infrastructure either via the command line in Community Edition or via a user interface in Enterprise Edition. The approach should make their life easier by allowing them to add/remove/edit components via high-level configuration concepts rather than having to manually edit Helm charts or other low-level mechanisms.

## Operator Requirements
The following is a list of requirements we hope to address with the operator.

### Ease of Configuration
The operator should make the system easy to configure for operations personnel.

* **Modular Component Hierarchy** - The component hierarchy should be modular so that a user can easily navigate to the components he wishes to configure. 
  * There can be high-level groupings such as `Messaging` for Kafka, `Databases` for PostgreSQL, or `Communication` for Mosquitto MQTT. 
  * This approach should also allow an arbitrary number of nested levels. For example `Databases` -> `Cloud` -> `Google Cloud SQL` -> `PostgreSQL`.
  * **Note:** Not all components will result in deployment of Helm charts, but rather may act as metadata for configuring the referenced service. For example the `Google Cloud SQL` reference would contain metadata for connecting to the instance, but would not result in a chart being deployed.
* **Introspection** - The configuration should support runtime introspection.
  * Each node in the configuration tree should be represented by a k8s resource so that the infrastructure can be introspected.
    * Ability to display the current configuration via command line tools such as `swctl`.
    * Ability to expose via API for UI tools such as SiteWhere EE Admin.

### Component Catalog
There will need to be a way to capture the list of components which may be installed via the infra operator.

* **Metadata** - The catalog will provide the metadata used by the EE user interface to choose which components may be added/removed. 
  * The catalog provides the structure for the hierarchy. Think of the catalog as classes and the components that plug into the structure as instances. There may be cases where more than one component plugs into a catalog item (e.g. multiple PostgreSQL servers)
  * Can we offer different catalogs for different cloud providers?
* **Versioning** - Do we support multiple versions of components, or is that locked in the catalog?
  * Maybe catalogs have versions, but the components within them do not so that we can ensure that all the components in a catalog work together well.
* **Dependencies** - Some components may have dependencies on other components being configured. 
  * How do we capture this?

## Ideas for Custom Resource Model
These are some ideas for the potential k8s CRD model structure to capture the above.

#### `InfraCatalog` - Top-level catalog CRD
Captures catalog metadata such as:

* Name
* Description

---

#### `InfraCatalogItemGroup` - Hierarchical entry in an `InfraCatalog`
Grouping in a catalog which may be a child of another catalog item group.

* `InfraCatalog` id _(linked via label)_
* Parent `InfraCatalogItemGroup` id (top-level group if null) _(linked via label)_
* Name
* Description

---

#### `InfraCatalogItem` - Item entry in an `InfraCatalogItemGroup`
Entry in a catalog item group.

* `InfraCatalog` id _(linked via label)_
* `InfraCatalogItemGroup` id _(linked via label)_
* Name
* Description
* Helm chart information (optional)
* Default configuration (map)
* Multiplicity (can support multiple components that match this item?)

To build the catalog hierarchy, you can query for all `InfraCatalogItemGroup` resources with a given `InfraCatalog` id. Then use the `Parent` field to organize the entries into a tree structure. Finally list all the `InfraCatalogItem` entries that match the groups to finish the tree.

---

#### `InfraConfiguration` - Grouping of configured components chosen from an `InfraCatalog`
Organizes infra components which have been configured based on a catalog.

* `InfraCatalog` id _(linked via label)_
* Name
* Description

---

#### `InfraComponent` - Component instance configuration
Contains information about a configured "instance" of a catalog item.

* `InfraConfiguration` id _(linked via label)_
* `InfraCatalogItem` id _(linked via label)_
* Configuration (map) - Merged with default configuration from `InfraCatalogItem`
