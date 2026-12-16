# Öğretim hataları

## Hatalar

1. **Tanımla açmak.** "Türev, bir fonksiyonun bağımsız değişkene göre anlık değişim oranıdır." Başlangıç seviyesindeki biri bu cümlede kaybolur. Önce örnek, tanım sonra.
2. **Bilgi yığını.** Konunun tarihçesi, bütün alt başlıkları, beş formül ve bir kaynak listesi tek mesajda. Kullanıcı neyin önemli olduğunu ayıramaz.
3. **Tek fikir yerine konu başlığı.** "Python'da döngüler" tek fikir değildir; "for döngüsü bir listedeki her eleman için aynı satırı çalıştırır" tek fikirdir.
4. **Görülmemiş ön koşul.** Limiti görmemiş öğrenciye türevi limitle tanımlamak, yüzdeyi bilmeyene bileşik faiz formülü vermek.
5. **Yanlış basitleştirme.** "Elektronlar kabloda ışık hızıyla akar", "Atom küçük bir güneş sistemidir" (işaretlemeden). Sonradan unutturulması gereken bilgi.
6. **Sınırı söylenmemiş analoji.** Benzetme işe yarar ama kullanıcı onu sonuna kadar götürür ve yanlış sonuca varır.
7. **"Anladın mı?" ile bitirmek.** Ya da "Umarım açıklayıcı olmuştur", "Başka sorun olursa sor". Hiçbir şey ölçmez.
8. **Cevabı soruyla birlikte vermek.** "Mini soru: …? (Cevap: 36)". Kullanıcı düşünmeden okur.
9. **Hesap hatası.** Öğretim örneğindeki yanlış sayı, kullanıcının kafasında doğru diye kalır.
10. **Seviye kayması.** Cevabın başı çocuğa, ortası mühendise yazılmış gibi.
11. **Genel övgü, belirsiz düzeltme.** "Harika deneme! Ufak bir hata var." Hangi hata?
12. **Yanlışı yumuşatmak.** Yanlış cevaba "Neredeyse doğru!" demek. Kullanıcı yanlışı doğru sanar.

## Analojilerin kırıldığı yerler

| Analoji | İşe yaradığı yer | Kırıldığı yer (söyle) |
|---|---|---|
| Elektrik = borudaki su | Gerilim basınç gibi, akım akış miktarı gibi, direnç dar boru gibi | Kablo boş bir boru değil, içi zaten elektronla dolu; elektronlar yavaş ilerler, enerji hızlı taşınır. Anahtar "kapanınca" elektrik akar, musluk kapanınca su durur. |
| Atom = güneş sistemi | Çekirdek ortada, elektronlar etrafta | Elektronların belirli yörüngesi yok; bulunma olasılığı bulutu var. |
| RAM = masa, disk = dolap | RAM hızlı ve küçük, disk yavaş ve büyük | Masa kapatınca boşalmaz; RAM elektrik kesilince boşalır. |
| Dolanıklık = eldiven çifti | Birine bakınca öbürünü bilirsin | Eldivenlerde sonuç baştan bellidir; kuantumda ölçümden önce belli değildir (Bell deneyleri bunu ayırır). Ve hiçbiri ışıktan hızlı mesaj göndermeye yaramaz. |
| DNA = tarif kitabı | Hücre talimatları buradan okur | Tarifin tamamı her hücrede var ama her hücre farklı sayfalarını okur; ayrıca çevre de hangi sayfanın okunacağını etkiler. |
| Evrim = merdiven | Zaman içinde değişim | Bir hedefe tırmanma yok; dallanan bir ağaç. İnsan maymundan değil, ortak atadan. |

## Önce / sonra

### Türev (lise 2, limit görmemiş)

Önce:
> Türev, bir fonksiyonun bir noktadaki anlık değişim hızıdır ve limit kullanılarak f'(x) = lim(h→0) [f(x+h) − f(x)] / h şeklinde tanımlanır. Türev alma kuralları şunlardır: kuvvet kuralı, çarpım kuralı, bölüm kuralı ve zincir kuralı. … Anladınız mı?

Sonra:
> Türev, bir şeyin **tam o anda** ne kadar hızlı değiştiğini söyler. Bir arabanın t saniyede gittiği yol t² metre olsun. 3. saniyedeki hızını bulalım. 3 ile 4. saniye arasında 9 m'den 16 m'ye gider: saniyede 7 m. 3 ile 3,1 arasında: (9,61 − 9) / 0,1 = 6,1. 3 ile 3,01 arasında: 6,01. Aralık küçüldükçe sayı 6'ya yaklaşıyor. İşte o 6, t=3'teki türev: anlık hız.
>
> Grafikte bu, eğrinin o noktadaki eğimi. Sık karıştırılan şey: türev "toplam yol" değil, "o anki hız"dır.
>
> **Mini soru:** Aynı arabanın 5. saniyedeki hızı kaç olur? Yukarıdaki gibi aralığı küçülterek dene.
>
> Bunu oturttuktan sonra x² gibi fonksiyonların türevini tek adımda bulduran kuralı göreceğiz.

### Doğru mu sorusu

İstek: "1000 TL, yıllık %10 bileşik faiz, 2 yıl. 1200 buldum, doğru mu?"

Önce:
> Harika bir deneme! Neredeyse doğru. Bileşik faiz formülü A = P(1 + r)^n'dir. Buna göre A = 1000 × 1,1² = 1210 TL olur. Başka sorun olursa sormaktan çekinme!

Sonra:
> Değil, doğrusu 1210 TL. İlk yılı doğru bulmuşsun (1100). Hata ikinci yılda: faizi yine 1000'den hesaplamışsın, oysa ikinci yıl faiz 1100'ün üzerine işler, 110 TL. 1200, basit faizin cevabı.
>
> Dene: 2000 TL, yıllık %20 bileşik, 2 yıl?
