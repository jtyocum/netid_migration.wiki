This is a work in progress. Consider these to be jumbled notes as I work out my preferred approach.

* Computer name should be prefix with our namespace reservation (DEOHS), https://itconnect.uw.edu/wares/msinf/ous/add-computer/
* Computer name should be 15 characters or less, https://lists.samba.org/archive/samba/2015-October/195273.html
* "groups: cannot find name for group ID 20004" is caused by an unresolvable SID, https://support.microsoft.com/en-us/help/2830145/sid-s-1-18-1-and-sid-s-1-18-2-cannot-be-mapped-on-windows-based-comput
* Make sure Kerberos realm is all caps, e.g. NETID.WASHINGTON.EDU (/etc/krb5.conf)
* DNS!!!! Make sure hostnames and IPs resolve!!!!
* Use CNAMEs to give hosts / services shorter more memorable names (A records would require SPNs for every record), https://techsupport.osisoft.com/Troubleshooting/KB/KB01574

# Ubuntu 16.04+ / Debian 9 #

## General Configuration ##

Required Packages:

```
apt-get -y install samba winbind libpam-winbind libnss-winbind krb5-user
```

Samba / Winbind Config:

```
[global]

  workgroup = NETID
  security = ADS
  realm = NETID.WASHINGTON.EDU

  kerberos method = secrets and keytab
  winbind refresh tickets = yes
  ntlm auth = no

  idmap config *:backend = tdb
  idmap config *:range = 20000-29999
  idmap config NETID:backend = rid
  idmap config NETID:range = 100000-9999999

  winbind use default domain = yes
  winbind nss info = template
  template shell = /bin/bash
  template homedir = /home/%D/%U
```

Add winbind to /etc/nsswitch.conf {passwd, group, shadow}

Join the domain:

```
net ads join -U NETID\\blah --no-dns-updates dnshostname=FQDN
```

Check for keytab file at /etc/krb5.keytab, if missing, request one:

```
sudo net ads keytab create -U jtyocum
sudo pkill -9 winbind
sudo service winbind restart
```

Replace Kerberos config at /etc/krb5.conf:

```
[libdefaults]
        default_realm = NETID.WASHINGTON.EDU
        dns_lookup_realm = false
        dns_lookup_kdc = true
```

## PAM ##

PAM performs user authentication, it's required for SSH, X2Go, Xrdp, etc.

```
pam-auth-update
```

## NFS Server ##

* Use gssproxy instead of rpc.svcgssd, https://www.spinics.net/lists/samba/msg147592.html

Add a SPN for NFS:

```
net ads keytab add nfs -U jtyocum
```

Required Packages:

```
apt-get install nfs-kernel-server nfs-common gssproxy
```

Example NFS Export (/etc/exports):

```
/projects 172.16.99.0/24(rw,sync,no_subtree_check,sec=krb5)
```

Reload NFS Exports:

```
service nfs reload
```

## NFS Client ##

Required Packages:

```
apt-get install nfs-common
```

Start gssd:

```
service gssd start

(D9) service rpc-gssd start
```

Example Mount Command:

```
sudo mount -t nfs -o sec=krb5 deohs-d9-nfstst:/projects /projects
```

## SSH ##

* Both hostname and FQDN must be listed in /etc/hosts

Kerberos and GSSAPI are disabled by default. Turn them on, by editing /etc/ssh/sshd_config

```
KerberosAuthentication yes
GSSAPIAuthentication yes
```

Restart SSH:

```
sudo service ssh restart
```

# CentOS 8

NOTE: This is for a file storage system, where users don't login via SSH (or any other PAM controlled service).

Config Backups:
```
mkdir -p /root/DEOHS/
```

Disable sssd:
```
systemctl stop sssd
mv /etc/sssd/sssd.conf /root/DEOHS/
systemctl start sssd
```

Required Packages (should already be installed on existing file server):

```
dnf install samba samba-winbind
```

Update nsswitch:

```
authselect select winbind --force
```

Stop Samba and Winbind:
```
systemctl stop smb
systemctl stop winbind
```

Modify smb.conf:
```
cp /etc/samba/smb.conf /root/DEOHS/
```

Replace global section

```
[global]

  workgroup = NETID
  security = ADS
  realm = NETID.WASHINGTON.EDU
  netbios name = DEOHS-XXX

  kerberos method = secrets and keytab
  winbind refresh tickets = yes
  
  idmap config *:backend = tdb
  idmap config *:range = 20000-29999
  idmap config NETID:backend = rid
  idmap config NETID:range = 100000-9999999

  winbind scan trusted domains = no
  winbind use default domain = yes
  winbind nss info = template
  template shell = /bin/bash
  template homedir = /home/%D/%U

  server min protocol = SMB2
  client min protocol = SMB2
```

Join NETID:
```
net ads join -U NETID\\blah --no-dns-updates dnshostname=FQDN
```

Start Winbind and Samba:
```
systemctl start winbind
systemctl start smb
```