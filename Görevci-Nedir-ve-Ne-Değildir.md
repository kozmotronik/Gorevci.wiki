## Görevci Nedir
Görevci, basit yöntemlerle görev yönetimi yapmak için tasarlanmış bir çoklu görev (multi-tasking) 
uygulamasıdır. [Protothreads](http://dunkels.com/adam/pt/index.html) projesinden esinlenerek 
yeniden yazılmıştır. API'ler Türkçeleştirilmiştir ve ayrıca Protohreads projesinde bulunmayan 
`grvOlustur()` ve `grvGECIK_MS()` gibi API'ler de geliştirilip mümkün olduğunca soyutlanıp bir 
katman haline getirilmeye çalışılmıştır.  
Görevler için ayrı ayrı görev yığınları (thread stack) kullanılmadığı için küçük gömülü sistemlerde 
bile çalışacak kadar hafiftir[^1]. Ortalama bir RTOS (Real Time Operating System) sisteminde herbir 
thread/task için 64 ve/veya üzeri byte miktarında thread stack kullanılır. Herbir thread için bu 
kadar bellek kullanmanın yalnızca 256 byte RAM'e sahip bir aygıt için ne kadar maliyetli olacağı 
açıktır ki; RTOS sistemler bu yüzden böyle küçük aygıtlarda çalışamazlar.  

Görevci üzerinde çalışacağı donanımın büyüklüğüne göre iki farklı kipte kullanılabilecek şekilde 
tasarlanmıştır:
* Hafif kip
* Normal kip

Bellek bakımından çok kısıtlı; örneğin 2 KByte veya altı ROM ve 256 Byte veya altı RAM'e sahip 
aygıtlar için *Hafif kip* idealdir.  
Bu değerlerin üstünde donanım kaynaklarına sahip aygıtlarda *Normal kip* kullanılabilir. Elbette 
uygulamanın büyüklüğüne göre doğru ölçekte bir aygıtı seçmek tasarımcının sorumluluğundadır.  
Kip, projeye eklenecek *gorevciypl.h* adında bir başlık dosyası içerisinde `grvCALISMA_KIPI` 
tanımlanarak seçilir. `grvCALISMA_KIPI` 0 olarak tanımlanırsa Görevci *Hafif kip*te, 
1 olarak tanımlanırsa *Normal kip*te yapılandırılacaktır. Kip olarak *Hafif kip* kullanıldığı 
durumda programcı, `main` döngüsü içinde görev yönetimini kendisi yapar. Her iki kipin kullanımı 
port demolarında örneklendirilmiştir.

Bununla birlikte Görevcinin çalışması için de gerekli minimum bellek gereksinimleri vardır. 
Ancak bu gereksinimler üst düzey RTOS'larla kıyaslandığında birçok küçük ölçekli aygıt için oldukça 
kabul edilebilirdir. 
Görevci her bir *Görev Kontrol Bloğu* için *Hafif kip*te 1 word, *Normal kip*te 2 word RAM 
kullanımı gerektirir. Gereksinimlerle ilgili ayrıntılı bilgi için 
[Minimum Sistem Gereksinimleri](#minimum-sistem-gereksinimleri) bölümüne bakınız.


## Görevci Ne Değildir
Görevci bir işletim sistemi değildir. İşletim sistemleri daha gelişmiş özelliklere sahiptir. 
Gömülü sistemlerin çoğunda genelde **Real Time Operating System** (RTOS) denen, 
[Gerçek Zamanlı İşletim Sistem](https://tr.wikipedia.org/wiki/RTOS)'leri kullanılır.  
Örneğin [FreeRTOS](https://www.freertos.org/index.html) popüler ve açık kaynaklı bir 
gerçek zamanlı işletim sistemidir. İşlevsellik ve zaman kısıtı (time constraint) açısından çok daha 
gelişmiştir ki, *[Hard real-time](https://tr.wikipedia.org/wiki/RTOS#%C3%96zellikler)* ve 
*[Soft real-time](https://tr.wikipedia.org/wiki/RTOS#%C3%96zellikler)* uygulamalar geliştirmek 
için kullanılabilir. FreeRTOS 
[priority](https://en.wikibooks.org/wiki/Operating_System_Design/Scheduling_Processes/Priority_Scheduling), 
[cooperative](https://en.wikipedia.org/wiki/Cooperative_Scheduling), 
[preemptive](https://en.wikipedia.org/wiki/Preemption_(computing)), 
[time slicing (round-robin)](https://en.wikipedia.org/wiki/Round-robin_scheduling) veya bunların 
karışımı biçiminde farklı planlayıcı yapılandırmalarına sahiptir ve çoğunda 
[context-switching](https://en.wikipedia.org/wiki/Context_switch) mekanizmasını kullanır. 
Ancak elbette bu gelişmişliğin maliyeti daha fazla ROM, RAM ve CPU zamanı gibi kaynak kullanımıdır.  

Görevci ise daha çok bir *Soft real-time* niteliğinde olup küçük gömülü sistemlerde görev 
organizasyonu için ihtiyaç duyulabilecek birçok işlevselliğe sahip olmasına rağmen *Hard real-time* 
uygulamaların gereksinimlerini karşılayamayabilir. Çünkü FreeRTOS'un sahip olduğu preemption ve 
contex-switching mekanizmalarını içermez.  
Görevci işlevselliklerine geliştirme sürecinde yenileri eklenebilir. Görevci planlayıcısı 
şu an için yalnızca cooperative (iş birlikçi) planlama türünü desteklemektedir. 
Cooperative planlamada görevler kontrolü kendi istekleriyle teslim edene kadar çalışırlar.