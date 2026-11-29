# Day 84: Domain Trust Relationships & Cross-Domain Hardening in Active Directory

## Overview
Continued the Active Directory learning track by exploring how trust relationships connect domains, why cross-domain boundaries require careful scoping, and how separating sensitive/administrative systems from routine systems reduces cross-domain risk in authorized environments.

## Key Concepts Learned

### 1. Domain Trust Relationships
- **Purpose:** Connects domains or forests so authenticated identities can access permitted resources across domain boundaries without duplicating accounts everywhere.
- **Risk Consideration:** Unnecessary or overly broad trusts and permissions between domains can allow issues in one area to spill across boundaries if a connected system or domain is compromised.

### 2. Boundary Hardening & Safe Lab Practice
- **Defensive Controls:** Connect domains only when there is a clear operational need, keep cross-domain access tightly scoped, separate high-privilege/administrative systems from everyday systems, and monitor cross-domain activity.
- **Lab & Privacy Discipline:** Practice strictly in authorized labs and exclude real passwords, private network IPs, or personal data from public documentation.

## Key Takeaways
- Connecting domains only when justified and keeping administrative/sensitive systems separated meaningfully lowers cross-domain risk.
- Narrow trust scope, clear privilege separation, and monitoring keep boundaries resilient.
