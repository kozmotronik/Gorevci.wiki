Hiçbir görev oluşturulmadan yalnızca Görevci çekirdeğinin gerektirdiği sistem 
kaynakları gereksinimleri her iki çalışma kipi için de aşağıdaki tabloda 
**yaklaşık olarak** verilmiştir. Tablodaki değerler *MPLABX/XC8/PIC18* portundan
elde edilmiştir. Farklı platformlarda farklı sonuçlar elde edilebileceğini 
unutmayınız. 

| Kaynak    | Tür               | Normal kip    | Hafif kip     |
| :---      | :----:            | :---:         | :---:         |
| ROM       | Program belleği   | 260 word      | 20 word       |
| RAM       | Sistem belleği    | 11 byte       | 4 byte        |
| Stack     | Donanım stack     | 6 düzey       | 5 düzey       |
| Tik Timer | Timer donanım     | 1 Adet        | 1 Adet        |

Görüldüğü gibi *Normal kip*te Görevcinin görev yönetim mekanizması da 
derlendiği için **260 word** kadar program belleğine, 11 byte kadar da 
RAM'e gerek duyar. Ancak hafif kipte görev yönetimini doğrudan programcı 
üstlendiğinden yalnızca **20 word** ROM ve **4 byte** RAM gibi oldukça az 
kaynak ister.  

Uygulama katmanı yazılırken kullanılan her görev ve değişkenler bu değerler 
üzerine eklenir. Görevci modülü statik bellek kullandığından görevlerin 
bellekleri derleme zamanında oluşturulmaktadır. Dolayısıyla `gorevciypl.h` 
dosyasında tanımlanacak `grvMAX_GOREV_SAYISI` tanımlaması minimum sistem 
gereksinimlerine ek olarak ne kadar bellek kullanılacağını belirler.

Aşağıda, önceden belirtilen sistem bellek gereksinimlerine ek olarak 
oluşturulacak her görev (yalnızca görevin kendisi) için her iki kipte 
**yaklaşık** ne kadar RAM kullanılacağının hesabı şöyle yapılır:

| Normal kip                | Hafif kip                 |
| :-:                       | :-:                       |
| Görev sayısı * 6 byte     | Görev sayısı * 2 byte     |