# SiteWhere Infrastructure Operator Requirements

This is a high-level overview of the motivations for the infra operator and a general direction in terms of initial requirements and design ideas.

## Motivation
The infrastructure operator will be used to control deployment of the SiteWhere infrastructure components such as Kafka, various databases, MQTT brokers, and other core components used by the microservices. It will allow the infrastructure of the system to be easily tailored for various use cases such as simple deployments or more complex HA production scenarios.

## Target Users
The user audience targeted by the operator is the operations team that deploys SiteWhere infrastructure either via the command line in Community Edition or via a user interface in Enterprise Edition. The approach should make their life easier by allowing them to add/remove/edit components via high-level configuration concepts rather than having to manually edit Helm charts or other low-level mechanisms.

