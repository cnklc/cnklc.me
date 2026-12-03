---
layout: post
lang: tr
translation_url: /en/blog/agent-harness-nedir/
title: "Agent Harness Nedir? Aynı Model, Farklı Ajan"
date: 2026-12-03
summary: "Modeli değiştirmeden bir ajanın başarısını 14 puan artırmak mümkün. Fark, modelin etrafındaki katmanda: harness. Ne olduğunu, neden 2026'nın en çok konuşulan konusu olduğunu ve fatura takibi örneğiyle küçük bir harness'ın nasıl yazıldığını anlatıyorum."
tags: [ai-ajanlari, agent-harness, harness-engineering, claude-code]
---

> Bu yazıdaki rakamlar ilgili şirketlerin kendi yayınlarından alındı; kaynaklar
> yazının sonunda. Model sürümleri ve benchmark skorları bu yazı yazıldığında
> (Aralık 2026) geçerli olan bilgiler; zamanla eskiyebilir.

Şubat 2026'da LangChain ekibi ilginç bir şey paylaştı: kodlama ajanlarını
Terminal Bench 2.0'da %52,8'den %66,5'e çıkarmışlar. Model aynı kalmış
(`gpt-5.2-codex`). Değiştirdikleri tek şey, modelin etrafındaki yazılım katmanı.

O katmanın bir adı var: **harness** (koşum takımı). Bu yıl "prompt engineering"
ve "context engineering"in yanına bir de "harness engineering" eklendi. Bu yazıda
harness'ın ne olduğunu, neden bu kadar önemli hâle geldiğini ve fatura takibi
projemiz üzerinden yaklaşık 100 satırlık bir harness'ın nasıl göründüğünü anlatacağım.

## Model tek başına ajan değildir

Bir dil modeli, kendisine verilen metne bakıp bir sonraki metni üretir. Dosya
okuyamaz, komut çalıştıramaz, veritabanına bağlanamaz, bir önceki adımda ne
yaptığını hatırlamaz. "Şu dosyayı oku" diye bir çıktı üretebilir ama o dosyayı
gerçekten okuyan başka bir yazılımdır.

İşte o "başka yazılım"ın tamamına harness diyoruz. Sektörde artık yerleşmiş
formül şu:

```text
Agent = Model + Harness
```

Kullandığın her ajan aslında bir harness. Claude Code, Codex ve Cursor, modellerin
etrafına kurulmuş harness'lar. Aynı modeli iki farklı harness'a koyduğunda iki
farklı ajan elde edersin. [Coding agent nedir?]({{ '/blog/coding-agent-nedir/' | relative_url }})
yazısında anlattığım ajan davranışının neredeyse tamamı da bu katmandan geliyor.

Kelimenin kendisi de yerinde seçilmiş. At güçlüdür ama koşum takımı olmadan
arabayı çekemez. Koşum takımı atın gücünü yönlendirir, sınırlar ve işe dönüştürür.

## Bir harness neleri yapar?

Tek bir "harness bileşeni" yok. Birlikte çalışan bir dizi sorumluluk var:

| Sorumluluk | Ne yapar? | Claude Code'daki karşılığı |
|---|---|---|
| **Agent loop (ajan döngüsü)** | Modeli çağırır, araç isteğini çalıştırır, sonucu geri verir, bitene kadar tekrarlar | [Agentic loop]({{ '/blog/agentic-loop-nedir/' | relative_url }}) |
| **Araçlar** | Modelin dış dünyaya dokunabildiği fonksiyonlar | Read, Edit, Bash, MCP sunucuları |
| **Context yönetimi** | Modelin her adımda ne göreceğine karar verir, dolunca sıkıştırır | CLAUDE.md, `/compact` |
| **İzinler ve güvenlik** | Hangi aksiyon onaysız yapılabilir, hangisi insana sorulur | İzin modları, onay istemleri |
| **Durum ve hafıza** | Oturumlar arasında neyin taşınacağını yönetir | Oturum geçmişi, `--resume` |
| **Doğrulama** | Ajanın "bitti" demesinin gerçekten doğru olup olmadığını kontrol eder | Hook'lar, testler |
| **Gözlemlenebilirlik** | Her adımı loglar; hata ayıklamayı ve iyileştirmeyi mümkün kılar | Transkriptler |

Burada temel bir iş bölümü var: **düşünmek modelin işi, geri kalan her şey
harness'ın işi.** Model "şu faturayı ödendi işaretle" der; o işlemi yapıp
yapmamaya, nasıl yapacağına ve sonucu nasıl raporlayacağına harness karar verir.

## Neden şimdi bu kadar konuşuluyor?

"Model artı iskele" fikri yeni değil. Değişen şey, ekiplerin bu iskeleyi işin
asıl ürünü olarak görmeye başlaması. Üç olay bu kaymayı iyi özetliyor:

**OpenAI'ın bir milyon satırı (Şubat 2026).** OpenAI'dan Ryan Lopopolo,
*Harness engineering* başlıklı yazısında küçük bir ekibin beş ayda, elle tek
satır kod yazmadan bir iç ürün çıkardığını anlattı. Ekibin ilk keşfi şu oldu:
ilerleme yavaştı ama bunun nedeni modelin yetersizliği değil, ortamın eksik
tanımlanmış olmasıydı. Bundan sonra mühendislerin işi kod yazmak yerine ajanın
çalışacağı ortamı kurmaya dönüştü: repo içinde düzenli dokümantasyon,
`AGENTS.md`, mimari kurallar, uygulamanın loglarını ve arayüzünü ajanın
görebileceği hâle getirmek.

**LangChain'in +13,7 puanı (Şubat 2026).** Girişteki örnek. Yaptıkları
değişiklikler oldukça sıradan görünüyor:

- Sistem prompt'una "planla, yap, doğrula, düzelt" döngüsü eklemek. En sık hata,
  ajanın kendi kodunu okuyup "iyi görünüyor" diyerek durmasıymış.
- Ajan çıkmadan hemen önce araya girip görev tanımına göre son bir kontrol yaptıran
  bir ara katman (middleware).
- Aynı dosyayı defalarca düzenleyen ajanı fark edip "yaklaşımını gözden geçir"
  diye dürten bir döngü dedektörü.
- Başlangıçta çalışma dizinini ve kurulu araçları haritalayıp ajana vermek.

Bunların hiçbiri modeli daha akıllı yapmıyor. Modelin zaten sahip olduğu
yeteneği doğru yere yönlendiriyor.

**Vercel'in araçlarının %80'ini silmesi.** Ters yönden gelen bir ders. Vercel,
şirket içi text-to-SQL ajanı d0 için aylarca özel araçlar yazmış: şema sorgulama,
sorgu doğrulama, hata kurtarma... Sonunda bunların büyük kısmını silip ajana
sadece bash ile dosya sistemine erişim vermişler. Sonuç daha iyi olmuş. İyi bir
harness her zaman daha fazla parça demek değil.

## Yaklaşık 100 satırlık bir harness: fatura takibi

Teoriyi bırakıp elle bir harness yazalım. Senaryo, serinin geri kalanında
kullandığımız fatura takibi projesi. Ajandan istediğimiz şu:

```text
Bugün 2026-12-03. Vadesi geçmiş faturaları listele, Acme'nin vadesi geçmiş
faturasını ödendi olarak işaretle ve kısa bir özet ver.
```

Ajana iki araç veriyoruz: `list_overdue` (okuma) ve `mark_paid` (durum
değiştirme). Kodun tamamı Python'da ve Anthropic SDK'sını kullanıyor; burada
önemli parçaları gösteriyorum.

**1. Araçlar düz fonksiyonlar, model onları şema üzerinden tanır:**

```python
def list_overdue(today: str) -> list:
    return [i for i in INVOICES if not i["paid"] and i["due"] < today]

def mark_paid(invoice_id: str) -> dict:
    for inv in INVOICES:
        if inv["id"] == invoice_id:
            inv["paid"] = True
            return inv
    raise ValueError(f"Invoice not found: {invoice_id}")

HANDLERS = {"list_overdue": list_overdue, "mark_paid": mark_paid}
NEEDS_APPROVAL = {"mark_paid"}  # state-changing tools go through a human
```

Model bu fonksiyonları hiçbir zaman doğrudan çağırmıyor. Sadece "şu aracı şu
argümanlarla çağırmak istiyorum" diyor. Çağrıyı yapan harness.

**2. Çalıştırma katmanı: izin kontrolü ve hata yakalama**

```python
def execute(block, approve) -> dict:
    result = {"type": "tool_result", "tool_use_id": block.id}
    if block.name in NEEDS_APPROVAL and not approve(block.name, block.input):
        return {**result, "content": "User denied this action.", "is_error": True}
    try:
        output = HANDLERS[block.name](**block.input)
        return {**result, "content": json.dumps(output, ensure_ascii=False)}
    except Exception as exc:  # errors go back to the model, not up the stack
        return {**result, "content": f"Error: {exc}", "is_error": True}
```

Burada iki önemli karar var. Durum değiştiren araçlar önce bir insana soruluyor.
Hatalar da programı çökertmek yerine modele geri gönderiliyor, böylece model
olmayan bir fatura numarası verdiğinde bunu görüp düzeltebiliyor.

**3. Ajan döngüsünün kendisi:**

```python
def run_agent(client, task: str, approve, max_turns: int = MAX_TURNS) -> str:
    messages = [{"role": "user", "content": task}]
    for turn in range(1, max_turns + 1):
        resp = client.messages.create(
            model=MODEL, max_tokens=1024, system=SYSTEM,
            tools=TOOLS, messages=messages,
        )
        messages.append({"role": "assistant", "content": resp.content})

        if resp.stop_reason != "tool_use":
            return "".join(b.text for b in resp.content if b.type == "text")

        results = []
        for block in resp.content:
            if block.type == "tool_use":
                res = execute(block, approve)
                print(f"[turn {turn}] {block.name}({block.input}) -> {res['content'][:80]}")
                results.append(res)
        messages.append({"role": "user", "content": results})

    raise RuntimeError(f"Stopped after {max_turns} turns without a final answer.")
```

Bütün "ajanlık" bu döngüde: model araç istedikçe çalıştır, sonucu geri ver,
model durana kadar devam et. `max_turns` ise sonsuz döngüye karşı emniyet
kemeri. `print` satırı da en ilkel hâliyle gözlemlenebilirlik.

### Gerçekten çalışıyor mu?

Harness'ı test etmek için her seferinde gerçek bir modele istek atmak hem
yavaş hem de sonucu belirsiz. Bu yüzden testlerde, Anthropic SDK'sının döndürdüğü
nesnelerle aynı yapıda cevaplar üreten sahte bir istemci kullandım. Modelin
cevapları önceden yazılı, harness kodu ise birebir aynı. Dört davranışı test
ediyoruz:

1. Araç sonuçları modele doğru `tool_use_id` ile geri dönüyor mu?
2. Kullanıcı onay vermezse fatura gerçekten ödenmemiş olarak kalıyor mu?
3. Olmayan bir fatura (`F-999`) hatası modele iletiliyor mu?
4. Kendini tekrar eden bir model `max_turns` sınırında durduruluyor mu?

```bash
$ python3 -m pytest -v
test_harness.py::test_tool_results_are_fed_back PASSED                   [ 25%]
test_harness.py::test_denied_action_does_not_change_state PASSED         [ 50%]
test_harness.py::test_tool_error_goes_back_to_model PASSED               [ 75%]
test_harness.py::test_turn_limit_stops_runaway_loop PASSED               [100%]

============================== 4 passed in 0.04s ===============================
```

Başarılı bir koşuda harness'ın logu şöyle görünüyor:

```text
[turn 1] list_overdue({'today': '2026-12-03'}) -> [{"id": "F-101", "customer": "Acme", "amount": 1200, "due": "2026-11-20", "paid"
[turn 2] mark_paid({'invoice_id': 'F-101'}) -> {"id": "F-101", "customer": "Acme", "amount": 1200, "due": "2026-11-20", "paid":
```

Bir not: testlerin ilk sürümü yanlıştı. Harness her adımda aynı `messages`
listesine ekleme yaptığı için sahte istemcinin kaydettiği "ikinci çağrı" aslında
listenin son hâlini gösteriyordu. Bu, harness'ı loglarken de karşına çıkacak
bir tuzak: kayıt alırken referansı değil, o anın kopyasını sakla.

Bu yaklaşık 100 satır, Claude Code'un yaptığı işin çok küçük bir kesiti. Ama iskelet aynı:
döngü, araçlar, izin kapısı, hata geri bildirimi, sınır ve log.

## Büyük harness'lardan öğrenilenler

Anthropic mühendislik ekibi son bir yılda harness tasarımı üzerine birkaç yazı
yayımladı. Bunlardan pratikte işe yarayan dersleri özetliyorum.

**Uzun işler için oturumlar arası köprü kur.** Ajanlar her yeni context
penceresinde sıfırdan başlıyor. Anthropic'in çözümü iki ajanlı bir yapı:
ilk oturumda bir "başlatıcı" ajan, kullanıcının isteğini her biri test adımları
olan bir özellik listesine (JSON) dönüştürüyor, bir `claude-progress.txt` ilerleme
dosyası ve uygulamayı ayağa kaldıran bir `init.sh` yazıyor. Sonraki her oturumda
kodlama ajanı önce bu dosyaları ve git geçmişini okuyor, temel bir uçtan uca test
koşuyor, tek bir özellik üzerinde çalışıyor ve commit atıp notları güncelliyor.
Listenin Markdown değil JSON olmasının nedeni ilginç: model JSON dosyasını
gelişigüzel değiştirmeye daha az eğilimli.

**Ajan kendi işini notlamasın.** Ajanlar kendi çıktılarını değerlendirirken
fazla iyimser oluyor. Anthropic'in sonraki deneyinde planlayıcı, üretici ve
değerlendirici olmak üzere üç ajan var. Ayrı bir değerlendiriciyi şüpheci olacak
şekilde ayarlamanın, üreticiyi kendine karşı eleştirel yapmaktan çok daha kolay
olduğunu bulmuşlar. [AI'a test yazdırmak]({{ '/blog/ai-a-test-yazdirmak/' | relative_url }})
yazısındaki "doğrulama ajandan bağımsız olmalı" fikrinin harness seviyesindeki
karşılığı bu.

**Harness'ın varsayımları eskir.** Bence en önemli ders bu. Claude Sonnet 4.5,
context limitine yaklaştığını hissedince işi erken bitirmeye çalışıyormuş;
Anthropic buna "context anxiety" diyor. Çözüm olarak harness'a context
sıfırlamaları eklemişler. Aynı harness Opus 4.5 ile çalıştırıldığında bu davranış
kaybolmuş ve sıfırlamalar gereksiz yüke dönüşmüş. Yani her harness, "modelin
yapamadığı şeyler" hakkında bir varsayımlar listesi. Model geliştikçe bu listeyi
yeniden test etmen gerekiyor.

**Beyni ellerden ayır.** Anthropic'in Managed Agents mimarisi harness'ı üç
parçaya bölüyor: olayların tutulduğu kalıcı bir oturum kaydı, modeli çağıran
durumsuz (stateless) harness döngüsü ve kodun çalıştığı geçici sandbox. Harness
çökerse oturum kaydından kaldığı yerden devam ediyor. Kimlik bilgileri de
sandbox'a hiç girmiyor, böylece ajanın ürettiği kod bunlara erişemiyor.

**Cache'i düşünerek sırala.** [Prompt caching]({{ '/blog/prompt-caching/' | relative_url }})
yazısında anlattığım gibi, sabit içerik (sistem prompt'u, araç tanımları) başta,
değişen içerik sonda olmalı. Oturum ortasında araç eklemek ya da çıkarmak
cache'i geçersiz kılıyor; bu yüzden araç listesini sık değiştiren bir harness
pahalıya mal olur.

## Kendi harness'ını kurarken kontrol listesi

Kendi ajanını yazıyorsan ya da Claude Code gibi hazır bir harness'ı
özelleştiriyorsan şu sorular işine yarayacaktır:

- **Geri alınamaz aksiyonlar bir insana soruluyor mu?** Okuma araçlarını serbest
  bırak, yazma ve dış dünyaya etki eden araçları onaya bağla.
  Claude Code'da bunu [hook'lar]({{ '/blog/hooks-olaylar-matcherlar/' | relative_url }})
  ve izin ayarlarıyla yapıyorsun.
- **Hatalar modele geri dönüyor mu?** Hatayı yutmak da programı çökertmek de
  yanlış. Model hatayı görüp düzeltebilmeli.
- **Bir durma koşulu var mı?** Tur sınırı, zaman sınırı ya da aynı dosyanın
  defalarca düzenlenmesini yakalayan bir dedektör.
- **"Bitti" kimin kararı?** Ajanın kendi beyanı yerine testler, bir kontrol
  listesi ya da ayrı bir değerlendirici.
- **Bir sonraki oturum nereden devam edecek?** İlerleme dosyası, görev listesi,
  git geçmişi.
- **Her adım loglanıyor mu?** Ajan hatalarının çoğu loglara bakmadan anlaşılmıyor.
  LangChain'in iyileştirmelerinin kaynağı da bu loglardı.
- **Neyi silebilirsin?** Yeni bir model çıktığında, eklediğin her ara katmanın
  hâlâ gerekli olup olmadığını test et.

## Son söz

Harness kavramını öğrendikten sonra ajanlara bakışım değişti. Bir ajan
beklediğim gibi davranmadığında ilk sorduğum soru artık "model mi yetersiz?" değil,
"modelin önüne ne koydum, elinden ne aldım?" oluyor. Çoğu zaman sorun ikincisinde
çıkıyor. Kod yazımını giderek daha fazla ajana bıraktıkça, geliştirici olarak
asıl işimiz de bu katmanı tasarlamak olacak gibi görünüyor.

*Kaynaklar:*

- [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/), OpenAI, 11 Şubat 2026
- [Improving Deep Agents with harness engineering](https://langchain.com/blog/improving-deep-agents-with-harness-engineering), LangChain, 17 Şubat 2026
- [We removed 80% of our agent's tools](https://vercel.com/blog/we-removed-80-percent-of-our-agents-tools), Vercel
- [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), Anthropic, 26 Kasım 2025
- [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps), Anthropic
- [Harnessing Claude's intelligence](https://claude.com/resources/articles/harnessing-claudes-intelligence), Anthropic, 2 Nisan 2026
- [Scaling Managed Agents: Decoupling the brain from the hands](https://www.anthropic.com/engineering/managed-agents), Anthropic, 8 Nisan 2026
