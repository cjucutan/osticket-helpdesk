# osticket-helpdesk

This project simulates a real IT service desk deplohyment using osTicket, which is a free widely used open-source help desk platform.

This project is broken down into three parts that mirror how a help desk is actually stood up in a company: build the environment, configure for real operations, and then run tickets through it the way a live service desk would.

Each part gets its own written doc with screenshots, and together they forma a single repository

## Tech-Stack

- Windows 10 VM
- IIS
- PHP
- MySQL
- OsTicket
- HeidiSQL
- PHP Manager

| Project                         | Docs                             |
| ------------------------------- | -------------------------------- |
| Prerequisites & Installation    | [Notes](prereqs&installation.md) |
| Post-Installation Configuration | [Notes](postconfig.md)           |
| Ticket Lifecycle & SLAs         | [Notes](ticketlifecycle.md)      |

## Skills Demonstrated

- Windows administration
- IIS web server configuration
- ITSM/help desk configuration
- SLA management
- Incident Escalation

## What I learned

Through this project, I learned how to deploy and configure osTicket on Windows Server using IIS, PHP, and MySQL. I gained hands-on experience creating departments, agents, SLA plans, and ticket filters to simulate a real IT service desk. I also practiced managing the full ticket lifecycle, including password resets, hardware issue escalation from Tier 1 to Tier 2, and SLA tracking. Overall, this project strengthened my understanding of IT support workflows, troubleshooting, and IT service management (ITSM) concepts while giving me experience documenting a professional home lab.
