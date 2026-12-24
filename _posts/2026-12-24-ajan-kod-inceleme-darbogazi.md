---
layout: post
lang: tr
translation_url: /en/blog/ajan-kod-inceleme-darbogazi/
title: "Ajanlar Daha Çok Kod Yazıyor, Biten İş Neden Aynı Oranda Artmıyor?"
date: 2026-12-24
summary: "Harvard'dan iki araştırmacı 655 şirketin verisine baktı: kodlama ajanlarından sonra açılan pull request sayısı %35,7, bunların birleştirilme süresi %56,1 artmış. Darboğazın neden kod incelemesine kaydığını, kendi ekibinde nasıl ölçeceğini ve nereden başlayabileceğini anlatıyorum."
tags: [ai-ajanlari, code-review, yazilim-ekipleri, verimlilik]
---

> Bu yazı bir çeviri değil. Rakamlar, Harvard Üniversitesi'nden Fiona Chen ve
> James Stratton'ın çalışmasının 16 Aralık 2026 tarihli sürümünden. Yazarlar metni
> hâlâ güncelliyor; haberlerde gördüğün bazı rakamlar eski bir sürüme ait olabilir.
> Yorumlar ve öneriler bana ait.

Harvard'dan iki araştırmacı 655 şirketin yazılım ekiplerine baktı. Kodlama ajanları
devreye girdikten on iki ay sonra kişi başına açılan pull request (PR, incelemeye
gönderilen kod değişikliği) sayısı %35,7 artmış. Kapanan iş sayısındaki artış ise
%13,7'de kalmış ve bu rakam sıfırdan ayırt edilemeyecek kadar belirsiz.

Aradaki kod nerede bekliyor? Çalışmanın cevabı kısa: incelemede. Bu yazıda darboğazın
neden oraya kaydığını, kendi ekibinde bunu yirmi satırlık bir betikle nasıl ölçeceğini
ve kuyruğu kısaltmaya nereden başlayabileceğini anlatacağım.

## Rakamlar ne söylüyor?

Veri, şirketlerin yazılım ekiplerini izlemek için kullandığı Jellyfish platformundan
geliyor: Ocak 2021 ile Ağustos 2026 arasında 720 bin çalışanın GitHub, Jira ve takvim
kayıtları. Araştırmacılar ajanları erken ve geç benimseyen şirketleri karşılaştırmış.

| Ajanlardan 12 ay sonra | Değişim | Ne kadar kesin? |
|---|---|---|
| Commit (kişi başına) | +%36,0 | Anlamlı |
| Açılan PR (kişi başına) | +%35,7 | Anlamlı |
| Kapanan iş (Jira issue) | +%13,7 | Belirsiz |
| Biten büyük iş (Jira epic) | +%18,0 | Belirsiz |
| PR açılışından birleştirmeye geçen süre | +%56,1 | Anlamlı |

"Belirsiz" yazan satırlarda gerçek etki sıfır da olabilir. Yazarlar kapanan iş için
%30,7'nin üstündeki bir artışı eliyor. İyimser uçta bile iş, kod kadar hızlanmamış.

Bunun bir nedeni, kod yazmanın günün tamamı olmaması. Kayıtlardan çıkan hesaba göre
mühendisler zamanlarının yaklaşık %41'inde kod yazıyor. Planlama, inceleme, test ve
toplantı aynı hızla kısalmıyor.

Bir ayrıntı daha var. Ajanlardan önceki nesil, yani satır tamamlayan asistanlar da PR
sayısını artırmış, ama inceleme süresinde anlamlı bir uzama görülmemiş. Kuyruk ajanlarla
birlikte uzamış.

## Neden incelemede tıkanıyor?

Süre iki yerden uzuyor. Yorum alan PR'larda bir insanın ilk yorumu ortalama 2,8 günde
geliyormuş, buna 1,7 gün eklenmiş. İlk yorumdan birleştirmeye kadar geçen 4 günlük süre
de 2,3 gün uzamış. PR başına yorum sayısı %38,6 artmış.

İlk akla gelen açıklama PR'ların büyümesi. Veri bunu desteklemiyor, boyutta anlamlı bir
değişiklik yok. Sayıları artmış ve her biri daha çok konuşma gerektirmiş.

Peki incelemeye neden daha fazla kişi verilmiyor? Çünkü inceleyen kişinin kodu tanıması
gerekiyor. Çalışmada incelemelerin %82,8'i, inceleyenin daha önce kod yazdığı bir repoda
yapılmış. Ajan hiç görmediği bir repoda ilk günden kod üretebiliyor. O kodu onaylayacak
kişi ise repoyu bilen iki üç geliştiriciden biri. Görüşülen geliştiricilerden biri,
projesinde onay yetkisinin tek bir kıdemli mühendiste olduğunu ve koduna ancak haftada
bir bakılabildiğini anlatmış.

Repo sayısı arttıkça tablo ağırlaşıyor. Şirketler repo sayısına göre üçe bölündüğünde
birleştirme süresi en kalabalık grupta %69,7, en küçük grupta %25,4 uzamış.

Anthropic'te de benzer bir kayma yaşanmış, orada sıkışan yerlerden biri kaynak kontrolü
olmuş. Onu [Scion yazısında]({{ '/blog/anthropic-scion-kaynak-kontrolu/' | relative_url }}) anlatmıştım. Bir adımı hızlandırınca yük bir sonrakine biniyor.

## İncelemeyi de ajana versek?

Çoğu şirket denemeye başlamış. Temmuz 2026 itibarıyla şirketlerin %79,1'i kod
incelemesinde bir yapay zekâ aracı kullanmış. Ama PR'ların yalnızca %10,8'i yapay
zekâdan yorum almış. Araç kurulu, yük hâlâ insanlarda. Çalışma bu araçların kuyruğu ne
kadar kısalttığını ayrıca ölçmüyor.

Bence ajan incelemesi ilk eleme için iyi bir fikir: unutulmuş hata kontrolü, eksik test,
isimlendirme tutarsızlığı. İnsanın önüne gelen PR bu ayıklamadan geçmiş olur. Onayı
devretmek başka bir karar, çünkü o değişikliğin sonucunu üstlenecek kişi yine ekipten
biri.

Burada bir tuzak var: kodu yazan ajana aynı oturumda "şimdi bunu incele" demek. Aynı
varsayımlarla yazılan kod, aynı varsayımlarla onaylanır. [AI'a test yazdırmak]({{ '/blog/ai-a-test-yazdirmak/' | relative_url }}) yazısındaki kural burada da geçerli:
doğrulama, üretimden bağımsız olmalı.

## Önce kendi kuyruğunu ölç

Başka şirketlerin ortalaması senin ekibini anlatmaz. Aşağıdaki betik, bir reponun son
kapanan 50 PR'ına bakıp iki sürenin ortanca değerini gün olarak veriyor: ilk insan
incelemesine kadar bekleme ve incelemeden birleştirmeye kadar geçen süre.

```javascript
// Usage: GITHUB_TOKEN=... node review-times.mjs owner/repo
const repo = process.argv[2];
const headers = process.env.GITHUB_TOKEN
  ? { Authorization: `Bearer ${process.env.GITHUB_TOKEN}` } : {};
const get = async (path) => {
  const res = await fetch(`https://api.github.com/repos/${repo}/pulls${path}`, { headers });
  if (!res.ok) throw new Error(`GitHub API: ${res.status}`);
  return res.json();
};
const days = (from, to) => (new Date(to) - new Date(from)) / 86_400_000;
const median = (xs) => xs.sort((a, b) => a - b)[Math.floor(xs.length / 2)]?.toFixed(1);

const waiting = [], inReview = [];
for (const pr of (await get("?state=closed&per_page=50")).filter((p) => p.merged_at)) {
  const first = (await get(`/${pr.number}/reviews`))
    .find((r) => r.user?.type === "User" && r.user.login !== pr.user.login);
  if (!first) continue; // merged without a human review
  waiting.push(days(pr.created_at, first.submitted_at));
  inReview.push(days(first.submitted_at, pr.merged_at));
}
console.log({ prs: waiting.length, waiting: median(waiting), inReview: median(inReview) });
```

Yalnızca okuma yetkisi olan bir token yeterli. Token'sız da çalışır ama GitHub saatte 60
istekte keser, 50 PR bu sınırı neredeyse doldurur. Betik taslak olarak açılan PR'larda
taslakta geçen günleri de bekleme sayıyor, bunu aklında tut.

`waiting` yüksekse sorun kapasite ya da öncelik: kod hazır, bakan yok. `inReview`
yüksekse gelen iş tartışmalı: kapsam belirsiz ya da değişiklik kendini anlatmıyor. `prs`
50'nin çok altındaysa ona da bak. Aradaki PR'lar birleştirilmeden kapanmış ya da hiç
insan incelemesi almamış demektir.

## Kuyruğu kısaltmak için dört değişiklik

Aşağıdakiler çalışmanın bulgusu değil, benim önerilerim.

**Açık PR sayısına sınır koy.** Kişi başına iki açık PR iyi bir başlangıç. İkisi de
bekliyorsa üçüncü görevi ajana vermek yerine bir başkasının PR'ına bakılır. Ajan
beklerse bir şey bozulmaz, kuyrukta bekleyen kod ise eskir.

**Görevi incelenecek boyda ver.** Google'ın inceleme rehberi 100 satırı makul, 1000
satırı genellikle fazla buluyor. Fatura takibi projesinde "gecikme faizi ekle" tek görev
olarak verilirse ajan veritabanını, hesabı ve ekranı aynı PR'da değiştirir. Üç ayrı PR
istersen hesabı bilen kişi yalnızca hesaba bakar. Görevi nasıl böleceğini [tek görevli
prompt yazısında]({{ '/blog/spesifik-prompt-tek-gorev/' | relative_url }}) anlatmıştım.

**Kanıtı PR'la birlikte iste.** Faiz hesabını değiştiren PR'ın açıklamasında ne
değiştiği, hangi testlerin çalıştığı ve ajanın emin olamadığı yerler yazsın. Bunu
`CLAUDE.md` dosyasına bir kez yazman yeterli. İnceleyen, kodun ne yaptığını çözmekle
uğraşmak yerine doğru olup olmadığına bakar.

**İncelemeye takvimde yer aç.** Aynı rehber, inceleme isteğine en geç bir iş günü içinde
cevap verilmesini istiyor. Bunun için incelemenin planlanan bir iş olması gerekiyor. Her
repoyu bilen ikinci bir kişi yetiştirmek de bu zamana dahil, çünkü tek onaycı izne
çıktığında kuyruk tamamen durur.

## Bu çalışma neyi söylemiyor?

Örneklem orta ve büyük ölçekli, oturmuş şirketlerden oluşuyor; ortalama şirkette 249
aktif mühendis var. Beş kişilik bir ekipte sonuç farklı çıkabilir. Ölçülen dönem
ajanlardan sonraki ilk on iki ay, alışkanlıkların değişmesi daha uzun sürebilir.

"Ajan kodu daha hatalı" sonucu da buradan çıkmıyor. Yazarlar kişi başına açılan hata
kaydı sayısında anlamlı bir değişiklik bulmamış. İnceleme işini yapıyor olabilir, belki
de bu yüzden uzun sürüyor. Bu son cümle benim yorumum, çalışma bunu test etmiyor.

Yazarların şirketlere uyarısı ise açık: satır ve commit sayısı, yapay zekânın kazancını
olduğundan büyük gösteriyor. Ajanların getirisini raporlayacaksan işin istenmesinden
canlıya çıkmasına kadar geçen süreye bak.

## Son söz

Ben olsam ajan lisansı sayısını artırmadan önce tek bir soru sorardım: bu ekipte bir
değişikliğe "evet" diyebilecek kaç kişi var? Kod yazmak ucuzladıkça o evet değerleniyor.
Cevap "bir" ise yeni ajanlar yalnızca o kişinin kuyruğunu uzatır.

Ekibinde ajanlara geçişi planlıyorsan [hizmetler sayfasından](/hizmetler/) bana
ulaşabilirsin.

*Kaynaklar:*

- [Artificial Intelligence in the Firm: Bottlenecks in Software Production](https://fion.ac/jellyfish.pdf), Fiona Chen ve James Stratton, Harvard Üniversitesi, 16 Aralık 2026 sürümü (PDF)
- [Speed of Code Reviews](https://google.github.io/eng-practices/review/reviewer/speed.html), Google Engineering Practices
- [Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html), Google Engineering Practices
- [Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control), Anthropic, 13 Ekim 2026
- [Rate limits for the REST API](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api), GitHub Docs
