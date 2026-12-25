---
layout: post
lang: tr
translation_url: /en/blog/anthropic-rattle-programlama-dili/
title: "Kodu Okumadan Güvenmek: Anthropic Neden Yeni Bir Programlama Dili Yazdı?"
date: 2026-12-25
summary: "Anthropic, Scion'ı duyurduktan iki ay sonra Rattle adlı bir programlama dilini açık kaynak yaptı. Bence asıl vaadi, kodu yapay zekâ yazarken insanın okuması gereken metni küçültmek. Rattle'ın ne getirdiğini, kanıtın neyi kapsamadığını ve aynı fikri bugün kendi projende nasıl kullanabileceğini anlatıyorum."
tags: [anthropic, programlama-dilleri, ai-ajanlari, yazilim-dogrulama]
---

> Bu yazı bir çeviri değil. Rattle'la ilgili bilgiler, Anthropic'in 17 Aralık 2026'da
> yayımladığı [deponun](https://github.com/anthropics/rattle) kendi belgelerinden ve
> deponun 24 Aralık'taki hâlinden. Hız rakamları Anthropic'in ön ölçümleri, bu yazı
> için dil kurulup denenmedi. Scion'la kurduğum bağ ve öneriler bana ait.

Ekimde Anthropic'in Git'i bırakıp kendi sürüm kontrol sistemini yazdığını [Scion yazısında]({{ '/blog/anthropic-scion-kaynak-kontrolu/' | relative_url }}) anlatmıştım. Aralıkta sıra
programlama diline geldi. Adı Rattle, Rust'a benziyor ve Scion'dan farklı olarak kaynak
kodu herkese açık.

İlk tepki "bir dile daha mı ihtiyacımız vardı?" olabilir. Soruyu biraz değiştirince dil
anlam kazanıyor: kodun çoğunu modeller yazıyorsa, insan neye bakıp "tamam" diyecek? Bu
yazıda Rattle'ın bu soruya verdiği cevabı, cevabın nerede durduğunu ve aynı fikri kendi
projende nasıl kullanabileceğini anlatacağım.

## Scion nerede bırakmıştı?

Anthropic'te günlük merge sayısı dört ayda yaklaşık 2.500'den 30 binin üzerine çıkmış,
Git bu yükü taşıyamayınca ekip Scion'ı yazmıştı. Aynı yazıda incelemenin de değiştiğini
görmüştük: inceleyenler her satırı okumayı bırakıp değişikliğin niyetine bakıyor, kalan
yükü yoğun test ve simülasyon taşıyordu.

İnceleme yükü yalnızca Anthropic'in derdi değil. [655 şirketlik çalışmada]({{ '/blog/ajan-kod-inceleme-darbogazi/' | relative_url }}) ajanlardan sonra pull request'lerin
(PR, incelemeye gönderilen kod değişikliği) birleştirilme süresi %56,1 uzamıştı.

Satırları okumayı bıraktığında geriye zor bir soru kalıyor. Kodun o niyeti gerçekten
yerine getirdiğini nereden biliyorsun? Testler bir cevap veriyor, ama yalnızca denediğin
girdiler için.

Rattle daha sert bir cevap deniyor: kanıt. Gerekçesi deponun giriş sayfasında yazıyor.
Anthropic, kodun çoğunu dil modelleri yazdığında doğru ve güvenli yazılım için formal
doğrulamayı kritik bir teknoloji olarak görüyor. Formal doğrulama, programın bir kurala
her girdide uyduğunun matematiksel olarak kanıtlanması demek.

Belgeler Scion'dan söz etmiyor. İki aracı aynı hikâyenin parçası olarak okumak benim
yorumum.

## Rattle nedir?

Rust'a benzeyen bir sistem programlama dili. Farkı, fonksiyonların sözleşme taşıması:
`requires` fonksiyonun ne beklediğini, `ensures` neyi garanti ettiğini söylüyor. Dilin
rehberindeki en küçük örnek şu:

```text
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

`ensures` satırı "sonuç, x ile y'nin büyüğüne eşittir" diyor. Bunun için test yazsan
birkaç sayı çifti denerdin. Rattle'da aynı cümlenin 65.536 olası çiftin hepsi için doğru
olduğu kanıtlanıyor, kanıtı da bilgisayar denetliyor. Sayılar 64 bit olduğunda bütün
çiftleri hiçbir test deneyemez. Kanıt yine hepsini kapsar.

Güvence kaynak kodda bitmiyor, çalıştırılabilir dosyanın baytlarına kadar iniyor. Depoda
bunun için iki parça daha var: AnTT adlı bir kanıt asistanı (kanıtın her adımını
denetleyen program) ve x86 işlemciyle Linux süreçlerinin matematiksel modeli.

Kanıt yazmak pahalı. Deponun zlib örneğinde boş satırlar çıkarılınca yaklaşık 7 bin satır
koda 11 binden fazla satır kanıt düşüyor. Bu işi elle yapmak çoğu ekip için gerçekçi
değil. Anthropic'in beklentisi, modeller güçlendikçe kanıt yazımında daha çok yardım
etmeleri.

## 500 satırı oku, gerisini kanıta bırak

O örnek dilin fikrini iyi anlatıyor. zlib, veri sıkıştırmada çok yaygın bir kütüphane.
Anthropic önce yaklaşık 500 satırlık, yavaş ama kısa bir çözücü yazmış. Bu çözücü "doğru
sonuç" ifadesinin tanımı. Ardından üç ayrı sürüm gelmiş, birinde elle yazılmış assembly
bile var. Üçünün de aynı tanıma uyduğu kanıtlanmış.

Anthropic'in ön ölçümünde Rattle sürümü, dosyaları karşılaştırılan en hızlı doğrulanmamış
kütüphaneden (libdeflate) yaklaşık 1,5 kat hızlı açıyor. Kod tek bir işlemci modeline
göre ayarlanmış ve belgeler "en iyi zlib" iddiası taşımadığını özellikle belirtiyor.

Bence hızdan daha ilginç bir ayrıntı var. Sıkıştırmada işin çoğu, tekrar eden veriyi
bulan sezgisel aramalar. Bunlar için ayrı bir doğruluk tanımı gerekmemiş. Kötü bir arama
çıktıyı büyütebilir ama bozamaz, çünkü her parça sözleşmesi olan tek bir kapıdan geçiyor.
Böyle bir tasarımda ajanın serbestçe deneme yapabileceği alan baştan belli oluyor.

Scion'da insan satırdan niyete çekilmişti. Burada niyet, makinenin denetleyebildiği bir
metne dönüşüyor. İnsanın okuması gereken de o metin.

## Sözleşme eksikse kanıt da eksiktir

Rattle'ın tehdit modeli, yani neye güvendiğini anlatan belgesi bu konuda açık: kanıtları
okumana gerek yok, sözleşmeleri ve tanımları ise hâlâ okuman gerekiyor. Bir sözleşme
göründüğünden azını söyleyebilir ve bunun için uyarı almazsın.

Sorunu görmek için Rattle kurmak şart değil. Fatura takibi projesinde, gelen ödemeyi açık
faturalara dağıtan bir `allocate` fonksiyonu düşün. Sözleşmesini Node.js'te üç kural
olarak yazıp rastgele girdilerle sınayabiliriz:

```javascript
// contract.mjs: the part a human writes. Amounts are integers (kuruş).
const sum = (xs) => xs.reduce((a, b) => a + b, 0);
const contract = {
  "no money appears or vanishes": (payment, open, { paid, left }) =>
    left >= 0 && sum(paid) + left === payment,
  "no invoice is overpaid": (payment, open, { paid }) =>
    paid.length === open.length && paid.every((p, i) => p >= 0 && p <= open[i]),
  "money is left only when every invoice is closed": (payment, open, { paid, left }) =>
    left === 0 || paid.every((p, i) => p === open[i]),
};

const random = (max) => Math.floor(Math.random() * (max + 1));
export function check(allocate, runs = 100_000) {
  for (let n = 0; n < runs; n++) {
    const open = Array.from({ length: random(4) }, () => 1 + random(20));
    const payment = random(60);
    const result = allocate(payment, open);
    for (const [rule, holds] of Object.entries(contract))
      if (!holds(payment, open, result)) return { broken: rule, payment, open, result };
  }
  return "no counterexample found";
}
```

Şimdi tembel bir çözüm yazalım. Bu fonksiyon hiçbir faturayı ödemiyor, paranın tamamını
kenarda tutuyor:

```javascript
const lazy = (payment, open) => ({ paid: open.map(() => 0), left: payment });
```

Yalnızca ilk iki kural varken `lazy` 100 bin denemenin hepsinden geçiyor. Para
kaybolmuyor, hiçbir fatura fazla ödenmiyor, iş de yapılmıyor. Üçüncü kural eklenince
birkaç denemede yakalanıyor.

Üç kural da yetmeyebilir. Ödemeyi en yeni faturadan başlayarak dağıtan bir sürüm
hepsinden geçiyor, çünkü hiçbir kural sıradan söz etmiyor. En eski fatura önce kapanacaksa
bunu birinin yazması gerekiyor.

Bu betik bir kanıt değil, rastgele örnekler deniyor. Rattle o boşluğu kapatmayı
hedefliyor. Yazmayı unuttuğun kuralı ise o da bilemez.

## Rattle bugün neyi garanti etmiyor?

- **Bakımı yok.** Depo kendini araştırma önizlemesi olarak tanıtıyor. Bakım yapılmadığı,
  katkı alınmadığı ve güvenlik denetiminden geçmediği yazıyor.
- **Kanıtlanmamış parçalara güveniyor.** Kaynak kodu derleyicinin ara diline çeviren
  bölüm, belgelere göre bazı programları sessizce yanlış çeviriyor. Kanıtları denetleyen
  çekirdek de yeni, henüz kimse onu satır satır okumamış.
- **Süre ve bellek kapsam dışında.** Kanıtlanmış bir program yavaş olabilir ya da belleği
  tüketip durabilir.
- **Ortamı dar.** Yalnızca x86-64 Linux'ta çalışıyor. Derleyiciyi kaynaktan kurmak 12
  çekirdek ve 32 GB bellekle dört ila altı saat sürüyor.

Bu listeyi Anthropic kendisi yayımlamış. Yapay zekâ ajanlarına yaptırdığı denetimde
onlarca hata bulunduğunu, bir kısmının hâlâ açık olduğunu da eklemiş.

## Rattle'ı öğrenmeli misin?

Üretimde kullanmak için hayır. Programlama dillerini seviyorsan rehberi okumaya değer.
Fikri ise bugünkü projene, bildiğin dille taşıyabilirsin. Benim önerilerim şunlar:

**Sözleşmeyi sen yaz, kodu ajana bırak.** Görevi vermeden önce "bu fonksiyonda her zaman
ne doğru olmalı?" sorusuna üç dört cümleyle cevap ver. [AI'a test yazdırmak]({{ '/blog/ai-a-test-yazdirmak/' | relative_url }}) yazısındaki yaklaşımın bir adım ötesi bu:
tek tek örneklerin yanına genel kuralı da koyuyorsun.

**Sözleşmeyi ayrı dosyada tut.** Ajan kodu düzeltirken kuralı gevşetirse bu PR'da hemen
görünsün. İncelemeye de o dosyadan başla.

**Sözleşmeye saldırt.** Onaylamadan önce yeni bir ajan oturumuna şunu ver:

```text
contract.mjs içindeki bütün kuralları sağlayan ama gerçekte işe yaramayan
bir allocate fonksiyonu yaz. Kuralları değiştirme. Bulursan hangi kuralın
eksik olduğunu tek cümleyle söyle.
```

Bulduğu her tembel çözüm, yazmayı unuttuğun bir kuralı gösterir. Bunu her fonksiyon için
yapman gerekmiyor. Para, yetki ve stok gibi yanlışı pahalıya patlayan yerlerden başla.

## Son söz

Scion yazısında mühendisin asıl katkısının "hayır" demeye kaydığını yazmıştım. Rattle
bana işin öbür yarısını düşündürdü: neye "evet" dediğini açıkça yazabilmek. Dilin kendisi
tutmayabilir, depo zaten bakım sözü vermiyor. Ama kodu kim yazarsa yazsın, neyin doğru
sayılacağını işi bilen birinin söylemesi gerekecek. Ben zamanımı o cümleyi iyi kurmaya
ayırırdım.

Ekibinin ajanların yazdığı kodu nasıl denetleyeceğini netleştirmek istiyorsan
[hizmetler sayfasından]({{ '/hizmetler/' | relative_url }}) bana ulaşabilirsin.

*Kaynaklar: [Rattle deposu](https://github.com/anthropics/rattle),
[dil rehberi](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md),
[tehdit modeli](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) ve
[zlib örneği](https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/README.md),
Anthropic, 17 Aralık 2026 (`max` örneği rehberden, Apache 2.0 lisanslı).
[Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control),
Anthropic, 13 Ekim 2026. Satır sayıları, zlib örneğinin `src` ve `proofs` klasörlerindeki
boş olmayan satırlar sayılarak bulundu.*
