- Çok küçük miktarda RAM kullanır. Her bir *Görev Kontrol Bloğu* için 
*Normal kip*te **6 byte**, *Hafif kip*te ise yalnızca **2 byte** gerekir ve 
extra yığınlar (thread stack) kullanılmaz.
- Oldukça taşınabilir. Görevci çekirdeğinde donanıma özel hiçbir içermediğinden
standart C destekleyen bütün derleyicilerde derlenebilir. Bunun yerine farklı 
mimari portları için her mimarinin kendi port dizininde o mimariye özel 
tanımlamalar ve kodlar yazılmıştır.
- İçerik-değiştirme (context-switching) ve planlayıcı (scheduler) 
mekanizmaları olmadan çalışmasına rağmen bloklayıcı bekleme mekanizmaları sağlar.
- Okunaklı, derli ve toplu bir program arayüzü sağlar.