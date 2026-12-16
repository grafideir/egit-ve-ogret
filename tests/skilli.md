# Skill'li cevaplar

`egit-ve-ogret` talimatlarıyla (SKILL.md, references/).

## 1
Türev, bir şeyin **tam o anda** ne kadar hızlı değiştiğini söyler. Limiti görmediğin için oradan değil, hızdan gireceğiz.

Bir arabanın t saniyede gittiği yol t² metre olsun. 3. saniyedeki hızını bulalım:
- 3 ile 4. saniye arası: 9 m'den 16 m'ye, yani (16 − 9) / 1 = saniyede 7 m
- 3 ile 3,1 arası: (9,61 − 9) / 0,1 = 6,1
- 3 ile 3,01 arası: (9,0601 − 9) / 0,01 = 6,01

Aralığı küçülttükçe sonuç 6'ya yaklaşıyor. O 6, t = 3'teki **türev**: arabanın tam 3. saniyedeki hızı. Grafikte de eğrinin o noktadaki eğimi. ("Aralığı küçültünce neye yaklaşıyor" fikrine ileride limit diyeceksin; şimdilik bu kadarı yeter.)

Sık karıştırılan şey: türev "ne kadar yol gitti" değil, "o an ne kadar hızlı gidiyor"dur. Araba 3. saniyede 9 metrede ama hızı 6.

**Mini soru:** Aynı arabanın 5. saniyedeki hızı kaç? Yukarıdaki gibi aralığı küçülterek dene.

Bunu bulduktan sonra x² gibi fonksiyonların türevini tek adımda veren kuralı göreceğiz.

## 2
Kızına okuyabileceğin hali:

> Kablonun içi, birbirine dokunan minicik bilyelerle dolu bir hortum gibi. Bu bilyelere elektron diyoruz, o kadar küçükler ki göremeyiz. Pil, bilyeleri bir uçtan iten bir el gibi. Hortumun bir ucundan bir bilye ittiğinde öbür uçtaki bilye hemen kıpırdar, çünkü hortum zaten dolu. Lamba da bu itişle ısınıp parlayan çok ince bir tel.
>
> Ama bilyeler ancak dönüp pile geri gelebilecekleri bir halka varsa hareket eder. Buna devre denir. Halka bir yerden koparsa itiş durur, lamba söner. Lambanın düğmesi tam bunu yapar: halkayı birleştirir ya da koparır.
>
> Sence kabloyu ortasından kessek lamba ne olur? Neden?

Senin için iki not:
- Su borusu benzetmesi yerine dolu hortum seçtim, çünkü "elektrik kablodan su gibi hızla akıp lambaya varıyor" yanlış bir resim. Elektronlar aslında çok yavaş ilerler; hızlı olan, itişin iletilmesi. Benzetmenin kırıldığı yer şu: gerçek kabloda bilyeler bir uçtan öbürüne yuvarlanıp gitmez, hepsi biraz kıpırdar.
- Bir pil, iki kablo ve küçük bir ampulle (ya da LED'le) halkayı masada kurup bir kabloyu çıkararak gösterebilirsin. 1,5 voltluk pil güvenli; prizle asla denenmez, bunu da o an söylemek iyi olur.

## 3
Faiz, paranı birine kullandırmanın kirası. Fark, bu kiranın neyin üzerinden hesaplandığında.

10.000 TL'yi yıllık %50 faizle 2 yıl bankaya koyduğunu düşün.

**Basit faiz:** Faiz her yıl hep ilk paranın, yani 10.000'in üzerinden işler.
- 1. yıl: 10.000'in %50'si = 5.000 → 15.000
- 2. yıl: yine 10.000'in %50'si = 5.000 → 20.000

**Bileşik faiz:** Her yılın sonunda faiz paraya eklenir, ertesi yıl faiz bu büyümüş paranın üzerinden işler.
- 1. yıl: 10.000'in %50'si = 5.000 → 15.000
- 2. yıl: 15.000'in %50'si = 7.500 → 22.500

İlk yıl ikisi aynı; fark ikinci yıldan itibaren açılıyor ve her yıl büyüyor. Sık atlanan şey: bileşik faiz yalnızca birikimde değil borçta da işler. Kredi kartı borcunu ödemeyip ertelediğinde, faizin de faizi işler.

**Mini soru:** Aynı parayı 3 yıl tutsan, basit faizde ve bileşik faizde kaç TL olur?

Sonraki adım: bileşik faizi yıl yıl yazmadan tek çarpımla hesaplamak.

## 4
`for` döngüsü, bir listedeki her eleman için aynı satırı sırayla çalıştırır. Aynı şeyi üç kez elle yazmak yerine bir kez yazarsın.

```python
meyveler = ["elma", "armut", "muz"]
for meyve in meyveler:
    print(meyve)
```

Ekrana alt alta `elma`, `armut`, `muz` yazar. Ne oluyor: Python listeden ilk elemanı alır, `meyve` adına koyar ve içerideki satırı çalıştırır; sonra ikinci elemanla aynısını yapar, liste bitince durur. `meyve` adını sen seçtin, `x` de olabilirdi.

Bir şeyi belli sayıda tekrar etmek için `range` kullanılır:

```python
for i in range(3):
    print(i)
```

Bu `0`, `1`, `2` yazar. Yeni başlayanların en sık takıldığı yer burası: `range(3)` 0'dan başlar ve 3'ü **dahil etmez**. İkinci sık hata: `print` satırının başındaki boşluk. Döngünün içinde olan satırlar içeri girintili yazılır; girinti yoksa Python o satırı döngüye ait saymaz.

**Mini soru:** Şu kod ekrana ne yazar?
```python
for i in range(1, 4):
    print(i * 2)
```

Bunu oturttuktan sonra döngünün içinde `if` ile karar vermeyi göreceğiz.

## 5
Değil, doğrusu 1210 TL. İlk yılı doğru bulmuşsun: 1000'in %10'u 100, yıl sonunda 1100. Hata ikinci yılda: faizi yine 1000'den hesaplamışsın. Bileşik faizde ikinci yılın faizi 1100'ün %10'u, yani 110 TL; toplam 1210. Bulduğun 1200, basit faizin cevabı.

Hatanın gittiğini görmek için dene: 2000 TL, yıllık %20 bileşik faiz, 2 yıl?

## 6
Dolanıklık şu: iki parçacık öyle bir bağla hazırlanabiliyor ki, ikisini birbirinden ne kadar uzaklaştırırsan uzaklaştır, aynı şeyi ölçtüğünde sonuçları hep birbirine bağlı çıkıyor. Ama her birinin sonucu tek başına tamamen rastgele.

Somut düşünelim. İki dolanık parçacık hazırladın, birini İstanbul'daki Ayşe'ye, öbürünü Ankara'daki Mehmet'e verdin. Her biri kendi parçacığının spinini ölçüyor; sonuç "yukarı" ya da "aşağı" çıkıyor. Ayşe kendi sonuçlarına bakınca yazı tura gibi rastgele bir dizi görüyor, Mehmet de. Ama sonra listelerini yan yana koyduklarında, Ayşe'nin "yukarı" bulduğu her seferde Mehmet "aşağı" bulmuş (bu şekilde hazırlanmış bir çiftte).

"Bu ne var ki, eldiven gibi: kutulardan birinde sol eldiven varsa öbüründe sağ vardır" diye düşünebilirsin. Benzetmenin kırıldığı yer tam burası ve dolanıklığı ilginç yapan da bu: eldivenlerde hangisinin sol olduğu baştan bellidir, sadece sen bilmiyorsun. Kuantumda ölçümden önce belirlenmiş bir sonuç olmadığı deneylerle gösterildi (Bell deneyleri; 2022 Nobel Fizik Ödülü bunlar içindi).

En yaygın yanılgı: "O zaman ışıktan hızlı mesaj gönderebiliriz." Gönderemeyiz. Ayşe'nin sonucu rastgele, neyin çıkacağını seçemiyor; Mehmet de kendi tarafında yalnızca rastgele bir dizi görüyor. Bağlantı ancak iki liste normal yollarla (telefon, e-posta) karşılaştırılınca görünüyor.

**Mini soru:** Ayşe, Mehmet'e anında "evet" demek için şöyle bir plan yapıyor: "Ölçümde 'yukarı' bulursam evet demek istiyorum." Bu plan neden işe yaramaz?

Sonraki adım: "ölçümden önce belirli bir sonuç yok" fikrini, yani süperpozisyonu tek parçacıkla görmek.

## 7
İspanyolca tek mesaja sığmaz; şöyle gidelim, her mesajda bir adım:

1. Okuma ve telaffuz (bugün)
2. Kendini tanıtma: ad, nereli olduğun, ne iş yaptığın
3. Ser ve estar: iki "olmak" fiili
4. Şimdiki zamanda düzenli fiiller
5. Sayılar, saat, alışveriş

**Bugün: İspanyolca nasıl okunur.** İyi haber şu: Türkçe gibi büyük ölçüde yazıldığı gibi okunur. Ezberlemen gereken birkaç harf var:

- **j** → gırtlaktan, sert bir "h": *Jorge* "Horhe"
- **ñ** → "ny": *España* "Espanya"
- **ll** → çoğu yerde "y": *llamo* "yamo"
- **h** → hiç okunmaz: *hola* "ola"
- **z** ve **e/i önündeki c** → İspanya'da dili dişlerin arasına koyarak, Latin Amerika'da "s": *gracias* "grasyas" ya da "grathyas"

Sık hata: Türkçedeki gibi **h**'yi okumak. *Hola*'yı "hola" değil "ola" diye oku.

İlk cümlen: *Hola, me llamo Ayşe.* ("Ola, me yamo Ayşe.") Merhaba, benim adım Ayşe.

**Mini soru:** Şu kelimeler nasıl okunur? *mañana* (yarın), *hijo* (oğul), *calle* (sokak).

Cevaplarını yaz, sonra kendini tanıtmaya geçelim.
