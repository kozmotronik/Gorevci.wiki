## Görevciyi Edinme
Görevci farklı yöntemlerle uygulamanıza tümleştirilebilir.
* Kaynak kodunu clon edip uygulamanın proje ağacına eklemek.
* Uygulamanızda git sürümleme kullanıyorsanız bir git alt modülü (submodule) 
olarak eklemek.

*Yakında CMake desteği eklenmesi de planlanmaktadır.*

## Görevciyi Kullanma
Bir görevin bir olay beklemesi ya da gecikmesi gerekiyorsa CPU'yu boşuna meşgul 
etmemek, gerektiğinde beklemesi gereken görevi bloklayıp çalışmaya hazır başka 
bir görevin çalışmasını sağlamak Görevcinin temel amaçlarındandır. Ancak bu 
mekanizmanın düzgün bir şekilde işlemesi için görev bloğu içerisinde, klasik 
super-loop veya state-machine programlama mantığında kullanılan `return` ve 
`break` gibi dönüş ve döngü kırma komutları kesinlikle kullanılmamalıdır. 
Böyle yapmak görevin düzgün ve beklendiği gibi çalışmamasına neden olur. 
Bunun yerine aşağıdaki örnek durumlara uygun düşen API'ler kullanılmalıdır.  

### Bir görevde gecikme yapılmak isteniyorsa
* `grvGECIK_MS()` - *işletim sistemlerinde `sleep()` işlevlerine benzer*
* `grvKOSULLU_GECIK_MS()` - *işletim sistemlerinde `sleep()` işlevlerine benzer*

### Bir koşul veya olayın beklenmesi isteniyorsa
* `grvKOSUL_BEKLE()`
* `grvBU_KOSULDA_BEKLE()`

### Verilere erişimde senkronizasyon gerekiyorsa
* `grvBAYRAK_BEKLE()` - *işletim sistemlerindeki `wait()` işlevlerine benzer*
* `grvBAYRAK_IMLE()` - *işletim sistemlerindeki `signal()` işlevlerine benzer*

### CPU kontrolünden vazgeçmek gerekiyorsa
Bazen bir görev kendi isteğiyle kontrolü çalışmak için bekleyen başka bir 
göreve vermek isteyebilir. Böyle bir durumda:
* `grvVAZGEC()` - *işletim sistemlerindeki `yield()` işlevlerine benzer*
* `grvKOSULA_DEK_VAZGEC()`  

Bu API' lerin örnek kullanımları için örnek programların kaynak dosyalarına 
bakılabilir.  
Bir diğer önemli konu, görev blokları içinde kullanılan değişkenlerdir. 
Görevci, yapısı gereği dinamik bellek yönetimi ve içerik değiştirme 
(context-switching) kullanmamaktadır. Görevcinin küçük ölçekli birçok aygıtta 
çalışabilmesini sağlayan en önemli özelliği az önce bahsedilen, bellek ve 
çalışma zamanı açısından küçük aygıtlar için çok maliyetli olan bu 
mekanizmaları kullanmamasıdır. Ancak görev blokları özünde birer işlev 
(function) olduğundan, görevler bloklandığında değişkenler normalde derleyici 
optimizasyonundan kaçamaz ve tuttukları verileri yitirirler. Bunu önlemek için 
değerini koruması gereken değişkenler tanımlanırken `static` niteleyicisi ile 
tanımlanmalıdır. Bu niteleyici derleyiciye ilgili değişkeni işlevden dönerken 
yok etmemesini, işlev bir dahaki sefer çağrıldığında bu değişkenin içeriğinin 
kullanılacağını bildirir.  

## Görevlerin Temel Yapısı
Bir görevin normal bir C işlevinden pek bir farkı yoktur, yalnızca biraz daha 
yapılandırılmıştır ve sürekli çalışması gereken görevler içlerinde bir sonsuz 
döngü içerir. Bir görevin temel yapısı şu şekilde olmalıdır:

```c
char gorev(gorevTutucu_t tutucu) {
    /* Görev kapsamında (scope) kullanılacak değişkenler burada
     * tanımlanabilir. Değerini koruması gereken değişkenler "static"
     * niteleyicisiyle tanımlanmalıdır.
     */
    static char karakter;

    /* Bir görev ana görev döngüsünden hemen önce her zaman görev yapısına
     * başvuru olarak parametre alan grvBASLA() ile başlamalıdır.
     */
    grvBASLA(tutucu);

    /* Buraya bir kereye mahsus çalışacak kodlar. Örneğin bir giriş - çıkış
     * portunu ilkleme veya bir analog ucunu ilkleme kodları gibi.
     * Buradaki kodlar görevin yaşam süresi boyunca yalnızca bir kez
     * çalışacağı için ilklendirme işlemlerini yapmak için idealdir.
     */

    /* Bu döngü bir görev bloğunun ana döngüsüdür. for(;;) biçiminde de
     * yazılabilir. Burada sonsuz döngüde kalmalı, kesinlikle break veya
     * return ile döngüden çıkılmamalıdır.
     */
    while(1) {
        // Buraya görev kodları ve bloklayıcı API çağrıları
    }

    /* Tüm görev işlevleri görev yapısına başvuru olarak parametre alan
     * grvBITIR() ile sonlanmalıdır. Akış sonsuz döngüden buraya buraya
     * gelmesi görevin bir daha çalışmamasına neden olabilir.
     */
    grvBITIR(tutucu);
}
```
