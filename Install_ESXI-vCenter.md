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
