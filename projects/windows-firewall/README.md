# Windows Firewall Administration

**Practical cybersecurity training · Host-based network security · Windows 10**

[← Back to portfolio](../../README.md)

## Objective

Understand how a host firewall controls network traffic and how inbound/outbound rules and exceptions can support a defined security policy.

## Environment

- Windows 10 virtual machine in Oracle VirtualBox
- Windows Defender Firewall
- Course assessment and practical screen recording

## Work documented

The assignment explains the role of a firewall, how to access Windows Defender Firewall, and the difference between inbound and outbound traffic exceptions. It also discusses application-specific rules, port-based filtering and an example of blocking plain HTTP traffic on TCP port 80.

| Topic | What the exercise covers |
| --- | --- |
| Inbound traffic | Restrictions and application-specific exceptions |
| Outbound traffic | Allowing or blocking applications from initiating connections |
| Port filtering | Controlling traffic based on a service port |
| HTTP restriction | Understanding a rule intended to block plain HTTP traffic |

## Security considerations

- Use the minimum access necessary for a legitimate service.
- Review rule direction, matching criteria, action and applicable network profiles.
- Verify behaviour after changing a rule; a configured rule alone is not proof of effective protection.
- Blocking TCP port 80 is not a comprehensive web-security solution and does not replace TLS validation or endpoint security.

## Learning outcomes

This exercise helped me understand host-based traffic filtering, the purpose of rule exceptions and the need to document and verify security configurations.

**Evidence:** The original course PDF and demonstration recording are retained privately. The public case study summarises the written assessment and sampled video evidence; it does not claim independent validation of every rule or test.
