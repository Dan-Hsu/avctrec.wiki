## Install vTPM in vSphere    
1	Preparing the Test Environment  
1.1	Architecture of test environment.  
	實際測試架構圖  
	找一台上面可安裝25G/100G/200G ...網卡的Server(視測試需求情況而定), 在上面安裝ESXi,成為ESXi Client 端, 並在ESXi Client 上安裝NFS virtual machine, vCenter and VIVA,並連接上Switch,如下圖所示。  
	另找一台電腦(有1G網孔即可),安裝設定成AD/DNS/DHCP Server,(此處是安裝使用Windows server 2016來架設,再連接到Switch。  
	架設兩台待測系統(相同配置)SUT-1 & SUT-2, 並連接到Switch(SUT-1包含BMC與所有要測試之網路ports)。  
	SUT-1：架設ESXi Host Client  
        SUT-2：架設ESXi Host Client & vSphere Client  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/28903775-ffe0-4218-baca-31fe3851357e)  

1.2	Other service environment setup.  
1.2.1	DNS server FQDN setup  
	由於在vSphere Client create/setup vTPM, 需要是用FQDN登入vSphere Client, 所以需要DNS Server  
	"Server Manager" -> "DNS" -> "DNS Manager"
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/f93dd92e-c677-4c36-ae4b-968d2f51e328)  

* Select "Forward Lookup Zones", click mouse right button, select "New Zone"  
 ![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/4c2204bb-e045-43b9-9a8b-36d85e0ae3b0)  

* Click "Next" button.  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/6d7e0b33-c398-4b7f-8957-823905474ecb)  

* Select "Primary zone", check "Store the zone in Active Directory", then click "Next" button.  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/914fb7cd-d157-4785-ba8d-f1e8d89a118c)

* Select "To all DNS servers running on domain controllers in this domain: XXXXXXX.XXXX", then click "Next" button.  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/9c31cd92-ac7c-4011-a73f-ad71bb5d98f6)

* Input zone name "CERTAD.com" in "Zone name", then click "Next" button.  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/6e0cc6eb-596a-4bff-a5d3-bc4ed217c0c5)

* Select "Do not allow dynamic updates", then click "Next" button.  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/01852dfe-d6e7-4b07-b2e1-4b30e819be1c)

* Verify setup data was corrected, then click "Finish" button.  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/218651bf-3280-4552-ae7d-ab16ff350103)

* Right click on "Reverse Lookup Zones" and select "New Zone"   
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/b6b63615-219a-4097-931d-e40135f18eda)

* New Zone Wizard "Next"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/4cf26495-1f39-4442-9de1-9a24fe69c208)

* Zone Type "Next"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/c6d4e071-ccb1-40f0-a705-475ebc884fe7)

* Active Directory Zone Replication Scope "Next"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/253b5699-a645-4c51-bb02-ef7fdf736911)

* Reverse Lookup Zone Name "Next"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/5ae55a3e-a981-4a34-9f41-4adca5d0852d)

* "Reverse Lookup Zone Name" -> "Network ID:192.168.10X", this ip range depended on vSphere Client IP address.  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/de420187-5dad-4d75-8e6d-aae66ac04454)

* Dynamic Update "Next"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/da2f22cc-920f-42d5-8c71-1247f7153b29)

* Completing the New Zone Wizard "Finish"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/633029ae-00ed-4932-81f2-bdc20004eead)  
	Add “100.168.192.in-addr.arpa” succeeded  

* Click "CERTAD.com" in "Forward Lookup Zones", click mouse right button, select "New Host(A or AAAA)".  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/1ff1495f-82d1-42a9-9422-687e1b6a99f8)  

* Input data "vcenter" in "Name (uses parent domain name if blank)”, input vSphere Client IP to "IP address:", click "Create associated pointer (PTR) record", then click "Add Host" button.  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/030ee04b-cc4f-4df1-884f-9112848b59ed)  

* The DNS Server should be had vcenter DNS record in "Forward Lookup Zones" -> "CERTAD.com".  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/a418689e-80b4-46e4-aad4-48b6b42e390b)

* Return to "Reverse Lookup Zones" and click "100.168.192.in-addr.arpa" and refresh  
        Check the dns host add succeeded.  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/de2e2d99-e3d3-4b6e-99d3-0222d3dfdd0f)  

1.3	vSphere create vTPM  
	透過以下網址進入SUT1 VMware ESXi Host Client  
	https://192.168.101.28  
	Account : administrator@vsphere.local  
        Password : Admin!23  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/e697eca5-497b-4253-bb86-9f927704555b)

* 點擊"datastore1"，點擊"資料存放區瀏覽器"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/bb984a52-6519-46d6-94cb-667825b8a911)    
 
* 點擊"上傳"，上傳Windows Server 2019 ISO檔案  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/2138b991-b440-4131-9fdc-2d951cbf6fe8)

* 上傳中  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/6113b05e-b7ca-47b9-9d92-43a2530f4539)
 
* 確認datastore1中已有剛剛上傳完成的Windows Server 2019 ISO檔  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/d1016c5a-cc53-4618-9ed0-f841c7449e1c)  
 
* 透過以下網址可進入SUT2 VMware vCenter Server 管理
	https://192.168.100.13:5480
	https://vcenter.certad.com:5480
	Account : administrator@vsphere.local
	Password : Admin!23
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/2553646f-bf9e-48ab-b4de-c2a67f754b3e)  

* 登入成功畫面如下  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/753188f6-4928-4a25-99f9-80381734836d)

* 點擊網路，在點擊右上方編輯  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/bc94110c-82e9-4b69-b0c4-08d109bc0676)  
 
* 點選需管理的網路，再點擊下一頁  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/f581f3ce-b1be-447d-8e9a-056cf0573c87)

* 點選主機名稱和DNS，選擇手動輸入DNS  
        主機名稱：vcenter.certad.com  
        DNS伺服器：DNS Server IP  
        輸入完成，按下一頁  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/2bcca1ba-d0c8-4491-94eb-9630c5ee6bcc)  

* 輸入SSO的使用者名稱跟密碼  
        使用者名稱: administrator@vsphere.local  
        密碼: Admin!23  
        輸入完成，按下一頁  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/4a28652b-d5bd-4a23-9189-cd411b3839f5)  

* 勾選"我確認在繼續設定我的網路之前以備份....."，再點擊完成  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/aa899cd9-d14b-4809-9104-2732ffffa750)
 
* 等待網路設定完成  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/2eff31ba-15d1-4b0f-860a-9738bdb0fb33)
 
* 按下關閉，結束VMware vCenter Server的DNS設定  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/3cbe073c-56bf-4154-9cf6-1a23eabff766)
 
* 透過以下網址可進入SUT2 VMware ® vSphere Client
	https://vcenter.certad.com:443  
	Account : administrator@vsphere.local  
	Password : Admin!23  
	點選 ”LAUNCH VSPHERE CLIENT (HTML5)  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/f6b1cd74-f989-4713-84f9-f99970d8b2fb)  
        Note：一定要用FQDN進入，不然無法建立金鑰跟vTPM  
 
* 點選"vcenter.certad.com"，按滑鼠右鍵，選擇"新增資料中心"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/bf498053-ef33-4b15-a86e-8d1602a084b7)  

* 在名稱輸入"Datacenter"，按"確定"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/ff6deb7a-7a77-4397-b97e-6faf89512fec)  
 
* 點選Datacenter，按滑鼠右鍵，選擇"新增叢集"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/3e9430ef-92ad-45ba-828f-6f20a9371a6d)  
 
* 名稱輸入"新增叢集"，點選"下一頁"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/3ad647fb-0279-4a24-81d7-619967b338c8)  

* 點選"下一頁"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/e0f4ad5f-f5b1-453e-8bd5-aa69845aa9bf)  

* 點選"完成"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/9f71c9dc-5616-417b-9eb8-a62947e55315)  
 
* 在新增叢集，按滑鼠右鍵，點選"新增主機"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/619e5103-4e01-4f4b-8fe7-654d24c779ff)  

* 在IP位址：輸入SUT1 ESXi Host Client IP  
        使用者名稱：root  
        密碼：Admin!23  
        按"下一頁"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/d44af861-2a16-4692-b091-0da86512364f)  
 
* 確認可以連線，資訊正確，按"下一頁"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/0c40e8f5-5ce5-422d-b929-5696f73cf70c)  

* 選擇"不匯入映像"，按"下一頁"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/1d2f1ec6-282f-4c83-923b-f6b48a79c0d0)  

* 確認資訊無誤，按"完成"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/39da18a4-b970-47a3-8ec2-dda3b0437b58)  
 
* 點選主機，按滑鼠右鍵，選擇維護模式，點選"結束維護模式"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/2f73caea-f39a-4918-817c-75423d524d9e)  

* 進入SUT1的ESXi Host Client確認SUT2的vSphere Client已連入  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/81417e9b-1966-4a81-8324-373976cfcd9f)  

* 登入成功畫面如下, 可進行相關建立設定  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/5c610e91-9e98-4885-b0a6-7f89e07936d0)  

* 選擇 "vcenter.certad,com ", 按下"設定",選擇"安全性" -> "金鑰提供者"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/aa427f14-670d-4fa4-98a9-531cbcd59d9b)
 
* 按下 "新增 ", 選擇"新增原生金鑰提供者"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/71144f39-92fb-45fc-9da2-f6b66a250298)  

	名稱： NKP_01  
        勾選"僅對受 TPM 保護的 ESXi 主機使用金鑰提供者 (建議)"  
        按下"新增金鑰提供者"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/71144f39-92fb-45fc-9da2-f6b66a250298)  
 
* 新產生的金鑰如下圖所示  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/0ccb3d73-b10f-48bd-b7a7-43dae513444b)  
 
* 選擇剛剛產生的金鑰，按下"備份"，開始備份金鑰  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/02613318-001d-498e-8d08-5405256fc3cd)   

* 勾選"使用密碼保護原生金鑰提供者資料 (建議)"，按"備份金鑰提供者"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/cf1c2e71-ee5b-48b6-b039-5fb8f8da8bc3)  

* 勾選"使用密碼保護原生金鑰提供資料者(建議)"，  
        密碼：Admin!23  
        驗證密碼：Admin!23  
        勾選"我已將密碼儲存在安全位置"  
        按下"備份金鑰提供者"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/897e9704-d2b4-4b8e-b31d-6003b0ed59a6)  

* 儲存完成後，在該筆金鑰的狀態會是"作用中"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/2a1ac723-60a8-41cd-91f7-e9067334b35c)  
 
* 確認下載資料夾已經存有該筆金鑰檔  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/c5a87a7b-a9c9-4f3e-a533-49fb19a9ec29)  

* 在"新增叢集"中按滑鼠右鍵，點選"新增虛擬機器"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/8e35b67b-d5a1-453d-b3f5-1b923af12257)  

* 在"建立新的虛擬機器"點選"下一頁"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/98d1bbba-d7ce-4cd3-899f-d92194ad1a0b)  
 
* 在"虛擬機器名稱"輸入"Windows2019"，點選"下一頁"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/90cd72f6-fa71-4a08-8a0b-7763d2c8e6cb)  

* 選擇相對應的節點IP，確認相容性狀態出現"相容性檢查成功"，點選"下一頁"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/bf764f03-2be6-4b9a-8584-a515d147b24a)  

* 選擇相對應的磁碟，點選"下一頁"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/87399fcb-60f0-4345-99eb-56a11d58e5e4)  
 
* 在"相容"選項，選擇"ESXi8.0及更新版本"，點選"下一頁"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/2a05c001-d5f4-4ef4-874d-eb696549542b)  
 
* 在"客體作業系統系列"，選擇"Windows"，  
        在"客體作業系統版本"，選擇"Microsoft Windows Server 2019 (64位元)"，點選"下一頁"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/780c8532-f66c-46b0-bb62-d563c0c82a71)  
 
* 點選"新增CD/DVD光碟機"，選擇"資料存放區ISO檔案"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/9c17034a-7e2d-4b45-9448-656b49667284)  

* 點選"datastore1"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/b7f8fd10-8c04-4f2a-81fb-df0135f8dab0)  

* 在"datastore1"中，選擇剛剛匯入的WindowsServer 2019 ISO檔，並按下"確定"鈕  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/8e28414d-ff6d-4933-8574-5dcf64988cdb)  

* 勾起"開啟電源時連線"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/60329707-4d02-481b-a26c-899dc468d1b7)   
 
* 點選"新增裝置"，在"其他裝置"點選"信賴平台模組"，選"下一頁"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/811751e9-7fc1-4423-9a15-ccaaa5042b00)  

* 在"自訂硬體"頁面，在"安全性裝置"確認有"TPM"，選"下一頁"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/811751e9-7fc1-4423-9a15-ccaaa5042b00)  
 
* 在"即將完成"頁面，在"信賴平台模組"確認"存在"，選"完成"
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/f0ff7440-5f80-4e59-99f8-bd884f723c5f)  

* 點選"開啟電源"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/b32c72ff-6235-49a2-b650-3524c2678a9f)  
 
* 點選"啟動主控台"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/ec002574-bd4f-4779-ab9c-48c9666fe535)  

* 選擇"Web主控台"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/b784bd7a-c3d5-4ff4-98bb-02cdacc4bf28)  

* 選擇"Return BIOS"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/facc8c41-8096-4f72-b165-c12c4c864cbd)  

* 選擇"EFI VMware Virtual SATA CDROM Drive (0.0)"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/1a08a685-7b49-494c-8aae-e0f66f4070cd)  
 
* 開始安裝Windows Server 2019。
  安裝完成之後，進入"Control Panel" -> "Device Manager"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/a42d33ef-7c58-4a51-b984-d4933070a0f0)  
 
* 確認"Security devices"中有"Trusted Platform Module 2.0"  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/37a23705-16a2-4b4f-a2a7-4a8459ddfaf1)  

1.4	Reference  
	VMware vSphere/vSphere安全性  
https://docs.vmware.com/tw/VMware-vSphere/8.0/vsphere-security/GUID-B3DA9865-A28F-4EFD-ACF4-CBC8813ED110.html  
	VMware vSphere/vSphere金鑰提供者的比較  
https://docs.vmware.com/tw/VMware-vSphere/8.0/vsphere-security/GUID-E5E8A9BF-F736-48D9-9DD4-A37F6333C692.html#GUID-E5E8A9BF-F736-48D9-9DD4-A37F6333C692  
	VMware vSphere/vSphere虛擬信賴平台模組概觀  
https://docs.vmware.com/tw/VMware-vSphere/7.0/com.vmware.vsphere.security.doc/GUID-6F811A7A-D58B-47B4-84B4-73391D55C268.html  
	VMware vSphere Native Key Provider  
https://docs.vmware.com/tw/VMware-vSphere/8.0/vsphere-security/GUID-2F18E7A0-707F-4739-A0B4-9A363F1C3213.html  
	VMware vSphere Native Key Provider backup not working  
https://www.yellow-bricks.com/2021/04/07/vsphere-native-key-provider-backup-not-working/  
	vTPM setup  
https://www.netadmin.com.tw/netadmin/zh-tw/technology/DE43768D12104B2A8DA5DC2ACBF4B91A  
https://www.netadmin.com.tw/netadmin/zh-tw/technology/08B8CF5A193D497FA56F83E09BC323DA  

