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

* 寫完儲存設定檔，可使用Ping FQDN的方式確認是否設定完成與正確  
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
  
* 安裝OpenLDAP的時候，系統會要求設置OpenLDAP管理員密碼，請輸入密碼並按下OK，在此步驟中，系統會要求再次確認密碼是否一致  
![3-setup-admin-password](https://github.com/Dan-Hsu/avctrec/assets/149467807/cf3b3e4e-e079-40e6-badb-7a382b70ca0e)

![4-confirm-admin-password](https://github.com/Dan-Hsu/avctrec/assets/149467807/955141cb-f1ff-4582-8c3f-67eecd20b5fd)

PS: 我自己設定的密碼：Password1  
  
  
### Setup OpenLDAP in Ubuntu  
* 啟動設定OpenLDAP command:  
```
sudo dpkg-reconfigure slapd  
```  

* 當出現"Omit OpenLDAP server configuration" 畫面時，請選擇"No"  
![5-no-omit-ldap-config](https://github.com/Dan-Hsu/avctrec/assets/149467807/e7f050a5-6d26-42c3-a94a-fe2df7ca24eb)  
  
* 系統會要使用者設定OpenLDAP 的 DN 資訊，由於前面的FQDN設定中域名為 "example.com"，所以DN也設定成 "example.com"。  
下圖是範例圖，請注意~~  
![6-setup-default-dn](https://github.com/Dan-Hsu/avctrec/assets/149467807/0adfedc3-d09e-44d6-bedc-286e0c6d112c)  
  
* 系統會要使用者在此DN中的組織名稱，可以使用域名稱當作組織名稱，也可以另外設，但是為了簡單性，建議還是用域名稱當作組織名稱    
下圖是範例圖，請注意~~  
![7-setup-orgs-name](https://github.com/Dan-Hsu/avctrec/assets/149467807/f3e33032-168f-4699-a542-af138d7459d7)  
  
* 輸入 OpenLDAP Server的管理员密碼再次確認  
![8-confirm-admin-password](https://github.com/Dan-Hsu/avctrec/assets/149467807/b9e95af9-f9ac-4009-a11f-6a540306ac36)  
![9-confirm-admin-password](https://github.com/Dan-Hsu/avctrec/assets/149467807/b1bddbb1-d4a1-4cc7-93ca-676c2a5f5acf)  
  
* 在"是否刪除舊有數據庫時"，請選擇"No"  
![10-purge-old-database-no](https://github.com/Dan-Hsu/avctrec/assets/149467807/1c548dc7-6cff-4e4b-82d9-65cba041062c)  

* 在"是否移動舊有數據庫時"，請選擇"Yes"  
![11-move-old-database-yes](https://github.com/Dan-Hsu/avctrec/assets/149467807/e46a3a6d-b5d3-454d-b40a-847b98d4322d)  
  
* 下面是 OpenLDAP 配置完成后的輸出結果圖  
![12-reconfigure-openldap](https://github.com/Dan-Hsu/avctrec/assets/149467807/973ce695-64f7-4518-87ba-1d89bb7405e2)  

* 使用以下命令編輯ldap.conf  
```
sudo nano /etc/ldap/ldap.conf  
```  
* 解除把被mark掉的Base和URL，並設定成以下的部分  
```
BASE dc=example,dc=com  
URI  ldap://ldap.example.com  
```  
設定完成之後，儲存並離開.
* 使用以下command，重新啟動slpad並確認slpad狀態  
```
sudo systemctl restart slapd  
sudo systemctl status slapd  
```  
![13-check-openldap-service](https://github.com/Dan-Hsu/avctrec/assets/149467807/a59fe8ec-c01e-4b03-9509-c82c8732868c)

至此，Openldap應該是使用DN dc=example,dc=com在運行，可以使用以下command，確認OpenLDAP到目前為止的基本配置是否符合上述設置    
```
sudo ldapsearch -Q -LLL -Y EXTERNAL -H ldapi:///  
```  
出現的結果，要如下圖所示  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/dfb0c865-e845-4d2d-9723-b74c1be7df9e)

* 由於OpenLDAP默認環境中，並沒有memberOf，所以在創建OpenLDAP整個組織架構時，必須先把memberOf先Enable起來  
> 先撰寫出一個文件 add_memberof_module.ldif，文件內容如下  
```
dn: cn=module,cn=config
cn: module
objectClass: olcModuleList
olcModulePath: /usr/lib/ldap

dn: cn=module{0},cn=config
changetype: modify
add: olcModuleLoad
olcModuleLoad: memberof.la
```  
> 確認無誤之後，使用以下command，將此文件所設定參數放進OpenLDAP  
```
ldapadd -Q -Y EXTERNAL -H ldapi:/// -f add_memberof_module.ldif  
```  
> 再撰寫出一個文件 add_groupofnames_module.ldif，文件內容如下  
```
dn: olcOverlay=memberof,olcDatabase={1}mdb,cn=config
objectClass: olcConfig
objectClass: olcMemberOf
objectClass: olcOverlayConfig
objectClass: top
olcOverlay: memberof
olcMemberOfDangling: ignore
olcMemberOfRefInt: TRUE
olcMemberOfGroupOC: groupOfNames
olcMemberOfMemberAD: member     
olcMemberOfMemberOfAD: memberOf
```  
> 確認無誤之後，使用以下command，將此文件所設定參數放進OpenLDAP  
```
ldapadd -Q -Y EXTERNAL -H ldapi:/// -f add_groupofnames_module.ldif  
```  
至此，OpenLDAP的memberOf的功能應該已經啟動完成  




