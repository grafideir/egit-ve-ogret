# Eğit ve Öğret

Claude'un bir konuyu bilgi yığını yerine gerçekten öğretmesi için bir skill: seviyeye göre, örnekle ve mini soruyla. / A Claude skill that actually teaches a topic instead of dumping information: pitched to your level, built on examples, with a short check question.

[Türkçe](#türkçe) · [English](#english)

---

## Türkçe

Eğit ve Öğret, kullanıcı bir konuyu öğrenmek istediğinde devreye girer: matematik, fizik, kimya, biyoloji, tarih, dil bilgisi, yabancı dil, programlama, ekonomi, finans ya da bir beceri. "Bana öğret", "anlat", "anlamadım", "sıfırdan başlıyorum", "sınava çalışıyorum", "çocuğuma nasıl anlatayım", "çözdüm, doğru mu" gibi isteklerde de çalışır.

Önce mesajdan seviyeyi çıkarır (çocuk, ortaokul-lise, yetişkin başlangıç, ileri) ve kullanıcının henüz görmediği ön koşula dayanmaz: limiti görmemiş bir liseliye türevi hızdan anlatır. Her cevapta tek bir yeni fikir verir; konu büyükse yol haritası çizip yalnızca ilk adımı öğretir. Tanımla değil, somut ya da sayılarla çalışılmış bir örnekle başlar, kuralı örnekten çıkarır. Konunun en yaygın yanılgısını ve kullandığı benzetmenin nerede kırıldığını açıkça söyler. "Anladın mı?" diye sormaz; yeni fikri kullandıran kısa bir mini soru bırakır ve cevabını aynı mesajda vermez. Kullanıcı kendi çözümünü getirdiğinde önce hükmü söyler, doğru kısmı adıyla belirtir, hatayı tek bir adıma indirir, öğrenen birine önce ipucu verir ve benzer bir soruyla hatanın gidip gitmediğine bakar.

Dört seviye için kelime, örnek, uzunluk ve soru türü rehberi; mini soru türleri ve ipucu merdiveni; öğretim hataları, sık kullanılan analojilerin kırıldığı yerler ve önce/sonra örnekler içerir.

[Sade Anlat](https://github.com/grafideir/sade-anlat), [Kod Açıkla](https://github.com/grafideir/kod-acikla), [Doğru Bilgi](https://github.com/grafideir/dogru-bilgi) ve [Doğal Yaz](https://github.com/grafideir/dogal-yaz) ile birlikte kullanmak için tasarlandı: Eğit ve Öğret öğretimin yapısına bakar; Sade Anlat verilen bir metni sadeleştirir, Kod Açıkla kodu anlatır, diğerleri bilgi dürüstlüğüne ve üsluba bakar.

### İçerik

```
egit-ve-ogret/
├── SKILL.md                 iş akışı, cevabın biçimi, geri bildirim, öğretim kuralları, son kontrol
└── references/
    ├── seviyeler.md         4 seviye için rehber ve aynı konunun (yüzde) 4 seviyede anlatımı
    ├── sorular.md           mini soru türleri, kötü sorular, geri bildirim ve ipucu merdiveni
    └── hatalar.md           12 öğretim hatası, analojilerin kırıldığı yerler, önce/sonra örnekler
tests/                       skill'li ve skill'siz karşılaştırma (bkz. tests/SONUC.md)
```

### claude.ai'ye kurulum
1. [Son sürüm sayfasından](https://github.com/grafideir/egit-ve-ogret/releases/latest) `egit-ve-ogret.zip` dosyasını indir. Açmana gerek yok.
2. claude.ai'de **Ayarlar → Yetenekler (Capabilities) → Skills** bölümünü aç.
3. **Skill yükle** ile zip dosyasını seç.

Sürüm sayfasında zip yoksa: repoyu indir, içindeki `egit-ve-ogret` klasörünü zip'le ve onu yükle.

### Claude Code'a kurulum
Tüm projelerde kullanmak için:
```bash
git clone https://github.com/grafideir/egit-ve-ogret.git
mkdir -p ~/.claude/skills
cp -r egit-ve-ogret/egit-ve-ogret ~/.claude/skills/
```
Sadece bir projede kullanmak için `egit-ve-ogret` klasörünü o projedeki `.claude/skills/` içine kopyala.

### Test
Yedi öğretim isteği (limit görmemiş liseliye türev, 10 yaşındaki çocuğa elektrik, yetişkine faiz, sıfırdan Python döngüsü, hatalı bir bileşik faiz çözümü, lise düzeyinde kuantum dolanıklık, İspanyolca) skill'li ve skill'siz cevaplandı. Skill'siz cevapların hiçbiri tanımdan önce örnek vermedi, hiçbiri kullanıcıya yeni fikri uygulatan bir soru sormadı ve hiçbiri konunun yaygın yanılgısını söylemedi; skill'li cevapların hepsi bunları yaptı. Skill'siz model "limit görmedik" diyen öğrenciye türevi limitle tanımladı, üç cevapta birden fazla yeni konuyu tek mesaja döktü ve dolanıklığı "bilgi anında aktarılıyormuş gibi" diye anlatıp ışıktan hızlı iletişimin mümkün olmadığını söylemedi. Skill'siz model bilgide eksik değildi; eksik olan öğretimin kendisiydi. Skill'li cevaplar %37 daha uzun. İki cevap seti aynı model tarafından yazıldığı için test kör değil. Ayrıntı: [tests/SONUC.md](tests/SONUC.md).

### Lisans
MIT, bkz. [LICENSE](LICENSE).

---

## English

Eğit ve Öğret ("train and teach") loads whenever you want to learn something: math, physics, chemistry, biology, history, grammar, a foreign language, programming, economics, finance or a skill. It also triggers on "teach me", "explain", "I don't get it", "I'm starting from zero", "I'm studying for an exam", "how do I explain this to my kid", "I solved it, is it right?".

It first reads your level from the message (child, middle/high school, adult beginner, advanced) and doesn't lean on prerequisites you haven't seen yet: a high schooler who hasn't met limits gets derivatives through speed. Each answer carries one new idea; for a big topic it sketches a roadmap and teaches only the first step. It opens with a concrete or worked numeric example rather than a definition, and draws the rule out of the example. It names the topic's most common misconception and where its analogy breaks down. Instead of "does that make sense?" it leaves a short check question that makes you use the new idea, without the answer in the same message. When you bring your own solution, it gives the verdict first, names what you got right, pins the mistake to a single step, offers a hint before the answer if you're learning, and follows up with a similar question.

It includes guidance on vocabulary, examples, length and question types for four levels; check-question types and a hint ladder; teaching mistakes, where common analogies break, and before/after examples. The skill's instructions are in Turkish.

It's designed to work alongside [Sade Anlat](https://github.com/grafideir/sade-anlat), [Kod Açıkla](https://github.com/grafideir/kod-acikla), [Doğru Bilgi](https://github.com/grafideir/dogru-bilgi) and [Doğal Yaz](https://github.com/grafideir/dogal-yaz): Eğit ve Öğret handles the structure of teaching; Sade Anlat simplifies a given text, Kod Açıkla explains code, and the others handle honesty about knowledge and style.

### Install on claude.ai
1. Download `egit-ve-ogret.zip` from the [latest release](https://github.com/grafideir/egit-ve-ogret/releases/latest). No need to unzip it.
2. On claude.ai, open **Settings → Capabilities → Skills**.
3. Choose **Upload skill** and pick the zip.

If the release has no zip, download the repo, zip the inner `egit-ve-ogret` folder and upload that.

### Install in Claude Code
```bash
git clone https://github.com/grafideir/egit-ve-ogret.git
mkdir -p ~/.claude/skills
cp -r egit-ve-ogret/egit-ve-ogret ~/.claude/skills/
```

### Test
Seven teaching requests (derivatives for a high schooler who hasn't seen limits, electricity for a 10-year-old, interest for an adult, Python loops from zero, a wrong compound-interest solution, quantum entanglement at high-school level, Spanish) were answered with and without the skill. None of the answers without the skill gave an example before the definition, asked a question that made the learner apply the idea, or named the topic's common misconception; all answers with the skill did. Without the skill the model defined derivatives via limits for a student who said they hadn't seen limits, crammed several new topics into one message three times, and described entanglement as "seeming to transmit information instantly" without saying faster-than-light communication is impossible. The model without the skill wasn't short on facts; what was missing was the teaching. Answers with the skill were 37% longer. Both sets were written by the same model, so the test isn't blind. Details: [tests/SONUC.md](tests/SONUC.md).

### License
MIT, see [LICENSE](LICENSE).
