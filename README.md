The provided repository holds the vulnerable Entra ID environment. You deploy this into your own test tenant to practice real-world attack techniques and see how to defend against them.

Entra Goat: Entra ID Security Lab
An intentionally vulnerable Microsoft Entra ID environment designed to master offensive and defensive cloud security.
Project Overview
This project explores the mechanics of privilege escalation, misconfigurations, and identity-based attacks within a cloud ecosystem. By deploying this lab, I analyze how attackers Exploit Entra ID and implement robust countermeasures.

Key Challenges
 * Privilege Escalation: Identifying paths from standard user to Global Administrator.
 * App Registration Exploitation: Discovering secrets and permissions misused by custom applications.
 * Securing the Environment: Applying Conditional Access, Privileged Identity Management, and Entra ID hardening best practices.

How to Get Started
 * Deploy the Lab: Use the official Semperis EntraGoat repository to deploy the intentionally vulnerable environment into your test Microsoft Entra ID tenant.
 * Execute Challenges: Explore the environment to identify misconfigurations and test attack methodologies.
 * Document & Remediate: Create a walk-through of your findings, explain the root cause, and implement the necessary remediation steps.

Key Highlights (Recruitment Points)
 * Hands-on Threat Modeling: Demonstrated ability to analyze and exploit cloud identity vulnerabilities.
 * Offensive & Defensive Balance: Not only breaking configurations, but proving how to secure them.
 * Methodical Documentation: Clear reporting showing technical depth and problem-solving skills.
   
[Entra Goat Lab Deployment]
   │   └──> [Test Tenant Setup]

[Hands-on Challenges] (Offensive)
   │
   ├──> [Privilege Escalation]
   │     └──> [Test Admin Paths]
   │
   └──> [App Registration Exploitation]
         └──> [Abuse Permissions]

[Root Cause Analysis]
   │
   ├──> [Identify Misconfigurations]
   └──> [Understand Attack Vectors]

[Remediation & Hardening] (Defensive)
   │
   ├──> [Apply Conditional Access]
   └──> [Implement Privileged Identity Management]

[Documentation]
   │
   └──> [Write Final Walkthrough & Report]

Tip on the Semperis Repo: Treat it as your live lab. Clone or use it to deploy the vulnerable setup in your test tenant, explore the specific challenges, and use that environment to verify your understanding and remedies.
Should we begin by setting up the repository structure, or do you want to dive into the lab first?
