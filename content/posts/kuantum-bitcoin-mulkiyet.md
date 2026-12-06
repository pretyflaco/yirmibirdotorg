---
index: 27
title: "Kuantum Tartışması: Bitcoin’de İmza, Göç ve Mülkiyet"
meta: "NSA’nın kuantum sonrası şifreleme uyarısı ve Bitcoin geliştiricilerinin ortak açıklaması ne anlama geliyor? Tehdit, göç yolları ve mülkiyet tartışması."
author: "Yirmibir"
authorURL: "https://x.com/yirmibirbitcoin"
translator: ""
translatorURL: ""
slug: "kuantum-bitcoin-mulkiyet"
flag: "turkey"
img: 'kuantum-bitcoin-mulkiyet'
tags:
    - original
---
**4 Aralık 2026**

Bitcoin’de kuantum tartışması çoğu zaman tek bir soruya indirgeniyor: Satoshi’nin coinleri bir gün kuantum bilgisayarla çalınacak mı, yoksa ağ bu coinleri önceden donduracak mı? Oysa burada birbirinden ayrılması gereken üç ayrı mesele var.

Tehdidin ne zaman ve nasıl gerçekleşeceği bir **araştırma konusu**; kullanıcıların daha güvenli adreslere nasıl taşınacağı bir **mühendislik konusu**; taşınmayan coinlere ne olacağı ise **mülkiyet ve yönetişim konusu**. Üçüncü sorunun cevabı, yalnızca yeni bir imza algoritması seçmekle verilemiyor.

## Bu tartışma neden şimdi alevlendi?

Tartışmanın Aralık 2026 başında yeniden gündemin merkezine oturmasının somut bir tetikleyicisi var. [ABD Ulusal Güvenlik Ajansı (NSA), 2 Aralık 2026’da yayımladığı açıklamada](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ulusal güvenlik sistemleri ve kritik altyapılar için kuantum sonrası (post-kuantum) şifrelemeye geçişin **derhal hızlandırılması** çağrısı yaptı.

Bu duyuruyu önceki rutin uyarılardan ayıran ayrıntı, öncü yapay zekâ şirketlerinin mevcut bazı kriptografik sistemlerin güvenliğini etkileyen yeni keşifleri ABD hükümetine bildirdiğinin açıklanmasıydı. Duyuru, günümüzde kullanılan şifrelemenin bugün kırıldığını söylemiyor; ancak bu keşifler ile kuantum bilgisayar endişelerinin birleşmesi, kurumların 2030’lu yıllara yaydığı geçiş takvimini öne çekti.

Bu sürecin kamuya açık önemli parçalarından biri, Anthropic’in 30 Kasım’da yayımladığı dört kafes tabanlı kriptografi makalesiydi. Bunlar Bitcoin’in kullandığı secp256k1 imzalarını değil, post-kuantum standartlarında kullanılan bazı matematiksel problemleri konu alıyordu. Anthropic, sonuçların bugünkü sistemler için pratik bir güvenlik ihlali oluşturmadığını belirtti. Bağımsız Cryptography Incident Review Group (**CIRG**) da yeni yöntemin mevcut ML-KEM ve ML-DSA parametrelerine uygulandığında bilinen en iyi saldırılardan çok daha fazla hesaplama gerektirdiğini; mevcut NIST standartlarını kırmaktan uzak olduğunu açıkladı. Dolayısıyla Aralık uyarısı ne Bitcoin imzalarının ne de bugünkü post-kuantum standartlarının kırıldığı anlamına geliyor.

Bu gelişme Bitcoin topluluğunda iki tepkiyi aynı anda doğurdu: Bir yandan geliştiriciler uzun süredir üzerinde çalışılan post-kuantum önerilerini hızlandırma kararı aldı; diğer yandan “panikle yanlış protokol kararları almayalım” uyarısı güçlendi.

## Tehdit: Açık anahtar görünür olduğunda

Bitcoin’de harcama yetkisi, **özel anahtar** ile üretilen dijital imzaya dayanır. Özel anahtarı kasanızın gizli şifresi, **açık anahtarı** ise bu şifreyle üretilen imzanın gerçek olduğunu doğrulayan kilidin kendisi gibi düşünebilirsiniz. `1...` (P2PKH) ve `bc1q...` (P2WPKH) gibi yaygın adres türlerinde **Bitcoin adresi**, açık anahtarın doğrudan kendisi değil, onun tek yönlü bir özetinden (hash) türetilir. Taproot (`bc1p...`) çıktılarında ise çıktı açık anahtarı zincirde doğrudan görünür.

Bugün kullanılan ECDSA ve Schnorr imzaları, açık anahtardan özel anahtarı bulmanın klasik bilgisayarlarla pratik olarak imkânsız olduğu varsayımına dayanır. Yeterince güçlü ve hata düzeltmeli bir kuantum bilgisayar, **Shor algoritması** ile bu varsayımı bozabilir. Böyle bir makinenin ne zaman yapılabileceği tartışmalı; bugün Bitcoin’in kullandığı secp256k1 eliptik eğrisini kırabilen bir kuantum bilgisayarın varlığı gösterilmiş değil.

Karma (**hash**) fonksiyonları için durum farklıdır. **Grover algoritması**, rastgele aramayı klasik bilgisayara kıyasla ciddi biçimde hızlandırır; ancak bu, Shor’un eliptik eğri imzalarına getirdiği türden toptan bir kırılma değildir. Dolayısıyla “kuantum bilgisayarlar bütün şifrelemeyi yok eder” de, “hash’lere hiçbir şey yapamaz” da doğru bir özet değildir. Güvenlik; kullanılan fonksiyona, çıktı uzunluğuna ve saldırı modeline göre hesaplanır.

Böyle bir saldırı için gereken kapasiteyi ölçmek, o kapasiteye ne zaman ulaşılacağını bilmek değildir. Google Quantum AI, Stanford ve Ethereum Foundation araştırmacılarının [Mart 2026 tarihli çalışması](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf), secp256k1 için iki devre tasarımı veriyor: En fazla 1.200 mantıksal kübit ve 90 milyon Toffoli kapısı ya da en fazla 1.450 mantıksal kübit ve 70 milyon kapı. Belirli hata oranı ve donanım varsayımları altında bunun yarım milyondan az fiziksel kübitle dakikalar içinde çalışabileceği tahmin ediliyor. [IonQ’nun Eylül 2026 tasarımı](https://www.ionq.com/blog/the-first-full-stack-blueprint-for-breaking-256-bit-elliptic-curve-signatures) ise farklı bir mimaride 19.397 fiziksel kübit ve deneme başına yaklaşık 25,7 gün öngörüyor; kanıtlanmış başarı alt sınırı yüzde 40,7. Bunlar gerçekleştirilmiş saldırılar değil, kaynak ve mühendislik hesapları. Hiçbirinde gerçek bir Bitcoin anahtarı kırılmadı; farklı mimarilerin sayıları doğrudan birbirine oranlanamaz ve bu çalışmaların hiçbiri “Bitcoin şu yıl kırılır” takvimi vermez.

Bitcoin kullanıcıları açısından iki saldırı türünü ayırmak gerekiyor:

- **Uzun süreli açık anahtar saldırısı:** Açık anahtar blok zincirinde önceden görünür hâldedir ve saldırganın özel anahtarı bulmak için ayları ya da yılları olabilir. İlk dönem P2PK çıktıları (Satoshi dönemindeki bazı adresler), açık anahtarı doğrudan gösteren eski çoklu imza çıktıları ve Taproot (`bc1p...`) adreslerinin anahtar yolu bu gruptadır. Ayrıca bir `1...` (P2PKH) veya `bc1q...` (P2WPKH) adresinden bir kez harcama yaptığınızda açık anahtarınız zincire yazılır; aynı adrese sonradan tekrar Bitcoin gönderirseniz yeni bakiye de uzun süreli saldırıya açık hâle gelir. (Bir adresin yalnızca birden fazla kez ödeme alması açık anahtarını ortaya çıkarmaz.)
- **Kısa süreli saldırı:** Açık anahtar ancak siz harcama işlemini ağa gönderdiğiniz anda ortaya çıkar. Saldırganın özel anahtarı bulup kendi işlemini öne geçirmesi için yalnızca işleminiz bir bloğa girip onaylanana kadar geçen kısa süre vardır. Daha önce hiç harcama yapılmamış `1...` veya `bc1q...` adresleri, uzun süreli saldırıya karşı açık anahtarlarını gizler; yalnızca harcama anında kısa süreli saldırıya açık hâle gelir.

| Adres türü | Örnek başlangıç | Açık anahtar zincirde görünür mü? | Temel risk |
| --- | --- | --- | --- |
| Hiç harcama yapılmamış modern / klasik adres (P2WPKH, P2PKH) | `bc1q...`, `1...` | Hayır (yalnızca hash özeti görünür) | Harcama anında kısa süreli saldırı |
| Daha önce harcama yapılıp tekrar kullanılan adres | `bc1q...`, `1...` | Evet (ilk harcamada açığa çıkmıştır) | Uzun süreli saldırı |
| Taproot ve ilk dönem eski çıktılar (P2TR, P2PK) | `bc1p...` veya eski P2PK | Evet (baştan itibaren görünür) | Uzun süreli saldırı |

[![Adres türlerine göre harcama öncesinde açık anahtarın gizlenmesi ve scriptPubKey içeriği](/images/content/kuantum-adres-turleri.jpg)](/images/content/kuantum-adres-turleri.jpg)

*Adres türlerine göre harcama öncesi açık anahtar görünürlüğü ve çıktıda (`scriptPubKey`) saklanan veri. Tam boyut için görsele dokunun.*

Bu ayrım, “Satoshi’nin eski coinleri” ile “açık anahtarı henüz açığa çıkmamış güncel bir cüzdan” arasındaki riskin neden aynı olmadığını gösterir. Ayrıca bir çıktının kuantuma tamamen dayanıklı sayılması için açık anahtarı bugün gizlemesinin tek başına yetmeyeceğini de ortaya koyar.

## Geliştiriciler ne yapıyor? Ortak açıklama, BIP-360 ve BIP-361

NSA’nın 2 Aralık duyurusunun ertesi günü, Bitcoin Core ve protokol geliştirme ekosisteminden dokuz kıdemli isim — **Antoine Poinsot, Cory Fields, Greg Sanders, Jonas Nick, Matt Corallo, Michael Ford, Murch, Pieter Wuille ve Tim Ruffing** — [ortak bir açıklama yayımladı](https://x.com/darosior/status/2128599016791261399).

Açıklama, sıradan kullanıcılar için üç önemli noktayı netleştiriyor:

1. **Somut takvim:** Geliştiriciler, Bitcoin’de post-kuantum imzaları en üst öncelik hâline getirdiklerini ve **Ocak 2027 sonuna kadar** yalnızca eliptik eğri kriptografisine dayanmadan güvenli işlem yapmayı sağlayacak taslak öneriler yayımlamayı hedeflediklerini duyurdu. Bu paket; bir post-kuantum imza şemasını, bunun Bitcoin betik (Script) sistemine entegrasyonunu ve en az bir yeni çıktı türünü kapsayacak.
2. **Sakinlik ve şeffaflık:** İmzacılar, kamuya açık olmayan bir bilgiye sahip olmadıklarını özellikle belirtti. Açıklamaya göre imzacılar somut bir saldırıdan haberdar değil; harekete geçme gerekçeleri gizli bir saldırı bilgisi değil, 2 Aralık gelişmeleriyle çalışmanın artan önceliği.
3. **Kullanıcı odaklı yönetişim:** Metin, herhangi bir kurum ya da proje adına değil, tamamen bireysel olarak imzalandı. Önerilecek değişikliklerin herkese açık biçimde inceleneceği ve benimsenmesinin diğer tüm Bitcoin güncellemeleri gibi **kullanıcıların tercihine bağlı olacağı** özellikle vurgulandı.

Açıklamada isimleri anılmasa da tartışmanın teknik çerçevesini anlamak için iki mevcut Bitcoin İyileştirme Önerisi (**BIP**) taslağı özellikle önemli:

[BIP-360](https://bips.dev/360/), bugünkü metniyle **Pay-to-Merkle-Root (P2MR)** adlı yeni bir çıktı türü öneriyor. Taproot’un gelişmiş betik (harcama koşulu) yeteneklerini büyük ölçüde korurken, açık anahtarı baştan görünür kılan anahtar yolu (key-path) harcamasını kaldırıyor. P2MR tek başına post-kuantum imza eklemez; ancak açık anahtarı zincirde gizlediği için uzun süreli saldırılara karşı koruma sağlayabilir. Kısa süreli işlem bekleme havuzu (**mempool**) saldırılarına karşı kapsamlı koruma içinse ileride P2MR ile birlikte post-kuantum imzaların etkinleştirilmesi gerekiyor.

[BIP-361](https://bips.dev/361/) ise yeni bir imza algoritmasından çok, göçün teşviklerini ve eski imzalarla harcamaya getirilecek aşamalı sınırlamaları ele alıyor. Güncel taslak iki aşama öneriyor:

1. **Aşama A:** BIP-361’in etkinleştirilmesinden 160.000 blok, yani yaklaşık üç yıl sonra kuantuma açık adres türlerine yeni gönderimlerin durdurulması.
2. **Aşama B:** Aşama A’nın yürürlüğe girmesinden iki yıl sonra ECDSA ve Schnorr harcamalarına, kuantum saldırganını dışlamayı amaçlayan bir kurtarma protokolüyle ek koşullar getirilmesi.

Bunların ikisi de yalnızca **taslak teklif**, yürürlükteki Bitcoin kuralları değil. BIP-361’in ilk tartışılan biçimi eski harcamaları doğrudan geçersiz kılmaya daha yakındı; güncel metin ise gerçek sahiplerin coinlerini kurtarabilmesi için ek ispat yollarını merkeze alıyor, fakat bu kurtarma protokolünün ayrıntılarını henüz kesinleştirmiyor.

Örneğin modern cüzdanların çoğu, 12 veya 24 kelimelik bir kurtarma ifadesinden (seed/tohum) hiyerarşik anahtarlar üretir. Anahtar yolunda sertleştirilmiş (hardened) türetme basamağı bulunan uygun cüzdanlarda saldırgan, zincirdeki açık anahtardan bir adresin özel anahtarını çıkarsa bile kurtarma ifadesine veya genişletilmiş üst özel anahtara (xpriv) ulaşamaz. Gerçek sahip, **sıfır bilgi ispatı** adı verilen yöntemlerle bu üst anahtarı açıklamadan adresin kendi cüzdanından türetildiğini kanıtlayabilir. Ancak eski tek anahtarlı cüzdanlar, kayıp kurtarma ifadeleri, özel betikler ve bazı tarihsel saklama düzenleri bu kapsama girmeyebilir. Kurtarma yöntemlerinin arzın ne kadarını gerçekten kapsayacağı hâlâ araştırma konusu.

## Ağ güncellemesi olmadan: QSB ve PQB

Bu noktada [PQB Explorer](https://pqbexplorer.com/how-it-works) üzerinden anlatılan iki deneysel tasarım dikkat çekici bir ara seçenek sunuyor: **Bugünkü Bitcoin kurallarıyla**, yeni bir ağ güncellemesi (**soft fork**) beklemeden hash temelli harcama koşulları oluşturmak.

Avihu Levy’nin StarkWare’de geliştirdiği **Quantum-Safe Bitcoin (QSB)** ve Fireblocks’un **Post-Quantum Bitcoin (PQB)** tasarımı, tek kullanımlık hash sırlarına dayanıyor. Kilitleme betiği çok sayıda hash taahhüdü içeriyor. Harcayan kişi bu taahhütlerin bir kısmını açıyor; işlemin başka bir alıcıya yönlendirilememesi için de ekran kartlarıyla (GPU) çözülen hesaplama bulmacaları işlemi belirli bir biçime bağlıyor.

İki tasarım aynı fikrin farklı uzantıları:

- **QSB:** Tamamen hash temelli tek kullanımlık imzaya dayanıyor ve yaklaşık 9,9 kB büyüklüğünde oldukça büyük bir kilitleme betiği kullanıyor.
- **PQB:** Betik boyutunu yaklaşık yarıya (4,7 kB düzeyine) indiriyor ve hash temelli kilidin yanında sahibin normal ECDSA imzasını da zorunlu kılan **hibrit** bir yapı kuruyor. Böylece hash sırları bir şekilde açığa çıksa bile klasik bir saldırganın geçerli ECDSA imzası üretmesi gerekir; kuantum saldırgan ECDSA özel anahtarını çıkarsa bile hash temelli harcama koşulunu ayrıca aşmak zorundadır.

PQB Explorer’a göre bu işlemler Bitcoin’in **mutabakat (consensus) kuralları bakımından geçerli**, fakat Bitcoin Core’un varsayılan **standartlık ve aktarım (relay) politikasına** uygun değil. Varsayılan standartlık politikaları nedeniyle normal düğümler bu işlemleri mempool’a kabul edip diğer düğümlere iletmiyor. İşlemin onaylanması için standart dışı işlemleri kabul eden bir madenciye doğrudan veya özel bir kanal üzerinden ulaştırılması gerekiyor; madenci bloğa dahil ettiğinde ise tüm ağ işlemi geçerli sayıyor.

Fireblocks’un aktardığına göre bir PQB harcamasındaki bulmacaları çözmek güçlü bir ekran kartıyla (RTX 4090) yaklaşık sekiz GPU-saat sürüyor ve işlem ücreti hariç yaklaşık 3 dolar (~153 TL) hesaplama maliyeti çıkarıyor. Ancak bunlar üreticinin teknik iddiaları; her cüzdan için hazır, bağımsızca denetlenmiş ve zahmetsiz bir kullanıcı deneyimi anlamına gelmiyor. Büyük işlem boyutları, madenciye özel gönderim ihtiyacı, tek kullanımlık sırlar ve işlem ücretini sonradan artırma (**RBF**) imkânının güvenle kullanılamaması ciddi operasyonel sınırlar getiriyor. Aynı kilide ikinci kez ödeme alıp harcamak da yeni sırlar açığa çıkardığı için hash temelli güvenliği zayıflatıyor.

Dolayısıyla QSB ve PQB, kolektif bir protokol kararını beklemeden koruma arayan ileri düzey kullanıcılar için deneysel bir yol açıyor. Fakat kayıp anahtarları geri getirmiyor ve taşınmayan coinlerin geleceğini çözmüyor. Sahibi aktif olan coinler için ek bir seçenek; hareket edemeyen coinler içinse aynı yönetişim sorusu devam ediyor.

## Kayıp coin ile taşınmamış coin aynı şey değil

Bir adresin yıllardır hareketsiz olması, anahtarının kaybolduğunu göstermez. Sahibi vefat etmiş ve mirasçıları henüz erişim sağlayamamış olabilir; kullanıcı hapis yatıyor, ağır bir hastalık geçiriyor, ülkesindeki baskı nedeniyle hareket edemiyor veya yalnızca çok uzun vadeli saklamayı tercih ediyor olabilir. Bazı kişiler yeni kuralları duymamış, bazıları da eski cüzdan biçimi nedeniyle önerilen kurtarma ispatını üretemiyor olabilir.

“Kayıp coinler herkes için deflasyondur” gözlemi, bu insanların varlıklarını protokol kararıyla kayıp ilan etme yetkisi vermez. Dondurma savunusundaki “coinler kimseye aktarılmıyor, yalnızca harcanamaz oluyor” ayrımı da arz üzerindeki sonucu doğru anlatır; ama anahtarı hâlâ elinde olan gerçek sahibin yaşadığı kaybı ortadan kaldırmaz.

Burada dört ana seçenek var:

- **Eski imzaları geçerli bırakmak:** Kuralların geriye dönük değiştirilmesini önler. Fakat açık anahtarı görünür coinlerin, özel anahtarları kırılabildiğinde bu kapasiteye ilk ulaşan kişi veya kurumlara aktarılmasına izin verir. Müdahale etmemek, sonuçları bakımından tarafsız kalmak anlamına gelmez.
- **Eski harcama yollarını dondurmak:** Kuantum hırsızlığını önleyebilir ve göç için güçlü bir teşvik kurar. Buna karşılık taşınamayan gerçek sahiplerin harcama koşullarını geriye dönük olarak geçersiz kılar. Belirli adresleri kara listeye almaktan farklı olarak bütün bir betik türünü devre dışı bırakmak daha nesneldir; yine de etkilediği sahipler açısından mülkiyet ihlali olabilir.
- **Harcamayı yavaşlatmak:** Eski adreslerden blok başına veya günlük olarak piyasaya çıkabilecek coin miktarına hız sınırı koyan **Hourglass** benzeri öneriler, ani arz şokunu sınırlamayı amaçlar. Ancak gerçek sahip ile kuantum saldırganı arasında uzun bir yarış kurabilir ve madenciler için yeni gelir fırsatları yaratabilir.
- **Kurtarma ispatlarına izin vermek:** Kurtarma ifadesi (tohum), türetme yolu veya önceden yapılmış taahhütler gibi ek bilgilerle gerçek sahipliği kanıtlamayı dener. Mülkiyet kaybını azaltır ama her tarihsel cüzdanı kapsayamaz; ispat maliyeti, gizlilik ve yeni kriptografik varsayımlar da ekler.

QSB ve PQB bu listeye beşinci bir seçenek gibi görünse de aslında ilk dördünden önce devreye giren bir **gönüllü korunma aracı**. Kalan coinlere ne olacağını belirlemez.

## Dondurma karşıtlığının anayasal itirazı

Dondurma karşıtlığının en güçlü biçimi yalnızca “kriptografik açıdan önemli kuantum bilgisayarlar belki hiç var olmayacak” tahminine dayanmaz. Kuantum hırsızlığı geleceğe dair koşullu bir risk; dondurma veya yakma kararı ise kurtarma kapsamı dışında kalan sahiplere, tehdit gerçekleşsin ya da gerçekleşmesin, ağın kendi tercihiyle doğrudan bir kayıp yüklüyor. Böyle bir makinenin varlığı açıkça gösterilmeden eski çıktılar geçersiz kılınırsa Bitcoin’in harcama vaadini ihlal eden dış saldırgan değil, belirsiz bir tehdit altında geriye dönük kural değiştiren ağ katılımcıları olur.

Buradaki emsal kaygısı yalnızca Satoshi’nin coinleriyle ilgili değildir. Yeterince güçlü bir aciliyet anlatısı bugün geçerli harcama koşullarını geçersiz kılabiliyorsa, gelecekte başka bir kriz veya toplumsal baskı da aynı yolu açabilir. Bu ihtimal, her kuantum uyarısının kasıtlı bir manipülasyon olduğunu kanıtlamaz; fakat zorlayıcı tedbir isteyen tarafa açık bir ispat yükümlülüğü getirir: Kamuya açık ve doğrulanabilir bir kapasite, gerçekçi bir göç süresi, mümkün olan en geniş kurtarma yolları ve kalan sahiplere yüklenecek kaybın açıkça kabul edilmesi.

Bu itiraz, kuantum kapasitesi gerçekten ortaya çıktığında ne yapılacağını kendiliğinden çözmez. Eski imza gerçek sahibi saldırgandan ayıramıyorsa müdahale etmemek de mülkiyet kaybına yol açabilir. Asıl anlaşmazlık, tarafların kıdemi veya fiyat beklentisi değil, hangi başarısızlığın Bitcoin’in mülkiyet vaadini daha ağır ihlal ettiği ve zorlayıcı bir müdahale için hangi kanıt düzeyinin gerektiğidir.

## Lopp ve Alden: İki farklı mülkiyet anlayışı

Güvenlik uzmanı ve BIP-361’in yazarlarından **Jameson Lopp**, [“Against Allowing Quantum Recovery of Bitcoin”](https://blog.lopp.net/against-quantum-recovery-of-bitcoin/) yazısında imzanın amacına odaklanıyor. İmza, yalnızca matematiksel olarak doğrulanan bir veri değil, coinin gerçek sahibinin harcama yetkisini kanıtlama aracıdır. Kuantum saldırganı da gerçek sahip gibi geçerli imzalar üretebildiğinde eski kuralı sürdürmek, mülkiyet düzenini korumak yerine bozulmuş bir doğrulama yöntemini sürdürmek olur. Lopp ayrıca kesin bir son tarihin cüzdanları, borsaları ve saklama kuruluşlarını harekete geçireceğini savunuyor.

Makroekonomi analisti **Lyn Alden** ise [karşı görüşün güçlü bir savunusunda](https://x.com/LynAldenContact/status/2128654530292154746) ekonomik felaket anlatısının abartılabileceğini söylüyor. Arzın yaklaşık %5’ine karşılık gelen Satoshi coinlerinin satılması elbette sert bir şok olabilir; fakat bunun Bitcoin’i sıfırlayıp sıfırlamayacağı saldırının zamanına, hızına, piyasanın büyüklüğüne ve saldırganın satış davranışına bağlıdır. Alden ayrıca fiyatı korumak amacıyla coin dondurmayı kolektif bir yönetişim kararı olarak eleştiriyor; uzun bir geçiş süresinin erişilebilir sahiplerin zararını azaltacağını kabul etmekle birlikte bu yaklaşımı da sorunlu buluyor.

Alden’in kuantum kurtarmayı “ikinci bir iş ispatı (proof-of-work) dönemi” olarak nitelendirmesi ise ancak sınırlı bir benzetme. Bitcoin madenciliği protokolün tanıdığı bir güvenlik hizmeti üretir ve ödülü kurallarla verilir. Başkasının özel anahtarını bulmak pahalı bir iş olabilir; fakat maliyetli olması ona sahiplik veya meşruiyet kazandırmaz. Madencilik ile anahtar kırma arasındaki fark işin pahalı olup olmamasında değil, ne için yapıldığında ve protokolün bu işe bir hak tanıyıp tanımadığındadır.

Lopp’un “kuantumla geri kazanılan coinler herkesten hırsızlıktır” ifadesi de iki şeyi ayırmayı gerektirir. Anahtarına hâlâ erişebilen gerçek bir sahibin coininin alınması doğrudan mülkiyet ihlalidir; diğer sahiplerin beklediği kıtlığın azalması ise ayrı bir fiyat etkisidir. Bitcoin sahipliği, başkalarının kayıp coinlerinin sonsuza kadar kayıp kalacağına dair ayrıca bir hak vermez.

Lopp’un daha kapsamlı [Eylül 2026 değerlendirmesi](https://blog.lopp.net/bitcoin-quantum-migration-debate/), aktif sahiplerin kıtlık kazancı nedeniyle çıkar çatışması yaşayabileceğini de kabul ederek tartışmayı “dondur ya da dondurma” ikiliğinden daha sağlıklı bir çerçeveye taşıyor: Eski imza gerçek sahibi saldırgandan ayıramadığında, toplam mülkiyet ihlalini en aza indiren kural ve kurtarma yolları nasıl kurulur? Bu çerçevede dondurma, fiyatı veya mevcut sahiplerin kıtlık kazancını korumak için değil, ancak bozulmuş kimlik doğrulamanın yol açacağı daha büyük kaybı önlemek için savunulabilir.

## Zucco’nun uyarısı: Aciliyet de bir yönetişim sorunu

Bitcoin eğitimcisi ve araştırmacı **Giacomo Zucco**, [“Two Weeks to Flatten the Elliptic Curve”](https://www.giacomozucco.com/two-weeks-to-flatten-the-elliptic-curve/) yazısında başka bir noktayı merkeze alıyor: Acil durumu kim ilan ediyor ve hangi yeni kriptografik varsayımlara geçmemiz isteniyor? Zucco, kuantum bilgisayarların yakın bir tehdit oluşturduğundan şüphe ediyor; güvenlik şirketlerinin, bulut sağlayıcılarının ve devlet kurumlarının aceleci bir göçten çıkarı olabileceğini söylüyor. Ona göre panik, yalnızca coin dondurmak için değil, yeni protokol özelliklerini ve standartları yeterince incelenmeden dayatmak için de kullanılabilir.

Bu uyarı ile tehdidin matematiği birbirini geçersiz kılmaz. Bir güvenlik ürünü satıcısının korkudan fayda görmesi, Shor algoritmasını yanlışlamaz. Gerçek ve uzun vadeli bir kırılganlık ile abartılı veya çıkar amaçlı bir aciliyet anlatısı aynı anda var olabilir.

Ayrıca “post-kuantum” tek bir güvenlik varsayımı değildir: Yeni matematiksel problemlere dayanan kafes tabanlı sistemler ile daha uzun süredir bilinen hash temelli imzalar farklı araştırma ve uygulama riskleri taşır. ABD Ulusal Standartlar ve Teknoloji Enstitüsü’nün (**NIST**) onayladığı bir standart etiketi, Bitcoin için ayrı ve titiz bir teknik değerlendirme ihtiyacını ortadan kaldırmaz.

Zucco’nun uyarısından hareketle şu ihtiyatlı sıra savunulabilir: Önce araştırma, gönüllü korunma ve bağımsız denetim; sonra standart göç araçları; zorlayıcı son tarihler ise ancak açık ve incelenebilir bir tehdit ile kapsamlı kurtarma yollarından sonra. Bu sıra, bugün hazırlık yapmanın gereksiz olduğu anlamına gelmiyor.

## Ratcliff: Geleceğin saldırısını bugünkü Bitcoin’e karşı kurmak

Yazılım geliştiricisi **John W. Ratcliff**, [2 Aralık duyurusunun ardından yükselen panik dalgasına verdiği cevapta](https://x.com/jratcliff/status/2128562898108829880) sık yapılan bir analiz hatasına işaret ediyor: Saldırı teknolojisinin hızla gelişeceğini varsayarken savunma teknolojisini sabit bırakmak ciddi bir tehdit analizi değildir. Geleceğin yapay zekâ veya kuantum kapasitesini bugünkü Bitcoin’e saldırırken hayal etmek, açık kaynak geliştiricilerinin, kriptografların ve cüzdan ekiplerinin aynı sürede yeni savunmalar üretebileceğini dışarıda bırakır.

Nitekim 3 Aralık’ta dokuz kıdemli Bitcoin geliştiricisinin Ocak 2027 hedefiyle bir araya gelmesi, savunma tarafının da harekete geçtiğini gösteriyor. Bitcoin yavaş ve ihtiyatlı değişen bir yazılım; fakat yavaş değişmesi değiştirilemez olduğu anlamına gelmiyor.

Yeni çıktı türleri, kurtarma ispatları, daha iyi cüzdanlar ve yapay zekâ destekli kod denetimi aynı savunma cephesinin parçaları. Ratcliff’in perspektifi iki uca da karşı çıkıyor: “Hiçbir şey yapamayız, derhal her şeyi değiştirmeliyiz” aceleciliği ile “saldırı hiçbir zaman gelmez” rahatlığı arasında, incelenerek ve gerektiğinde harekete geçerek ilerleyen açık kaynak savunması var.

## Bugün ne yapmalı?

Sıradan Bitcoin kullanıcılarının panikle coinlerini bilmedikleri bir “kuantum kasasına” göndermesi gerekmiyor. QSB ve PQB gibi deneysel tasarımların varlığı, bunların herkes için denetlenmiş ürünlere dönüştüğü anlamına gelmiyor. Küçük denemeler yapmak ile büyük birikimleri yeni ve karmaşık bir harcama düzenine emanet etmek arasında büyük fark var.

Bugün yapılabilecek makul hazırlıklar şunlar:

- **Adresleri yeniden kullanmamak:** Aynı adresten harcama yaptıktan sonra o adrese tekrar Bitcoin almayarak açık anahtarın gereksiz yere zincirde görünmesini azaltmak.
- **Yedekleri güncel tutmak:** 12 veya 24 kelimelik kurtarma ifadesi (seed/tohum) ve anahtar yedeklerini güvenli ve erişilebilir biçimde saklamak; miras ve emanet planlarını gözden geçirmek.
- **Doğrulanmış araçları beklemek:** Kullandığınız cüzdanın post-kuantum çalışmalarını takip etmek ve gerçek bir göç başladığında yalnızca bağımsızca doğrulanmış sürümleri kullanmak.
- **Dolandırıcılığa karşı uyanık olmak:** “Kuantum kurtarma” veya “acil göç” vaadiyle **12/24 kelimelik kurtarma ifadesi (seed/tohum)**, özel anahtar ya da cüzdan dosyası isteyen kişilere kesinlikle bilgi vermemek.
- **Kurumsal envanter çıkarmak:** Kurumlar ve büyük saklama hizmetleri için açık anahtarı görünür bakiyelerin ([UTXO](/blog/utxo-rehberi)) envanterini çıkarmak ve taşıma prosedürlerini önceden test etmek.

Protokol düzeyinde ise tartışılması gereken ölçütler açık: Bağımsız incelenmiş bir çıktı türü var mı? Cüzdan ve donanım desteği ne kadar yaygın? Göç için gerçekçi süre ne kadar? Kurtarma ispatları hangi sahipleri dışarıda bırakıyor ve bu kapsama girmeyen coinlerin fiilen dondurulacağı açıkça ifade ediliyor mu?

Bu karar tek bir aktöre ait değildir: Geliştiriciler kodu yazar, madenciler etkinleştirme ve blok üretiminde rol oynar, borsalar ve diğer ekonomik aktörler zincirin kullanımını etkiler; düğüm çalıştıran kullanıcılar ise hangi kuralları doğrulayacaklarını seçer. Bir zincirin ekonomik olarak baskın hâle gelmesi, kalan sahiplere yapılan işlemin adil olduğunu tek başına kanıtlamaz.

Kuantum göçünün teknik kısmı yeni imzalar üretmekten ibaret değil. Asıl zorluk, eski imzanın artık sahibi saldırgandan ayırt edemediği noktada mülkiyeti nasıl koruyacağımız. Gönüllü göç yollarını ve kurtarma ispatlarını ne kadar genişletirsek, bu soruyu sert bir “dondurma ya da çalınma” kararına dönüşmeden cevaplama imkânımız o kadar artar.

## Kısa cevaplar

**Bitcoin’in imzaları bugün kırılmış durumda mı?**

Bunu gösteren kamuya açık bir kanıt yok. Yayımlanan çalışmalar, gelecekteki bir saldırının kaynak ihtiyacını azaltan mühendislik ve matematik araştırmaları; mevcut bir Bitcoin anahtarının kırıldığını göstermiyor.

**Anthropic’in çalışması Bitcoin’i mi hedefliyor?**

Hayır. Dört makale kafes tabanlı kriptografiyle ilgili. Bitcoin bugün kafes tabanlı değil, secp256k1 üzerinde ECDSA ve Schnorr imzaları kullanıyor. Bulguların uzun vadeli araştırma önemi var; fakat mevcut NIST standartlarına veya Bitcoin’e pratik bir saldırı gerçekleştirilmiş değil.

**Kuantum bilgisayarlar madenciliği de aynı şekilde kırar mı?**

Ana risk imzalarda. Grover algoritması SHA-256 aramasını hızlandırabilir; fakat bu, Shor algoritmasının açık anahtardan özel anahtar çıkarmasıyla aynı türden bir kırılma değildir. Madenciliğin donanım yarışı ve zorluk ayarı ayrıca değerlendirilir.

**“Bitcoin 2028’de kırılacak” iddiası araştırmalardan mı çıkıyor?**

Kesin bir tarih yok. Donanım yol haritaları ve saldırı kaynak tahminleri, böyle bir makinenin ne zaman inşa edileceğine dair uzlaşılmış bir takvim oluşturmuyor. Kaynak tahmini ile saldırı gerçekleşmesini veya tarih öngörüsünü birbirine karıştırmamak gerekiyor.

**Hareketsiz veya taşınmayan her coin kayıp mı sayılmalı?**

Hayır. Hareketsizlik, anahtarın kaybolduğunu kanıtlamaz. Anahtarına erişebilen fakat taşınamayan ya da taşınmayan sahiplerin durumu, yeni imza seçmekle çözülemeyen ayrı bir mülkiyet ve yönetişim meselesidir.

---

### Kaynaklar ve ileri okuma

- [NSA — Post-Kuantum Kriptografiye Acil Geçiş Duyurusu (2 Aralık 2026)](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- [Anthropic — Kafes tabanlı kriptografi araştırmaları üzerine açıklama](https://x.com/AnthropicAI/status/2127538548119339339)
- [CIRG — Anthropic’in bulgularına ilişkin ilk teknik değerlendirme](https://cirg.org/statements/1/)
- [Google Quantum AI, Stanford ve Ethereum Foundation — Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf)
- [IonQ — 256-bit eliptik eğri imzaları için uçtan uca kaynak tahmini](https://www.ionq.com/blog/the-first-full-stack-blueprint-for-breaking-256-bit-elliptic-curve-signatures)
- [Bitcoin Geliştiricilerinin Post-Kuantum Ortak Açıklaması (3 Aralık 2026, Antoine Poinsot / @darosior)](https://x.com/darosior/status/2128599016791261399)
- [BIP-360: Pay to Merkle Root](https://bips.dev/360/)
- [BIP-361: Post Quantum Migration and Legacy Signature Sunset](https://bips.dev/361/)
- [Jameson Lopp — Against Allowing Quantum Recovery of Bitcoin](https://blog.lopp.net/against-quantum-recovery-of-bitcoin/)
- [Jameson Lopp — Bitcoin’s Quantum Migration Debate](https://blog.lopp.net/bitcoin-quantum-migration-debate/)
- [Lyn Alden — Dondurmama lehindeki savunu](https://x.com/LynAldenContact/status/2128654530292154746)
- [Giacomo Zucco — Two Weeks to Flatten the Elliptic Curve](https://www.giacomozucco.com/two-weeks-to-flatten-the-elliptic-curve/)
- [John W. Ratcliff — Saldırı ve savunma teknolojileri üzerine](https://x.com/jratcliff/status/2128562898108829880)
- [PQB Explorer — How it works](https://pqbexplorer.com/how-it-works)

*Blok yüksekliği: 978741. Kapak görseli: The Locksmith (1630’lar), kamu malı.*
