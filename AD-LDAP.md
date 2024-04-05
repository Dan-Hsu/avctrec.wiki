此頁面是在Windows Server 2016上安裝設定AD-LDAP Server  

### A. 建立 AD-LDAP Server  

1. Install 1st Windows Server 2016 or later(here is 2016)  
2. In Server Manager>Add Roles and Features  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/c2b81437-c851-4c42-89a4-25e8b5ec4f77)

3. In Select installation type  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/bc3cf818-7993-4710-8f23-37d3cfe13f40)  

4. In Select destination server  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/50936abe-ea5e-48f1-96d6-36ff589d416d)  

5. In Select server roles, click "Active Directory Domain Service" & "DNS Server"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/b6af7caf-e0ca-4170-9ea1-3e9a6068d01b)  

6. In Select features, not selct anyone  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/4caddd2a-5e9b-44d2-8e09-001b28435f64)  

7. In Confirm installation selections, click "Restart the destination server automatically if requored",此圖為示意圖:  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/a035dbf1-b931-47d4-b873-736964433d39)  

接下來是網路找來的圖片，圖片是中文，但是安裝英文版是一樣的，只是中翻英而已  

8.安裝完成後，點擊 "將此伺服器升級為網域控制站"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/6918aa9d-e44b-4dac-8aad-5df9c5a5b5e6)  

9.在設定精靈部屬作業新增樹系，並輸入根網域名稱為: testldap.com  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/c87b0f5d-e972-49fe-9395-bebdff279d42)

10.網域控制站必須勾選DNS 伺服器及AD設定還原密碼(Password1)  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/0054d494-5996-4ab4-bb55-65e900d93a49)

11.NetBIOS 網域名稱設定為:TESTLDAP  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/4e9a0a87-5a84-4e3e-94a3-d9e3b928ce6e)

12.資料庫及Log等路徑使用預設值  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/f125b7ad-5349-412a-98c2-8bf0ee69fbe5)

13.檢閱選項再次檢查內容有無需要修改  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/47b9e80a-3298-499d-bca7-a14f36cd0b49)

14.下一步自動執行先決條件檢查，如出現通過即可點擊安裝，安裝完畢後機器會自動重新開機  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/4693a070-bc6b-4b6c-b304-7202d2a223fa)

15.重新開機後帳號使用網域管理員帳號 : VMLAB01\administrator 來登入，密碼為Password1，可以順利登入表示AD 已完成安裝及設定  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/0539c45c-3749-491f-99ff-ecf29e2307c4)  

16.In "Internet Protocol Version 4 (TCP/IPv4) Properties, Change DNS to "Use the following DNS server address",  
   the DNS IP address is Windows Server 2016 IP address  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/650381cf-92c7-44b2-9add-595cb59e16ad)  
  
  
  
### B. 建立 AD-LDAP User  
1.In "Tools", select "Active Directory Users and Computers"
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/da90df19-8c05-4ccf-be1a-cfcd9ffbdfea)

2.In "Users", click mouse right button, select "New -> User"
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/96f8b07c-aa7b-4207-81f0-f8c4f8aa1533)

3.In "New Object - User", input this data  
> "First Name": test  
> "Full Name": test  
> "User Logon Name": test  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/c0ef34a0-b510-413b-864e-485ddead8159)

4.In Password setup page,
> "Password": Password1
> "Confirm password": Password1  
> Un-check "User moust change password at next logon"  
> Check "Password never expires"    
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/51f3e1e4-096f-423e-b43f-b50e42827482)

5.Click "Finish" button  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/d5fb869e-443c-4a6a-8a2d-a8c78df9db10)


6.In "This PC", click mouse right button, select "properties", click "Change settings" in Computer name, domain, and workgroup settings  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/3f868505-a33c-41aa-b8db-2ecb7975b390)

7.In "Computer Name", click "Change" button, change Computer name to "ldaptest"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/4d25fbf6-cb41-4d41-bffb-9aba2ca921ce)
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/5b395864-4299-4edc-9eb6-89c3859702be)

8.In "Search Window", click mmc.  
9.In "MMC", click "Add/Remove Snap-in..."  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/3fd55489-2b46-4a16-9153-e6a157fa9eb8)

10.Add this service  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/89ea9c3b-eb35-45c7-8cb2-722e61cad2b1)

11.Restart System.  


### C. How to self-test AD-LDAP function  
1.In "Search Window", input "ldp" to trigger "ldp" program  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/243bb781-a534-4eec-833f-f44dc1d4ea8b)

2.In ldp, select "Connection -> Connect..."  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/38db3a19-6b7e-42af-a980-f7f0c464a46b)

3.Input AD-LDAP server IP & Port number  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/c0bc851a-cb29-42d7-81f2-328f074550b4)

4.Connection success, the ldp response data like this:
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/f46fe4a4-6c10-4d3f-b5f7-bba1c4891fae)

5.In ldp, select "Connection -> Bind"
> User: test  
> Password: Password1  

![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/be8e3354-e312-46ff-bea8-e0b8bb7975aa)  

If bind success, the ldp response data like this:
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/f7aaaa6a-c6b0-4ff0-beb5-b87d662095bc)

6.In ldp, select "Viw -> Tree"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/ffb764fd-a927-42c0-9756-5240b746898f)  

In "Tree View" dialog, click "Base DN" option box, can see "DC=testldap, DC=com"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/0f614e8a-d9a9-44ef-b21b-733e08f35f9c)  

7.Select "DC=testldap, DC=com", click "OK" button, the ldp response data like this:  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/d1a1e348-6c60-48d5-80dc-7c5e8ba61f45)


### Ref
https://how64bit.com/posts/windows/2022/windows-2016-ad-installer/  
https://www.youtube.com/watch?v=mGyTNA7AK_Q  
https://www.youtube.com/watch?v=Pm4QoaNQ5Dw  
https://www.ibm.com/docs/zh-tw/addi/6.1.1?topic=tutorials-setting-up-ldap-connections-addi-extensions  
https://blog.darkthread.net/blog/setup-ad-n-ca/