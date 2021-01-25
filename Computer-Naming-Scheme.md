New computer naming scheme that prevents recycling of computer names,
and is compatible the NetID domain’s requirement for unique computer
names.

*NOTE:* Computer names must be 15 characters or less. This is a limitation of Active Directory, and is further complicated by the NetID prefix requirement.

Vendor Shorthand
----------------

Vendor             | Code
------------------ | -----
Dell               | DE
Lenovo             | LE
IBM                | IB
HP                 | HP
Silicon Mechanics  | SM
Apple              | AP

Desktops and Laptops
--------------------

DEOHS-VENDOR-LAST6MAC

For example, if we had a Silicon Mechanics system with the MAC of
00:25:90:e0:c3:8c, the name would be DEOHS-SM-E0C38C

Servers
-------

DEOHS-WXYZ

Suffix       | Meaning
------------ | ------------------------------------------
W (TYPE)     | (P)roduction, (D)evelopment, or (T)esting
X (GROUP)    | Shared (SH), MESA (ME), OEHOP (OHP), etc
Y (SERVICE)  | Web, RDS, Shiny, MYSQL (MY), Compute (CMP), etc.
Z (COUNT)    | Sequence number

Both GROUP and SERVICE codes should be reduced to 2 or 3 characters. If two groups or services have similar names, reduce them to two characters, and add a sequence digit. For example, OE1.

For example, a shared MySQL service (such as CRUD) would become
DEOHS-PSHMYS01. We would then apply a DNS alias for user
convenience, e.g. user’s would access it as “CRUD”.

Another example, a shared print server (such as imaging-mhsc) would
become DEOHS-PSHPRN01. We would then apply a DNS alias for
user convenience, e.g. user’s would access it as “PRINTING”.

Printers
--------

DEOHS-XYZ

Suffix       | Meaning
------------ | ---------------------
X (ROOM)     | Room Number
Y (BUILDING) | Roosevelt (OTT), etc
Z (COUNT)    | Sequence number

For example, the first printer in Roosevelt room 2309 would be called DEOHS-2309OTT1. The printer could then be assigned a human friendly alias, of "ROO2309-Ricoh-01".