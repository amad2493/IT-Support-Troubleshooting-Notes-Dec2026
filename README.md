# IT Support Troubleshooting Notes (Dec 2026)

A collection of straightforward, practical checklists and reference notes for day-to-day desktop and IT support tasks.

## Guides

1. [Windows 10/11 Clean USB Installation Checklist](windows-usb-clean-install.md)
   Creating bootable installation media, BIOS/UEFI boot selection, clean partitioning, updates, drivers, and post-install setup.
2. [Basic Windows Network Troubleshooting](network-troubleshooting-basics.md)
   Everyday diagnostic commands (`ipconfig`, `ping`, `tracert`), physical checks, and quick plain-English explanations of DHCP, DNS, and RBAC.
3. [NVMe M.2 SSD Installation & Setup Checklist](nvme-ssd-upgrade-checklist.md)
   Safe installation steps, BIOS verification, and initializing a new drive in Windows Disk Management.
4. [Local SQL Server Express & ODBC Connectivity Notes](sql-server-express-odbc-setup.md)
   Troubleshooting checklist based on setting up Python Flask with Microsoft SQL Server Express via `pyodbc`.

## Approach to Troubleshooting

When dealing with an unfamiliar issue:
1. Reproduce the problem and note any exact error messages.
2. Check the simplest causes first (cables, power, restarts, recent updates, permissions).
3. Test one change at a time using official docs or verified troubleshooting references.
4. Document the root cause and fix so the next ticket takes less time.
