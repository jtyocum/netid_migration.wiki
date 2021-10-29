This is an evolving document. It's purpose is to outline the steps involved in the NETID migration, general status on each, etc. For steps that are complicated, they should be separated into a separate linked document.

# Current Environment and Objectives #

## Current Environment ##

* Active Directory (running on Samba 4)
    * Centralized Windows policies using Group Policy
    * Usernames match UW NetIDs
    * Single directory serving Windows, Linux, OmniOS, and macOS systems
* Centralized Storage
    * Combination of OmniOS and CentOS systems with ZFS
    * Storage is exposed using NFS and SMB
    * NFS access is restricted to select servers
* Centralized Printing
    * Most department printers are accessed via printer server using either IPP or SMB
    * Large MFPs have print accounting (printing is charged to a budget) using Papercut
* Web Apps
    * Most web apps don't have authentication, or have internal auth
    * Almost all of our Drupal instances use Shibboleth, and local LDAP for groups
    * RT imports user information via LDAP
* Brain
    * Uses internal authorization system
    * Leverages UW Kerberos / NETID for authentication
* Remote Desktop Services
    * Single RD Gateway, with AD Group based restrictions (both CAP and RAP)
    * RD Session Hosts, mix of 2012R2, 2016, and 2019 (some shared, some workgroup specific)
    * Limited RD access to select workstations for specialized software
* Endpoint systems
    * macOS
    * Windows 10 (mostly), with handful of 7 systems (primarily lab systems)
* Machine Names
    * Most machines are already named according to NETID rules

**NOTE:** DEOHS already has an existing delegated OU, with multiple systems joined to it. So, some steps / processes aren't included, as they are already done.

## Objectives ##

* Full AD Integration
    * Utilizing LDI would introduce additional administrative burden, that isn't necessary in our case
    * Prefer to use Samba / Winbind where possible, reducing the number of pieces that need configuration
    * This approach does mean, that shell, UID / GID, etc. must be set using Winbind template
* Overall reduction in administrative technical debt, e.g. reducing the need for user, group, etc. management scripts
* Ability to support Kerberos for SSH, etc
* Ability to leverage Duo for remotely accessible systems
* Utilize UW Groups to manage system, and data access. Empowering managers / PIs to directly manage their security groups.
* Lay a foundation for utilizing UW-IT shared services, like file storage

# Domain Migration #

## Migration Sequence ##

This process integrates our 4545 and NETID migrations.

1. Request Delegated OU (DEOHS)
2. Create OU Structure
3. Create Groups, https://github.com/jtyocum/uw_groups_create_group
4. Assign admins to their respective groups, e.g. workstation admin accounts to workstations
5. Export / Import Group Policies (adjust SIDs, etc where needed)
6. Begin syncing group memberships from local domain to NETID, https://github.com/jtyocum/uw_groups_domain_sync
7. Push policy update to prevent systems from sleeping
8. Inventory systems to be migrated from Roo to 4545
    - determine which systems are most critical (NFS consumers)
        - mesa3
        - plasmid
        - vector (will be replaced)
9. Setup network ports for systems
    - test ports prior to move
10. Request Duo integration for RD
11. Identify which systems (VMs) should be rebuilt
    - General Purpose RDSH hosts (deohs-pshrdsh01, deohs-pshrdsh02, consolidate in snow)
    - vector
12. Identify which systems (VMs) can be moved prior to main migration
    - web servers (osha, www, portal, rt, invent)
13. Request Duo integration for SSH
14. Build replacement VMs
    - General Purpose RDSH hosts (deohs-pshrdsh01, deohs-pshrdsh02, consolidate in snow)
    - vector
15. Migrate VMs that aren't dependent on NFS
    - web servers (osha, www, portal, rt, invent)
16. Evacuate a VM host at Roo
17. Move evacuated VM host to 4545
    - reprovision system with HyperV (if necessary)
18. Move deohs-pshfs01 from Roo to 4545 (it'll become new primary storage system)
19. Fix Windows desktop names, https://github.com/jtyocum/netid_migration/blob/main/Rename_Windows_to_NETID_Compliant_Name.ps1
    - review systems in GLPI
    - add second A record for each incorrectly named host, with the corrected name
    - ensure incorrectly named systems are online
    - from integrity, run computer rename script
20. Precreate domain accounts for Windows servers (under appropriate OU)
21. Precreate domain accounts for Linux servers (under appropriate OU)
22. Final sync groups from DEOHS to NETID
23. Final sync group membership from DEOHS to NETID
24. Prepare UID / GID translation table (to update permissions on Linux servers)
25. Storage system swap (consolidating med and pacific onto fs01)
    - perform final sync from pacific
    - perform final sync from med
    - join fs01 to NETID
    - update home directory paths to eliminate primary group from paths
    - update ownership on project folders to reflect NETID group naming
    - update ownership on home directories
    - update SIDs in Windows profiles
    - enable NFS exports
    - enable SMB shares
26. Join Windows servers to NETID
27. Join Linux servers to NETID, https://github.com/jtyocum/netid_migration/wiki/Linux
28. Precreate domain accounts for desktops
    - move RD enabled desktops into correct OU
    - move lab instrument desktops into correct OU
    - move OEHOP desktops into correct OU
29. Join Windows desktops to NETID, https://github.com/jtyocum/netid_migration/blob/main/Migrate_Windows_to_NETID_v2.ps1
    - ensure desktop systems are powered on, and on the network
    - from integrity, run NETID join script
30. Fix macOS desktop names
    - review systems in GLPI
    - add second A record for each incorrectly named host, with the corrected name
31. Join macOS desktops to NETID
    - ensure desktop systems are powered on, and on the network
    - from integrity, run NETID join script
32. Verify desktop SPNs are correct, fix if necessary
    - SPNs should be MACHINE.clients.uw.edu


## Misc / Prep ##

### Misc ###

Links / References that don't fit within a specific category.

* Delegated OU, https://itconnect.uw.edu/wares/msinf/ous/
* Migration Template (generic), https://itconnect.uw.edu/wares/msinf/ous/migration/

### Prep ###

* Request OU Assignment (DEOHS)
* Request workstation and server admin NETIDs

## Operating Systems ##

### Windows ###

* User Profile Migration
    * USMT? https://docs.microsoft.com/en-us/windows/deployment/usmt/usmt-overview
    * ForensiT User Profile Wizard? https://www.forensit.com/domain-migration.html
* Join / Unjoin from Domain
    * PowerShell example, http://jeffwouters.nl/index.php/2012/09/join-or-unjoin-a-computer-to-a-domain-through-powershell/
    * PowerShell Add-Computer, https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.management/add-computer?view=powershell-5.1
* Group Policy
    * GPO's that reference group names will need to be updated to reflect the new names
* Specialized Machine Groups or Attributes
    * How to handle RD license servers?

### Linux ###

* Samba / Winbind
    * Deb9 notes (includes SSH and NFS), https://github.com/jtyocum/netid_migration/wiki/Linux
    * Ansible inspiration can be taken from, https://github.com/jtyocum/netid_rstudio_server
* Shared Project Folders
    * Update paths to reflect new group names
    * Update permissions scripts to reflect new names, and run them to apply changes
* Home Directories
    * Flatten the home directory path structure. Reduce it to home/NETID.
    * Flat structure solves the pain point of users changing roles or having multiple roles
    * Flat structure also means we don't need to store the path in AD (which we can't)

### macOS ###

* Active Directory integration
    * Pre-create NETID computer account
    * General info, https://support.apple.com/guide/deployment-reference-macos/integrating-macos-with-active-directory-iorbeda89d1d/web, https://www.reddit.com/r/macsysadmin/comments/505hfi/remove_mac_from_active_directory/
    * Joining via GUI, https://4sysops.com/archives/how-to-join-a-mac-os-x-computer-to-active-directory/
    * Join / Unjoin, https://wiki.afp548.com/index.php/Add_or_Remove_Mac_from_Active_Directory
    * Unjoin (CLI), https://apple.stackexchange.com/questions/268957/how-do-i-unbind-a-mac-from-the-ad-using-the-command-line


### OmniOS ###

Current plan is to retire our use of OmniOS before, or as part of the migration.

## Applications / Systems / Services ##

### Systems Monitoring ###

* Wazuh
    * No changes needed
* GLPI / Fusion
    * No changes needed on agent side
    * WebUI may need some changes regarding access controls
* Sophos
    * No changes needed
* Windows Update Compliance
    * No changes needed

### Patch / Update Management ###

* PDQ
    * New deployment user required
    * Ideally we'd add PDQ Inventory, and switch to LAPS
    * LAPS, https://itconnect.uw.edu/wares/msinf/ous/laps/
* Munki
    * No change should be needed
* Windows Update for Business
    * No change needed, other than bringing over the GPO

### Groups / OU Structure / Naming ###

* Groups need to ported over to UW Groups
    * Group names should fit UW-IT defined heirarchy
    * Need to automate a one-way sync from local directory into NETID
* OU Structure
    * Structure should match local directory, simply placed under our NETID branch
* Group Policy
    * Export / import using GPO Management
    * Policy names adjusted to fit delegated OU, e.g. prefix with DEOHS
* Machine Names
    * Most systems already have names that meet NETID requirements
    * DEOHS naming scheme, https://github.com/jtyocum/netid_migration/wiki/Computer-Naming-Scheme

### Web Apps ###

* Apache / Shibboleth Access Controls
    * Portal, etc. use mod_ldap to limit access by group at the web server level
    * Group membership can be passed via UW Groups, https://wiki.cac.washington.edu/pages/viewpage.action?pageId=53160691
* Drupal
    * UW Auth supports UW Groups natively, https://github.com/deohs/uwauth
* Request Tracker
    * Utilizes Shibboleth for authentication
    * User information (name, room, etc.) are imported from LDAP
    * LDAP filtering is supported, https://docs.bestpractical.com/rt/4.4.4/RT/LDAPImport.html
* Shiny / ShinyProxy
    * Currently none of our apps utilize authentication
* FileMaker Server
    * Utilizes internal authentication
* phpIPAM
    * Utilizes internal authentication / authorization
    * Uses Shibboleth to get the user ID

### Printing ###

* See Linux for general system integration
* Papercut supports Active Directory, and can limit scope to an OU or Group

### Brain (Linux Cluster) ###

* Already uses NETID for authentication
* Needs integration for authorization
* Needs account management automation

### MSSQL (TERIS) ###

* Database uses AD groups for access control
* Database will need group and permissions updates to reflect new names

### Future Plans ###

These are items that aren't part of the actual migration, but stuff we'll want to implement in the near future afterward.

* **DONE** 2FA for Remote Desktop, https://duo.com/docs/rdgateway
* UW Groups dependencies, e.g. require someone to be staff, student, etc to have membership
* Join / Hybrid Join for off campus systems (both laptops and desktops)
* Bitlocker on all Windows endpoints (store recovery in AD)
* Decouple access to web apps from computer access