### Environment:
* OS: Ubuntu 22.04（Jammy Jellyfish）
* OpenLDAP: 2.4.44  

### Setup FQDN in Server  
* Setup FQDN to ldap.example.com 
```
sudo hostnamectl set-hostname ldap.example.com  
```  
* 使用以下命令編輯文件  
```
sudo nano /etc/hosts    
```  
* 在文件中加入以下設定資料  
```
192.168.5.25 ldap.example.com ldap  
```  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/a561269a-76c3-4563-bedd-abbc77a7bacc)

PS: 配置資料格式為這樣：  
server-IP fqdn 主机名  

寫完儲存設定檔，可使用Ping FQDN的方式確認是否設定完成與正確  
```
ping ldap.example.com  
```  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/65a71bc1-3080-47cf-9a7f-2851f5e588a5)  

### Install OpenLDAP in Ubuntu  
* 安裝OpenLDAP 套件
```
sudo apt install slapd ldap-utils  
```  
![2-install-openldap](https://github.com/Dan-Hsu/avctrec/assets/149467807/88f4bd28-7ff7-4376-a191-f3db1d0768bd)  
  
安裝OpenLDAP的時候，系統會要求設置OpenLDAP管理員密碼，請輸入密碼並按下OK，在此步驟中，系統會要求再次確認密碼是否一致  
![3-setup-admin-password](https://github.com/Dan-Hsu/avctrec/assets/149467807/cf3b3e4e-e079-40e6-badb-7a382b70ca0e)

![4-confirm-admin-password](https://github.com/Dan-Hsu/avctrec/assets/149467807/955141cb-f1ff-4582-8c3f-67eecd20b5fd)

PS: 我自己設定的密碼：Password1

