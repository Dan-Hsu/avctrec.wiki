## Install ESXI Client  
* 把VMware ESXi ISO image製作成安裝USB key進行安裝, 如下圖依照步驟執行。  
  此處是安裝VMvisor 8.0b版本  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/7201d3b3-258b-4c44-9d0a-c121469463c9)  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/b9b90dd6-bef8-4998-8d19-eeadb50e4502)  

* 按”F11”繼續  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/ed82327d-2488-49de-af16-400c9338d5f8)  

* 選取要安裝的硬碟,請使用較大容量硬碟(因裡面還要安裝佈署其他VM)  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/dcedca36-ea2a-4ee1-a2e8-78574c229b0e)  

* 選擇overwrite VMFS datastore  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/1fd75fd4-23fe-44a7-9f94-aad554cbce85)

* Use US default then continue.  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/02f02dc0-803c-4dc4-b478-43e884e78d43)  

* 設定Password: Admin!23  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/c43fbaad-0894-46b2-be23-8711054817d6)  

* 按F11繼續安裝  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/8f11f02e-8362-4e6a-9cbc-50b0ea4bfb4d)  

* 移除USB key後重新啟動系統  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/5d919505-40ad-45cc-9983-9def939b3d6b)  

* 此畫面為安裝完成  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/a40738a2-1fd5-4bce-8b65-8aac905da676)  

* VMware 8.0b(ESXi) setup  
  Press “F2” login ESXi with “root/Admin!23”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/da7638c4-ed94-4dfd-9d92-c97daae3cef5)  
Note: 輸入特殊字元需用鍵盤左Shift鍵，右Shift鍵為無效鍵  

* 選擇 ”Troubleshooting Options”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/14ee5065-fcd7-4647-94fc-eff14d30aaa3)  

* Enable “ESXi Shell” & “SSH” then “Restart Management Agents”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/ac7e8058-d595-45f4-bda4-aa00b2c011ec)  

* Press ”F11” OK to Restart  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/5d3aad62-9c70-41e3-b953-b5e961ee3a87)  

* Press “Enter” after restart management agents done.  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/5819397b-b22c-4701-b44c-19cba687935b)  

* Press “ESC” return to home page  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/1e53214a-5602-4657-9385-334952a23212)  

* Press “Alt+F1” then input “root/Admin!23” to login Shell mode  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/2a5491d3-8a44-42f2-a24a-15ce08006005)  

* Disable firewall by below CMD.  
```
 # esxcli network firewall set --enabled false  
 # esxcli network firewall get  
```  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/4ca8d436-1538-48c5-9a2c-cc6ca1b0bf58)  

* Press “Alt+F2”to home page when setup done.  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/babbaa47-d04e-444b-9be5-15f3e2e16a3f)  

* Login ESXi Web Client with “ESXi IP”:  
  https://ESXi-IP-Address  
  UserName/Password: root/Admin!23  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/2e7e9fc7-1516-488a-a6f8-0a102dc0599c)  

* Login successfuly  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/2546d6af-186c-46d7-a3f4-61a9c5aabb45)  

## vCenter (VCSA) install & setup  
vCenter (VCSA): vCenter Server Appliance
此處把vCenter 佈署在ESXi Client裡面  
* 掛載ISO “VMware-VCSA-all-8.0”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/c90c1565-110d-4fa7-817e-27748fa098eb)  

* 進到以下路徑, 點擊”installer”進行安裝  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/2dd488ca-caf6-4965-9ee3-72e989e2e785)  

* Press “install”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/1927a8b1-a436-469e-b537-e824170919d4)  

* 依照圖片標示執行設定&NEXT  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/19b77990-3b49-4c8f-8061-dc0687c19307)  

* 輸入ESXi Client host IP ; Password 設定成”Admin!23”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/73c14685-78e4-4ea4-baad-266c11c44703)  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/261c9b9d-f762-4fd1-85e1-25e56c59825c)  

* VM name : vCenter ; Password : Admin!23  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/c915b3bf-3be9-4e05-a313-1baf8f925019)  

* Deployment size 選擇”Tiny” or “Small”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/812d3c0c-366b-4d00-87b8-589cc888a131)  

* 依照圖片標示執行設定&NEXT  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/ec087af2-5049-40e5-bf78-b68a0d0d9b86)  

* Deploying vCenter Server  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/e25d4f21-977a-47ce-9889-cc831d9c5c85)  

* Stage 1 done then press “CONTINUE”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/67924c6e-4fd6-40b3-a10d-27d259f8aa36)  

* 依照圖片標示執行設定&NEXT  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/4df0dde3-f25d-48c9-aeea-edb8681948cc)  

* Domain name : vsphere.local ; Password : Admin!23  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/c962ea75-07d1-4928-a728-1dc48e4f96fc)  

* Un-select Join the VMware’s CEIP then NEXT.  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/d50ed5a0-a1da-4ea1-a887-8717b74d19cf)  

* Setup finish  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/cbf716f9-ed4f-4938-b0e6-b548b230cc97)  

* Stage 2: Start install  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/32d52a1b-69d9-4eba-9791-22b486574d59)  

* Stage 2 install complete  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/e9c613ec-7a22-452c-b634-2b7a8f2c4696)  

* 安裝完成後,可在ESXi Client 看到vCenter VM, 再啟動vCenter  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/d3dd3fad-6771-4f40-9bf1-4b80836495db)  

* vCenter Setup  
  Start vCenter  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/e8e102d7-6610-487f-875f-b11fa9b5ddce)  

* Press “F2” to login by “root/Admin!23”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/509b58e7-ff01-49a1-ab8c-b6ec468023b1)  

* Select “Configure Management Network”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/c0dea38c-8a3c-4d41-9e94-323ba3ac4b02)  

* Select “DNS Configuration” and the Hostname set to “vcenter.certad.com”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/615654d1-36c5-43bf-b8f4-5b17e835e809)  

* Select “Custom DNS Suffixes” and the Suffixes set to “CERTAD.com”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/32b3c5eb-b7f9-49f8-b630-3e2fbac33c9b)  

* Confirm Network setting and restart management network.  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/b2158fae-9573-4f56-868c-b4882500b996)  

* Select “Troubleshooting Mode Options”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/9cf7ef9f-9565-40e2-88fa-d87bbb3c2f13)  

* Enable “BASH Shell” and “SSH”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/8aee0580-145c-4ae4-9f05-0d4769232205)  

* Return to home page by “ESC”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/3bf3863e-b5c7-48d7-a4d3-baf924bdbe0a)  

* Press “Alt+F1”, login with “root/Admin!23”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/a3006f0c-159c-4bce-a8c6-a7f73d43e915)  
Note: 輸入特殊字元需用鍵盤左Shift鍵，右Shift鍵為無效鍵  

* Type below CMD to enter Shell mode  
```
# shell.set --enable true  
# shell  
```  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/38ee793a-043e-4656-8b45-3f5b7945a3c0)  

* Modify etc/hosts file  
  讀取hosts file : # cat /etc/hosts  
  修改hosts file : # vi /etc/hosts  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/87aae754-50c0-4b94-b610-ba89fd99925f)  

* 確認添加以下資訊  
```
127.0.0.1 vcenter.certad.com.localdomain  
127.0.0.1 vcenter.certad.com vcenter localhost  
```  

* 修改完成後, 確認資訊已成功添加進hosts file
```
# cat /etc/hosts  
```  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/8f7192be-0a20-4695-b188-576a4c29c3f0)  

* Return to home page by press “Alt+F2”  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/b8ae7655-2027-4dd6-9f51-9075b6aa12f5)  

* Press “F12” then press “F11” for restart vCenter  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/d60ba035-d487-4f74-b7ed-6e8c1847c7b9)  

* 透過以下網址可進入VMware vCenter Server 管理  
  https://vCenter_Server_IP_address:5480/  
  https://vcenter.certad.com:5480/   
  Account : administrator@vsphere.local
  Password : Admin!23  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/ee54654f-f192-4158-afc4-84e09fbc68ff)  

* 登入成功畫面如下, 可確認相關服務資訊  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/f6b31ed1-d89f-442f-97d3-1f2cbc95403f)  

* 透過以下網址可進入VMware ® vSphere Client  
  https://vCenter_Server_IP_address:443  
  or    
  https://vcenter.certad.com:443  
  Account : administrator@vsphere.local  
  Password : Admin!23  

* 點選 ”LAUNCH VSPHERE CLIENT (HTML5)  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/eaedd2cd-48a1-4044-965d-72b5a4fc97d3)  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/c66bc608-9455-4ed1-aabe-0c923e1af337)

* 登入成功畫面如下, 可進行相關測試的設定  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/bef6f181-4ade-40e3-9f63-69e7f48e4a2a)  

* 在測試時, 可監看測試運行狀態  
![image](https://github.com/Dan-Hsu/avctrec/assets/149467807/880061ea-ab41-4732-9991-b5abc10c6210)  
