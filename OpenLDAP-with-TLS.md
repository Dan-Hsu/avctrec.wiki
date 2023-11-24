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