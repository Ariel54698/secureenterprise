# Current-State Architecture Diagram

```mermaid
flowchart TD

    Internet[Internet Users]
    Vendor[External Vendor]
    Remote[Remote Employees]

    Firewall[Perimeter Firewall]
    VPN[Traditional VPN]

    Web[Customer360 Web Server]
    App[Application Server]
    DB[(Microsoft SQL Database)]
    Files[Customer Document File Share]

    AD[Active Directory]
    Admin[Administrator Workstation]
    SIEM[Partial SIEM]
    Backup[Backup Server]

    Internet --> Firewall
    Firewall --> Web
    Web --> App
    App --> DB
    App --> Files

    Remote --> VPN
    Vendor --> VPN
    VPN --> Web
    VPN --> App
    VPN --> DB
    VPN --> Files

    Admin --> AD
    Admin --> Web
    Admin --> App
    Admin --> DB

    AD --> Web
    AD --> App

    Firewall -. Partial Logs .-> SIEM
    AD -. Partial Logs .-> SIEM
    Web -. Partial Logs .-> SIEM

    DB --> Backup
    Files --> Backup