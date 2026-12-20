# Ubuntu Firewall — Uncomplicated Firewall (UFW)

**Practical cybersecurity training · Linux network security · Rule management**

[← Back to portfolio](../../README.md)

## Objective

Learn the administration of a Linux host firewall through a structured exercise using UFW (Uncomplicated Firewall) on Ubuntu.

## Environment

- Ubuntu virtual lab
- UFW command-line interface
- A 21-task exercise and practical screen recording

## Exercise coverage

| Stage | Topics |
| --- | --- |
| Preparation | Installation, default inbound/outbound policies and firewall activation |
| Service rules | SSH, HTTP and HTTPS service access; selected TCP port ranges |
| Access restriction | Source-address restrictions and targeted port access |
| Review | Interface status, numbered rules and complete firewall rule review |
| Maintenance | Removing rules by index or definition, resetting rules and changing firewall state |

The course exercise uses a deny-incoming / allow-outgoing default policy and explores how exceptions affect that baseline. It includes practice with permitting and denying specific traffic, inspecting rule lists and managing rule lifecycle.

## Defensive considerations

- Remote administration should be restricted to trusted sources and only enabled when needed.
- Allow rules for legacy or unnecessary services should not be carried into production by default.
- Rule ordering and scope matter; review both IPv4 and IPv6 behaviour where applicable.
- Validate authorised and denied traffic independently before treating a configuration as effective.
- Resetting or disabling a firewall is a lab maintenance exercise, not a recommended production baseline.

## Learning outcomes

This project reinforced my understanding of default-deny policies, network access rules, command-line workflows and the importance of reviewing and maintaining firewall configurations.

**Evidence:** The original 21-task worksheet and practical recording are retained privately. This is a summary of the exercise scope and sampled evidence, not a claim that every rule was independently tested.
