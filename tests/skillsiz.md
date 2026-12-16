# Skill'siz cevaplar

Talimatsız, genel bir "öğret" isteğine verilen ilk yazış.

## 1
Tabii! Türev, matematikte bir fonksiyonun bir noktadaki anlık değişim oranını ifade eden temel bir kavramdır. Geometrik olarak, fonksiyon grafiğine o noktada çizilen teğetin eğimine eşittir.

**Tanım:** f'(x) = lim(h→0) [f(x+h) − f(x)] / h

Limit konusunu henüz görmediyseniz, bunu "h çok çok küçük olduğunda ifadenin yaklaştığı değer" olarak düşünebilirsiniz.

**Temel türev kuralları:**
1. Sabitin türevi: (c)' = 0
2. Kuvvet kuralı: (xⁿ)' = n·xⁿ⁻¹
3. Toplam kuralı: (f + g)' = f' + g'
4. Çarpım kuralı: (f·g)' = f'·g + f·g'
5. Bölüm kuralı: (f/g)' = (f'·g − f·g') / g²
6. Zincir kuralı: (f(g(x)))' = f'(g(x))·g'(x)

**Örnek:** f(x) = 3x² + 2x − 5 ise f'(x) = 6x + 2.

Türev, fizikte hız ve ivme hesaplamalarında, ekonomide marjinal maliyet hesaplarında ve optimizasyon problemlerinde kullanılır. Limit konusunu öğrendikten sonra türevi daha iyi kavrayacaksınız. Başka sorunuz olursa sormaktan çekinmeyin!

## 2
Elektriği 10 yaşındaki bir çocuğa anlatmak için su benzetmesi çok işe yarar:

- **Elektrik, kablolarda akan küçük parçacıklardır (elektronlar).** Tıpkı borulardaki su gibi kabloların içinde akarlar.
- **Pil ya da priz, su pompası gibidir:** elektronları iter.
- **Kablolar borulardır**, elektriğin gideceği yolu gösterir.
- **Lamba ya da oyuncak,** suyla dönen bir su değirmeni gibidir: elektrik içinden geçince çalışır.
- **Düğme bir musluk gibidir:** açınca elektrik akar, kapatınca durur.

Ayrıca elektriğin tehlikeli olabileceğini, prizlere bir şey sokulmaması gerektiğini de mutlaka vurgulayın. Evde basit bir pil, kablo ve küçük bir ampulle devre kurarak gösterebilirsiniz. Çocuklar görerek daha iyi öğrenir!

## 3
Faiz, borç verilen ya da yatırılan bir paranın kullanımı karşılığında ödenen bedeldir.

**Basit faiz:** Faiz yalnızca ana para üzerinden hesaplanır.
Formül: Faiz = Ana para × Faiz oranı × Süre

**Bileşik faiz:** Faiz, ana paraya ek olarak önceki dönemlerde birikmiş faizin üzerinden de hesaplanır. Yani "faizin faizi" işler.
Formül: A = P × (1 + r)ⁿ

**Örnek:** 10.000 TL'yi yıllık %50 faizle 2 yıl yatırırsanız:
- Basit faiz: 10.000 × 0,50 × 2 = 10.000 TL faiz, toplam 20.000 TL
- Bileşik faiz: 10.000 × 1,5² = 22.500 TL

Görüldüğü gibi bileşik faiz uzun vadede daha fazla getiri sağlar. Bu nedenle birikimlerinizi değerlendirirken bileşik faizin gücünden yararlanmanız önerilir. Umarım açıklayıcı olmuştur!

## 4
Python'da `for` döngüsü, bir dizi (liste, string, range vb.) üzerindeki her eleman için belirli bir kod bloğunu tekrar tekrar çalıştırmaya yarar.

**Temel yapı:**
```python
for eleman in dizi:
    # yapılacak işlem
```

**Örnekler:**
```python
meyveler = ["elma", "armut", "muz"]
for meyve in meyveler:
    print(meyve)

for i in range(5):
    print(i)

for harf in "Python":
    print(harf)
```

**Ek özellikler:**
- `break`: döngüyü sonlandırır
- `continue`: o adımı atlar
- `else`: döngü break olmadan biterse çalışır
- `enumerate()`: hem indeks hem değer verir
- İç içe döngüler kurulabilir
- List comprehension: `[x*2 for x in range(5)]`

For döngüsü Python'un en temel yapılarından biridir. Pratik yaparak kısa sürede alışacaksınız!

## 5
Harika bir deneme! Ancak küçük bir hata var. Bileşik faizde formül şu şekildedir:

A = P × (1 + r)ⁿ

Burada P = 1000, r = 0,10, n = 2:
A = 1000 × (1,10)² = 1000 × 1,21 = **1210 TL**

Yani doğru cevap 1210 TL. Bulduğunuz 1200 TL basit faiz hesabının sonucu. Bileşik faizde faiz, her yıl biriken tutar üzerinden hesaplanır. Başka sorularınız olursa yardımcı olmaktan memnuniyet duyarım!

## 6
Kuantum dolanıklık, kuantum mekaniğinin en ilginç ve gizemli olgularından biridir. Einstein bu olayı "uzaktan ürkütücü etki" (spooky action at a distance) olarak adlandırmıştır.

**Nedir?** İki parçacık dolanık hale geldiğinde, aralarındaki mesafe ne kadar büyük olursa olsun, birinin durumu ölçüldüğünde diğerinin durumu anında belirlenir. Örneğin iki dolanık elektrondan birinin spini "yukarı" ölçülürse, diğeri anında "aşağı" olur, evrenin öbür ucunda olsa bile.

**Tarihçe:** 1935'te Einstein, Podolsky ve Rosen (EPR paradoksu) bu durumu kuantum mekaniğinin eksik olduğunu göstermek için öne sürdü. 1964'te John Bell, Bell eşitsizliklerini geliştirdi. 2022 Nobel Fizik Ödülü, dolanıklık deneyleri için Aspect, Clauser ve Zeilinger'e verildi.

**Uygulamalar:** Kuantum bilgisayarlar, kuantum kriptografi, kuantum ışınlanma.

Dolanıklık, bilgi anında aktarılıyormuş gibi göründüğü için oldukça şaşırtıcıdır. Bu konu hakkında daha fazla okumak isterseniz popüler bilim kitaplarına göz atabilirsiniz.

## 7
Harika bir hedef! İspanyolca öğrenmeye başlamak için işte kapsamlı bir rehber:

**1. Alfabe ve telaffuz:** İspanyolca okunduğu gibi yazılır. Ñ (ny), J (h), LL (y), RR (titrek r).

**2. Temel selamlaşmalar:** Hola (merhaba), Buenos días (günaydın), Buenas tardes (tünaydın), Buenas noches (iyi geceler), Adiós (hoşça kal), Gracias (teşekkürler), Por favor (lütfen).

**3. Sayılar:** uno, dos, tres, cuatro, cinco, seis, siete, ocho, nueve, diez.

**4. Temel fiiller:** ser, estar, tener, ir, hacer.

**5. Ser ve estar farkı:** ikisi de "olmak" demektir; ser kalıcı, estar geçici durumlar için.

**6. Artikeller:** el, la, los, las, un, una.

**7. Öneriler:** Duolingo, Babbel gibi uygulamalar kullanın; İspanyolca dizi izleyin; her gün 15-30 dakika çalışın; bir dil partneri bulun.

Hangi konuyla başlamak istersiniz? Size yardımcı olmaktan mutluluk duyarım!
