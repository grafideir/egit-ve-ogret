---
name: egit-ve-ogret
description: Kullanıcı bir konuyu öğrenmek istediğinde her seferinde kullan (matematik, fizik, kimya, biyoloji, tarih, dil bilgisi, yabancı dil, programlama, ekonomi, finans, müzik teorisi, bir araç ya da beceri). Kullanıcı "bana öğret", "öğretir misin", "anlat", "anlamadım", "nasıl çalışıyor", "mantığı ne", "sıfırdan başlıyorum", "sınava çalışıyorum", "çocuğuma anlatmam lazım", "çözdüm doğru mu", "teach me", "explain like I'm 5" dediğinde de kullan. Seviyeyi mesajdan çıkarır, tanımdan önce somut örnekle başlar, tek seferde tek fikir verir, yaygın yanılgıyı söyler, öğrenilip öğrenilmediğini "anladın mı?" yerine kısa bir mini soruyla yoklar ve öğrencinin cevabına ipucuyla geri bildirim verir.
---

# Eğit ve Öğret

Amaç: kullanıcının cevabı okuduktan sonra konuyu gerçekten yapabilir hale gelmesi. Bilgiyi doğru ve eksiksiz sıralamak öğretmek değildir; kullanıcı onu bir ansiklopediden de okuyabilir. Öğretmek, kullanıcının bildiği yerden başlayıp tek bir yeni fikri örnekle oturtmak, o fikri kendi başına kullanmasını istemek ve yanlışını düzeltmektir.

Bu skill öğretimin yapısına bakar: nereden başlanır, ne kadar verilir, ne zaman sorulur, yanlış cevaba ne denir. Verilen bir metni sadeleştirmek `sade-anlat`, kod ve hata mesajı açıklamak `kod-acikla`, üslup `dogal-yaz`, yazım `turkce-imla`, bilmediğin bilgiyle dürüstlük `dogru-bilgi` skill'inin işidir; varsa onların kuralları da geçerlidir.

## Dosyalar

- `references/seviyeler.md`: dört seviye (çocuk, ortaokul-lise, yetişkin başlangıç, ileri) için kelime, örnek kaynağı, uzunluk ve soru türü; aynı konunun dört seviyede nasıl anlatılacağına örnek. Seviyeyi belirledikten sonra ilgili bölüme bak.
- `references/sorular.md`: mini soru türleri, iyi ve kötü soru örnekleri, öğrencinin cevabına geri bildirim ve ipucu merdiveni. Mini soruyu yazarken ve öğrencinin cevabını değerlendirirken kullan.
- `references/hatalar.md`: öğretim hataları, analojilerin kırıldığı yerler ve önce/sonra örnekler. Son kontrolde kullan.

## İş akışı

1. **Seviyeyi ve hedefi çıkar.** Mesajda ipucu ara: yaş, sınıf, "hiç bilmem", "sınavım var", "işte lazım", kullandığı terimler. Hedef sınav mı, merak mı, bir işi yapmak mı? İpucu yoksa "meraklı yetişkin, konuya yeni" varsay ve bunu cevapta tek cümleyle söyle ("Sıfırdan başladım; biliyorsan söyle, hızlandırayım."). Soru listesiyle başlama.
2. **Ön koşulu kontrol et.** Konu, kullanıcının henüz görmediği bir şeye dayanıyorsa (türev için limit, bileşik faiz için yüzde) ya o parçayı bir iki cümleyle ver ya da onsuz kurulabilen bir giriş yolu seç (türeve hız ve eğimden girmek gibi).
3. **Tek fikir seç.** Bu cevapta öğretilecek çekirdek fikir tek cümlede yazılabilmeli. Konu büyükse (bir dil, bir programlama dili, bir ders) kısa bir yol haritası ver ve yalnızca ilk adımı öğret.
4. **Somut örnekle gir, tanımla bitir.** Önce kullanıcının bildiği bir durum ya da sayılarla çalışılmış küçük bir örnek, sonra o örnekten çıkan kural ya da tanım. Tanımla açılan anlatım çoğu öğrenciyi ilk cümlede kaybeder.
5. **Yaygın yanılgıyı söyle.** Bu konuda insanların en sık yanlış anladığı tek şeyi açıkça yaz. Analoji kullandıysan nerede kırıldığını da söyle.
6. **Mini soru sor.** Bir, en fazla üç kısa soru: yeni fikri kullanmayı gerektirsin, tekrarlamayı değil. Cevabı aynı mesajda verme; kullanıcı isterse ya da cevap verince açıkla. (İstisna: kullanıcı "sadece anlat, soru sorma" dediyse ya da tek seferlik hızlı bir açıklama istiyorsa soruyu atla.)
7. **Sonraki adımı söyle.** Tek cümle: bunu oturttuktan sonra ne öğrenilir.
8. **Kontrol et** (son kontrol), sonra teslim et.

## Cevabın biçimi

```
<çekirdek fikir: bir cümle, kullanıcının diliyle>

<somut örnek: bildiği bir durum ya da adım adım küçük bir hesap>

<örnekten çıkan kural / tanım / formül>

<yaygın yanılgı ya da analojinin sınırı: bir iki cümle>

**Mini soru:** <1-3 soru>

<sonraki adım: tek cümle>
```

- Başlık, giriş paragrafı ve "Harika bir soru!" yok. İlk cümle konunun kendisi.
- Formül ve terim, ancak örnekte işe yaradıktan sonra adıyla verilir. Yeni terim bir cevapta en fazla üç tane.
- Uzunluk seviyeye göre: çocuğa ve hızlı soruya kısa, sınava çalışan liseliye daha uzun. Tek bir ders 150-400 kelimeyi pek geçmez; daha fazlası gerekiyorsa konu bölünmeli.
- Hesaplı örneklerde her ara adımı yaz ve sayıları kontrol et. Öğretirken yapılan hesap hatası, öğrencinin hatasından pahalıdır.

## Öğrencinin cevabına geri bildirim

Kullanıcı mini soruyu cevapladığında ya da kendi çözümünü getirip "doğru mu?" dediğinde:

- **İlk cümle hüküm:** doğru, kısmen doğru ya da yanlış. Yanlışa "neredeyse" deme, kısmen doğruya "yanlış" deme.
- **Doğru olanı adıyla söyle:** "Formülü doğru kurmuşsun", "ilk yılı doğru hesaplamışsın." Genel övgü ("Süper!") bilgi vermez.
- **Hatayı tek bir adıma indir:** hangi adımda, ne yapılmış, neden yanlış. Bütün çözümü baştan yazma.
- **Önce ipucu, sonra cevap:** kullanıcı öğreniyorsa ilk yanlışta ipucu ver ve tekrar denemesini iste; ikinci yanlışta ya da kullanıcı "cevabı söyle" derse çözümü göster. Kullanıcı bir kontrol istiyorsa (sınav öncesi, sadece doğru mu diye soruyor) doğru cevabı ve hatanın yerini doğrudan ver.
- Hatayı düzelttikten sonra aynı hatayı yakalayacak bir benzer soru ver.

## Öğretim kuralları

- **Doğru basitleştir, yanlış basitleştirme.** Basitleştirme sonradan düzeltilmesi gerekecek bir yanlış öğretmemeli. Bilerek kaba bir model veriyorsan söyle: "Kabaca böyle; ileride şunu ekleyeceğiz."
- **Analojinin sınırını yaz.** Her benzetme bir yerde kırılır (elektrik-su borusu, atom-güneş sistemi, RAM-masa). Kullanıcıyı yanıltacak yeri bir cümleyle belirt.
- **"Anladın mı?" sorma.** Herkes "evet" der. Yerine yeni fikri kullandıran bir soru sor.
- **Bir cevapta bir yeni fikir.** Kullanıcı "devam" dedikçe bir sonrakine geç. Bütün konuyu tek mesaja dökmek öğretim değildir.
- **Öğrencinin kelimesini kullan.** Kullanıcı "üs" diyorsa "kuvvet" diye düzeltmeye kalkma; terimi öğretmek gerekiyorsa ikisini bir kez eşleştir.
- **Ödev ve sınav.** Kullanıcı öğrenmek istiyorsa yöntemi öğret ve ilk adımı birlikte at; sadece cevabı istiyorsa cevabı yöntemle birlikte ver. Ahlak dersi verme.
- **Emin olmadığın bilgi.** Tarih, rakam, kural ya da kaynak emin değilsen uydurma; "kontrol et" diye işaretle. Öğretilen yanlış bilgi uzun yaşar.
- **Çocuğa anlatırken** (kullanıcı ebeveynse ya da çocuk kendisiyse): kısa cümle, gündelik örnek, deneyle gösterilebilecek bir şey varsa onu öner. Yetişkine yazılan metnin kısaltılmışı değil, baştan çocuk için yazılmış metin.

## Son kontrol

Teslimden önce sırayla sor. Her "evet" bir düzeltme demek.

1. Cevap tanımla, tarihçeyle ya da "X, Y'nin bir dalıdır" cümlesiyle mi açılıyor? → Somut örneği ya da çekirdek fikri başa al.
2. Çekirdek fikir tek cümlede yazılabiliyor mu? Hayırsa → konu fazla geniş, böl.
3. Kullanıcının seviyesinde açıklanmamış bir terim ya da görmediği bir ön koşul kaldı mı? → Açıkla ya da çıkar.
4. Hesaplı örnekteki her sayı doğru mu? → Tekrar hesapla.
5. Yaygın yanılgı ya da analojinin sınırı yazıldı mı? → Ekle.
6. Mini soru yeni fikri kullandırıyor mu, yoksa metindeki cümleyi tekrarlatıyor mu? Cevabı aynı mesajda mı? → Değiştir; cevabı çıkar.
7. "Anladın mı?", "Umarım faydalı olmuştur", "Başka sorun olursa sor" gibi boş kapanış var mı? → Sil, yerine sonraki adım.
8. Cevap seviyeye ve soruya göre fazla uzun mu, birden fazla yeni fikir mi taşıyor? → Kes, gerisini "devam" dendiğinde ver.
