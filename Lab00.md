
Objective: The goal for today was to perform the initial setup of two servers, a firewall, and a workstation, ensuring effective communication between them. Additionally, I focused on setting up the `matthew.local` domain and integrating the systems with Active Directory.

Environment Configuration and Key Challenges:

Initial Setup:
   - Configured two servers, a firewall, and a workstation (`WKS01`). Ensured network connectivity and proper settings for seamless communication.

Setting Up `matthew.local` Domain:
   - Successfully established the `matthew.local` domain on one of the servers, preparing for Active Directory integration.

Active Directory Integration:
   - Added `-adm` account to Domain Admins group in `matthew.local`. Faced initial confusion over the object name but resolved it.
   - Attempted joining `WKS01` to the domain, encountered a DNS resolution issue with the AD DC, leading to a deeper exploration of network configurations.

Key Learning Points:

- Importance of DNS in Active Directory connectivity.
- Troubleshooting network issues in a domain environment.
- Precise configuration steps for Windows 10 domain joining.

Reflection:

Today's session was quite insightful, offering a practical understanding of setting up and integrating a networked environment with Active Directory. The challenges encountered emphasized the importance of accurate network and DNS configurations in a Windows domain setting.
