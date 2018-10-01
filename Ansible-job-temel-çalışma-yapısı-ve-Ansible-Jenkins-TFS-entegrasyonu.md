Ansible job temel çalışma yapısı ve Ansible Jenkins TFS entegrasyonu
Ansible playbooklar, Jenkins arayüzden ulaşılan joblarla yönetilmekte ve takip edilmektedir.
Joblar direk olarak çalıştırılabildiği gibi, otomatik olarakta çalıştırılmaktadır. İhtiyaç durumunda sağlanan parametrik değerlere göre hedef sunucu(lar) ve ortama karşı çalışabilmektedir.

Ansible genel yapısı:
- jobların yönetim ve takip için Jenkins kullanılır. (1)

- Jenkins pipeline olarak çalışır, alt seviyede ansible kullanılır.
- Repo üzerindeki http sunucu üzerinden alınan konfig dosyaları ile merkezi olarak tüm agent konfigürasyonları yönetir. (2)
-  Parameterik olarak çalışabilir.
- Konfigürasyon dosyası türü için environment parametresi kullanılıabilir.(DEV,UAT,PREPROD)
- Target paramatresi olarak hedef sunucu veya tüm ortam olabilir.
- Seçilen environment parametresine karşılık gelen konfig şablonu http sunucu üzerinden hedef sunucuya değişiklik varsa uygulanır.
- Playbooklar SCM’de, örnekTFS’ te tutularak versiyonlanır. (3)
- SDLC ortamlarındaki node yönetimi için envanter kullanılır. (4)
- Bu envanterler dinamik ansible envanteri olarak kullanılmaktadır. Değişiklikler push ve pull jobları ile yönetilmektedir. (5)

(1)	Jenkins adresi:
http://buildserver/job/SystemMaintenance/job/AutomationEngineetric/

(2)	Intrepo11 repository, dosya sunucu olarak kulanılır. Üzerinde tutulan dosya, dizin, yardımcı program, uygulam vb. metaryeller ansible joblarda kullanılmatadır. 

 

(3)	 Ansible senaryolarının, aksiyonlarının yazılmış olduğu playbooklar TFS tutulmaktadır.
Aşağıdaki adresten ilgili playbooklara erişilebilir:
http://scmserver:8080/tfs/DefaultCollection/CICONFIG/_git/AnsiblePlayBooks



 

















(4)	Tüm SDLC(Software Development Lifecycle) sürecinde kullanılan sunucuları bir envanter dosyasında konumlandırlmaktadır. Tüm otomasyon scirpt ve joblarında bu envanter aktif olarak kullanılmaktadır.
SDLC envanterlerinin tutulduğu dosya TFS’te  V2 klasörü altında “$/aaaaaaa/Hosts” dizininde tutulmaktadır.

 




(5)	Ansible  push ve pull maintenance jobları mevcut durumda Jenkins’te  aşağıdaki dizinde bulunmaktadır: Jenkins > aaa > System > AutomationEngine 

 



PushAutomationToolInventory:
Belirli periyotlarla örnek 5 dakikade bir  scm kontrol eder. Dianmik olarak TFS’te tutulan envanter dosyası için new commit varsa güncel envanteri CICONFIG repoya push eder.
(DALMAF merkezi Host envanterini alır, CICONFIG git repository'e atar.)
Jenkins'te üretilen build numarası ile buildserver18 üzerinden git'e versiyonlar.

 

Dimamik envanter: hosts 
Envanter adresi: “$/V2/TOOLS/DALMAF/Inventory/Intertech/Hosts
TFS sunucu: tfsmaster
TFS adresi: http://scmgitserver:8080/tfs/defaultcollection
GIT Repo Sunucu: scmgitserver
Repositoru: DefaultCollection/_git/CICONFIG
Versiyon numarası: $BUILD_NUMBER
Yöntem: TFS  GIT, push
Jenkins agent: buildserver 
Jenkins workspace: E:\JenkinsWorkspace\V2\TOOLS\DALMAF\Inventory\Intertech
Zamanlama: H/5 * * * *


 PullAnsiblePlayBooks
Devops otomasyon toollarında kullanılan envanteri belirlenen periyotta scm kontrol eder. Envanter dosyası olan Hosts dosyasında new commit varsa güncel envanteri repodan pull eder. Ansible sucunusu, Ansible Control Machine olarak kullanılan Linux sunucu. Playbookları Ansible dizin yapısındaki ait olduğu lokasyona yerleştirir. devopstest19.intertech.denizbank.com sunucusu ansible control machine olarak kullanılmaktadır.
 




Envanter loksyonu: /etc/ansible/hosts 
Repo adresi: http:// scmgitserver:8080/tfs/DefaultCollection/CICONFIG/_git/AnsiblePlayBooks
Ansible sunucu hostname: ansiblecontrol.intertech.denizbank.com 
Ansible sunucu ip: A.B.C.D
TFS adresi: http:// scmgitserver:8080/tfs/DefaultCollection/CONFIG/_git/AnsiblePlayBooks
GIT Repo Sunucu: scmgitserver
Repositoru: DefaultCollection/_git/CONFIG
Versiyon numarası: $BUILD_NUMBER
Yöntem: GIT -> Ansible server,  pull(deploy)
Jenkins agent: ansiblecontoller
Jenkins workspace: /home/devops/jenkins_slave/workspace/_NC/SystemMaintenance/AutomationEngine/PullAnsiblePlayBooks/
Zamanlama: H/5 * * * *

Dimamik envanter push-pull mekanizmasında PushAutomationToolInventory  yeni bir  commit sonrası belirlenen periyot içerisinde tetiklenmekte, başarılı çalışma sonrasıda gerçekleşen değişiklik ile oluşan commit PullAnsiblePlayBooks jobını tetiklemektedir.
