All about definition files: what they are and how to write them.

## Contents

- [Contents](#contents)
- [What Are They?](#what-are-they)
- [What Is The Syntax?](#what-is-the-syntax)
- [List of Supported EDRs](#list-of-supported-edrs)


## What Are They?

Sigma rule files are collections of queries in YAML format that are EDR-agnostic. This allows you to write more complex queries (as compared to definition files) that can be used across different products.

Use-cases include
- Search for IOCs across all machines in an EDR platform
- Baseline environments and identify commonly used tools and any outliers
- Inventory programs based on execution history
- Test detector logic to reduce noise and tune for accuracy
- Hunt for behavior too noisy or false-positive prone to be used as automated detector logic.

## What Is The Syntax?

Examples of these rules can be found here: https://github.com/SigmaHQ/sigma

There also many articles available on how to write these
- https://intezer.com/blog/threat-hunting/intro-to-sigma-rules/
- https://socprime.com/blog/sigma-rules-the-beginners-guide/


## List of Supported EDRs

**Note:** Sigma support is determined by libraries created and maintained by the open source community

- Microsoft Defender for Endpoint https://github.com/AttackIQ/pySigma-backend-microsoft365defender
- SentinelOne Deep Visibility https://github.com/7RedViolin/pySigma-backend-sentinelone
- VMware Carbon Black EDR and VMware Carbon Black Enterprise EDR https://github.com/7RedViolin/pySigma-backend-carbonblack
