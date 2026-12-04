---
index: 27
title: "Kuantum Tartışması: Bitcoin’de İmza, Göç ve Mülkiyet"
meta: "Kuantum bilgisayarlar Bitcoin’i nasıl tehdit ediyor? BIP-360 ve BIP-361 ne öneriyor, QSB ve PQB bugün ne yapabiliyor; taşınmayan coinlerin dondurulması neden yalnızca teknik değil, bir mülkiyet ve yönetişim meselesi?"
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
Bitcoin’de kuantum tartışması çoğu zaman tek bir soruya indirgeniyor: Satoshi’nin coinleri bir gün kuantum bilgisayarla çalınacak mı, yoksa ağ bu coinleri önceden donduracak mı? Oysa burada birbirinden ayrılması gereken üç mesele var. Kuantum tehdidinin gerçekleşip gerçekleşmeyeceği ve gerçekleşirse ne zaman olacağı bir araştırma konusu; kullanıcıların daha güvenli çıktılara nasıl taşınacağı bir mühendislik konusu; taşınmayan coinlere ne olacağı ise mülkiyet ve yönetişim konusu. Üçüncü sorunun cevabı, yeni bir imza algoritması seçmekle verilemiyor.

## Tehdit: Açık anahtar görünür olduğunda

Bitcoin’de harcama yetkisi, özel anahtarla üretilen dijital imzaya dayanır. Bugün kullanılan ECDSA ve Schnorr imzaları, açık anahtardan özel anahtarı bulmanın pratik olarak imkânsız olduğu varsayımına dayanır. Yeterince güçlü ve hata düzeltmeli bir kuantum bilgisayar, Shor algoritmasıyla bu varsayımı bozabilir. Böyle bir makinenin ne zaman yapılabileceği tartışmalı; bugün Bitcoin’in secp256k1 eğrisini kırabilen bir kuantum bilgisayarın varlığı gösterilmiş değil.

Karma fonksiyonları için durum farklıdır. Grover algoritması, rastgele aramayı klasik bilgisayara kıyasla kuadratik hızlandırır. Bu önemli bir hızlanmadır ama Shor’un eliptik eğri imzalarına getirdiği türden bir kırılma değildir. Dolayısıyla “kuantum bilgisayarlar bütün şifrelemeyi yok eder” de, “hash’lere hiçbir şey yapamaz” da doğru bir özet değildir. Güvenlik; kullanılan fonksiyona, çıktı uzunluğuna ve saldırı modeline göre hesaplanır.

Bitcoin açısından iki saldırı türünü ayırmak gerekiyor:

- **Uzun süreli açık anahtar saldırısı:** Açık anahtar zincirde önceden görünmüştür ve saldırganın özel anahtarı bulmak için ayları ya da yılları olabilir. İlk dönem P2PK çıktıları, açık anahtarı doğrudan gösteren eski çoklu imza çıktıları ve Taproot’un anahtar yolu bu gruptadır. Açık anahtarı daha önce bir harcamayla açığa çıkmış adreslere yeniden gönderimle oluşan P2PKH ve P2WPKH çıktıları da bu gruptadır; adresin yalnızca birden fazla kez para alması açık anahtarını açığa çıkarmaz.
- **Kısa süreli saldırı:** Açık anahtar, harcama işlemi yayımlandığında ortaya çıkar. Saldırganın özel anahtarı bulup kendi işlemini yayınlaması için işlem onaylanana kadar geçen süre vardır. Açık anahtarı daha önce açığa çıkmamış P2PKH veya P2WPKH çıktıları, uzun süreli saldırıya karşı açık anahtarlarını gizler; harcama işlemi yayımlandığında ise kısa süreli saldırıya açık hâle gelir.

Bu ayrım, “Satoshi’nin eski coinleri” ile “açık anahtarı daha önce açığa çıkmış güncel bir cüzdan” arasındaki riskin neden aynı olmadığını gösterir. Ayrıca bir çıktının kuantuma dayanıklı sayılması için yalnızca açık anahtarı bugün gizlemesinin yetmeyebileceğini de ortaya koyar.

## Protokol değişiklikleri: BIP-360 ve BIP-361

[BIP-360](https://bips.dev/360/), bugünkü metniyle **Pay-to-Merkle-Root (P2MR)** adlı yeni bir çıktı türü öneriyor. Taproot’un betik ağacı işlevselliğini büyük ölçüde korurken anahtar yolu (key-path) harcamasını kaldırıyor; betik yapraklarındaki açık anahtar ve ECDSA/Schnorr kullanımını ise kaldırmıyor. P2MR tek başına post-kuantum imza eklemez. Zincirde açık anahtar bulundurmayan uygun P2MR çıktıları, uzun süreli saldırılara karşı korunabilir. BIP-360, P2MR’nin kısa süreli mempool saldırılarını tek başına engellemediğini; bu saldırılara karşı kapsamlı korumanın ileride P2MR ile birlikte post-kuantum imzaların etkinleştirilmesiyle sağlanabileceğini belirtiyor.

[BIP-361](https://bips.dev/361/) ise yeni bir imza algoritmasından çok, göçün teşviklerini ve eski imzalarla harcamaya getirilecek aşamalı sınırlamaları ele alıyor. Güncel taslak iki aşama öneriyor:

1. **Aşama A:** BIP-361’in etkinleştirilmesinden 160.000 blok, yani yaklaşık üç yıl sonra kuantuma açık adres türlerine yeni gönderimlerin durdurulması.
2. **Aşama B:** Aşama A’nın yürürlüğe girmesinden iki yıl sonra ECDSA ve Schnorr harcamalarına, kuantum saldırganını dışlamayı amaçlayan bir kurtarma protokolüyle ek koşullar getirilmesi.

Bunların ikisi de **teklif**, yürürlükteki Bitcoin kuralları değil. BIP-361’in ilk tartışılan biçimi eski harcamaları doğrudan geçersiz kılmaya daha yakındı; güncel metin, gerçek sahiplerin coinlerini kurtarabilmesi için ek ispat yollarını merkeze alıyor, ancak kurtarma protokolünün ayrıntılarını henüz tanımlamıyor. Örneğin anahtar yolunda en az bir sertleştirilmiş (hardened) türetme basamağı bulunan uygun bir BIP-32 cüzdanında, saldırganın açık anahtardan öğrenemeyeceği genişletilmiş üst özel anahtarın (xpriv) bilgisine dayanan bir sıfır bilgi ispatı düşünülebilir. Ancak eski tek anahtarlı cüzdanlar, kayıp tohumlar, özel betikler ve bazı tarihsel saklama düzenleri bu kapsama girmeyebilir. Kurtarma yöntemlerinin arzın ne kadarını gerçekten kapsayacağı hâlâ araştırma konusu.

## Soft fork olmadan: QSB ve PQB

Bu noktada [PQB Explorer](https://pqbexplorer.com/how-it-works) üzerinden anlatılan iki deneysel tasarım önemli bir seçenek sunuyor: **Bugünkü Bitcoin kurallarıyla**, yeni bir soft fork olmadan karma temelli harcama koşulları oluşturmak.

Avihu Levy’nin StarkWare’de geliştirdiği **Quantum-Safe Bitcoin (QSB)** ve Fireblocks’un **Post-Quantum Bitcoin (PQB)** tasarımı, tek kullanımlık hash sırlarına dayanıyor. Kilitleme betiği çok sayıda hash taahhüdü içeriyor. Harcayan kişi bu taahhütlerin bir kısmını açıyor; işlemin başka bir alıcıya yönlendirilememesi için de GPU ile çözülen hesaplama bulmacaları işlemi belirli bir biçime bağlıyor.

İki tasarım aynı fikrin farklı uzantıları:

- **QSB:** Hash temelli tek kullanımlık imzaya dayanıyor, iki taahhüt tablosu kullanıyor ve yaklaşık 9,9 kB büyüklüğünde bir kilitleme betiğine sahip.
- **PQB:** Tek tabloda 109 taahhüt kullanıyor, harcamada toplam 17 sır açıklanıyor ve yaklaşık 4,7 kB betikle çalışıyor. Ayrıca hash temelli kısmın yanında sahibin normal ECDSA imzasını da zorunlu kılan hibrit bir yapı kullanıyor. Böylece hash sırlarının tamamı açığa çıksa bile klasik saldırganın geçerli bir ECDSA imzası üretmesi gerekir; kuantum saldırgan ECDSA özel anahtarını çıkarsa bile hash temelli harcama koşulunu ayrıca aşmak zorundadır.

PQB Explorer’a göre bu işlemler **mutabakat (consensus) kuralları bakımından geçerli**, fakat Bitcoin Core’un varsayılan **standartlık ve aktarım (relay) politikasına** uygun değil. Bu nedenle varsayılan yapılandırmadaki düğümler bunları mempool’larına kabul edip başka düğümlere aktarmıyor; işlemlerin standart olmayan işlemleri kabul eden bir madenciye doğrudan veya özel bir aktarım yoluyla ulaştırılması gerekiyor. Madencinin blok zincirine dahil ettiği işlem ise herkes tarafından geçerli kabul ediliyor.

PQB Explorer, üç bulmacayı çözmek için RTX 4090 ile yaklaşık sekiz GPU-saat hesaplama gerektiğini ve Fireblocks’un hesabıyla bunun yaklaşık 3 dolar (~153 TL) GPU hesaplama maliyeti oluşturduğunu bildiriyor; bu tutar işlem ücretini kapsamıyor. Bunlar üreticinin teknik iddiaları; her cüzdan için hazır, denetlenmiş ve zahmetsiz bir kullanım deneyimi anlamına gelmiyor. Büyük betikler, madenciye özel aktarım ihtiyacı, tek kullanımlık sırlar ve RBF ile güvenli ücret artırımının yapılamaması ciddi operasyonel sınırlar getiriyor. Aynı kilitleme betiğine yapılmış ikinci bir ödemenin harcanması da yeni sırlar açıkladığı için hash temelli güvenliği zayıflatıyor.

Dolayısıyla QSB ve PQB, kullanıcıya kolektif bir protokol kararını beklemeden koruma satın alabileceği deneysel bir yol açıyor. Fakat kayıp anahtarları geri getirmiyor ve taşınmayan coinlerin geleceğini çözmüyor. Sahibi aktif olan coinler için ek seçenek; sahibi hareket edemeyen coinler için ise aynı yönetişim sorusu devam ediyor.

## Kayıp coin ile taşınmamış coin aynı şey değil

Bir adresin yıllardır hareketsiz olması, anahtarının kaybolduğunu göstermez. Sahibi ölmüş ve mirasçıları henüz erişim sağlayamamış olabilir; kullanıcı hapis yatıyor, hastalanmış, ülkesindeki baskı nedeniyle hareket edemiyor veya yalnızca uzun vadeli saklamayı tercih ediyor olabilir. Bazı kişiler yeni kuralları duymamış, bazıları da eski cüzdan biçimi nedeniyle önerilen kurtarma ispatını üretemiyor olabilir.

“Kayıp coinler herkes için deflasyondur” gözlemi, bu insanların varlıklarını protokol kararıyla kayıp ilan etme yetkisi vermez. Dondurma savunusundaki “coinler kimseye aktarılmıyor, yalnızca harcanamaz oluyor” ayrımı da arz üzerindeki sonucu doğru anlatır ama anahtarı hâlâ elinde olan sahibin yaşadığı kaybı ortadan kaldırmaz.

Burada dört ana seçenek var:

- **Eski imzaları geçerli bırakmak:** Kuralların geriye dönük değiştirilmesini önler. Fakat açık anahtarı görünür coinlerin, özel anahtarları kuantumla çıkarılabildiğinde kuantum kapasitesine ilk ulaşan kişi veya kurumlara aktarılmasına izin verir. Müdahale etmemek, sonuçları bakımından tarafsız kalmak anlamına gelmez.
- **Eski harcama yollarını dondurmak:** Kuantum hırsızlığını önleyebilir ve göç için güçlü bir teşvik kurar. Buna karşılık taşınamayan gerçek sahiplerin harcama koşullarını geriye dönük olarak geçersiz kılar. Belirli adresleri kara listeye almaktan farklı olarak bütün bir betik türünü devre dışı bırakmak daha nesneldir; yine de etkilediği sahipler açısından mülkiyet ihlali olabilir.
- **Harcamayı yavaşlatmak:** Hourglass benzeri öneriler, eski çıktıların piyasaya hızla çıkmasını sınırlamayı amaçlar. Ancak gerçek sahip ile kuantum saldırganı arasında uzun bir yarış kurabilir ve madenciler için yeni gelir imkânları yaratabilir.
- **Kurtarma ispatlarına izin vermek:** Tohum, türetme yolu veya önceden yapılmış taahhütler gibi ek bilgilerle gerçek sahipliği kanıtlamayı dener. Mülkiyet kaybını azaltır ama her tarihsel cüzdanı kapsayamaz; ispat maliyeti, gizlilik ve yeni kriptografik varsayımlar da ekler.

QSB ve PQB bu listeye beşinci bir seçenek gibi görünse de aslında ilk dördünden önce devreye giren bir **gönüllü korunma aracı**. Kalan coinlere ne olacağını belirlemez.

## Lopp ve Alden: İki farklı mülkiyet anlayışı

Jameson Lopp, [“Against Allowing Quantum Recovery of Bitcoin”](https://blog.lopp.net/against-quantum-recovery-of-bitcoin/) yazısında imzanın amacına odaklanıyor. İmza, yalnızca matematiksel olarak doğrulanan bir veri değil, coinin gerçek sahibinin harcama yetkisini kanıtlama aracıdır. Kuantum saldırganı ile gerçek sahip geçerli imzalar üretebildiğinde eski kuralı sürdürmek, mülkiyet düzenini korumak yerine bozulmuş bir doğrulama yöntemini sürdürmek olur. Lopp ayrıca kesin bir tarihin cüzdanları, borsaları ve saklama kuruluşlarını harekete geçireceğini savunuyor.

Lyn Alden ise [karşı görüşün güçlü bir savunusunda](https://x.com/LynAldenContact/status/2128654530292154746) ekonomik felaket anlatısının abartılabileceğini söylüyor. Arzın yaklaşık %5’ine karşılık gelen Satoshi coinlerinin satılması elbette sert bir şok olabilir; fakat bunun Bitcoin’i sıfırlayıp sıfırlamayacağı saldırının zamanına, hızına, piyasanın büyüklüğüne ve saldırganın satış davranışına bağlıdır. Alden ayrıca fiyatı korumak amacıyla coin dondurmayı kolektif bir yönetişim kararı olarak eleştiriyor; uzun bir ertelemenin, coinlerine hâlâ erişebilen sahiplerin zararını azaltacağını kabul etmekle birlikte bu yaklaşımı da sorunlu buluyor. Aktif sahiplerin kıtlık kazancı nedeniyle çıkar çatışması yaşayabileceği gözlemi ise Lopp’un Eylül 2026 değerlendirmesinde yer alıyor.

Alden’in kuantum kurtarmayı “ikinci bir proof-of-work dönemi” olarak nitelendirmesi ise ancak sınırlı bir benzetme. Bitcoin madenciliği protokolün tanıdığı bir güvenlik hizmeti üretir ve ödülü kurallarla verilir. Başkasının özel anahtarını bulmak pahalı bir iş olabilir; fakat maliyetli olması ona sahiplik veya meşruiyet kazandırmaz. Madencilik ile anahtar kırma arasındaki fark işin pahalı olup olmamasında değil, ne için yapıldığında ve protokolün bu işe bir hak tanıyıp tanımadığındadır.

Lopp’un “kuantumla geri kazanılan coinler herkesten hırsızlıktır” ifadesi de iki şeyi ayırmayı gerektirir. Açık bir sahibin coininin alınması doğrudan mülkiyet ihlalidir; diğer sahiplerin beklediği kıtlığın azalması ise ayrı bir fiyat etkisidir. Bitcoin sahipliği, başkalarının kayıp coinlerinin sonsuza kadar kayıp kalacağına dair ayrıca bir hak vermez.

Lopp’un daha kapsamlı [Eylül 2026 değerlendirmesi](https://blog.lopp.net/bitcoin-quantum-migration-debate/), tartışmayı “dondur ya da dondurma” ikiliğinden çıkarıp daha iyi bir çerçeveye taşıyor: Eski imza gerçek sahibi saldırgandan ayıramadığında, toplam mülkiyet ihlalini en aza indiren kural ve kurtarma yolları nasıl kurulur? Bu çerçevede dondurma, fiyatı veya mevcut sahiplerin kıtlık kazancını korumak için değil, ancak bozulmuş kimlik doğrulamanın yol açacağı daha büyük kaybı önlemek için savunulabilir.

## Zucco’nun uyarısı: Aciliyet de bir yönetişim sorunu

Giacomo Zucco, [“Two Weeks to Flatten the Elliptic Curve”](https://www.giacomozucco.com/two-weeks-to-flatten-the-elliptic-curve/) yazısında başka bir noktayı merkeze alıyor: Acil durumu kim ilan ediyor ve hangi yeni kriptografik varsayımlara geçmemiz isteniyor? Zucco, kuantum bilgisayarların yakın tehdit oluşturduğundan şüphe ediyor; güvenlik şirketlerinin, bulut sağlayıcılarının ve devlet kurumlarının aceleci göçten çıkarı olabileceğini söylüyor. Ona göre panik, yalnızca coin dondurmak için değil, yeni protokol özelliklerini ve standartları yeterince incelenmeden dayatmak için de kullanılabilir.

Bu uyarı ile kuantum tehdidinin matematiği birbirini geçersiz kılmaz. Bir güvenlik ürünü satıcısının korkudan fayda görmesi, Shor algoritmasını yanlışlamaz. Gerçek ve uzun vadeli bir kırılganlık ile abartılı veya çıkar amaçlı bir aciliyet anlatısı aynı anda var olabilir. Ayrıca “post-kuantum” tek bir güvenlik varsayımı değildir: Kafes tabanlı sistemler ile hash temelli imzalar farklı araştırma ve uygulama riskleri taşır. “NIST standardı” etiketi, Bitcoin için ayrı teknik değerlendirme ihtiyacını ortadan kaldırmaz.

Zucco’nun uyarısından hareketle şu ihtiyatlı sıra savunulabilir: Önce araştırma, gönüllü korunma ve bağımsız denetim; sonra standart göç araçları; zorlayıcı son tarihler ise ancak açık ve incelenebilir bir tehdit ile kapsamlı kurtarma yollarından sonra. Bu sıra, bugün hazırlık yapmanın gereksiz olduğu anlamına gelmiyor.

## Ratcliff: Geleceğin saldırısını bugünkü Bitcoin’e karşı kurmak

John W. Ratcliff, [aynı panik dalgasına verdiği cevapta](https://x.com/jratcliff/status/2128562898108829880) başka bir eksikliği işaret ediyor: Saldırı teknolojisinin gelişeceğini varsayarken savunma teknolojisini sabit bırakmak ciddi bir tehdit analizi değildir. Geleceğin yapay zekâ veya kuantum kapasitesini bugünkü Bitcoin’e saldırırken hayal etmek, açık kaynak geliştiricilerinin, kriptografların ve cüzdan ekiplerinin aynı sürede yeni savunmalar üretebileceğini dışarıda bırakır.

Bu, tehdidi küçümsemek için değil, savunma kapasitesini de hesaba katmak için önemli bir düzeltme. Bitcoin yavaş ve ihtiyatlı değişen bir yazılım; fakat yavaş değişmesi değiştirilemez olduğu anlamına gelmiyor. Yeni çıktı türleri, kurtarma ispatları, daha iyi cüzdanlar ve yapay zekâ destekli kod denetimi aynı savunma cephesinin parçaları. Ratcliff’in perspektifi iki uca da karşı çıkıyor: “Hiçbir şey yapamayız, derhal her şeyi değiştirmeliyiz” aceleciliği ile “saldırı hiçbir zaman gelmez” rahatlığı arasında, incelenerek ve gerektiğinde harekete geçerek ilerleyen açık kaynak savunması var.

## Bugün ne yapmalı?

Sıradan kullanıcıların panikle coinlerini bilmedikleri bir “kuantum kasasına” göndermesi gerekmiyor. QSB ve PQB’nin varlığı, bu araçların herkes için denetlenmiş ürünler hâline geldiği anlamına gelmiyor. Küçük denemeler ile büyük birikimleri yeni ve karmaşık bir harcama düzenine emanet etmek arasında büyük fark var.

Bugün yapılabilecek makul hazırlıklar şunlar:

- Adresleri yeniden kullanmamak ve açık anahtarın gereksiz yere zincirde görünmesini azaltmak.
- Tohum ve anahtar yedeklerini güncel, erişilebilir ve güvenli tutmak; miras ve emanet planlarını gözden geçirmek.
- Kullanılan cüzdanın post-kuantum çalışmalarını takip etmek ve gerçek bir göç başladığında yalnızca doğrulanmış araçları kullanmak.
- “Kuantum kurtarma” vaadiyle tohum, özel anahtar veya cüzdan dosyası isteyen kişilere kesinlikle bilgi vermemek.
- Kurumlar ve büyük saklama hizmetleri için açık anahtarları görünür UTXO’ların envanterini çıkarmak ve taşıma prosedürlerini önceden test etmek.

Protokol düzeyinde ise tartışılması gereken ölçütler açık: Bağımsız incelenmiş bir çıktı türü var mı? Cüzdan ve donanım desteği ne kadar yaygın? Göç için gerçekçi süre ne kadar? Kurtarma ispatları hangi sahipleri dışarıda bırakıyor? Dışarıda kalanlar için önerilen sonuç açıkça “dondurma” olarak yazılmış mı? Bu karar tek bir aktöre ait değildir: geliştiriciler kodu yazar, madenciler etkinleştirme ve blok üretiminde rol oynar, borsalar ve diğer ekonomik aktörler zincirin kullanımını etkiler; düğüm çalıştıran kullanıcılar ise hangi kuralları doğrulayacaklarını seçer. Bir zincirin ekonomik olarak baskın hâle gelmesi, kalan sahiplere yapılan işlemin adil olduğunu kanıtlamaz.

Kuantum göçünün teknik kısmı yeni imzalar üretmekten ibaret değil. Asıl zorluk, eski imzanın artık sahibi saldırgandan ayırt edemediği noktada mülkiyeti nasıl koruyacağımız. Gönüllü göç yollarını ve kurtarma ispatlarını ne kadar genişletirsek, bu soruyu sert bir “dondurma ya da çalınma” kararına dönüşmeden cevaplama imkânımız o kadar artar.

---

### Kaynaklar ve ileri okuma

- [BIP-360: Pay to Merkle Root](https://bips.dev/360/)
- [BIP-361: Post Quantum Migration and Legacy Signature Sunset](https://bips.dev/361/)
- [Jameson Lopp — Against Allowing Quantum Recovery of Bitcoin](https://blog.lopp.net/against-quantum-recovery-of-bitcoin/)
- [Jameson Lopp — Bitcoin’s Quantum Migration Debate](https://blog.lopp.net/bitcoin-quantum-migration-debate/)
- [Lyn Alden — Dondurmama lehindeki savunu](https://x.com/LynAldenContact/status/2128654530292154746)
- [Giacomo Zucco — Two Weeks to Flatten the Elliptic Curve](https://www.giacomozucco.com/two-weeks-to-flatten-the-elliptic-curve/)
- [John W. Ratcliff — Saldırı ve savunma teknolojileri üzerine](https://x.com/jratcliff/status/2128562898108829880)
- [PQB Explorer — How it works](https://pqbexplorer.com/how-it-works)

*Kur notu: 4 Aralık 2026, 1 USD ≈ 50,97 TL.*
