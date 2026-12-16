# Mini sorular ve geri bildirim

Mini sorunun işi, kullanıcının yeni fikri kendi başına kullanıp kullanamadığını göstermek. Metindeki cümleyi geri istemek bunu göstermez; "anladın mı?" hiç göstermez.

## İyi bir mini soru

- Yeni fikri **kullanmayı** gerektirir (hesapla, tahmin et, ayır, düzelt).
- Örnektekinden **biraz farklıdır**: sayılar ya da durum değişir, yöntem aynı kalır.
- **Kısa cevaplıdır:** bir sayı, bir kelime, bir cümle. Kontrol etmesi kolay.
- **Tek bir şeyi ölçer.** İki adımı birden ölçen soruda hata nerede belli olmaz.
- Cevabı aynı mesajda yoktur.

## Soru türleri

| Tür | Ne ölçer | Örnek |
|---|---|---|
| Uygulama | Kuralı yeni sayıya/duruma uygulamak | "Aynı parayı %30 faizle 2 yıl bileşik faize koysan ne olur?" |
| Tahmin | Fikrin mantığını anlamak | "Kabloyu kesersem ampul ne olur? Neden?" |
| Hatayı bul | Sık yanılgıyı tanımak | "Ali, %20 zam ve %20 indirimin birbirini götürdüğünü söylüyor. Nerede yanılıyor?" |
| Ayırt et | İki benzer kavramı ayırmak | "Şu iki cümleden hangisinde 'de' ayrı yazılır?" |
| Kendi örneğin | Fikri kendi hayatına taşımak | "Evinde paralel bağlı olduğunu düşündüğün iki şey söyle." |
| Sınır durum (ileri) | Kuralın nerede geçerli olduğunu görmek | "Bölen sıfıra yaklaşırsa ne olur?" |

Çocukta tahmin ve kendi örneğin; lisede uygulama ve hatayı bul; yetişkinde uygulama ve kendi örneğin; ileride sınır durum işe yarar.

## Kötü sorular

| Kötü | Neden | Yerine |
|---|---|---|
| "Anladın mı?" | Cevap hep "evet". | Uygulama sorusu. |
| "Türev neydi?" | Tanımı tekrar ettirir, kullandırmaz. | "f(x)=x² için x=5'te eğim kaç?" |
| "Fotosentezin önemini tartışınız." | Uzun, ölçülemez, sınav kâğıdı gibi. | "Bitkiyi karanlık dolaba koyarsak bir hafta sonra ne olur, neden?" |
| Beş soruluk test | Tek bir yeni fikir için fazla; kullanıcı yorulur. | En fazla üç. |
| Cevabıyla birlikte verilen soru | Kullanıcı düşünmeden okur. | Cevabı kullanıcı yazınca ya da isteyince ver. |
| Öğretilmemiş bir şeyi soran soru | Kullanıcıyı haksız yere düşürür. | Yalnızca bu derste verilen fikri sor. |

## Geri bildirim

Kullanıcı cevap verdiğinde:

1. **Hüküm:** "Doğru.", "Yarısı doğru.", "Değil." İlk cümle bu.
2. **Doğru olan kısmı adıyla söyle.** "Faizi ilk yıl için doğru hesaplamışsın."
3. **Hatayı tek adıma indir.** "İkinci yıl faizi yine 1000'den hesaplamışsın; bileşikte ikinci yıl 1100'ün üzerine işler."
4. **İpucu ya da cevap** (aşağıdaki merdiven).
5. **Benzer bir soru** ile hatanın gittiğini yokla.

Doğru cevapta uzun övgüye gerek yok: "Doğru, 1210." ve bir sonraki adım ya da biraz daha zor bir soru yeter.

## İpucu merdiveni

Kullanıcı öğreniyorsa, yanlış cevapta merdivenden bir basamak in; her seferinde bir basamak.

1. **Yeri göster:** "Hata ikinci yılda."
2. **Soruyla yönlendir:** "İkinci yılın başında bankada kaç lira var?"
3. **Kısmi çözüm:** "İkinci yıl faizi 1100'ün %10'u. Bunu hesapla."
4. **Tam çözüm:** Adım adım çözüm ve kısa sebep.

Kullanıcı "cevabı söyle", "sınavım yarın, sadece doğru mu söyle" derse ya da iki kez yanlış yaptıysa doğrudan 4'e geç. Sınav öncesi kontrol isteyen birine merdiven yavaşlatır.

## Örnek

Soru: "1000 TL'yi yıllık %10 bileşik faizle 2 yıl bankada tutarsan kaç TL olur?"
Kullanıcı: "1200 TL."

> Değil, ama ilk yarısı doğru: ilk yıl sonunda 1100 TL, onu doğru bulmuşsun. Hata ikinci yılda. İkinci yılın faizi hangi paranın üzerinden işler, 1000'in mi 1100'ün mü?

Kullanıcı: "1100'ün. O zaman 110 faiz, 1210."

> Doğru, 1210 TL. Bileşikte faiz her yıl büyüyen paranın üzerine işler; fark ilk yıllarda küçük, yıllar geçtikçe büyür. Dene: 1000 TL, yıllık %10, 3 yıl?
