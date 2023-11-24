### Environment:
* OS: CentOS 7 (64bit) Eng. (Server with GUI)
* OpenLDAP: 2.4.44
* OpenSSL: 1.1.1b (tgz)
* VMWare: workstation 9.0
* OpenLDAP: 2.4.47(tgz) for TLS 1.3 support  

### OpenLDAP with TLS 1.3 support
* Install OpenSSL (tgz)
* Create CA key/certificates, server key/certificates
* Install OpenLDAP (tgz)
* Setup slapd.conf file
* Import LDAP tree
* Setup service and firewall
* Test LDAP connection  

### Install OpenSSL 1.1.1b
* Prepare tools  
```
sudo yum install libtool perl-core zlib-devel -y  
```

* Download package and install
```
cd /usr/local/src
wget https://www.openssl.org/source/openssl-1.1.1b.tar.gz
tar -zxf openssl-1.1.1b.tar.gz
cd openssl-1.1.1b
./config --api=0.9.8 enable-ssl-trace enable-weak-ssl-ciphers
make
make test
make install
```

* Setup default openssl and test (remove exists link if need)
```
mv /usr/bin/openssl /root/
ln -s /usr/local/bin/openssl /usr/bin/openssl
ln -s /usr/local/include/openssl /usr/include/openssl
ln -s /usr/local/lib64/libssl.so.1.1 /usr/lib64/libssl.so.1.1
ln -s /usr/local/lib64/libcrypto.so.1.1 /usr/lib64/libcrypto.so.1.1
ln -s /usr/local/lib64/libssl.so.1.1 /usr/lib64/libssl.so
ln -s /usr/local/lib64/libcrypto.so.1.1 /usr/lib64/libcrypto.so
openssl version
```

### Create CA key/certificates, server key/certificates (After OpenLDAP installed)
* Create CA key and certificate
```
cd /usr/local/etc/openldap/certs
openssl genrsa -des3 -out rootca.key 2048
openssl req -new -key rootca.key -out rootca.req  
openssl x509 -req -days 7305 -sha256 -extfile /usr/local/ssl/openssl.cnf -extensions v3_ca -signkey rootca.key -in 
rootca.req -out rootca.crt 
openssl x509 -in rootca.crt -outform der -out rootca.der
```

### Create Server key and certificate (wildcard) (Contunite with previous path)
```
openssl genrsa -out ldapskey_wildcard.pem 2048
openssl req -new -key ldapskey_wildcard.pem -out ldapscert_wildcard.csr
openssl x509 -req -days 3650 -sha256 -extfile /usr/local/ssl/openssl.cnf -extensions v3_req -CA rootca.crt -CAkey rootca.key -CAserial rootca.srl -CAcreateserial -in ldapscert_wildcard.csr -out ldapscert_wildcard.pem
```

### Create Server key and certificate (FQDN) (Contunite with previous path)
```
openssl genrsa -out ldapskey_fqdn.pem 2048
openssl req -new -key ldapskey_fqdn.pem -out ldapscert_fqdn.csr
openssl x509 -req -days 3650 -sha256 -extfile /usr/local/ssl/openssl.cnf -extensions v3_req -CA rootca.crt -CAkey rootca.key -CAserial rootca.srl -CAcreateserial -in ldapscert_fqdn.csr -out ldapscert_fqdn.pem
```
Note:
* Using sha256 to ensure security strength
* Sign ca key for 7305 days (20 years)
* CP4 need CA signed certificate and ca key(Import to BMC as trusted CA)
* Transfer key format to der for CP4 import
* When sign certificate, common name should be set correctly
    * wildcard: *.tfb.com
    * FQDN: openldap.tfb.com
* [openldapcerts](https://gitlab.com/vertiv-co/its/embedded/team-space/svtesting/Lenovo-IMM3/blob/master/docs/LDAP/openldapcerts.zip)
    * Include
        * rootca.key, rootca.crt
        * ldapscert_wildcard.pem, ldapskey_wildcard.pem
        * ldapscert_fqdn.pem, ldapskey_fqdn.pem
        * slapd.conf

### Install OpenLDAP 2.4.47
* Download package and install
```
wget ftp://ftp.openldap.org/pub/OpenLDAP/openldap-release/openldap-2.4.47.tgz
tar -zxf openldap-2.4.47.tgz
cd openldap-2.4.47
./configure --with-tls=openssl --enable-crypt=yes --enable-ldap=yes
make depend
make
make test (optional)
make install
```

* Check lib
```
ldd /usr/local/libexec/slapd 
```
* Response should be
```
linux-vdso.so.1 =>  (0x00007ffc07b8f000)
libdb-5.3.so => /lib64/libdb-5.3.so (0x00007f9044961000)
libssl.so.1.1 => /lib64/libssl.so.1.1 (0x00007f90446cf000)
libcrypto.so.1.1 => /lib64/libcrypto.so.1.1 (0x00007f90441e8000)
libresolv.so.2 => /lib64/libresolv.so.2 (0x00007f9043fcf000)
libpthread.so.0 => /lib64/libpthread.so.0 (0x00007f9043db3000)
libc.so.6 => /lib64/libc.so.6 (0x00007f90439e6000)
libdl.so.2 => /lib64/libdl.so.2 (0x00007f90437e2000)
/lib64/ld-linux-x86-64.so.2 (0x00007f9044d20000)
```

* Setup access and prepare certificate, schema then change ownership of files
```
groupadd -g 55 ldap
useradd  -g 55 -u 55 -s /sbin/nologin -d /var/lib/ldap -c "OpenLDAP server" ldap
chown ldap:ldap /usr/local/etc/openldap -R
```
* Put certificate files under /usr/local/etc/openldap/certs, for example
    * /usr/local/etc/openldap/certs/rootca.crt
    * /usr/local/etc/openldap/certs/ldapscert_wildcard.pem
    * /usr/local/etc/openldap/certs/ldapskey_wildcard.pem
    * add rfc2307bis.schema
    * /usr/local/etc/openldap/schema/rfc2307bis.schema  

* Edit slapd.conf and run up, check the listen port
```
/usr/local/libexec/slapd -h "ldap:/// ldapi:/// ldaps:///" -d 256
netstat -tunlp
```
* slapd.conf (ref to openldapcerts)
* port 389 and 636 should display in response of netstat -tunlp

* Import LDAP tree and test
```
ldapadd -c -Wx -D "cn=Manager,dc=imm,dc=avct,dc=com" -H ldap://127.0.0.1 -a -f /tmp/ldap_dump-opensuse_mod.ldif
ldapsearch -x uid=hurdle -b dc=imm,dc=avct,dc=com
```

* Setup firewall
```
firewall-cmd --permanent --add-service=ldap
firewall-cmd --permanent --add-service=ldaps
firewall-cmd --reload
```

* Test tls 1.3 by openssl command
```
openssl s_client -connect 10.162.243.204:636 -tls1_3
```

### Test LDAP connection (CP4) with CentOS(10.162.247.228)
```
system> ldap -a locld -b client -c cn=Manager,dc=imm,dc=avct,dc=com -g member -l description -r ou=login,dc=imm,dc=avct,dc=com -rbs disabled -s3ip 10.162.247.228 -s3pn 389  -u uid -v off -p secret -pc secret
```
* After set LDAP configuration in BMC, connect to bmc with LDAP user (hurdle)

### Test LDAPs connection
* Change CentOS server IPv4 IP to 10.162.243.204, than add record HOST(AAAA) openldap in tfb.com DNS server(10.162.243.203)
* Set BMC DNS server to 10.162.243.203
* Add LDAPs server configuration
```
system> ldap -s2ip openldap.tfb.com -s2pn 636
```

* Import rootca.der as trusted certificate by sslcfg command and enable client security in order to enable LDAPs
* Login BMC with LDAP user hurdle

***
