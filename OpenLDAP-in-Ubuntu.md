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

