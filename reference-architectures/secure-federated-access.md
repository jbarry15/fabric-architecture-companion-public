# Reference Architecture: Secure Federated Access

Based on [Implement a secure federated access data platform with Fabric](https://learn.microsoft.com/en-us/azure/architecture/guide/fabric/fabric-secure-federated-access). See the [architecture diagram and explanation](https://learn.microsoft.com/en-us/azure/architecture/guide/fabric/fabric-secure-federated-access#architecture) or download Microsoft's [editable Visio diagram](https://arch-center.azureedge.net/fabric-secure-federated-access.vsdx).

## When to use this pattern

Use this single-tenant pattern when business domains own and share data products under common platform guardrails, while selected sensitive workloads need stronger network isolation. It complements the [Medallion architecture](end-to-end-medallion.md): domain ownership and access boundaries apply across Bronze, Silver, and Gold.

## Architecture pattern

![Secure federated access architecture showing domain workspaces, identity and network controls, and OneLake shortcuts](images/secure-federated-access.png)

The diagram shows domain workspaces sharing data through OneLake shortcuts, with identity and network controls applied to their access paths. Source: [Microsoft Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/guide/fabric/fabric-secure-federated-access#architecture).

## Recommended design

| Area | Approach | Watch-out |
|------|----------|-----------|
| Ownership | The platform team sets identity, governance, capacity, and operational guardrails; domain teams own their data products and workspaces. | Fabric domains organize and delegate governance; domain membership does not grant data access. |
| Workspaces | Separate products or environments when ownership, permissions, lifecycle, or sensitivity differs. Separate consumer and restricted workspaces where appropriate. | Shared capacity still means shared compute; workspace separation alone does not isolate performance. |
| Identity and access | Use Microsoft Entra groups and Conditional Access, least-privilege workspace and item permissions, and applicable OneLake, SQL, or semantic-model security. | Admin, Member, and Contributor roles can provide broad access that OneLake security roles do not restrict. |
| Inbound networking | Keep public endpoints where identity and authorization meet requirements; use workspace private links and block public access only where the threat model requires it. | Verify supported workloads, clients, and dependencies before restricting access. |
| Outbound networking | Apply workspace outbound access protection where supported and explicitly approve required connections. Use managed private endpoints, connection rules, or gateways as appropriate to the workload. | Inbound private access does not independently control outbound data movement. |
| Data sharing | Publish governed products and use OneLake shortcuts when their identity, availability, and network characteristics fit. Document producer and consumer responsibilities. | Validate the actual engine and shortcut authentication path: passthrough, delegated identity, and item-owner access can enforce different permissions. |

For private cross-workspace access, a client private endpoint alone does not provide workspace-to-workspace connectivity. When a target workspace restricts public inbound access, use a supported managed private endpoint or data gateway path; support depends on the specific scenario. See [cross-workspace communication](https://learn.microsoft.com/en-us/fabric/security/security-cross-workspace-communication) and [shortcut security](https://learn.microsoft.com/en-us/fabric/onelake/onelake-shortcut-security).

## Validate before production

1. Assign platform and domain owners and record data-product consumers, classifications, support responsibilities, and environment-specific identities.
2. Verify licensing, tenant settings, workload support, network approvals, DNS, regional and residency requirements, and cross-workspace dependencies.
3. Test allowed and denied access using representative consumer, producer, administrator, and automation identities through every intended engine and connection path. Test removal of access as well.
4. Confirm the architecture against organizational security, privacy, resilience, and compliance requirements; the reference architecture alone does not establish compliance.

## Related guidance

- [Fabric deployment patterns](deployment-patterns.md)
- [Security best practices](../security/best-practices.md)
- [Network security](../security/network-security.md)
- [OneLake shortcuts](../best-practices/onelake-shortcuts.md)
- [Workspace outbound access protection](https://learn.microsoft.com/en-us/fabric/security/workspace-outbound-access-protection-overview)
