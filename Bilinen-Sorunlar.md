### Görevci İşlevleri İçinde `switch-case` Kullanımı
Görev işlevleri içerisinde özellikle `grvBASLA()` ile `grvBITIR()` makroları 
arasında `switch-case` içerisinde görevci API'lerini kullanmak beklenmeyen 
davranışlara yol açabilmektedir. Bir örnek verecek olursak:
```c
char birGorev(gorevTutucu_t gt) {
    grvBASLA(gt);
    static sure_t sure;
    while(1) {
        static char c;
        c = siradakiKomut();
        switch(c) {
            case A:
                ...
                break;
            case B:
                grvGECIK_MS(gt, &sure, 100); // Hop! Görevcinin burada kafası karışabilir :)
                break;
            default:
                ...
                break;
        }
        grvVAZGEC(gt);
    }
    grvBITIR(gt);
}
```
Örnekte görüldüğü gibi bir yapı Görevcinin kafasını karıştırabilir bu da, 
görevin bir sonraki çalışmasında beklendiği yerden çalışmamasına neden 
olabilir. Bu sorunun önüne geçmek için `switch-case` yapısı yalnızca içerisinde 
Görevci API'si çalıştırılmayacaksa tercih edilmelidir. Eğer herhangi bir 
bloklayıcı görevci API'si kullanılması gerekiyorsa `switch-case` yerine 
`if-else` yapısı kullanılmalıdır.