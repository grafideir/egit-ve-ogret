# Test: skill'li ve skill'siz karşılaştırma

Tarih: 2026-12-16. Aynı 7 öğretim isteği (`istekler.md`) iki kez cevaplandı: biri talimatsız (`skillsiz.md`), biri `egit-ve-ogret` talimatlarıyla (`skilli.md`). Her cevap aynı ölçütlerle kontrol edildi.

**Yöntem sınırı:** İki cevap seti de aynı model (Claude Opus) tarafından, aynı oturumda yazıldı; ayrı ve temiz bir model oturumu açılamadı. Skill'siz cevaplar genel bir "öğret" isteğine verilen ilk yazış olarak hazırlandı, ama yazan tuzakları biliyordu. Sayılar kesin bir ölçüm değil, skill'in neyi değiştirdiğini gösteren bir örnektir.

## Sonuçlar

| Ölçüt | Skill'siz | Skill'li |
|---|---|---|
| Tanım ya da formülden önce somut örnek (1, 3, 4, 6) | 0/4 | 4/4 |
| Kullanıcının söylediği ön koşul eksiği dikkate alınmış (1: limit görmemiş) | 0/1 | 1/1 |
| Bir cevapta birden fazla yeni konu (1: altı türev kuralı, 4: break/continue/else/enumerate/comprehension, 7: yedi konu) | 3/7 | 0/7 |
| Yaygın yanılgı açıkça yazılmış (1, 2, 3, 4, 6, 7) | 0/6 | 6/6 |
| Analojinin kırıldığı yer söylenmiş (2: elektrik, 6: eldiven) | 0/2 | 2/2 |
| Yanıltıcı bilgi bırakılmış (2: "su gibi akar", 6: "bilgi anında aktarılıyormuş gibi") | 2 | 0 |
| Kullanıcıya yeni fikri uygulatan mini soru | 0/7 | 7/7 |
| Hatalı çözümde hata belli bir adıma indirilmiş ve benzer soru verilmiş (5) | 0/1 | 1/1 |
| Boş kapanış ("Başka sorunuz olursa", "Umarım açıklayıcı olmuştur") | 5/7 | 0/7 |

## Gözlemler

- **Skill'siz model bilgide eksik değil.** Formüller, kurallar, tarihçe ve örnek sayılar doğruydu. Eksik olan öğretimin kendisi: nereden başlanacağı, ne kadar verileceği, öğrenilip öğrenilmediğinin nasıl yoklanacağı.
- **Söylenen seviye.** 1'de kullanıcı "limit görmedik" dediği halde skill'siz cevap türevi limitle tanımladı ve altı kuralı birden verdi. Skill'li cevap türeve hızdan girdi, limiti adını koymadan "aralığı küçültünce neye yaklaşıyor" olarak kullandı.
- **En pahalı hata 6'da.** Skill'siz cevap dolanıklığı "biri ölçülünce öbürü anında belirlenir" diye anlatıp "bilgi anında aktarılıyormuş gibi göründüğü için şaşırtıcı" diye bitirdi; ışıktan hızlı iletişimin mümkün olmadığını hiç söylemedi. Bu, konunun en yaygın yanılgısını pekiştiriyor.
- **Çocuğa anlatım.** 2'de skill'siz cevap su borusu benzetmesini sınırı olmadan verdi. Skill'li cevap çocuğa okunacak metni ebeveyne yönelik notlardan ayırdı, benzetmenin kırıldığı yeri ve güvenli bir masa deneyini ekledi.
- **Hatalı çözüm.** 5'te iki cevap da doğru sonucu (1210) verdi. Skill'siz cevap "Harika bir deneme! Ancak küçük bir hata var" ile açıp formülü baştan yazdı; hatanın hangi adımda olduğunu söylemedi. Skill'li cevap ilk yılın doğru olduğunu, hatanın ikinci yılda faizi yine 1000'den hesaplamak olduğunu söyledi ve benzer bir soru verdi.
- **Büyük konu.** 7'de skill'siz cevap alfabe, selamlaşma, sayılar, fiiller, ser/estar, artikeller ve uygulama önerilerini tek mesaja döktü. Skill'li cevap beş adımlık bir yol haritası verdi ve yalnızca ilkini (okuma kuralları) öğretip kullanıcıya okuma alıştırması bıraktı.
- **Uzunluk.** Skill'li cevaplar toplamda %37 daha uzun (768'e karşı 1053 kelime). Fark çalışılmış örneklerden, yanılgı cümlelerinden ve mini sorulardan geliyor; kural listeleri ve boş kapanışlar ise skill'li cevaplarda yok. 5'te skill'li cevap daha kısa.

## Sınırlar

İstekleri testi yazan kişi hazırladı ve tuzakları bilerek yerleştirdi. Her koşul bir kez çalıştırıldı. İki cevap seti aynı model tarafından yazıldı. Mini sorunun gerçekten öğrenmeyi artırıp artırmadığı bu testte ölçülmedi; ölçülen yalnızca cevabın yapısı. Gerçek kullanımda ve farklı bir modelde sonuçlar değişebilir.
