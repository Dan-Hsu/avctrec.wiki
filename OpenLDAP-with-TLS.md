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