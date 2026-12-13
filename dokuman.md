# Açık kaynak araçlarla custom IC tasarımı: sıfırdan üretime

Aralık 2026

## Bu döküman nasıl okunur

Bu döküman, hiç çip tasarlamamış birini kendi tasarladığı entegre devreyi (IC) üretip eline alacak ve test edecek seviyeye getirmek için yazıldı. Baştan sona sırayla okunduğunda önce kavramları, sonra araçları, sonra tasarım akışını, en sonda da üretim, paketleme ve testi öğretir.

**Kime hitap eder:** Gömülü yazılım, elektronik veya FPGA geçmişi olan biri en hızlı ilerler. Hiç geçmişi olmayan biri de Bölüm 1–4'ü dikkatle okuyarak takip edebilir. Her yeni terim ilk geçtiği yerde tanımlanır; hepsi Bölüm 1'deki sözlükte toplanmıştır.

**Dökümandaki işaretler:**

- **Ücretsiz** = açık kaynak veya bedava kullanılabilen araç/hizmet.
- **Ücretli** = ticari lisans, abonelik veya üretim bedeli gerektiren araç/hizmet.
- Fiyatlar ve takvimler Aralık 2026 itibarıyla geçerlidir; üretim servislerinin fiyatları her shuttle'da değişebilir, sipariş öncesi resmi sayfadan doğrulanmalıdır.

### Bölüm haritası

| Bölüm | Ne öğreneceksin | Seviye |
| --- | --- | --- |
| 1. Temel kavramlar ve sözlük | Çip dünyasının dilini: PDK, node, tapeout, GDSII, DRC, LVS… | Başlangıç |
| 2. Çip fiziksel olarak nasıl üretilir | Wafer'dan pakete fabrikada ne olduğu | Başlangıç |
| 3. Tasarım türleri | Dijital, analog, mixed-signal, RF; FPGA mı ASIC mi | Başlangıç |
| 4. Ön bilgi temeli | Hangi bilgileri, hangi kaynaklardan öğrenmen gerektiği | Başlangıç |
| 5. Çalışma ortamı kurulumu | Bilgisayar, işletim sistemi, araçların kurulumu | Başlangıç–Orta |
| 6. Dijital tasarım akışı | Spesifikasyondan üretim dosyasına 15 adım | Orta |
| 7. Analog/mixed-signal akış | Transistör seviyesinde tasarım | Orta–İleri |
| 8. Ücretsiz araçlar kataloğu | Açık kaynak EDA araçlarının tamamı | Referans |
| 9. Ücretli araçlar kataloğu | Cadence, Synopsys, Siemens ve diğerleri; akademik erişim | Referans |
| 10. PDK'lar | Hangi fabrikanın hangi teknolojisi açık, hangisi ticari | Referans |
| 11. Hazır IP blokları | İşlemci, bellek, arayüz bloklarını sıfırdan yazmamak | Orta |
| 12. Üretim | Nerede, nasıl, ne kadara, ne kadar sürede | Tüm seviyeler |
| 13. Paketleme, test, bring-up | Çip geldikten sonra ne yapılır | Orta |
| 14. Uygulamalı ilk proje | Tiny Tapeout'a adım adım ilk çip | Başlangıç–Orta |
| 15. Yapay zeka destekli tasarım | LLM'lerin nerede işe yaradığı, nerede yaramadığı | Tüm seviyeler |
| 16. Türkiye'den erişim | Gönderim, ödeme, ihracat kontrolü, yerel imkânlar | Tüm seviyeler |
| 17. İleri seviye konular | DFT, düşük güç, formal, chiplet, güvenlik | İleri |
| 18. Öğrenme yol haritası | Aşama aşama ne zaman ne öğrenilir | Tüm seviyeler |
| 19. Kaynaklar | Bağlantılar | Referans |

### Yolculuğun özeti

Bir çipin hayatı şu sırayla ilerler:

1. **Fikir ve spesifikasyon:** Çip ne yapacak, kaç pini olacak, hangi frekansta çalışacak?
2. **Tasarım:** Dijital kısım için donanım tanımlama dili (HDL) ile kod yazılır; analog kısım için transistör seviyesinde şematik çizilir.
3. **Doğrulama:** Tasarımın doğru çalıştığı simülasyonla, formal yöntemlerle ve mümkünse FPGA'de kanıtlanır.
4. **Fiziksel tasarım:** Kod, gerçek transistör ve tel geometrisine (layout) dönüştürülür.
5. **Sign-off (son kontrol):** Geometrinin fabrikanın kurallarına uyduğu (DRC), şematikle birebir aynı olduğu (LVS) ve hedef frekansta çalıştığı (STA) kontrol edilir.
6. **Tapeout:** Son dosya (GDSII) fabrikaya ya da bir paylaşımlı üretim servisine gönderilir.
7. **Üretim:** Fabrika wafer'ları üretir; bu genellikle 3–9 ay sürer.
8. **Paketleme ve test:** Çipler kesilir, pakete konur, bir test kartında çalıştırılır (bring-up).

Açık kaynak dünyasının bugün sunduğu şey şudur: bu yolculuğun 1–6. adımları tamamen ücretsiz araçlarla yapılabilir, 7–8. adımlar ise küçük bir tasarım için birkaç yüz euroya satın alınabilir.

## 1. Temel kavramlar ve sözlük

Çip tasarımında karşına çıkacak terimlerin neredeyse tamamı İngilizcedir ve Türkçe kaynaklarda da çoğunlukla İngilizce kullanılır. Bu yüzden aşağıda her terimin İngilizce adı korunmuş, yanına ne olduğu ve neden önemli olduğu yazılmıştır. Terimler, tasarım yolculuğunda karşına çıkış sırasına göre gruplanmıştır.

### 1.1 Temel yapı taşları

| Terim | Anlamı | Neden önemli |
| --- | --- | --- |
| **IC (Integrated Circuit), entegre devre** | Transistör, direnç, kapasitör ve bağlantıların tek bir silisyum parçası üzerinde birlikte üretildiği devre. | Tasarladığın her şeyin nihai hali. |
| **Transistör (MOSFET)** | Gerilimle açılıp kapanan anahtar. Modern çiplerin %99'u CMOS teknolojisinde NMOS ve PMOS transistörlerden oluşur. | Dijital kapıların da analog yükselteçlerin de temel parçası. |
| **CMOS** | NMOS ve PMOS transistörlerin birbirini tamamlayacak şekilde kullanıldığı teknoloji. Durağan halde çok az akım çeker. | Açık PDK'ların hepsi CMOS tabanlıdır. |
| **BiCMOS** | CMOS'a ek olarak bipolar (BJT/HBT) transistörler de içeren teknoloji. | Yüksek frekans ve RF devrelerinde avantaj sağlar (ör. IHP SG13G2). |
| **Die (kalıp)** | Wafer'dan kesilmiş tek bir çip parçası. | Paketlenmeden önceki çıplak çip. |
| **Wafer (pul)** | Üzerinde yüzlerce/binlerce die'ın aynı anda üretildiği yuvarlak silisyum disk; genelde 200 mm veya 300 mm çapında. | Üretim maliyeti wafer başına hesaplanır. |
| **Paket (package)** | Die'ı koruyan ve dış dünyaya pinlerle bağlayan kılıf: QFN, QFP, BGA, DIP vb. | Çipi bir PCB'ye lehimleyebilmenin yolu. |
| **Pad / I/O pad** | Die'ın kenarındaki, paket tellerinin bağlandığı metal alanlar ve bunların arkasındaki koruma/sürücü devreleri. | Dış dünyayla her bağlantı bir pad gerektirir; ESD koruması burada bulunur. |
| **Padframe / padring** | Die'ın etrafını saran pad halkası. | Tam çip tasarımlarında kendin yerleştirirsin; Tiny Tapeout gibi servislerde hazır gelir. |

### 1.2 Teknoloji ve fabrika terimleri

| Terim | Anlamı | Neden önemli |
| --- | --- | --- |
| **Foundry / fab** | Çipleri fiziksel olarak üreten fabrika: TSMC, GlobalFoundries, SkyWater, IHP, X-FAB vb. | Tasarımın hangi fabrikada üretileceği baştan belli olmalıdır. |
| **Process / teknoloji** | Fabrikanın belirli bir üretim tarifi: transistör tipleri, katman sayısı, gerilimler. | Her process'in kendine ait kuralları ve hücre kütüphaneleri vardır. |
| **Node (teknoloji düğümü)** | Process'in kuşağını belirten sayı: 180 nm, 130 nm, 65 nm, 28 nm, 3 nm… Küçüldükçe transistör küçülür, hız artar, maliyet de artar. | Açık PDK'lar 130–180 nm'dedir; modern telefon işlemcileri 3–5 nm'dedir. |
| **PDK (Process Design Kit)** | Fabrikanın tasarımcıya verdiği paket: transistör modelleri (SPICE), tasarım kuralları, katman tanımları, standart hücre kütüphaneleri, I/O hücreleri, doğrulama kural dosyaları. | PDK olmadan tasarım yapılamaz. Normalde gizlilik sözleşmesi (NDA) gerektirir; **açık PDK'lar** herkese açıktır. |
| **Design rules (tasarım kuralları)** | Geometrik kısıtlar: bir metal tel en az kaç nm genişlikte olmalı, iki tel arasında en az ne kadar boşluk olmalı vb. | Kurala uymayan tasarım üretilemez veya çalışmaz. |
| **Metal stack (metal katmanları)** | Transistörlerin üstünde, bağlantıları taşıyan üst üste metal katmanlar (M1, M2, … ). Katmanlar arası geçişlere **via** denir. | Kaç katman olduğu, yönlendirmenin ne kadar kolay olacağını belirler. |
| **Standard cell (standart hücre)** | Önceden tasarlanmış, aynı yükseklikte dijital kapılar: AND, OR, NAND, flip-flop, mux, buffer… | Dijital tasarım bu hücrelerin binlercesinin yan yana dizilmesiyle oluşur. |
| **Standard cell library** | Bir process için hazırlanmış hücre seti; her hücrenin layout'u, zamanlama ve güç bilgisi (Liberty `.lib` dosyası) ve soyut görünümü (LEF) ile birlikte. | Sentez ve yerleştirme araçları bu kütüphaneyi kullanır. |
| **PVT köşeleri (corners)** | Process (üretim sapması), Voltage (gerilim) ve Temperature (sıcaklık) kombinasyonları: ör. yavaş-düşük gerilim-sıcak (SS) ve hızlı-yüksek gerilim-soğuk (FF). | Çip her köşede çalışmalıdır; analiz tüm köşelerde yapılır. |

### 1.3 Tasarım ve dil terimleri

| Terim | Anlamı | Neden önemli |
| --- | --- | --- |
| **HDL (Hardware Description Language)** | Donanımı tarif eden dil. Yazılım dili gibi görünür ama satırlar sırayla değil, aynı anda çalışan devreleri tarif eder. | Dijital tasarımın giriş noktası. |
| **Verilog / SystemVerilog** | En yaygın HDL'ler. SystemVerilog, Verilog'un doğrulama ve tip özellikleriyle genişletilmiş halidir. | Açık kaynak araçların en iyi desteklediği dil Verilog'dur. |
| **VHDL** | Özellikle Avrupa'da ve savunma sanayinde yaygın, daha katı tipli HDL. | Açık kaynak ASIC akışlarında desteği sınırlıdır (GHDL eklentisiyle kullanılabilir). |
| **RTL (Register Transfer Level)** | Devreyi register'lar (flip-flop'lar) ve aralarındaki mantıkla tarif eden soyutlama seviyesi. "RTL yazmak" = HDL ile tasarım yapmak. | Tasarımcının en çok zaman geçirdiği seviye. |
| **HLS (High-Level Synthesis)** | C/C++ veya benzeri yüksek seviye dilden otomatik RTL üretimi. | Algoritma ağırlıklı bloklarda hız kazandırır. |
| **Netlist** | Devrenin hangi hücrelerden oluştuğunu ve bunların birbirine nasıl bağlandığını listeleyen dosya. | Sentezin çıktısı, yerleştirmenin girdisi. |
| **Gate-level netlist** | Standart hücre seviyesinde netlist. | Sentez sonrası simülasyonda kullanılır. |
| **Testbench** | Tasarımı test etmek için yazılmış, girişleri üreten ve çıkışları kontrol eden kod. Üretilmez, sadece simülasyonda çalışır. | Doğrulamanın temeli. |
| **IP (Intellectual Property) blok** | Hazır, tekrar kullanılabilir tasarım bloğu: işlemci çekirdeği, UART, PLL, SRAM vb. | Her şeyi sıfırdan yazmamanı sağlar. |
| **SoC (System on Chip)** | İşlemci, bellek, çevre birimleri ve arayüzlerin tek çipte toplandığı sistem. | Mikrodenetleyiciler birer SoC'dir. |

### 1.4 Akış ve doğrulama terimleri

| Terim | Anlamı | Neden önemli |
| --- | --- | --- |
| **EDA (Electronic Design Automation)** | Çip tasarım yazılımlarının genel adı. | Bu dökümandaki bütün araçlar EDA aracıdır. |
| **Simülasyon** | Tasarımın davranışını bilgisayarda çalıştırarak gözlemlemek. | Hataların %90'ı burada yakalanmalıdır. |
| **Formal doğrulama** | Matematiksel olarak bir özelliğin her durumda doğru olduğunu kanıtlamak. | Simülasyonun kaçırdığı köşe durumları bulur. |
| **Sentez (synthesis)** | RTL'yi standart hücrelerden oluşan netlist'e otomatik dönüştürme. | RTL'den donanıma ilk adım. |
| **Floorplan** | Çip alanının planlanması: die boyutu, blokların yeri, pin ve güç hatlarının konumu. | Kötü floorplan, sonraki her adımı zorlaştırır. |
| **PDN (Power Distribution Network)** | Besleme (VDD) ve toprak (VSS) gerilimini her hücreye taşıyan metal ızgara. | Zayıf PDN gerilim düşümüne (IR drop) ve arızaya yol açar. |
| **Placement (yerleştirme)** | Standart hücrelerin die üzerindeki fiziksel konumunun belirlenmesi. | Tel uzunluklarını ve zamanlamayı belirler. |
| **CTS (Clock Tree Synthesis)** | Saat sinyalini tüm flip-flop'lara aynı anda ulaştıracak tampon ağacının kurulması. | Saat kayması (skew) zamanlamayı bozar. |
| **Routing (yönlendirme)** | Hücreler arası bağlantıların metal katmanlarda gerçek tellere dönüştürülmesi. | Fiziksel tasarımın en ağır hesaplama adımı. |
| **Parasitic extraction (PEX)** | Layout'taki tellerin direnç ve kapasitansının hesaplanması. | Gerçekçi zamanlama ve analog performans için gerekir. |
| **STA (Static Timing Analysis)** | Tüm sinyal yollarının hedef saat frekansında zamanında ulaşıp ulaşmadığının simülasyonsuz kontrolü. | Çipin hangi hızda çalışacağını belirler. |
| **Setup / hold ihlali** | Verinin saat kenarından önce yeterince erken gelmemesi (setup) veya kenardan sonra yeterince kalmaması (hold). | STA'nın yakaladığı iki temel hata türü. |
| **Timing closure** | Tüm zamanlama ihlallerinin giderilmesi süreci. | Sign-off'un ön şartı. |
| **DRC (Design Rule Check)** | Layout'un fabrikanın geometri kurallarına uyup uymadığının kontrolü. | DRC hatası olan tasarım fabrikaya kabul edilmez. |
| **LVS (Layout Versus Schematic)** | Layout'tan çıkarılan devrenin netlist/şematikle birebir aynı olup olmadığının kontrolü. | Yanlış bağlanmış bir teli yakalar. |
| **Antenna kuralları** | Üretim sırasında uzun tellerde biriken yükün transistör kapısına zarar vermesini önleyen kurallar. | Açık akışlar bunları otomatik düzeltmeye çalışır. |
| **Sign-off** | Tasarımın üretime hazır olduğunu onaylayan son kontrollerin (DRC, LVS, STA, güç) tamamı. | Bu aşamadan sonra geri dönüş yoktur. |
| **GDSII / OASIS** | Layout'un tüm katmanlarını geometrik şekiller olarak tutan endüstri standardı dosya formatları. | Fabrikaya gönderilen asıl dosya. |
| **DEF / LEF** | Fiziksel tasarım araçları arasında yerleşim (DEF) ve hücre soyutlarını (LEF) taşıyan metin formatları. | Araçlar arası veri alışverişinde kullanılır. |
| **SPICE** | Transistör seviyesinde analog devre simülasyonu yapan program ailesi ve netlist formatı. | Analog tasarımın temel aracı. |

### 1.5 Üretim ve iş terimleri

| Terim | Anlamı | Neden önemli |
| --- | --- | --- |
| **Tapeout** | Tasarımın son halinin üretim için fabrikaya teslim edilmesi. Adını eski dönemde verilerin manyetik banda yazılmasından alır. | Tasarım sürecinin bitiş çizgisi. |
| **MPW (Multi-Project Wafer)** | Birçok farklı tasarımın aynı wafer'ı paylaştığı üretim modeli. Maske maliyeti katılımcılar arasında bölünür. | Bireyler ve küçük ekipler için tek uygun yol. |
| **Shuttle** | Belirli bir tarihte kapanan ve birlikte üretime giden MPW turu. | Başvurular shuttle son tarihine göre planlanır. |
| **Mask set (maske seti)** | Litografide her katman için kullanılan fotomaskelerin tamamı. İleri node'larda milyonlarca dolara mal olur. | ASIC'in pahalı olmasının ana sebebi. |
| **NRE (Non-Recurring Engineering)** | Bir defalık mühendislik ve kurulum maliyeti (maske, lisans, tasarım emeği). | Adet başı maliyetten ayrı düşünülmelidir. |
| **Yield (verim)** | Üretilen die'ların çalışan oranı. | Büyük die = düşük verim. |
| **Bring-up** | Fabrikadan dönen çipin ilk kez çalıştırılıp test edilmesi. | Tasarımın gerçekten çalışıp çalışmadığını ancak burada öğrenirsin. |
| **Errata / respin** | Çipte bulunan hatalar / hataları düzeltmek için yeniden üretim. | Respin pahalıdır; doğrulamanın önemi buradan gelir. |
| **Tile** | Tiny Tapeout'ta bir tasarıma ayrılan standart boyutlu alan birimi. | Tiny Tapeout'ta fiyat tile sayısına göre belirlenir. |
| **Chip-on-board (COB)** | Die'ın pakete konmadan doğrudan PCB'ye yapıştırılıp tel bağlandığı montaj yöntemi. | Ucuz ve hızlı; açık kaynak shuttle'larda yaygın. |

## 2. Bir çip fiziksel olarak nasıl üretilir

Tasarımcı fabrikaya bir GDSII dosyası verir; fabrika bu dosyadaki her katmanı bir fotomaskeye çevirir ve silisyum üzerine yüzlerce işlem adımıyla katman katman "basar". Bu süreci bilmek, tasarım kurallarının neden var olduğunu anlamanı sağlar.

### 2.1 Wafer'ın hazırlanması

Çok saf silisyum eritilip tek kristal halinde büyütülür (Czochralski yöntemi), sonra ince diskler halinde kesilir ve ayna gibi parlatılır. Açık PDK'ların kullandığı 130–180 nm fabrikalar genellikle 200 mm wafer kullanır; ileri node'lar 300 mm kullanır.

### 2.2 Litografi: deseni aktarmak

1. Wafer'ın üstü ışığa duyarlı bir malzemeyle (fotorezist) kaplanır.
2. Maske üzerindeki desen, ışıkla (130 nm için derin ultraviyole, 3–5 nm için EUV) wafer'a küçültülerek yansıtılır.
3. Işık alan ya da almayan bölgeler banyoyla çözülür; desen fotoreziste geçer.
4. Açıkta kalan bölgelere işlem yapılır: aşındırma (etch), katkılama (iyon implantasyonu) veya malzeme biriktirme (deposition).
5. Fotorezist temizlenir ve bir sonraki katman için döngü tekrarlanır.

Bu döngü bir çipte 20–80 kez tekrarlanır. Her tekrar bir maske gerektirir; maske sayısı ve hassasiyeti maliyetin ana kalemidir.

### 2.3 FEOL ve BEOL

| Aşama | Ne üretilir | Tasarımcı açısından karşılığı |
| --- | --- | --- |
| **FEOL (Front End Of Line)** | Transistörler: kuyular (well), kaynak/akaç bölgeleri, kapı oksidi, polisilisyum kapı | Analog tasarımcının çizdiği transistör geometrisi; dijitalde standart hücrelerin içi |
| **MOL (Middle Of Line)** | Transistörleri ilk metal katmana bağlayan kontaklar | Kontak ve "licon"/"mcon" gibi katman adları |
| **BEOL (Back End Of Line)** | Üst üste metal katmanları (alüminyum veya bakır) ve aralarındaki yalıtkan ile via'lar | Yönlendirmenin (routing) yapıldığı katmanlar; PDN; kalın üst metaller indüktör ve güç hatları için |

Örneğin SkyWater SKY130 sürecinde 1 lokal ara bağlantı katmanı (li) ve 5 metal katmanı vardır; IHP SG13G2'de ise 5 ince ve 2 kalın üst metal katmanı bulunur.

### 2.4 Test, kesim ve paketleme

1. **Wafer testi (probing):** Wafer kesilmeden önce iğneli kartlarla die'lar elektriksel olarak test edilir. Açık kaynak MPW'lerde genelde atlanır.
2. **Kesim (dicing):** Wafer elmas testere veya lazerle die'lara ayrılır.
3. **Die attach ve wire bonding:** Die, paketin içine ya da doğrudan bir PCB'ye (COB) yapıştırılır; pad'ler ince altın veya alüminyum tellerle paket bacaklarına bağlanır.
4. **Kapsülleme:** Die'ın üstü epoksi veya plastikle kapatılır.
5. **Final test:** Paketlenmiş çip test cihazında (ATE) çalıştırılır.

### 2.5 Tasarım kuralları bu süreçten doğar

Litografinin çözünürlüğü sınırlı olduğu için en küçük tel genişliği; iki desenin birbirine karışmaması için en küçük aralık; parlatma (CMP) sırasında yüzeyin düz kalması için metal yoğunluğu (density) kuralları; plazma aşındırmada biriken yük için antenna kuralları vardır. DRC hatası aldığında aslında "bu şekil fabrikada doğru basılamaz" uyarısı alıyorsun demektir.

## 3. Tasarım türleri ve doğru yolu seçmek

İlk karar, ne tür bir devre tasarlayacağın ve bunun gerçekten bir ASIC gerektirip gerektirmediğidir. Dijital tasarım otomasyona en yatkın olandır ve açık kaynak araçlarla başlamak için en doğru yerdir; analog ve RF daha fazla teori ve deneyim ister.

### 3.1 Devre türleri

| Tür | Ne yapar | Örnekler | Nasıl tasarlanır | Zorluk |
| --- | --- | --- | --- | --- |
| **Dijital** | 0 ve 1 ile çalışır; mantık, sayaç, durum makinesi, işlemci | UART, SPI, PWM, RISC-V çekirdeği, kripto hızlandırıcı | HDL ile yazılır, otomatik sentez ve yerleştirme | Başlangıç–Orta |
| **Analog** | Sürekli gerilim/akım değerleriyle çalışır | Op-amp, karşılaştırıcı, referans gerilim, LDO regülatör, sıcaklık sensörü | Transistör seviyesinde şematik, SPICE simülasyonu, elle layout | Orta–İleri |
| **Mixed-signal (karma sinyal)** | Analog ve dijitalin birlikte olduğu devreler | ADC, DAC, PLL, sensör arayüz çipi | Analog bloklar elle, dijital kısım otomatik; sonra birleştirme | İleri |
| **RF (radyo frekansı)** | GHz seviyesinde sinyal işleme | LNA, mikser, osilatör, alıcı-verici | Analog + elektromanyetik simülasyon, indüktör tasarımı | İleri |
| **Güç (power)** | Yüksek akım/gerilim anahtarlama | DC-DC dönüştürücü, motor sürücü, gate driver | Özel yüksek gerilim transistörleri, termal tasarım | İleri |

### 3.2 Tasarım metodolojileri

- **Full-custom (tam özel):** Her transistör ve tel elle çizilir. Analog, RF ve en yüksek performanslı dijital bloklarda kullanılır. Yavaş ama en iyi sonucu verir.
- **Semi-custom / standard-cell tabanlı:** Dijital tasarım standart hücre kütüphanesiyle otomatik üretilir. Bugünkü dijital ASIC'lerin neredeyse tamamı böyle yapılır. Açık kaynak akışların (LibreLane, OpenROAD) yaptığı budur.
- **Gate array / structured ASIC:** Transistörleri önceden üretilmiş, sadece üst metal katmanları kişiye göre yapılan çipler. Maliyeti düşürür; bugün az kullanılır.
- **eFPGA (embedded FPGA):** ASIC içine programlanabilir mantık bloğu gömmek. Açık kaynak FABulous gibi araçlarla mümkündür.

### 3.3 FPGA mı, ASIC mi, mikrodenetleyici mi?

| Kriter | Mikrodenetleyici (MCU) | FPGA | ASIC |
| --- | --- | --- | --- |
| Ne zaman doğru seçim | İş yazılımla çözülebiliyorsa | Paralel/hızlı donanım gerekiyor, adet düşük | Çok yüksek adet, çok düşük güç, analog entegrasyon, maliyet/alan kritik, güvenlik veya IP koruma |
| Bir defalık maliyet (NRE) | Neredeyse sıfır | Neredeyse sıfır | Açık kaynak MPW ile yüzlerce euro; ileri node'da milyonlarca dolar |
| Adet başı maliyet | Düşük | Orta–Yüksek | Yüksek adette en düşük |
| Hata düzeltme | Yazılım güncellemesi | Yeniden programla | Yeniden üretim (aylar) |
| Analog içerebilir mi | Hazır analog çevre birimleri | Çok sınırlı | Evet, istediğin her şey |
| Geliştirme süresi | Günler–haftalar | Haftalar–aylar | Aylar + 3–9 ay üretim |

**Pratik kural:** Yapmak istediğin şeyi önce FPGA'de çalıştır. FPGA'de çalışan bir dijital tasarım, açık kaynak akışta ASIC'e dönüştürülebilir. FPGA aşaması, silisyuma göndermeden önce en ucuz hata ayıklama ortamıdır.

### 3.4 Açık kaynak araçlarla gerçekçi hedefler

Açık PDK'lar 130–180 nm teknolojilerindedir. Bu teknolojilerle tipik olarak şunlar yapılabilir:

- 10–100 MHz civarında çalışan dijital devreler; küçük RISC-V çekirdekleri, özel çevre birimleri, hızlandırıcılar.
- Sensör arayüzleri, düşük hızlı ADC/DAC, referans devreleri, regülatörler.
- IHP SG13G2'nin SiGe HBT transistörleriyle onlarca GHz'e çıkan RF devreleri.
- Eğitim, araştırma, prototip ve küçük seri ürünler.

Yapılamayan şey, modern bir telefon işlemcisi veya GHz'lerde çalışan büyük bir dijital SoC'dir; bunlar ileri node ve ticari araçlar gerektirir.

## 4. Ön bilgi temeli ve öğrenme kaynakları

Dijital çip tasarımına başlamak için dört temel yeterli: dijital mantık, bir HDL (Verilog), Linux komut satırı ve biraz Python. Analog için bunlara ek olarak devre teorisi ve yarı iletken fiziği gerekir. Aşağıdaki kaynakların büyük kısmı ücretsizdir.

### 4.1 Hangi bilgiye neden ihtiyaç var

| Konu | Ne kadar bilmelisin | Neden |
| --- | --- | --- |
| Dijital mantık | Kapılar, Boole cebri, flip-flop, durum makinesi (FSM), sayaç, mux | RTL'nin dili budur |
| Verilog / SystemVerilog | Modül, `always` blokları, blocking/non-blocking atama, parametreler, sentezlenebilir alt küme | Tasarımı bununla yazacaksın |
| Bilgisayar mimarisi | İşlemci boru hattı (pipeline), bellek, veri yolu (bus) | İşlemci veya SoC yapacaksan |
| Linux komut satırı | Dosya işlemleri, `make`, `git`, Docker, metin editörü | Açık kaynak araçların hepsi Linux'ta yaşar |
| Python | Temel betik yazma | cocotb testleri, akış betikleri, veri analizi |
| Tcl (az) | Okuyabilecek kadar | OpenROAD ve birçok EDA aracı Tcl ile yönetilir |
| Elektronik temelleri | Ohm yasası, RC devreleri, kapasitans | Güç, zamanlama ve I/O'yu anlamak için |
| Yarı iletken fiziği ve MOSFET | Eşik gerilimi, doyma bölgesi, küçük sinyal modeli | Analog tasarım için şart; dijitalde temel düzey yeter |
| Analog devre teorisi | Akım aynası, diferansiyel çift, OTA, geri besleme, kararlılık | Analog/mixed-signal yapacaksan |

Gömülü yazılım geçmişin varsa en büyük zihinsel geçiş şudur: HDL'de satırlar sırayla çalışmaz, hepsi aynı anda donanım olarak vardır. Bu fikri oturtmak ilk birkaç haftanın asıl işidir.

### 4.2 Ücretsiz öğrenme kaynakları

**Dijital tasarım ve HDL**

- **HDLBits** (hdlbits.01xz.net): Tarayıcıda çözülen, otomatik değerlendirilen yüzlerce kısa Verilog alıştırması. Verilog öğrenmenin en hızlı yolu.
- **Nand2Tetris** (nand2tetris.org): NAND kapısından bilgisayara kadar her şeyi kendin kurduğun ücretsiz kurs. Mimari sezgisi kazandırır.
- **ZipCPU blogu** (zipcpu.com): Verilog, formal doğrulama ve FPGA tasarımı üzerine derin, pratik yazılar.
- **ChipVerify** (chipverify.com): Verilog/SystemVerilog ve doğrulama için referans niteliğinde örnekler.
- **MIT OpenCourseWare 6.004 ve 6.111 / 6.205:** Dijital sistemler ve FPGA tabanlı tasarım ders notları ve videoları.
- **Matt Venn YouTube kanalı ve Zero to ASIC podcast'i:** Açık kaynak silisyum ekosistemindeki projeler ve röportajlar.

**Açık kaynak ASIC akışı**

- **Tiny Tapeout dökümantasyonu** (tinytapeout.com): Sıfırdan ilk çipe kadar adım adım rehber; Verilog şablonu, analog şablon, test ve PCB bilgileri.
- **LibreLane dökümantasyonu ve öğreticileri** (librelane.readthedocs.io): RTL'den GDSII'ye akışın resmi rehberi.
- **OpenROAD-flow-scripts öğreticileri** (openroad-flow-scripts.readthedocs.io): OpenROAD'u adım adım öğreten resmi öğretici.
- **RESCHIP4EU "Open-Source ASIC Design" kursu:** AB'nin Digital Europe programı desteğiyle hazırlanmış, HLS'den layout'a kadar Yosys, OpenROAD ve OpenLane ile tüm akışı anlatan çevrimiçi kurs ([kaynak](https://digital-skills-jobs.europa.eu/en/learning-space/training-catalogue/open-source-asic-design-reschip4eu)).
- **JKU "KV Open Source IC Design" ders materyalleri** (github.com/iic-jku): Linz Johannes Kepler Üniversitesi'nin açık kaynak araçlarla karma sinyal çip tasarımı dersinin materyalleri.

**Analog ve RF**

- **JKU Analog (Integrated) Circuit Design** (iic-jku.github.io/analog-circuit-design): Harald Pretl ve ekibinin orta seviye MOSFET analog devre tasarımı dersi. Xschem ile şematik, ngspice ile simülasyon ve IHP SG13G2 130 nm teknolojisi kullanılıyor; tüm araçlar IIC-OSIC-TOOLS Docker imajında ([kaynak](https://research.jku.at/en/publications/analog-circuit-design/)). Tamamen ücretsiz ve açık.
- **JKU Radio-Frequency Integrated Circuits:** Aynı ekipten giriş seviyesi RF entegre devre dersi; analog dersinin devamı niteliğinde, Apache-2.0 lisanslı ([kaynak](https://iic-jku.github.io/radio-frequency-integrated-circuits/rfic.pdf)).
- **Behzad Razavi'nin UCLA ders videoları (YouTube):** Analog CMOS tasarımının en bilinen anlatıcısından ücretsiz ders kayıtları.
- **NPTEL (Hindistan) analog ve VLSI dersleri:** Ücretsiz, uzun ve kapsamlı video dersler.

### 4.3 Ücretli kurslar

| Kurs | Kapsam | Not |
| --- | --- | --- |
| **Zero to ASIC Course** (zerotoasiccourse.com), Matt Venn | Temel elektronik bilgisinden MPW'de üretilmiş kendi çipine kadar; video içerik ve pratik projeler. Ayrıca ayrı bir analog kursu var. | Tiny Tapeout bu kurstan doğdu. Güncel fiyat sitede. |
| **Coursera: Introduction to Chip Design with Open-Source EDA Tools** | Magic, OpenROAD ile 3 saatlik giriş | Coursera Plus aboneliğine dahil; kısa bir tanıtım |
| **VLSI System Design (VSD)** kursları | OpenLane/Sky130 ile RTL-GDSII atölyeleri | Hindistan merkezli, sık indirimli |
| **Tiny Tapeout çevrimiçi atölyeleri** | İki günlük "ilk çipini tasarla" atölyeleri | Tarih ve fiyat her dönem duyurulur |
| **Üniversite yüksek lisans dersleri** | Sistematik VLSI eğitimi | Türkiye'de ODTÜ, Bilkent, İTÜ, Sabancı, Koç gibi üniversitelerde VLSI/analog IC dersleri bulunur |

### 4.4 Kitaplar (hepsi ücretli)

**Dijital ve mimari**

- *Digital Design and Computer Architecture, RISC-V Edition* — Sarah Harris, David Harris. Dijital mantıktan RISC-V işlemciye; başlangıç için en iyi kitap.
- *CMOS VLSI Design: A Circuits and Systems Perspective* — Neil Weste, David Harris. VLSI'nin "kutsal kitabı"; transistörden sisteme.
- *Digital Integrated Circuits: A Design Perspective* — Jan Rabaey ve ark. Dijital devrelerin transistör seviyesi.
- *FPGA Prototyping by Verilog Examples / SystemVerilog Examples* — Pong P. Chu. Uygulamalı HDL ve FPGA.
- *SystemVerilog for Verification* — Chris Spear, Greg Tumbush. Doğrulama metodolojisi.
- *Computer Organization and Design RISC-V Edition* — Patterson, Hennessy. Bilgisayar mimarisi temeli.

**Analog ve RF**

- *Design of Analog CMOS Integrated Circuits* — Behzad Razavi. Analog IC tasarımının standart ders kitabı.
- *CMOS Circuit Design, Layout, and Simulation* — R. Jacob Baker. Analog ve dijital layout'a pratik yaklaşım.
- *Analog Integrated Circuit Design* — Tony Chan Carusone, David Johns, Ken Martin.
- *Systematic Design of Analog CMOS Circuits* — Paul Jespers, Boris Murmann. Modern gm/Id tasarım yöntemi.
- *RF Microelectronics* — Behzad Razavi. RF tasarımı.
- *The Art of Analog Layout* — Alan Hastings. Analog layout teknikleri.

### 4.5 Önerilen okuma sırası

1. HDLBits'in ilk yarısı + Harris & Harris'in ilk 5 bölümü (dijital mantık, Verilog).
2. Tiny Tapeout dökümantasyonu baştan sona (akışı genel olarak görmek için).
3. Weste & Harris'ten seçme bölümler (CMOS temelleri, zamanlama, güç).
4. LibreLane ve OpenROAD öğreticileri (fiziksel tasarım).
5. Analog'a geçeceksen: JKU Analog dersi + Razavi kitabı + Razavi videoları.

## 5. Çalışma ortamı kurulumu

En kolay yol, JKU'nun hazırladığı IIC-OSIC-TOOLS konteynerini Docker ile çalıştırmaktır. Bu konteynerde bütün açık kaynak araçlar ve PDK'lar kurulu gelir. GPU gerekmez; iyi bir çok çekirdekli işlemci, yeterli RAM ve SSD yeterlidir.

### 5.1 Donanım

| Bileşen | Minimum | Önerilen | Açıklama |
| --- | --- | --- | --- |
| İşlemci | 4 çekirdek, x86-64 veya ARM64 | 8+ çekirdek | Yerleştirme ve yönlendirme çok çekirdek kullanır |
| RAM | 16 GB | 32–64 GB | Büyük tasarımlarda OpenROAD ve KLayout DRC çok bellek ister |
| Depolama | 50 GB boş SSD | 200 GB+ NVMe SSD | Konteyner için en az 20 GB boş alan gerekir; PDK'lar ve çalıştırma çıktıları hızla büyür |
| GPU | Gerekmez | Gerekmez | Açık kaynak EDA araçları CPU'da çalışır |
| Ekran | Herhangi biri | Geniş veya çift monitör | Layout görüntüleyicileri ve dalga formları için alan rahatlatır |

Tiny Tapeout'a yapılan küçük tasarımlar için bilgisayarın gücü neredeyse önemsizdir: ağır işi GitHub Actions bulutta yapar.

### 5.2 İşletim sistemi

- **Linux (önerilen):** Ubuntu 24.04 LTS veya benzeri. Araçların hepsi önce Linux için geliştirilir.
- **Windows:** WSL2 (Windows içinde Linux) + Docker Desktop. IIC-OSIC-TOOLS'un Windows için `.bat` başlatma betikleri ve PowerShell kurulum betiği vardır.
- **macOS:** Docker Desktop ile çalışır. Apple Silicon (ARM64) Mac'ler doğrudan desteklenir.

### 5.3 Temel araçlar (hepsi ücretsiz)

1. **Git** ve bir **GitHub hesabı:** Tiny Tapeout tasarım teslimi GitHub depoları üzerinden yapılır.
2. **Docker** (veya Podman): Konteyneri çalıştırmak için.
3. **Kod editörü:** VS Code + Verilog eklentileri (Verible, TerosHDL veya "Verilog-HDL/SystemVerilog" eklentisi) sözdizimi renklendirme ve hata gösterimi sağlar.
4. **Python 3.10+:** cocotb testleri ve betikler için.

### 5.4 Seçenek A: IIC-OSIC-TOOLS (önerilen, her şey tek pakette)

IIC-OSIC-TOOLS, açık kaynak analog ve dijital IC tasarımı için tüm araçları tek Docker/Podman konteynerinde toplar; Ubuntu 24.04 LTS tabanlıdır ve x86-64 ile ARM64'ü doğrudan destekler ([kaynak](https://github.com/iic-jku/IIC-OSIC-TOOLS)).

**İçindeki başlıca araçlar:** Yosys, ABC, Icarus Verilog, Verilator, GHDL, cocotb, Xschem, ngspice, Xyce, KLayout, Magic, Netgen, OpenROAD, LibreLane, GTKWave, Surfer ve RF/elektromanyetik araçlar.

**İçindeki PDK'lar:** sky130A, gf180mcuD, ihp-sg13g2, ihp-sg13cmos5l, ics55 (ICsprout 55 nm, yalnızca dijital) ve asap7 (7 nm öğretim amaçlı, üretilemez). PDK değiştirmek için konteyner içinde `sak-pdk <isim>` komutu kullanılır.

**Kurulum adımları:**

1. Docker'ı kur (Linux'ta `docker` paketi, Windows/macOS'ta Docker Desktop).
2. Hızlı kurulum: Linux/macOS'ta terminalde `curl -fsSL https://osic.tools/install.sh | bash`; Windows'ta PowerShell ile `install.ps1`. Alternatif olarak GitHub deposunu `git clone` ile indir.
3. Başlatma betiklerinden birini çalıştır:
   - `start_vnc.sh`: Masaüstünü tarayıcıda açar. Yeni başlayanlar için önerilen yol.
   - `start_x.sh`: Araçların pencerelerini doğrudan kendi masaüstünde (X11) açar.
   - `start_jupyter.sh`: Jupyter not defteri ortamı; analog hesaplar için kullanışlı.
   - `start_shell.sh`: Sadece komut satırı.
4. İlk açılışta yaklaşık 4 GB'lık sıkıştırılmış imaj indirilir; diskte açıldığında daha fazla yer kaplar.
5. Konteynerin içinde `sak-pdk ihp-sg13g2` gibi bir komutla çalışacağın PDK'yı seç.
6. Çalışma dosyalarını konteynerin dışarıyla paylaşılan klasörüne kaydet; konteyner silinse bile dosyaların kalır.

VS Code kullanıyorsan, `hpretl/iic-osic-tools-devcontainer` imajıyla "Dev Container" olarak da açabilirsin.

### 5.5 Seçenek B: LibreLane'i doğrudan kurmak

Sadece dijital akış lazımsa LibreLane'i tek başına kurabilirsin. Resmi kurulum yolları Nix tabanlı kurulum (Windows 10+, macOS 15+, Linux), AppImage (Windows 10+, Linux), Docker tabanlı kurulum ve elle kurulumdur ([kaynak](https://librelane.readthedocs.io/en/latest/getting_started/index.html)). Python paketi olarak PyPI'da da yayımlanır.

Kurulumdan sonra doğrulama ve ilk çalıştırma (IHP dökümantasyonundaki örnek):

```bash
librelane --smoke-test
librelane --pdk ihp-sg13g2 config.yaml
```

LibreLane, PDK'ları **Ciel** adlı PDK yöneticisiyle otomatik indirir ve `~/.ciel/` altında saklar; ilk indirme 10–15 dakika sürebilir ([kaynak](https://ihp-open-pdk-docs.readthedocs.io/en/latest/digital/librelane_setup.html)).

### 5.6 Seçenek C: FPGA ve simülasyon için OSS CAD Suite

YosysHQ'nun **OSS CAD Suite** paketi; Yosys, nextpnr (FPGA yerleştirme), Icarus Verilog, Verilator, GTKWave, SymbiYosys ve FPGA programlama araçlarını tek bir indirilebilir arşivde sunar. Linux, macOS ve Windows için her gün güncellenen derlemeler vardır. FPGA ile prototip yapacaksan bu paketi ayrıca kur.

### 5.7 Hiç kurulum yapmadan başlamak

- **Tiny Tapeout + GitHub Actions:** Verilog dosyalarını şablon depoya yüklersin, GDSII'yi GitHub'ın sunucuları üretir. Yalnızca tarayıcı ve GitHub hesabı yeter.
- **Wokwi:** Tiny Tapeout'un desteklediği tarayıcı tabanlı mantık devresi çizim aracı. HDL bilmeden kapılarla ilk tasarımını yapabilirsin.
- **GitHub Codespaces:** Bulutta çalışan bir VS Code ortamı; ücretsiz kullanım kotası vardır.

### 5.8 Kurulum sonrası kontrol listesi

- [ ] `docker run hello-world` çalışıyor.
- [ ] IIC-OSIC-TOOLS masaüstü açılıyor, `klayout`, `xschem` ve `magic` pencereleri görünüyor.
- [ ] `yosys -V`, `verilator --version`, `openroad -version` sürüm yazdırıyor.
- [ ] `librelane --smoke-test` başarıyla bitiyor.
- [ ] GitHub hesabın hazır, `git` kullanıcı adın ve e-postan ayarlı.

## 6. Dijital tasarım akışı adım adım

Dijital bir çip 15 adımda spesifikasyondan GDSII dosyasına ulaşır. 1–6. adımlar **front-end** (mantıksal tasarım ve doğrulama), 7–15. adımlar **back-end** (fiziksel tasarım ve sign-off) olarak adlandırılır. Açık kaynak dünyasında 7–15. adımların hepsini LibreLane tek komutla otomatik çalıştırır; yine de her adımın ne yaptığını bilmek, hata çıktığında nereye bakacağını bilmek demektir.

Her adımda üç şey yazıyor: ne yapılır, hangi araçla yapılır (ücretsiz / ücretli karşılığı) ve çıktısı nedir.

![Dijital tasarım akışı: 15 adım, front-end ve back-end](images/dijital-akis.png)

Simülasyonda bulunan her hata RTL'ye geri döndürür; back-end'de zamanlama veya DRC hatası çıkarsa ayarlar düzeltilip akış yeniden çalıştırılır.

### Front-end: mantıksal tasarım ve doğrulama

**Adım 1 — Spesifikasyon**

Çipin ne yapacağı yazılı hale getirilir: işlev, giriş/çıkış pinleri ve protokolleri, saat frekansı, güç hedefi, alan sınırı, reset davranışı. Tiny Tapeout'ta sınırlar hazırdır: 8 giriş, 8 çıkış, 8 çift yönlü pin, saat ve reset.

- Araç: Metin dosyası, Markdown, çizim aracı (draw.io, Excalidraw). Dalga formu çizimi için **WaveDrom** (ücretsiz).
- Çıktı: Spesifikasyon belgesi, pin tablosu, zamanlama diyagramları.
- Dikkat: Spesifikasyon belirsizse, doğrulama neyi kontrol edeceğini bilemez. Her özellik test edilebilir bir cümle olmalıdır.

**Adım 2 — Mimari tasarım**

Sistem bloklara bölünür: veri yolu, kontrol birimi, register haritası, saat alanları (clock domain), bellek ihtiyacı. Hangi blokların hazır IP olarak alınacağına karar verilir.

- Araç: Blok diyagramı, register haritası için **PeakRDL / SystemRDL** (ücretsiz) gibi araçlar register tanımından otomatik RTL ve belge üretir.
- Çıktı: Blok diyagramı, arayüz tanımları, register haritası.

**Adım 3 — RTL yazımı**

Her blok Verilog/SystemVerilog ile yazılır. Yalnızca **sentezlenebilir** yapılar kullanılır: `#10` gibi gecikmeler, `initial` blokları ve dosya işlemleri donanıma dönüşmez.

- Ücretsiz araçlar: Herhangi bir editör + **Verible** (biçimlendirme ve lint), **Verilator --lint-only**, **Slang** (SystemVerilog ön işleyici/denetleyici). Alternatif diller: **Amaranth** (Python), **Chisel** (Scala), **SpinalHDL** (Scala), **Clash** (Haskell), **Google XLS** (HLS). Hepsi sonunda Verilog üretir.
- Ücretli karşılığı: Synopsys **SpyGlass**, Siemens **Questa Lint**, Cadence **JasperGold Superlint** (gelişmiş lint ve CDC analizi).
- Çıktı: `.v` / `.sv` dosyaları.
- Dikkat: Kombinasyonel döngüler, eksik `else` yüzünden oluşan latch'ler ve birden fazla saat alanı arasında senkronize edilmemiş sinyaller en sık hatalardır.

**Adım 4 — Fonksiyonel simülasyon**

Testbench ile tasarımın davranışı simüle edilir; çıkışlar beklenen değerlerle otomatik karşılaştırılır. Hedef, spesifikasyondaki her özelliğin bir testle kapsanmasıdır.

- Ücretsiz araçlar: **Icarus Verilog** (basit, hızlı başlangıç), **Verilator** (çok hızlı, C++'a derler), **cocotb** (testbench'i Python ile yazmak), **GTKWave** veya **Surfer** (dalga formu görüntüleme). UVM benzeri metodoloji için **pyuvm**.
- Ücretli karşılığı: Synopsys **VCS** + **Verdi**, Cadence **Xcelium** + **SimVision**, Siemens **Questa** (tam SystemVerilog/UVM desteği, kapsama analizi).
- Çıktı: Geçen/kalan test raporu, dalga formları (`.vcd`/`.fst`), kod kapsama raporu.

**Adım 5 — Formal doğrulama (önerilir)**

Tasarıma "bu FIFO asla taşmaz" gibi özellikler (assertion) eklenir; araç bunların her durumda doğru olduğunu matematiksel olarak kanıtlar ya da bozan bir örnek gösterir.

- Ücretsiz araçlar: **SymbiYosys (SBY)** + Yosys + SMT çözücüler (Yices, Boolector, Bitwuzla).
- Ücretli karşılığı: Cadence **JasperGold**, Synopsys **VC Formal**, Siemens **Questa Formal**.
- Çıktı: Kanıt raporu veya hatayı gösteren dalga formu.

**Adım 6 — FPGA prototipi (önerilir)**

Aynı RTL bir FPGA kartına yüklenip gerçek donanımda, gerçek hızda ve gerçek çevre birimleriyle denenir. Simülasyonda görülmeyen arayüz hataları burada çıkar.

- Ücretsiz araçlar: **Yosys + nextpnr + Project IceStorm/Trellis/Apicula** (Lattice iCE40, ECP5 ve Gowin FPGA'ları için tamamen açık akış). Uygun kartlar: iCEBreaker, ULX3S, OrangeCrab, Tang Nano serisi, Tiny Tapeout demo kartı ile uyumlu FPGA kartları.
- Ücretli karşılığı: AMD **Vivado** (Xilinx), Intel/Altera **Quartus** (ücretsiz sürümleri de vardır ama açık kaynak değildir).
- Çıktı: Çalışan bir donanım prototipi.

### Back-end: fiziksel tasarım ve sign-off

**Adım 7 — Lojik sentez**

RTL, seçilen PDK'nın standart hücre kütüphanesine (ör. `sky130_fd_sc_hd`, `sg13g2_stdcell`) eşlenir. Araç mantığı sadeleştirir ve zamanlama/alan hedeflerine göre hücre seçer.

- Ücretsiz araç: **Yosys** + **ABC**.
- Ücretli karşılığı: Synopsys **Design Compiler** / **Fusion Compiler**, Cadence **Genus**.
- Girdi: RTL + Liberty (`.lib`) zamanlama dosyaları + kullanıcı kısıtları (SDC: saat periyodu, giriş/çıkış gecikmeleri).
- Çıktı: Gate-level netlist, alan ve hücre sayısı raporu.
- Dikkat: Sentez uyarılarını oku. "Sinyal kullanılmıyor, siliniyor" uyarısı çoğu zaman bir bağlantı hatasının işaretidir.

**Adım 8 — Floorplan**

Die boyutu ve çekirdek alanı belirlenir, hücre sıraları (row) oluşturulur, giriş/çıkış pinleri kenara yerleştirilir, varsa SRAM gibi büyük makro bloklar konumlandırılır. **Utilization** (hücrelerin kapladığı alan oranı) tipik olarak %40–70 arasında tutulur.

- Ücretsiz araç: **OpenROAD** (LibreLane içinde otomatik).
- Ücretli karşılığı: Cadence **Innovus**, Synopsys **IC Compiler II** / **Fusion Compiler**, Siemens **Aprisa**.

**Adım 9 — Güç dağıtım ağı (PDN)**

VDD ve VSS için üst metal katmanlarda ızgara (grid), hücre sıralarında ince ray (rail) oluşturulur. Amaç her hücreye yeterli akımı düşük gerilim kaybıyla ulaştırmaktır.

- Ücretsiz araç: **OpenROAD (pdngen)**; IR drop analizi için OpenROAD'un **PDNSim** modülü.
- Ücretli karşılığı: Ansys **RedHawk-SC** (2025'ten beri Synopsys bünyesinde), Cadence **Voltus**.

**Adım 10 — Yerleştirme (placement)**

Önce **global placement** hücreleri yaklaşık konumlara dağıtır, sonra **detailed placement** hücreleri sıralara, çakışmasız ve kurallara uygun şekilde oturtur. Uzun teller için tampon (buffer) eklenir, zamanlama iyileştirmesi yapılır.

- Ücretsiz araç: **OpenROAD** (RePlAce, OpenDP, Resizer modülleri).

**Adım 11 — Saat ağacı sentezi (CTS)**

Saat sinyali binlerce flip-flop'a aynı anda ulaşacak şekilde tamponlardan oluşan bir ağaçla dağıtılır. Amaç skew'ü (saat varış zamanları arasındaki fark) ve gecikmeyi küçük tutmaktır. CTS sonrası hold ihlalleri düzeltilir.

- Ücretsiz araç: **OpenROAD (TritonCTS)**.

**Adım 12 — Yönlendirme (routing)**

Önce **global routing** her bağlantının hangi bölgelerden geçeceğini planlar, sonra **detailed routing** gerçek metal şerit ve via'ları çizer. Bu adımda antenna ihlalleri için diyot eklenir; boş alanlar "fill" hücreleriyle doldurulur.

- Ücretsiz araç: **OpenROAD (FastRoute, TritonRoute)**.
- Dikkat: Routing "congestion" (sıkışıklık) hatası alırsan die'ı büyüt veya utilization'ı düşür.

**Adım 13 — Parazitik çıkarım ve statik zamanlama analizi (STA)**

Yönlendirilmiş tellerin direnç ve kapasitansı hesaplanır (SPEF dosyası), sonra tüm yollar tüm PVT köşelerinde setup ve hold için kontrol edilir. Negatif **slack** (pay) varsa tasarım o frekansta çalışmaz.

- Ücretsiz araçlar: **OpenRCX** (OpenROAD içinde parazitik çıkarım), **OpenSTA** (zamanlama analizi).
- Ücretli karşılığı: Synopsys **PrimeTime** + **StarRC**, Cadence **Tempus** + **Quantus**. Endüstride sign-off standardı PrimeTime'dır.
- Çıktı: Zamanlama raporu; en kötü yol (critical path) ve ulaşılabilir maksimum frekans.

**Adım 14 — Fiziksel doğrulama: DRC, LVS, antenna**

GDSII üzerinde fabrika kuralları kontrol edilir (DRC), layout'tan çıkarılan devre netlist ile karşılaştırılır (LVS), antenna ve yoğunluk kuralları denetlenir.

- Ücretsiz araçlar: **Magic** (DRC, çıkarım), **KLayout** (DRC, LVS, görüntüleme), **Netgen** (LVS).
- Ücretli karşılığı: Siemens **Calibre** (endüstri standardı sign-off), Synopsys **IC Validator**, Cadence **Pegasus**.
- Çıktı: Sıfır hatalı DRC ve "eşleşti" diyen LVS raporu. **Hatalı tasarım shuttle'a kabul edilmez.**

**Adım 15 — Sign-off ve teslim (tapeout)**

Tüm raporlar temizdir: DRC = 0, LVS eşleşiyor, STA tüm köşelerde pozitif slack, güç analizi uygun. Son GDSII ve gerekli belgeler (pin listesi, test bilgisi) üretim servisine yüklenir. Gate-level simülasyon (sentez sonrası netlist'i SDF gecikme dosyasıyla tekrar simüle etmek) son güvence olarak önerilir.

- Çıktı: `çip_adı.gds` + raporlar + shuttle'ın istediği formlar.

### LibreLane bu adımları nasıl birleştirir

LibreLane, RTL'den GDSII'ye kadar olan adımları yalnızca açık kaynak EDA araçlarıyla otomatik çalıştıran bir ASIC akışıdır. Mantık sentezi için Yosys'i; floorplan, yerleştirme, saat ağacı, yönlendirme ve zamanlama için OpenROAD'u; GDSII çıkışı ve DRC için Magic ile KLayout'u; LVS için Netgen'i çağırır ([kaynak](https://www.issoh.co.jp/md/tech/10733)).

Tipik bir LibreLane yapılandırması (`config.yaml`) şu bilgileri içerir:

```yaml
DESIGN_NAME: my_counter
VERILOG_FILES: dir::src/*.v
CLOCK_PORT: clk
CLOCK_PERIOD: 20        # nanosaniye; 20 ns = 50 MHz
FP_CORE_UTIL: 50        # yüzde olarak hücre doluluk hedefi
```

Çalıştırdıktan sonra `runs/<tarih>/` klasöründe her adımın ayrı alt klasörü, raporları ve son GDSII bulunur. Sonucu KLayout veya OpenROAD GUI ile açıp görsel olarak inceleyebilirsin.

### En sık hatalar ve çözümleri

| Belirti | Muhtemel sebep | Çözüm |
| --- | --- | --- |
| Setup ihlali (negatif slack) | Saat periyodu çok kısa veya kritik yol çok uzun | Periyodu artır, kritik yola pipeline register'ı ekle |
| Hold ihlali | CTS sonrası çok kısa yollar | Akışın hold düzeltmesini aç, gerekirse tampon ekle |
| Routing congestion | Hücreler çok sıkışık | Utilization'ı düşür veya die'ı büyüt |
| DRC hataları | Elle eklenen geometri veya makro yerleşimi | KLayout'ta hatayı bul, makro aralığını artır |
| LVS uyuşmazlığı | Bağlanmamış pin, kısa devre, güç pini eksik | Netgen raporundaki ilk uyuşmazlığa odaklan |
| Sentezde tasarımın büyük kısmı silinmiş | Çıkışa bağlanmayan mantık optimize edilip atılmış | Bağlantıları ve üst modülü kontrol et |

## 7. Analog ve mixed-signal tasarım akışı adım adım

Analog tasarımda otomasyon azdır: transistörlerin boyutlarını tasarımcı hesaplar, şematik elle çizilir, layout elle yapılır. Açık kaynak tarafta bu akış Xschem, ngspice, Magic/KLayout ve Netgen ile tamamen yapılabilir; IHP'nin AMS (analog mixed-signal) çip şablonu da baştan sona hazır bir örnek sunar.

### 7.1 Adımlar

**Adım 1 — Spesifikasyon**

Sayısal hedefler yazılır: kazanç (dB), bant genişliği (Hz), gürültü, güç tüketimi (µW/mW), besleme gerilimi, çıkış salınım aralığı, sıcaklık aralığı. Bir ADC için çözünürlük (bit) ve örnekleme hızı eklenir.

**Adım 2 — Topoloji seçimi ve elle hesap**

Hedefe uygun devre yapısı seçilir (ör. iki katlı Miller OTA, katlanmış kaskod). Transistör boyutları (W/L) hesaplanır. Modern yöntem **gm/Id metodolojisidir**: PDK'nın transistörleri bir kez karakterize edilip tablolar çıkarılır, boyutlandırma bu tablolardan yapılır.

- Ücretsiz araçlar: **Jupyter + Python**, **pygmid** (gm/Id tabloları ve hesap kütüphanesi).
- Ücretli karşılığı: MATLAB; Cadence/Synopsys ortamlarının kendi hesap araçları.

**Adım 3 — Şematik girişi**

Devre, PDK'nın transistör sembolleriyle çizilir; test devresi (testbench) ayrı bir şematik olarak hazırlanır.

- Ücretsiz araç: **Xschem** (açık PDK'ların hepsi için sembol kütüphaneleri vardır). Alternatif: **Qucs-S**.
- Ücretli karşılığı: Cadence **Virtuoso Schematic Editor**, Synopsys **Custom Compiler**, Siemens **S-Edit**, Keysight **ADS** (RF).

**Adım 4 — SPICE simülasyonu**

DC çalışma noktası, AC (frekans cevabı, kazanç, faz payı), transient (zaman ekseni), gürültü ve distorsiyon analizleri yapılır.

- Ücretsiz araçlar: **ngspice** (en yaygın), **Xyce** (Sandia; paralel, büyük devreler için).
- Ücretli karşılığı: Cadence **Spectre**, Synopsys **HSPICE** / **PrimeSim**, Siemens **AFS** / **Eldo**, Keysight **ADS** (RF için harmonik denge analizi).

**Adım 5 — Köşe (corner) ve Monte Carlo analizi**

Devre tüm PVT köşelerinde (ör. SS/TT/FF, -40/27/125 °C, ±%10 besleme) ve rastgele üretim sapmalarıyla (Monte Carlo, uyumsuzluk/mismatch) simüle edilir. Amaç, üretilen her çipin spesifikasyonu tutmasıdır.

- Ücretsiz araç: **CACE** (Circuit Automatic Characterization Engine): bir yapılandırma dosyasından tüm köşe ve Monte Carlo simülasyonlarını otomatik çalıştırıp spesifikasyonla karşılaştırır.
- Ücretli karşılığı: Cadence **Virtuoso ADE Explorer/Assembler**, Siemens **Solido Design Environment**.

**Adım 6 — Layout**

Transistörler ve teller elle çizilir. Analog layout'ta kritik teknikler: eşleşmesi gereken transistörleri **ortak merkezli (common-centroid)** ve **iç içe (interdigitated)** yerleştirmek, kenar etkileri için sahte (dummy) transistör eklemek, hassas düğümleri koruma halkasıyla (guard ring) çevrelemek, simetrik yönlendirme yapmak.

- Ücretsiz araçlar: **Magic** (analog layout için pratik, hızlı), **KLayout** (güçlü düzenleyici, Python ile parametrik hücre/PCell), **gdsfactory** (Python ile programatik layout; IHP için giriş noktası var). Otomatik analog layout için deneysel araçlar: **ALIGN**, **gLayout / OpenFASOC**.
- Ücretli karşılığı: Cadence **Virtuoso Layout Suite** (endüstrinin fiilen standardı), Synopsys **Custom Compiler**, Siemens **L-Edit**.

**Adım 7 — DRC ve LVS**

Dijitaldeki gibi: kurallar kontrol edilir, layout'tan çıkarılan devre şematikle karşılaştırılır.

- Ücretsiz araçlar: **KLayout** ve **Magic** (DRC), **Netgen** veya **KLayout LVS**.
- Ücretli karşılığı: Siemens **Calibre**, Synopsys **IC Validator**, Cadence **Pegasus**.

**Adım 8 — Parazitik çıkarım ve post-layout simülasyonu**

Layout'taki tellerin parazitik direnç ve kapasitansları çıkarılır, devre bunlarla tekrar simüle edilir. Şematikte çalışıp layout sonrası bozulan devre çoktur; bu adım atlanmamalıdır.

- Ücretsiz araçlar: **Magic** (ext2spice ile parazitik çıkarım), **KLayout PEX** (geliştirilme aşamasında), RF ve indüktörler için elektromanyetik simülatör **openEMS**.
- Ücretli karşılığı: Siemens **Calibre xRC/xACT**, Synopsys **StarRC**, Cadence **Quantus**; EM için Keysight **Momentum**/**RFPro**, Ansys **HFSS**, Cadence **EMX**.

**Adım 9 — Mixed-signal entegrasyon**

Analog bloklar bir makro olarak paketlenir (LEF soyutu, GDS, Liberty zamanlama/davranış modeli, Verilog davranış modeli). Dijital akış (LibreLane) bu makroyu diğerleriyle birlikte çipe yerleştirir; üst seviyede analog-dijital karma simülasyon yapılır.

- Ücretsiz araçlar: LibreLane (makro yerleştirme), ngspice'ın dijital birleşik simülasyonu veya Verilog davranış modelleriyle Verilator/Icarus.
- Ücretli karşılığı: Cadence **Spectre AMS Designer**, Synopsys **VCS AMS**, Siemens **Symphony**.

**Adım 10 — Padframe, ESD ve tapeout**

Tam çip tasarımında I/O pad hücreleri, ESD koruma devreleri ve besleme pad'leri yerleştirilir; analog sinyaller için özel analog pad'ler kullanılır. Tiny Tapeout'un analog seçeneğinde padframe ve analog pinler hazır gelir.

### 7.2 Hazır şablon: IHP SG13G2 AMS chip template

JKU'nun hazırladığı bu şablon, IHP SG13G2 açık PDK'sı için açık kaynak bir karma sinyal çip tasarımı şablonu ve öğreticisidir; aynı zamanda araçların bu PDK'yla çalıştığını doğrulayan bir regresyon testi olarak kullanılır ([kaynak](https://github.com/iic-jku/ihp-sg13g2-ams-chip-template)).

Şablonun kullandığı araçlar: Xschem, Magic, KLayout, ngspice, CACE, LibreLane, Yosys, OpenROAD, Verilator, cocotb, GTKWave ve Surfer. IIC-OSIC-TOOLS konteynerinde `make all` çalıştırıldığında sonuç tapeout'a hazır bir karma sinyal çip olur ([kaynak](https://iic-jku.github.io/ihp-sg13g2-ams-chip-template/index.pdf)).

### 7.3 Analog'a başlamak için önerilen ilk devreler

1. Akım aynası (current mirror) — boyutlandırma ve eşleşmeyi öğretir.
2. Tek katlı diferansiyel yükselteç — kazanç ve bant genişliği.
3. İki katlı OTA — frekans kompanzasyonu ve kararlılık.
4. Karşılaştırıcı (comparator) — ADC'lerin temel parçası.
5. Halka osilatör (ring oscillator) — üretim sonrası hız ölçümü için de faydalı.
6. Bandgap referans ve LDO — orta seviye.
7. SAR ADC — mixed-signal'e geçiş projesi.

## 8. Ücretsiz / açık kaynak araçlar kataloğu

Aşağıdaki araçların hepsi ücretsizdir ve büyük kısmı açık kaynaktır. Başlangıç için ayrı ayrı kurmana gerek yok: çoğu IIC-OSIC-TOOLS konteynerinde hazır gelir ("Konteynerde" sütunu). Kalın yazılanlar, başlangıçta öğrenmen gereken çekirdek araçlardır.

### 8.1 Tam akışlar (her şeyi birleştiren çatı araçlar)

| Araç | Ne yapar | Not |
| --- | --- | --- |
| **LibreLane** | RTL'den GDSII'ye tam dijital akış; OpenLane 2'nin devamı | SKY130, GF180MCU, IHP SG13G2/SG13CMOS5L destekli; Tiny Tapeout, wafer.space ve IHP şablonları bunu kullanır |
| **OpenROAD-flow-scripts (ORFS)** | OpenROAD projesinin kendi Makefile tabanlı akışı | Araştırma ve ince ayar için esnek; ASAP7, SKY130, GF180, IHP vb. |
| **SiliconCompiler** | Python tabanlı, çoklu araç ve PDK destekli derleyici benzeri akış | Ticari araçlarla da çalışabilir |
| **Hammer** (UC Berkeley) | Ticari ve açık araçları soyutlayan akış çerçevesi | Chipyard ekosistemiyle birlikte kullanılır |
| **Coriolis / Alliance** (LIP6, Sorbonne) | Avrupa menşeli tam açık kaynak RTL-GDS akışı | Akademik; kendi yerleştirme/yönlendirme motorları var |
| **Qflow** | Eski, basit dijital akış | Tarihsel; yeni projeler için LibreLane tercih edilmeli |

### 8.2 HDL'ler, üreteci diller ve dönüştürücüler

| Araç | Ne yapar | Konteynerde |
| --- | --- | --- |
| **Verilog / SystemVerilog** | Standart HDL'ler | — |
| Amaranth | Python ile donanım tanımlama | Hayır (pip ile) |
| Chisel | Scala tabanlı donanım üreteci (Rocket, BOOM işlemcileri) | Hayır |
| SpinalHDL | Scala tabanlı HDL (VexRiscv işlemcisi) | Hayır |
| Clash | Haskell'den Verilog/VHDL | Hayır |
| Veryl | Modern sözdizimli, SystemVerilog'a derlenen yeni HDL | Hayır |
| Google XLS | Yüksek seviye sentez (DSLX/C++ → Verilog) | Hayır |
| CIRCT | LLVM tabanlı donanım derleyici altyapısı | Hayır |
| sv2v | SystemVerilog'u Verilog-2005'e çevirir (eski araçlar için) | Evet |
| GHDL | VHDL simülatörü; Yosys eklentisiyle VHDL sentezi | Evet |

### 8.3 Simülasyon ve dalga formu

| Araç | Ne yapar | Konteynerde |
| --- | --- | --- |
| **Icarus Verilog** | Basit, olay tabanlı Verilog simülatörü | Evet |
| **Verilator** | Verilog/SystemVerilog'u C++'a derleyen çok hızlı simülatör | Evet |
| **cocotb** | Testbench'leri Python ile yazma çerçevesi | Evet |
| pyuvm | Python'da UVM metodolojisi | Hayır (pip) |
| **GTKWave** | Klasik dalga formu görüntüleyici | Evet |
| **Surfer** | Modern, hızlı dalga formu görüntüleyici (tarayıcıda da çalışır) | Evet |
| WaveDrom | Metinden zamanlama diyagramı çizimi | Hayır |

### 8.4 Lint, formal ve doğrulama

| Araç | Ne yapar | Konteynerde |
| --- | --- | --- |
| **Verible** | SystemVerilog biçimlendirici, lint, dil sunucusu (Google) | Hayır |
| Slang | Hızlı ve eksiksiz SystemVerilog derleyici ön yüzü; yosys-slang eklentisiyle Yosys'e SystemVerilog desteği | Kısmen |
| **SymbiYosys (SBY)** | Formal doğrulama ön yüzü | Evet |
| SMT çözücüler (Yices, Boolector, Bitwuzla, Z3) | Formal kanıt motorları | Evet |
| EQY (Yosys) | İki tasarımın eşdeğer olduğunu kanıtlama | Evet |

### 8.5 Sentez, yerleştirme, yönlendirme, zamanlama

| Araç | Ne yapar | Konteynerde |
| --- | --- | --- |
| **Yosys** | Lojik sentez (ASIC ve FPGA) | Evet |
| ABC | Mantık optimizasyonu ve teknoloji eşleme (Yosys içinde) | Evet |
| **OpenROAD** | Floorplan, PDN, yerleştirme, CTS, yönlendirme, parazitik çıkarım, IR drop | Evet |
| **OpenSTA** | Statik zamanlama analizi (OpenROAD içinde de var) | Evet |

### 8.6 Layout, fiziksel doğrulama ve çıkarım

| Araç | Ne yapar | Konteynerde |
| --- | --- | --- |
| **KLayout** | GDS/OASIS görüntüleme ve düzenleme, DRC, LVS, Python API | Evet |
| **Magic** | Layout düzenleyici, DRC, parazitik çıkarım | Evet |
| **Netgen** | LVS (devre karşılaştırma) | Evet |
| gdsfactory | Python ile programatik layout (fotonık ve elektronik) | Kısmen |
| ALIGN | Analog layout otomasyonu (araştırma) | Hayır |
| gLayout / OpenFASOC | Analog/karma blok üreteci (araştırma) | Hayır |

### 8.7 Analog ve RF

| Araç | Ne yapar | Konteynerde |
| --- | --- | --- |
| **Xschem** | Şematik girişi | Evet |
| **ngspice** | SPICE simülatörü | Evet |
| Xyce | Paralel SPICE simülatörü (Sandia) | Evet |
| Qucs-S | Şematik + simülasyon arayüzü (ngspice/Xyce üzerinde) | Evet |
| **CACE** | Otomatik devre karakterizasyonu (köşe, Monte Carlo) | Evet |
| pygmid | gm/Id tasarım yöntemi için Python kütüphanesi | Evet |
| openEMS | Elektromanyetik alan simülatörü (indüktör, anten, iletim hattı) | Evet |
| scikit-rf | RF ağ analizi (S-parametreleri) için Python | Kısmen |

### 8.8 IP üreteci ve özel amaçlı araçlar

| Araç | Ne yapar |
| --- | --- |
| OpenRAM | SRAM bellek makrosu üreteci |
| FABulous | ASIC içine gömülü FPGA (eFPGA) üreteci |
| OpenFPGA | FPGA mimarisi üreteci |
| PeakRDL / SystemRDL | Register tanımından RTL, C başlık dosyası ve belge üretimi |
| FuseSoC + Edalize | IP paketi yönetimi ve farklı araçlar için tek arayüz |
| Bender | Donanım projeleri için bağımlılık yöneticisi (PULP ekosistemi) |

### 8.9 FPGA akışı

| Araç | Ne yapar |
| --- | --- |
| **OSS CAD Suite** | Yosys, nextpnr, simülatörler ve programlayıcıların hazır paketi |
| nextpnr | FPGA yerleştirme/yönlendirme (iCE40, ECP5, Nexus, Gowin) |
| Project IceStorm / Trellis / Apicula | Lattice iCE40, Lattice ECP5 ve Gowin FPGA'larının açık bitstream belgeleri |
| openFPGALoader | Birçok FPGA kartı için programlayıcı |
| F4PGA | Bazı AMD/Xilinx FPGA'ları için açık akış girişimi |

### 8.10 PDK ve ortam yönetimi

| Araç | Ne yapar |
| --- | --- |
| **IIC-OSIC-TOOLS** | Tüm araçları ve PDK'ları içeren Docker konteyneri (JKU) |
| Ciel | PDK sürüm yöneticisi (eski adıyla volare'nin devamı); LibreLane tarafından kullanılır |
| open\_pdks | SKY130 ve GF180MCU PDK'larını açık araçlar için derleyen kurulum sistemi |
| Nix | LibreLane'in tekrarlanabilir kurulumu için paket yöneticisi |

### 8.11 Tarayıcı tabanlı ve yardımcı araçlar

| Araç | Ne yapar |
| --- | --- |
| Wokwi | Tarayıcıda mantık kapılarıyla devre çizimi; Tiny Tapeout'a doğrudan gönderim |
| Tiny Tapeout GitHub Actions | Tarayıcıdan Verilog yükleyip GDSII üretme |
| GDS3D | GDS'i 3B olarak görselleştirme |
| KiCad | Test kartı (PCB) tasarımı — çip geldikten sonra lazım olacak |
| sigrok / PulseView | Ucuz lojik analizörlerle çip çıkışlarını izleme |

## 9. Ücretli / ticari araçlar kataloğu ve erişim programları

Ticari EDA pazarına üç şirket hâkimdir: Synopsys, Cadence ve Siemens EDA. Synopsys 2025 takvim yılında Ansys dahil yaklaşık 8 milyar dolar, Cadence 5,3 milyar dolar, Siemens EDA ise tahminen 2,2–2,5 milyar dolar gelir elde etti ([kaynak](https://newsletter.semianalysis.com/p/eda-market-primer?open=false)). Synopsys, Ansys'i satın alma işlemini 17 Temmuz 2025'te tamamladı; RedHawk, HFSS gibi Ansys araçları artık Synopsys çatısı altında ([kaynak](https://news.synopsys.com/2025-07-17-Synopsys-Completes-Acquisition-of-Ansys)).

**Fiyatlar:** Ticari EDA lisanslarının herkese açık liste fiyatı yoktur; şirketle pazarlık edilir. Sektörde tek bir tam akış koltuğunun yıllık maliyeti genelde on binlerce ile yüz binlerce dolar arasında konuşulur (yaklaşık, kamuya açık resmi veri değildir). Bireysel bir hobi tasarımcısının bu araçları satın alması gerçekçi değildir; erişim genellikle üniversite, şirket veya startup programları üzerinden olur.

### 9.1 Aşama aşama ticari araçlar ve açık kaynak karşılıkları

| Tasarım aşaması | Synopsys | Cadence | Siemens EDA | Açık kaynak karşılığı |
| --- | --- | --- | --- | --- |
| RTL lint / CDC | SpyGlass, VC SpyGlass | JasperGold Superlint, Conformal | Questa Lint, Questa CDC | Verible, Verilator lint, Slang |
| Dijital simülasyon | VCS | Xcelium | Questa | Verilator, Icarus, cocotb |
| Hata ayıklama / dalga formu | Verdi | SimVision, Verisium | Visualizer | GTKWave, Surfer |
| Formal doğrulama | VC Formal | JasperGold | Questa Formal | SymbiYosys |
| Emülasyon / prototip donanımı | ZeBu, HAPS | Palladium, Protium | Veloce | FPGA kartları |
| Lojik sentez | Design Compiler, Fusion Compiler | Genus | — | Yosys + ABC |
| Yerleştirme ve yönlendirme | IC Compiler II, Fusion Compiler | Innovus | Aprisa | OpenROAD |
| Statik zamanlama (sign-off) | PrimeTime | Tempus | — | OpenSTA |
| Parazitik çıkarım | StarRC | Quantus | Calibre xRC/xACT | OpenRCX, Magic |
| Güç / IR drop | PrimePower, RedHawk-SC (eski Ansys) | Voltus, Joules | — | OpenROAD PDNSim |
| Fiziksel doğrulama (DRC/LVS) | IC Validator | Pegasus | **Calibre** (endüstri standardı) | KLayout, Magic, Netgen |
| Eşdeğerlik kontrolü | Formality | Conformal LEC | — | Yosys EQY |
| DFT (test edilebilirlik) | TestMAX | Modus | **Tessent** | Sınırlı (Yosys ile basit scan) |
| Analog şematik ve layout | Custom Compiler | **Virtuoso** (fiilî standart) | Tanner S-Edit/L-Edit | Xschem, Magic, KLayout |
| SPICE simülasyonu | HSPICE, PrimeSim | Spectre, Spectre X | AFS, Eldo, Symphony | ngspice, Xyce |
| Analog varyasyon analizi | PrimeSim (Monte Carlo) | Virtuoso ADE | Solido | CACE |
| Elektromanyetik / RF | HFSS, RaptorX (eski Ansys) | EMX, AWR Microwave Office | — | openEMS |

### 9.2 Diğer ticari araç sağlayıcıları

| Şirket | Öne çıkan araçlar | Kimler için |
| --- | --- | --- |
| **Keysight** | ADS (RF/mikrodalga devre ve sistem simülasyonu), RFPro, Momentum | RF ve yüksek frekans tasarımcıları |
| **Siemens Tanner** | S-Edit, L-Edit, T-Spice | Büyük üçlüye göre daha uygun fiyatlı analog/MEMS paketi; küçük şirketler |
| **Silvaco** | Analog/karma sinyal ve TCAD araçları, IP | Proses geliştirme, güç ve ekran (display) devreleri |
| **Aldec** | Riviera-PRO, Active-HDL (simülasyon) | FPGA ve ASIC doğrulama, daha düşük maliyetli simülatör |
| **MunEDA** | WiCkeD (analog boyutlandırma ve verim optimizasyonu) | Analog tasarımcılar |
| **Real Intent, Blue Pearl** | Lint, CDC, RDC analizi | Doğrulama ekipleri |
| **Agnisys** | Register ve spesifikasyon otomasyonu | SoC ekipleri |
| **Empyrean, Primarius** (Çin) | Analog/karma sinyal akışı, SPICE | Çin pazarı ağırlıklı; ihracat kısıtlarına dikkat |
| **AMD Vivado, Altera Quartus** | FPGA araçları | Ücretsiz sürümleri var ama açık kaynak değil |

### 9.3 Ticari araçlara erişim yolları

**Üniversiteler için**

- **EUROPRACTICE:** Avrupa ve EMEA bölgesindeki uygun ülkelerin üniversite ve araştırma enstitülerine akademik, ticari olmayan kullanım için Cadence, Synopsys, Siemens EDA ve diğer araçların lisanslarını; ayrıca tasarım kitlerini ve MPW üretimini sağlar. Kurumsal yıllık üyelik ücretleri: Full-IC üyelik 1.100 €, yalnızca yazılım üyeliği 600 €; araç paketleri için ayrıca lisans ücreti ödenir ([kaynak](https://www.europractice.stfc.ac.uk/membership/membership.html)). Üyelik yılı 1 Ekim–30 Eylül arasıdır.
- **Cadence Academic Network / University Program:** Akredite, diploma veren kurumlara eğitim amaçlı, ticari olmayan kullanım için endüstriyel araçlar ([kaynak](https://www.cadence.com/content/dam/cadence-www/global/en_US/documents/terms-and-conditions/2025-university-program-faqs.pdf)).
- **Synopsys University Program** ve **Siemens EDA Academic Program:** Benzer akademik lisans programları.

**Startup'lar için**

- **Synopsys Cloud Startup Program:** Uygun startup'lara Synopsys Cloud üzerinde tarayıcı tabanlı, araç ve altyapısı ücretsiz bir EDA ortamı sağlar ([kaynak](https://synopsys.com/cloud/startup-program.html)).
- **Synopsys Cloud FlexEDA:** Dakika bazlı "kullandığın kadar öde" lisans modeli; büyük yatırım yapmadan ticari araç kullanmanın yolu ([kaynak](https://synopsys.com/blogs/chip-design/ai-chip-startups-cloud-eda-tools.html)).
- **Cadence ve Siemens startup programları:** Şirketlerin girişimcilere yönelik indirimli/esnek lisans programları vardır; koşullar başvuru üzerine belirlenir.

**Şirketler için**

- Doğrudan satış ekipleriyle yıllık veya çok yıllık lisans anlaşması.
- Bulut tabanlı EDA (Synopsys Cloud, Cadence OnCloud) ile proje bazlı kullanım.
- Tasarım hizmeti şirketleri (design house): Lisansları ve ekibi olan bir şirketle sözleşme yapmak.

### 9.4 Ne zaman ticari araca ihtiyaç duyarsın

- 65 nm ve altı gibi ileri node'larda tasarım yapacaksan; bu PDK'lar zaten NDA'lıdır ve fabrikalar ticari araçlarla sign-off ister.
- Seri üretime girecek bir ürünün garanti edilmiş sign-off'u gerekiyorsa (Calibre DRC/LVS, PrimeTime STA).
- Büyük, yüksek frekanslı dijital SoC veya hassas analog/RF tasarımı yapacaksan.
- Müşterin veya yatırımcın endüstri standardı araçlarla doğrulama talep ediyorsa.

Öğrenme, prototip, açık PDK'lı MPW ve küçük seri üretim için açık kaynak araçlar yeterlidir.

## 10. PDK'lar: açık ve ticari süreç teknolojileri

Aralık 2026 itibarıyla üretilebilir beş açık PDK ailesi vardır: SkyWater SKY130, GlobalFoundries GF180MCU, IHP SG13G2, IHP SG13CMOS5L ve önizleme aşamasındaki ICsprout 55 nm. Yeni başlıyorsan en çok örnek ve döküman SKY130'da, analog/RF için en güçlü seçenek IHP SG13G2'de, yüksek gerilim ve sağlamlık için en uygun seçenek GF180MCU'dadır.

### 10.1 Açık (ücretsiz) PDK'lar

| PDK | Fabrika | Node | Öne çıkan özellikler | En uygun olduğu işler | Nerede üretilir |
| --- | --- | --- | --- | --- | --- |
| **SKY130** (sky130A, sky130B) | SkyWater (ABD) | 130 nm | 1,8 V çekirdek; 5 metal + lokal ara bağlantı katmanı; yüksek gerilim cihazları; sky130B'de SONOS bellek seçeneği; en geniş hücre kütüphanesi ve OpenRAM SRAM'leri | Öğrenme, dijital tasarımlar, karma sinyal | Tiny Tapeout (TTSKY), ChipFoundry shuttle'ları |
| **GF180MCU** (A/B/C/D) | GlobalFoundries | 180 nm | 3,3 V ve/veya 5 V; varyantlar arka uç metal yığınına göre: A=3, B=4, C ve D=5 yönlendirme metali ve kalın üst metal; hazır 64–512 × 8 bit SRAM makroları ([kaynak](https://vlsida.github.io/chip-tutorials/gf180mcu.html)) | Sağlam, yüksek gerilimli I/O, MCU tarzı çipler, analog | wafer.space, Tiny Tapeout (TTGF) |
| **IHP SG13G2** | IHP (Almanya) | 130 nm SiGe BiCMOS | SiGe HBT transistörler fT/fmax = 300/500 GHz ([kaynak](https://europractice-ic.com/wp-content/uploads/2026/02/IHP_February_2026.pdf)); 5 ince + 2 kalın üst metal; analog, karma sinyal ve RF için tasarlanmış | RF, yüksek hızlı analog, milimetre dalga, karma sinyal | IHP açık kaynak shuttle'ları, Tiny Tapeout (TTIHP), EUROPRACTICE |
| **IHP SG13CMOS5L** | IHP | 130 nm CMOS | IHP'nin yeni, yalnızca CMOS içeren açık PDK'sı; LibreLane tarafından tam çip tapeout için destekleniyor ([kaynak](https://fossi-foundation.org/librelane/blog/2026-03-25-website_release_3-0)) | Dijital ve genel amaçlı CMOS tasarımlar | IHP shuttle'ları |
| **ICsprout 55 nm** (ics55) | ICsprout (Çin, Zhejiang) | 55 nm | Ekim 2025'te yayımlandı, hâlâ önizleme sürümü ([kaynak](https://gitee.com/RV4Kids/icsprout55-pdk)); dökümantasyonu CC BY-NC-SA 4.0 (ticari olmayan) lisanslı | Daha yoğun dijital tasarımlar (yalnızca dijital) | ICsprout; 2025'te açıklanan fiyat aralığı mm² başına 1.400–5.600 $ ([kaynak](https://mastodon.f-si.org/@fsi/114827906876417229)) |

Not: Google ve SkyWater bir zamanlar 90 nm FD-SOI (SKY90-FD) PDK'sını da açmaya yönelik çalışma duyurmuştu; bu PDK'nın üretim için kullanılabilir açık bir sürümü şu an yaygın değildir.

### 10.2 Eğitim amaçlı (üretilemeyen) tahminî PDK'lar

| PDK | Node | Ne için |
| --- | --- | --- |
| ASAP7 | 7 nm (tahminî FinFET) | İleri node fiziksel tasarımı öğrenmek, araştırma; OpenROAD ve IIC-OSIC-TOOLS'ta mevcut |
| FreePDK45 + NanGate45 kütüphanesi | 45 nm | Akademik araştırma ve yayınlar |
| FreePDK15 | 15 nm FinFET | Akademik araştırma |

Bu PDK'larla tasarlanan çip hiçbir fabrikada üretilemez; yalnızca öğrenme ve karşılaştırma içindir.

### 10.3 Ticari (NDA gerektiren) PDK'lar

Bu PDK'lara erişmek için fabrikayla veya bir aracı kurumla gizlilik sözleşmesi imzalamak gerekir; tasarımlar genelde ticari EDA araçlarıyla sign-off edilir. MPW aracıları (Bölüm 12) üzerinden üniversite ve şirketler erişebilir.

| Fabrika | Tipik teknolojiler | Not |
| --- | --- | --- |
| TSMC (Tayvan) | 180 nm'den 3 nm'ye kadar | Dünyanın en büyük dökümhanesi; MPW erişimi EUROPRACTICE, MOSIS, muse Semiconductor gibi aracılarla |
| GlobalFoundries | 22FDX (FD-SOI), 12LP, 40/55 nm, 130/180 nm | 22FDX düşük güç ve RF için popüler |
| UMC | 28 nm–180 nm | Uygun maliyetli olgun node'lar |
| X-FAB (Almanya) | XH018, XT018 (180 nm), XP018; MEMS ve yüksek gerilim | Otomotiv, sensör, yüksek gerilim |
| ams OSRAM | 0,35 µm ve 0,18 µm analog/HV | Analog ve sensör çipleri |
| Tower Semiconductor | RF-SOI, SiGe, görüntü sensörü, güç | Özel analog süreçler |
| STMicroelectronics | 28 nm FD-SOI, BiCMOS | Fransa'daki CMP aracılığıyla akademik erişim |
| IHP (ticari sürüm) | SG13S, SG13G2, SG13G3 | Açık sürümün dışındaki tam cihaz seti |
| SkyWater (ticari) | S130, S90 vb. | ABD'de güvenilir dökümhane |
| Samsung, Intel Foundry | İleri node'lar | Bireysel/küçük projeler için pratikte erişilemez |

### 10.4 PDK seçim rehberi

| Hedefin | Önerilen PDK |
| --- | --- |
| İlk çip, öğrenme, dijital | SKY130 (Tiny Tapeout) veya IHP SG13G2 (Tiny Tapeout IHP) |
| 3,3/5 V I/O, sağlam MCU tarzı çip, 1.000 adet üretim | GF180MCU (wafer.space) |
| RF, GHz'ler, düşük gürültülü yükselteç, radar | IHP SG13G2 |
| Daha yoğun dijital, araştırma | ICsprout 55 nm (lisans koşullarını kontrol et) veya ticari PDK |
| Ticari ürün, yüksek performans | Ticari PDK + ticari araçlar |

## 11. Hazır IP blokları: açık kaynak ve ticari

Bir çipin her parçasını sıfırdan yazmak gerekmez: işlemci çekirdeği, UART, SPI, bellek ve veri yolu gibi blokların çok sayıda ücretsiz ve olgun açık kaynak sürümü vardır. Kendi katkını, çipini farklı kılan bloğa ayırmak en verimli yoldur.

### 11.1 Açık kaynak işlemci çekirdekleri (ücretsiz)

| Çekirdek | Mimari / sınıf | Dil | Ne zaman seçilir |
| --- | --- | --- | --- |
| SERV | RV32I, bit-seri, dünyanın en küçük RISC-V'lerinden | Verilog | Alan son derece kısıtlıysa (Tiny Tapeout'a sığar) |
| PicoRV32 | RV32IMC, küçük ve basit | Verilog | İlk SoC deneyimi, kontrol işlemcisi |
| TinyQV | RISC-V tabanlı küçük SoC, Tiny Tapeout için tasarlandı | Verilog | Tiny Tapeout'ta çalışan bir mikrodenetleyici örneği |
| Ibex (lowRISC) | RV32IMC, endüstriyel kalite, iyi doğrulanmış | SystemVerilog | Güvenilir mikrodenetleyici çekirdeği (OpenTitan'da kullanılır) |
| CV32E40P / CVE2 (OpenHW) | RV32 mikrodenetleyici sınıfı | SystemVerilog | Endüstri destekli açık çekirdek |
| Hazard3 | RV32, verimli 3 aşamalı boru hattı | Verilog | Ticari bir mikrodenetleyicide de kullanılmış, olgun |
| VexRiscv | RV32, çok yapılandırılabilir | SpinalHDL (Verilog üretir) | LiteX SoC'leri, FPGA |
| NEORV32 | RV32 mikrodenetleyici SoC (çevre birimleriyle) | VHDL | VHDL tercih edenler |
| CVA6 (OpenHW) | RV64, Linux çalıştırabilen uygulama sınıfı | SystemVerilog | Linux çalıştıran SoC (130 nm'de büyük ve yavaş olur) |
| Rocket / BOOM (Berkeley) | RV64, sıralı / sırasız yürütme | Chisel | Araştırma, Chipyard ekosistemi |

### 11.2 SoC çerçeveleri ve platformlar (ücretsiz)

| Platform | Ne sağlar |
| --- | --- |
| LiteX | Python ile SoC oluşturma; çekirdek, DRAM denetleyici (LiteDRAM), Ethernet (LiteEth), USB gibi bloklar; FPGA'de çok popüler |
| Chipyard (UC Berkeley) | Rocket/BOOM tabanlı SoC üretimi, simülasyon ve ASIC akışı |
| PULP Platform (ETH Zürih, Bologna Üniv.) | PULPissimo, Cheshire gibi SoC'ler; AXI veri yolu bileşenleri; IHP 130 nm için eğitim amaçlı "Croc" SoC |
| OpenTitan (lowRISC) | Açık kaynak güvenli kök (root of trust) çipi; kripto ve güvenlik blokları |
| Caravel (Efabless'tan miras) | Kullanıcı projesini saran hazır yönetim SoC'si ve padframe; ChipFoundry shuttle'larında kullanılıyor |

### 11.3 Çevre birimleri, veri yolları ve bellek (ücretsiz)

- **Veri yolu standartları:** Wishbone (açık standart, basit), AXI4 / AXI4-Lite / APB (Arm'ın açık yayımlanmış protokolleri; PULP'un `axi` kütüphanesi), TileLink (Chipyard).
- **Çevre birimleri:** OpenCores (UART, SPI, I2C, GPIO — kaliteyi kontrol et), LiteX çekirdekleri, Alex Forencich'in Ethernet/AXI-Stream/PCIe Verilog kütüphaneleri, PULP'un `common_cells` kütüphanesi (FIFO, senkronizatör, arbiter).
- **SRAM bellek:** OpenRAM ile üretilen SRAM makroları (SKY130 için birçok boyut), GF180MCU PDK'sındaki hazır SRAM makroları, IHP açık PDK'sındaki SRAM makroları, flip-flop tabanlı küçük bellekler için DFFRAM.
- **Analog bloklar:** IHP Open IP deposu, SSCS Chipathon ve Tiny Tapeout analog projelerinden çıkan bandgap, LDO, PLL, ADC örnekleri; OpenFASOC ile üretilen sıcaklık sensörü ve LDO'lar. Açık analog IP'ler dijitale göre daha az olgundur; ölçüm sonuçları yayımlanmış olanları tercih et.

### 11.4 Ticari IP sağlayıcıları (ücretli)

| Kategori | Sağlayıcılar | Not |
| --- | --- | --- |
| İşlemci çekirdekleri | Arm (Cortex-M/A/R), SiFive, Andes, Codasip, Synopsys ARC, Cadence Tensilica | Arm'ın "Flexible Access" programı startup'lara düşük başlangıç maliyetiyle deneme imkânı sunar; koşullar başvuruyla belirlenir |
| Arayüz IP'leri (USB, PCIe, DDR, MIPI, Ethernet PHY) | Synopsys DesignWare, Cadence, Rambus, Alphawave, Arasan | Yüksek hızlı PHY'ler genelde sadece ileri node'larda |
| Analog/karma sinyal IP (ADC, PLL, LDO, POR) | Agile Analog, Dolphin Design, Faraday, Silvaco IP | Node ve fabrikaya özgü lisanslanır |
| Kalıcı bellek (OTP, eFlash) | eMemory, Synopsys, fabrikaların kendi IP'leri | Çip içinde ID, anahtar, kalibrasyon saklamak için |
| DSP ve yapay zeka hızlandırıcıları | CEVA, Cadence Tensilica, Arm Ethos |  |
| NoC (çip içi ağ) | Arteris | Büyük SoC'ler için |

### 11.5 Lisanslara dikkat

Açık IP'ler farklı lisanslarla gelir: Apache-2.0, MIT ve BSD serbest kullanıma izin verir; Solderpad Hardware License, Apache'nin donanıma uyarlanmış halidir; CERN-OHL-S ve GPL türü "copyleft" lisanslar, türetilmiş tasarımı da açmanı gerektirebilir. Ticari üründe kullanmadan önce her IP'nin lisansını oku. Ayrıca Tiny Tapeout gibi açık shuttle'lar tasarımının açık kaynak olarak yayımlanmasını şart koşar.

## 12. Üretim: nerede, nasıl, ne kadara, ne kadar sürede

Bireysel bir tasarımcı için en ucuz yol Tiny Tapeout'tur (birkaç yüz euro, tek bir çip). 1.000 adetlik gerçek bir ürün denemesi için en uygun yol wafer.space'tir (3.000–8.000 $). Üniversiteler ve ticari projeler için ise EUROPRACTICE ile TSMC/UMC/X-FAB gibi ticari teknolojilere erişilir. Tasarımı teslim ettikten sonra çipin eline ulaşması tipik olarak 5–9 ay sürer.

### 12.1 Üretim servisleri karşılaştırması

| Servis | PDK | Ne alırsın | Maliyet (örnek) | Teslimden çipe | Açık kaynak şartı | Kimler |
| --- | --- | --- | --- | --- | --- | --- |
| **Tiny Tapeout** | SKY130, GF180MCU, IHP SG13G2 | Paylaşımlı çipte bir veya birkaç "tile"; demo kartı üzerinde çipin bir kopyası | Tasarım boyutuna, shuttle'a ve analog/dijital olmasına göre değişir; güncel fiyat app.tinytapeout.com hesaplayıcısında. Geçmiş örnekler: IHP25b'de tile 50 €, geliştirme kartı 100 €, kargo 25 € ([kaynak](https://docs.google.com/document/d/12KPutDPBst7FF0ncB1qyxErDYeATmXoQLGjRq38dfjU/mobilebasic)) | Yaklaşık 5–7 ay (aşağıdaki takvim) | Evet | Herkes; yeni başlayanlar için ideal |
| **wafer.space** | GF180MCU | Kendine ait tam bir alan (slot) ve **1.000 adet** die; çıplak die veya PCB'ye tel bağlanmış (COB) | Run 3 standart fiyatları: tam slot 8.000 $, yarım slot 5.000 $, çeyrek slot (4,9 mm²) 3.000 $; her biri 1.000 die ([kaynak](https://www.crowdsupply.com/wafer-space/gf180mcu-run-3)) | Run 1'de GDS teslimi Aralık 2025, die gönderimi Mart 2026 planlandı ([kaynak](https://www.crowdsupply.com/wafer-space/gf180mcu-run-1)) | Hayır; tasarım kapalı da olabilir | Herkes; küçük seri ürün ve ciddi prototip |
| **ChipFoundry** | SKY130 | Caravel taşıyıcı çipi içinde kendi alanın; paketli çipler | 2025'te 100 çip için yaklaşık 15.000 $ olarak açıklandı ([kaynak](https://www.eenewseurope.com/en/tiny-tapeout-sees-industrial-boost-as-it-recovers-from-efabless-closure/)) | Birkaç ay | Hayır | Şirketler, araştırmacılar; shuttle ancak slotların %50'si dolarsa yapılır ([kaynak](https://tinytapeout.com/news/chipfoundry-sponsor/)) |
| **IHP ücretsiz açık kaynak MPW** | IHP SG13G2 / SG13CMOS | Seçilen açık kaynak tasarımlar ücretsiz üretilir; Alman kamu projesi FMD-QNC ile finanse edilir ([kaynak](https://ihp-open-ip.readthedocs.io/en/latest/)) | Ücretsiz (seçime bağlı) | Birkaç ay | Evet, zorunlu | Araştırmacılar; çipler en fazla iki yıllığına ödünç verilir ve yalnızca AB/İsviçre'ye gönderilir ([kaynak](https://docs.google.com/document/d/12KPutDPBst7FF0ncB1qyxErDYeATmXoQLGjRq38dfjU/mobilebasic)) |
| **Cadence + SkyWater MPW** | SKY130 | Ticari veya açık araçlarla tasarlanmış SKY130 projeleri için MPW toplama hizmeti ([kaynak](https://www.design-reuse.com/blog/56209-next-steps-for-the-cadence-and-skywater-mpw-service/)) | Başvuru ile | Birkaç ay | Hayır | Üniversiteler, şirketler |
| **EUROPRACTICE** (imec, Fraunhofer IIS, CMP/CIME-P) | TSMC, GlobalFoundries, UMC, X-FAB, ams OSRAM, IHP ve diğerleri | Ticari teknolojilerde MPW ve küçük bloklu **mini@sic** üretimi; paketleme ve seri üretime geçiş | 2026 standart mini@sic örnekleri: UMC L180 1,525×1,525 mm blok 4.110 €; TSMC 65 nm (min. 1 mm²) 4.491 €; TSMC 28 nm (min. 1 mm²) 10.609 €; TSMC 16 nm (min. 1 mm²) 30.592 € ([kaynak](https://anysilicon.com/?p=133346)) | Teknolojiye göre 3–6 ay | Hayır (NDA gerekir) | Üniversiteler ve araştırma enstitüleri (indirimli), şirketler (standart fiyat) |
| **Muse Semiconductor** (GSME) | Yalnızca TSMC, tüm TSMC teknolojileri ([kaynak](https://musesemi.com/faq)) | Küçük minimum alanlı, sık tapeout'lu TSMC MPW | Teknolojiye göre teklif | Kısa döngü süreleri | Hayır (NDA) | Üniversiteler, startup'lar, IP firmaları |
| **ICsprout** | ICsprout 55 nm | 55 nm üretim | 2025'te mm² başına 1.400–5.600 $ aralığı açıklandı | — | PDK lisansına bağlı | Çin merkezli; ihracat ve lojistik koşullarını kontrol et |

### 12.2 Tiny Tapeout shuttle takvimi (Aralık 2026 itibarıyla)

Tiny Tapeout, 2027 boyunca SKY130, GF180MCU ve IHP süreçlerinde düzenli shuttle'lar planlıyor ([kaynak](https://www.tinytapeout.com/runs)):

| Shuttle | Durum | Son teslim tarihi | Tahmini gönderim |
| --- | --- | --- | --- |
| TTIHP27a | **Açık** (10 Aralık 2026'da açıldı) | 8 Mart 2027 | 23 Ağustos 2027 |
| TTGF27a | Planlı | Nisan 2027 | Ekim 2027 |
| TTSKY27a | Planlı | Mayıs 2027 | Kasım 2027 |
| TTGF27b | Planlı | Temmuz 2027 | Ocak 2028 |
| TTSKY27b | Planlı | Eylül 2027 | Nisan 2028 |
| TTGF27c | Planlı | Ekim 2027 | Nisan 2028 |
| TTSKY27c | Planlı | Aralık 2027 | Haziran 2028 |
| TTGF28a | Planlı | Ocak 2028 | Haziran 2028 |

Tarihler tahminîdir ve değişebilir. IHP shuttle'larında gönderim ve mülkiyet koşulları farklı olabilir; katılmadan önce shuttle sayfasındaki koşulları oku (Türkiye için Bölüm 16'ya bak).

### 12.3 Üretime gönderme adımları (genel)

1. **Servisi ve shuttle'ı seç:** PDK, bütçe, adet, takvim ve açık kaynak şartına göre.
2. **Yer ayırt ve öde:** Tiny Tapeout'ta tile ve kartı önceden satın alırsın; wafer.space'te slotu Crowd Supply üzerinden alırsın; EUROPRACTICE'te tasarımı kayıt formuyla kaydedersin (genellikle tapeout'tan 3–4 hafta önce).
3. **Servisin şablonunu kullan:** Tiny Tapeout'un GitHub şablonu, wafer.space'in `gf180mcu-project-template` deposu, IHP'nin LibreLane şablonları. Şablon pin yerleşimini, padframe'i ve kuralları hazır getirir.
4. **Sign-off kontrollerini çalıştır:** DRC, LVS, antenna ve servisin kendi "precheck" araçları. Hatasız olmalı.
5. **GDS'i yükle:** Son tarihten önce. wafer.space Run 2'de örneğin slot satın alma son tarihi 30 Haziran 2026, temiz GDS teslim son tarihi 14 Temmuz 2026 idi ([kaynak](https://www.crowdsupply.com/wafer-space/gf180mcu-run-2)).
6. **Bekle:** Fabrika üretimi (GF180MCU için yaklaşık 12 hafta), ardından kesim, paketleme ve gönderim.
7. **Teslim al ve test et:** Bölüm 13.

### 12.4 Seri üretime geçiş

MPW, prototip içindir. Binlerce–milyonlarca adet için **tam maske seti** (dedicated mask set) ile kendi wafer'larını ürettirirsin:

- **Yol:** EUROPRACTICE'in seri üretim hizmeti, fabrikanın doğrudan satış ekibi veya bir **tasarım hizmeti / turnkey ASIC şirketi** (tasarım, üretim, paketleme ve testi tek elden yöneten firmalar).
- **Maliyet kalemleri:** maske seti, wafer başı üretim bedeli, paketleme, test programı geliştirme ve üretim testi, kalifikasyon (güvenilirlik testleri).
- **Toplam geliştirme bütçesi (kaba model):** Bir sektör kaynağının yalnızca planlama amacıyla verdiği tahminî senaryolara göre ilk geliştirme bütçesi 180/130 nm için 0,4–3 milyon $, 28/22 nm için 3–20 milyon $, 5/4 nm için 30–200 milyon $ aralığındadır; bunlar piyasa teklifi değil, editoryal tahmindir ([kaynak](https://anysilicon.com/?p=133346)).
- **wafer.space'in ara yolu:** 1.000 adetlik slotlar, "100 prototip, 100 pilot, kalanı ilk müşteriler" gibi bir küçük ürün lansmanına imkân verir; kurucusu da hizmetin bu amacı taşıdığını belirtiyor ([kaynak](https://www.electronics-lab.com/e-lab-interview-wafer-space-founder-aims-to-make-custom-silicon-accessible-again/)).

### 12.5 Bütçe senaryoları

| Senaryo | Yol | Yaklaşık toplam |
| --- | --- | --- |
| İlk çip, öğrenme | Tiny Tapeout, 1 tile + demo kartı | Birkaç yüz euro |
| Atölye ile ilk çip | Tiny Tapeout çevrimiçi atölyesi (bilet 150 € veya 250 €, çipin bir kopyası demo kartında dahil) ([kaynak](https://tinytapeout.com/online-workshop/)) | 150–250 € |
| Ciddi prototip, 1.000 die | wafer.space çeyrek veya yarım slot + test kartı | 3.000–6.000 $ + PCB |
| Üniversite projesi, ticari teknoloji | EUROPRACTICE mini@sic | 4.000–30.000 € (teknolojiye göre) |
| Ticari ürün, olgun node | Tam maske seti + ticari araçlar + ekip | Yüz binlerce – milyonlarca dolar |

## 13. Paketleme, test ve bring-up

Çip fabrikadan döndüğünde iş bitmez: die'ı bir pakete veya karta bağlaman, bir test kartı tasarlaman ve çipi kontrollü bir sırayla çalıştırman gerekir. Tiny Tapeout bu adımların hepsini senin yerine yapar ve çipi hazır bir demo kartında gönderir; diğer servislerde bu iş sana kalır.

### 13.1 Paketleme seçenekleri

| Yöntem | Nasıl | Avantaj | Dezavantaj | Nerede yaptırılır |
| --- | --- | --- | --- | --- |
| **Çıplak die (bare die, Gel-Pak)** | Die'lar özel kutuda gönderilir | En ucuz; istediğin paketi sonra seçersin | Kendin bağlamak zorundasın | wafer.space (çıplak die seçeneği) |
| **Chip-on-board (COB)** | Die doğrudan PCB'ye yapıştırılır, pad'ler tellerle karta bağlanır, üstü epoksiyle kapatılır | Hızlı ve ucuz; prototip için ideal | Tamir edilemez, küçük kart üzerinde gelir | wafer.space (COB seçeneği), Tiny Tapeout (bazı GF180 shuttle'ları), üniversite laboratuvarları |
| **QFN / QFP** | Plastik paket, kenar bacaklı veya bacaksız | Seri üretime uygun, standart PCB'ye lehimlenir | Paket tasarımı ve kalıp maliyeti; MPW'de genelde ek ücret | EUROPRACTICE paketleme ortakları, OSAT firmaları (ASE, Amkor, JCET gibi), küçük seri paketleme firmaları |
| **Seramik DIP / PGA** | Laboratuvar tipi seramik paket | Soketlenebilir, kaç kez istersen çıkar-tak | Pahalı, büyük | Prototip paketleme hizmetleri |
| **WLCSP** | Die'ın üzerine doğrudan lehim topları eklenir | En küçük paket | İnce hatlı PCB ve montaj gerekir | Fabrika veya OSAT |

**Tasarım aşamasında düşünmen gerekenler:** pad sayısı ve yerleşimi pakete uymalı; besleme ve toprak için birden fazla pad ayır; ESD koruması olmayan pad bırakma; tel bağlama (bonding) diyagramını paketleme firmasının kurallarına göre hazırla.

### 13.2 Test kartı (bring-up board) tasarımı

Test kartını çip üretimdeyken tasarla; çip geldiğinde kart hazır olsun.

- **Araç:** KiCad (ücretsiz). Ticari karşılıkları: Altium Designer, Cadence Allegro/OrCAD, Siemens Xpedition/PADS.
- **Besleme:** Her besleme hattı için ayrı ayarlanabilir regülatör, akım ölçmek için seri direnç veya jumper, bol dekuplaj kapasitörü.
- **Saat:** Ayarlanabilir saat kaynağı (programlanabilir osilatör veya mikrodenetleyiciden üretilen saat).
- **Kontrol:** Çipe reset, konfigürasyon ve test vektörleri göndermek için bir mikrodenetleyici veya FPGA (ör. RP2040, STM32, küçük bir iCE40).
- **Erişim noktaları:** Her önemli sinyal için test noktası, lojik analizör bağlantısı, osiloskop için kısa toprak bağlantılı noktalar.
- **Gerilim seviyeleri:** Çipin I/O gerilimiyle (ör. 1,8 V, 3,3 V, 5 V) kontrol kartının gerilimi farklıysa seviye dönüştürücü.
- **Analog için:** Ayrı analog toprak düzlemi, SMA konnektörler, düşük gürültülü regülatörler (LDO).

**Tiny Tapeout demo kartı:** Tiny Tapeout çipleri, üzerindeki bir mikrodenetleyiciyle istediğin projeyi seçip saat verebildiğin, giriş/çıkışlara Pmod konnektörleriyle erişebildiğin hazır bir kartla gelir. Kendi test kartını tasarlaman gerekmez.

### 13.3 Laboratuvar ekipmanı

| Ekipman | Ne için | Ucuz seçenek | Profesyonel seçenek |
| --- | --- | --- | --- |
| Akım sınırlı laboratuvar güç kaynağı | İlk enerji verme, kısa devre koruması | Ayarlanabilir masaüstü kaynak | Keysight, Rohde & Schwarz programlanabilir kaynaklar |
| Multimetre | Gerilim, akım, direnç | Herhangi bir kaliteli multimetre | 6,5 haneli masaüstü multimetre |
| Lojik analizör | Dijital sinyalleri izleme | sigrok/PulseView uyumlu ucuz analizörler | Saleae, Keysight |
| Osiloskop | Saat, kenarlar, analog sinyaller | 100–200 MHz giriş seviyesi dijital osiloskop | Yüksek bant genişlikli osiloskoplar |
| SMU (kaynak-ölçü birimi) | Transistör ve analog karakterizasyon | — | Keithley, Keysight |
| Spektrum analizörü / VNA | RF ölçümleri | NanoVNA (sınırlı) | Rohde & Schwarz, Keysight |
| Sıcaklık odası veya termal akış | Sıcaklık köşelerinde test | Isı tabancası + termometre (kaba) | Termal akış sistemleri |

### 13.4 Bring-up adımları

1. **Görsel kontrol:** Mikroskopla tel bağlantılarını ve die'ı incele.
2. **Enerjisiz kontrol:** Besleme ile toprak arasında kısa devre olup olmadığını multimetreyle ölç.
3. **Kontrollü enerji verme:** Güç kaynağını düşük akım sınırıyla aç, gerilimi yavaşça artır, çekilen akımı simülasyondaki beklentiyle karşılaştır.
4. **Saat ve reset:** Düşük frekansta saat ver, reset uygula, reset sonrası çıkışların beklenen değerde olup olmadığına bak.
5. **Basit işlev testi:** En basit özellikten başla (ör. bir sayaç çıkışı, bir register'a yazıp okuma).
6. **Tam işlev testi:** Simülasyondaki test vektörlerini (cocotb testlerinden üretilmiş olabilir) gerçek çipe uygula ve sonuçları karşılaştır.
7. **Karakterizasyon:** Maksimum çalışma frekansını, güç tüketimini, gerilim ve sıcaklık aralığını ölç. Analog bloklarda kazanç, gürültü, doğrusallık gibi spesifikasyonları ölç.
8. **İstatistik:** Birden fazla die'ı test et; sonuçlardaki dağılım üretim sapmasını gösterir.
9. **Belgele:** Sonuçları, hataları (errata) ve öğrendiklerini yaz; açık kaynak topluluk yayımlanmış ölçüm sonuçlarına büyük değer verir.

### 13.5 Çip çalışmazsa

- **Akım çok yüksek:** Kısa devre, ESD hasarı veya kilitlenme (latch-up). Beslemeyi hemen kes, başka bir die ile dene.
- **Hiçbir çıkış yok:** Saat, reset ve besleme pinlerini kontrol et; bonding diyagramını pin tablosuyla karşılaştır.
- **Düşük frekansta çalışıp yüksekte bozuluyor:** Zamanlama sorunu; besleme gerilimini biraz artırmak çoğu zaman tanı koydurur.
- **Bazı özellikler yanlış:** RTL veya entegrasyon hatası; aynı senaryoyu gate-level simülasyonda tekrar üret.
- Profesyonel ortamda **FIB (odaklanmış iyon demeti)** ile die üzerinde tel kesip bağlayarak küçük düzeltmeler denenebilir; bir sonraki üretimde (respin) hata giderilir.

### 13.6 Seri üretim testi

Yüksek adetli üretimde her çip otomatik test cihazında (ATE) saniyeler içinde test edilir. Bunun için tasarıma **DFT (Design for Test)** yapıları eklenir: tarama zinciri (scan chain), dahili kendini test (BIST), JTAG. Ayrıntı Bölüm 17'de.

## 14. Uygulamalı ilk proje: Tiny Tapeout'a adım adım

Bu bölümde 8 bitlik ayarlanabilir bir sayaç tasarlayıp test edecek, GDSII dosyasını GitHub üzerinde üretecek ve Tiny Tapeout'a göndereceksin. Açık shuttle TTIHP27a'nın son teslim tarihi 8 Mart 2027'dir ([kaynak](https://www.tinytapeout.com/runs)); IHP shuttle koşullarını (özellikle gönderim) kontrol et, uygun değilse 2027'deki SKY veya GF shuttle'larından birini seç.

### 14.1 Proje: adım boyu ayarlanabilir sayaç

- **İşlev:** Her saat darbesinde sayıcı, girişlerden okunan adım kadar artar. Sonuç 8 çıkış pinine yansır; LED veya 7 segment göstergeyle izlenebilir.
- **Girişler (`ui_in`):** bit 0 = sayım izni (enable), bit 7:4 = adım boyu (1–15).
- **Çıkışlar (`uo_out`):** 8 bitlik sayaç değeri.
- **Çift yönlü pinler (`uio`):** Kullanılmıyor; giriş olarak bırakılıyor.

### 14.2 Adım 1 — Şablon depoyu oluştur

1. GitHub'a giriş yap.
2. Hedef shuttle'ın şablonunu aç: IHP için `TinyTapeout/ttihp-verilog-template`; SKY130 ve GF180 için Tiny Tapeout sitesindeki ilgili şablon.
3. **"Use this template"** düğmesiyle kendi hesabında yeni bir depo oluştur.
4. Deponun **Settings → Pages** bölümünde kaynağı "GitHub Actions" yap; **Actions** sekmesinde iş akışlarının etkin olduğundan emin ol.

Şablon şu dosyaları içerir: `info.yaml` (proje bilgisi), `src/` (Verilog dosyaları), `test/` (cocotb testbench'i), `docs/info.md` (proje açıklaması) ve `.github/workflows` (otomatik derleme). GitHub Action, ASIC dosyalarını LibreLane ile üretir ([kaynak](https://github.com/TinyTapeout/ttihp-verilog-template)).

### 14.3 Adım 2 — Verilog kodunu yaz

Tiny Tapeout'ta üst modülün adı `tt_um_` ile başlamalı ve standart port listesine sahip olmalıdır. `src/project.v` dosyasını şöyle düzenle (`kullaniciadi` yerine kendi GitHub kullanıcı adını yaz):

```verilog
`default_nettype none

module tt_um_kullaniciadi_sayac (
    input  wire [7:0] ui_in,    // özel girişler
    output wire [7:0] uo_out,   // özel çıkışlar
    input  wire [7:0] uio_in,   // çift yönlü pinler: giriş yolu
    output wire [7:0] uio_out,  // çift yönlü pinler: çıkış yolu
    output wire [7:0] uio_oe,   // çift yönlü pinler: 1 = çıkış
    input  wire       ena,      // tasarım seçildiğinde 1
    input  wire       clk,      // saat
    input  wire       rst_n     // aktif-düşük reset
);

    wire       sayim_izni = ui_in[0];
    wire [3:0] adim       = ui_in[7:4];

    reg [7:0] sayac;

    always @(posedge clk) begin
        if (!rst_n)
            sayac <= 8'd0;
        else if (sayim_izni)
            sayac <= sayac + {4'd0, adim};
    end

    assign uo_out  = sayac;
    assign uio_out = 8'd0;
    assign uio_oe  = 8'd0;   // tüm uio pinleri giriş

    // Kullanılmayan girişler için uyarıyı bastır
    wire _unused = &{ena, ui_in[3:1], uio_in, 1'b0};

endmodule
```

**Bu kodda dikkat edilecek noktalar:**

- `default_nettype none`: Yanlış yazılmış sinyal adlarının sessizce yeni tel oluşturmasını engeller.
- Reset senkron ve aktif-düşüktür (`rst_n` = 0 iken sıfırlanır).
- Kullanılmayan çıkışlar mutlaka bir değere bağlanmalıdır; başıboş çıkış bırakma.

### 14.4 Adım 3 — `info.yaml` dosyasını doldur

Başlıca alanlar: proje adı (`title`), yazar (`author`), kısa açıklama (`description`), dil (`language: Verilog`), saat frekansı (`clock_hz`), tile boyutu (`tiles`, ör. "1x1"), üst modül (`top_module: tt_um_kullaniciadi_sayac`), kaynak dosyalar (`source_files: [project.v]`) ve pin açıklamaları (`pinout`). Pin açıklamaları Tiny Tapeout'un çip belgesine otomatik eklenir.

### 14.5 Adım 4 — cocotb ile test yaz

`test/test.py` dosyasını şöyle uyarlayabilirsin:

```python
import cocotb
from cocotb.clock import Clock
from cocotb.triggers import ClockCycles

@cocotb.test()
async def sayac_testi(dut):
    cocotb.start_soon(Clock(dut.clk, 10, unit="us").start())

    # Reset
    dut.ena.value = 1
    dut.ui_in.value = 0
    dut.uio_in.value = 0
    dut.rst_n.value = 0
    await ClockCycles(dut.clk, 5)
    dut.rst_n.value = 1
    await ClockCycles(dut.clk, 1)
    assert dut.uo_out.value == 0, "Reset sonrası sayaç 0 olmalı"

    # Adım = 3, sayım izni = 1
    dut.ui_in.value = (3 << 4) | 1
    await ClockCycles(dut.clk, 10)
    dut.ui_in.value = 0          # sayımı durdur
    await ClockCycles(dut.clk, 2)
    assert dut.uo_out.value == 30, f"Beklenen 30, okunan {int(dut.uo_out.value)}"
```

Testi yerelde çalıştırmak için IIC-OSIC-TOOLS konteynerinde veya Icarus Verilog + cocotb kurulu bir ortamda `test/` klasörüne gidip `make` komutunu ver. Dalga formunu `tb.vcd`/`tb.fst` dosyasından GTKWave veya Surfer ile incele. Not: cocotb sürümüne göre `Clock` parametresinin adı (`unit` / `units`) farklı olabilir; şablondaki örneği esas al.

### 14.6 Adım 5 — GitHub'a gönder ve sonuçları incele

1. Değişiklikleri `git add`, `git commit`, `git push` ile yükle.
2. **Actions** sekmesinde üç iş akışının yeşil olmasını bekle:
   - **test:** cocotb testlerini çalıştırır.
   - **gds:** LibreLane ile sentez, yerleştirme, yönlendirme ve DRC/LVS yapar; GDS'i ve 3B görünümü üretir.
   - **docs:** `info.md` ve `info.yaml`'dan belgeyi kontrol eder.
3. GDS iş akışının özet sayfasında hücre sayısını, alan kullanımını ve zamanlama sonuçlarını gör. GitHub Pages bağlantısından tasarımının 3B görüntüsünü aç.
4. Kırmızı olan iş akışı varsa günlüğü (log) aç, ilk hatayı bul, düzelt ve tekrar gönder.

### 14.7 Adım 6 — FPGA'de dene (isteğe bağlı ama önerilir)

Şablonun FPGA iş akışı tasarımı bir FPGA bitstream'ine dönüştürebilir. Tiny Tapeout'un pin düzenine uygun bir FPGA kartında sayaç çalışıyorsa çip de büyük olasılıkla çalışacaktır.

### 14.8 Adım 7 — Gönder (submit)

1. app.tinytapeout.com adresinde GitHub hesabınla giriş yap.
2. Tile'ı (ve istersen demo kartını) satın al.
3. Yeni gönderim oluştur, depo bağlantını ve başarılı GDS iş akışını seç.
4. Son teslim tarihine kadar istediğin kadar güncelleme gönderebilirsin; geçerli olan, tarihten önceki son gönderimdir.

### 14.9 Adım 8 — Bekle, teslim al, test et

Çip geldiğinde demo kartını USB'ye tak, kartın yazılımıyla kendi projeni seç, saat frekansını ayarla, girişleri değiştir ve çıkışları gözlemle. Simülasyondaki testi gerçek çip üzerinde tekrarla.

### 14.10 Sonraki projeler için fikirler

| Seviye | Proje | Öğrettikleri |
| --- | --- | --- |
| Başlangıç | PWM üreteci, 7 segment sayaç, UART verici | Zamanlayıcılar, durum makineleri |
| Başlangıç–Orta | VGA desen üreteci | Zamanlama ve senkronizasyon (Tiny Tapeout'ta çok popüler) |
| Orta | SPI/I2C çevre birimi, CRC hızlandırıcı, küçük FIR filtresi | Protokoller, DSP |
| Orta–İleri | Küçük RISC-V çekirdeği (SERV, kendi tasarımın) | Mimari, bellek arayüzü |
| İleri | Analog tile: halka osilatör, karşılaştırıcı, DAC | Analog akış, özel GDS gönderimi |
| İleri | wafer.space'te tam çip: kendi padframe'in, birden fazla blok | Tam çip entegrasyonu |

## 15. Yapay zeka destekli çip tasarımı

Büyük dil modelleri (LLM) bugün çip tasarımının "dil" tarafında — spesifikasyon, RTL, testbench, betik yazma ve hata ayıklama — ciddi hız kazandırıyor; fiziksel tasarımda ve sign-off'ta ise hâlâ yardımcı rolünde. Doğru kullanım, yapay zekayı hızlı bir yardımcı olarak kullanıp her çıktısını doğrulamaktır.

### 15.1 Bugüne kadar gösterilenler

- **2023, Chip-Chat:** Bir tapeout'un HDL kodunun tamamı ilk kez bir LLM'e (GPT-4) yazdırıldı; tasarım Tiny Tapeout üzerinden üretildi. Tüm konuşma kayıtları ve üretilen Verilog açık olarak yayımlandı ([kaynak](https://arxiv.org/pdf/2305.13243)).
- **Ocak 2026, eğitim çalışması:** Tiny Tapeout altyapısı üzerine kurulmuş LLM destekli bir tarayıcı ortamıyla, çip tasarımı deneyimi olmayan 18 lise öğrencisi 90 dakikada 130 nm teknolojide sekiz çalışan VGA çip tasarımı çıkardı ([kaynak](https://arxiv.org/abs/2601.13815)).
- **2026, OpenAI Jalapeño:** OpenAI'ın ilk yapay zeka hızlandırıcı çipinde ilk RTL'den tapeout'a yaklaşık dokuz ay geçti. Ön uç akışı, Google'ın açık kaynak yüksek seviye sentez aracı XLS üzerine kuruldu; yapay zeka yazılıma benzeyen işlerde iyi sonuç verdi. Fiziksel tasarım ise büyük ölçüde Broadcom'a bırakıldı ve mühendisler "son karar verici" olarak kaldı ([kaynak](https://spectrum.ieee.org/llms-for-chip-design)).

### 15.2 Yapay zekanın işe yaradığı yerler

| Görev | Nasıl kullanılır | Risk |
| --- | --- | --- |
| Kavram öğrenme | "Setup ve hold farkını örnekle anlat", "bu Yosys uyarısı ne demek" | Düşük; ama kritik bilgiyi dökümandan doğrula |
| Spesifikasyon yazma | Fikri test edilebilir maddelere dönüştürme, pin tablosu, register haritası | Düşük |
| RTL taslaktırı | Modül iskeleti, FSM, FIFO, protokol denetleyicisi | **Yüksek:** derlenen ama yanlış davranan kod |
| Testbench ve test senaryoları | cocotb testleri, köşe durumları, rastgele uyarıcılar | Orta; test de yanlış olabilir |
| Formal özellik (assertion) yazma | SystemVerilog Assertion / SBY özellikleri | Orta |
| Akış betikleri ve yapılandırma | LibreLane `config.yaml`, Makefile, Tcl, Python betikleri | Düşük–Orta |
| Günlük (log) ve rapor yorumlama | DRC/LVS/STA hatalarını açıklama, çözüm önerme | Düşük |
| Analog hesaplar | gm/Id hesabı, Jupyter defteri, ilk boyutlandırma | Orta; simülasyonla doğrula |
| Belgeleme | `info.md`, veri sayfası, kullanım kılavuzu | Düşük |

### 15.3 Yapay zekanın zayıf olduğu yerler

- **Doğrulamayı yerine koyamaz:** LLM'in yazdığı Verilog sözdizimi olarak doğru olup mantıksal olarak yanlış olabilir. Silisyumda yama yapılamaz; her blok simülasyon, mümkünse formal doğrulama ve FPGA ile kanıtlanmalıdır.
- **Fiziksel tasarım ve sign-off:** Floorplan, zamanlama kapanışı ve DRC düzeltmeleri araçların ve mühendisin işidir; LLM ancak raporları yorumlayıp yön gösterebilir.
- **Analog sezgi:** Topoloji seçimi, layout'ta eşleştirme ve parazitik etkiler deneyim ister.
- **Güncel olmayan bilgi:** Araç ve PDK'lar hızla değişir (örneğin OpenLane'in LibreLane olması); model eski komutlar önerebilir. Resmi döküman her zaman önceliklidir.

### 15.4 Ticari yapay zeka EDA araçları (ücretli)

- **Synopsys.ai:** DSO.ai (tasarım alanı optimizasyonu), VSO.ai (doğrulama), Synopsys.ai Copilot (üretken yapay zeka asistanı).
- **Cadence:** Cerebrus (yapay zeka ile yerleştirme-yönlendirme optimizasyonu), JedAI veri platformu, Verisium (doğrulama).
- **Siemens EDA:** Solido (yapay zekalı analog varyasyon analizi), Questa ve Calibre içinde yapay zeka destekli özellikler.

### 15.5 Açık kaynak tarafta yapay zeka

- Genel amaçlı LLM'ler (Claude, GPT, Gemini ve açık ağırlıklı modeller) Verilog, cocotb, Tcl ve Python üretmekte yeterince iyidir.
- **Benchmark'lar:** VerilogEval ve RTLLM, modellerin Verilog üretme başarısını ölçmek için kullanılan açık test setleridir ([kaynak](https://arxiv.org/pdf/2404.08029)).
- **Ajan tabanlı akışlar:** Spesifikasyondan GDS'e kadar LLM ajanlarını araştıran akademik çalışmalar ve hackathon'lar (ör. ICLAD Spec2Tapeout) yaygınlaşıyor ([kaynak](https://forge.engineering.asu.edu/wp-content/uploads/2026/03/Rauniyar_FURI.pdf)).

### 15.6 Yapay zekayla çalışma yöntemi (önerilen döngü)

1. **Spesifikasyonu sen yaz** (veya yapay zekayla birlikte yaz, ama son halini sen onayla).
2. **Yapay zekadan önce testi iste**, sonra RTL'yi. Test, spesifikasyonun koda dönüşmüş halidir.
3. RTL'yi iste, **lint ve simülasyonu çalıştır**, hataları modele geri ver.
4. Kritik özellikler için **formal assertion** ekle.
5. **FPGA'de dene.**
6. LibreLane'i çalıştır; zamanlama ve DRC raporlarını modele yorumlat ama düzeltmeyi kendin onayla.
7. Her adımda üretilen kodu **okumadan ve anlamadan** çipe koyma.

Bu döngüyle yapay zeka özellikle öğrenme eğrisinin başında (sözdizimi, araç kullanımı, hata mesajları) haftalar kazandırır; tasarım kararı ve doğrulama sorumluluğu ise tasarımcıda kalır.

## 16. Türkiye'den erişim notları

Türkiye'den açık kaynak çip tasarımı yapmak için bir engel yoktur: araçların hepsi ücretsiz indirilebilir, SKY130 ve GF180MCU shuttle'ları uluslararası gönderim yapar. Dikkat edilmesi gereken üç nokta vardır: IHP kaynaklı bazı shuttle'ların AB'ye sınırlı gönderim koşulları, gümrük ve ödeme işlemleri, ticari araçların lisans koşulları.

### 16.1 Hangi servis Türkiye'den kullanılabilir

| Servis | Türkiye'den durum | Not |
| --- | --- | --- |
| Açık kaynak araçlar ve PDK'lar | Kullanılabilir | GitHub ve Docker üzerinden serbestçe indirilir |
| Tiny Tapeout SKY ve GF shuttle'ları | Genel olarak kullanılabilir | Sipariş anında gönderim ülkesi listesini kontrol et |
| Tiny Tapeout IHP shuttle'ları | **Koşulları kontrol et** | IHP'nin ücretsiz açık kaynak shuttle'ına dayanan önceki IHP turlarında çipler satılmayıp en fazla iki yıllığına ödünç veriliyor ve yalnızca AB veya İsviçre'ye gönderiliyordu; Tiny Tapeout 2026 için bu kısıtların gevşetilmesini araştıracağını belirtmişti ([kaynak](https://docs.google.com/document/d/12KPutDPBst7FF0ncB1qyxErDYeATmXoQLGjRq38dfjU/mobilebasic)). TTIHP27a'nın sayfasındaki güncel koşulları oku. |
| wafer.space | Kullanılabilir | Crowd Supply üzerinden kartla ödeme; gümrük işlemlerini hesaba kat |
| IHP ücretsiz açık kaynak MPW | Kısıtlı olabilir | AB/İsviçre gönderim koşulu ve ödünç modeli uygulanmıştı; bir AB ortaklı proje üzerinden katılım bir yol olabilir |
| EUROPRACTICE | **Üniversiteler ve kamu araştırma laboratuvarları için uygun** | Türkiye, EUROPRACTICE'in uygun ülkeler listesinde yer alıyor; kurum üye olup yıllık üyelik ücretini ödedikten sonra hizmetleri kullanabilir ([kaynak](https://www.europractice.stfc.ac.uk/membership/eligible.html)) |
| Muse Semiconductor, ChipFoundry | Ticari teklif ve NDA ile | Şirketler için doğrudan iletişim |

### 16.2 Ödeme, gümrük ve kargo

- **Ödeme:** Tiny Tapeout ve Crowd Supply uluslararası kredi kartı kabul eder. Kur farklarını ve kartın yurt dışı işlem ücretini hesaba kat.
- **Gümrük:** Yurt dışından gelen elektronik kartlar ve çipler gümrük vergisine ve KDV'ye tabi olabilir. Küçük gönderiler için uygulanan muafiyet limitleri ve oranlar sık değişir; sipariş öncesi güncel mevzuatı kontrol et.
- **Kurumsal alımlar:** Üniversite veya şirket adına alımda proforma fatura, ithalat beyannamesi ve gerekiyorsa ihracat kontrol belgeleri istenebilir; satın alma birimiyle erken iletişime geç.

### 16.3 Ticari araçlar ve ihracat kontrolü

- Açık kaynak EDA araçları için lisans sınırlaması yoktur.
- Ticari EDA araçları ve ileri node PDK'ları ABD ve AB ihracat kontrolü kurallarına tabidir. Lisans sözleşmesi sırasında son kullanıcı ve son kullanım beyanı istenmesi olağandır; savunma amaçlı projelerde ek izinler gerekebilir.
- Çin menşeli servisler (ör. ICsprout) için de lojistik ve ihracat koşullarını ayrıca kontrol et.

### 16.4 Türkiye'deki üretim ve tasarım altyapısı

- **TÜBİTAK BİLGEM YİTAL (Gebze):** 1983'te kurulan Yarı İletken Teknolojileri Araştırma Laboratuvarı; milli kripto algoritmalarının kendi CMOS teknolojisiyle ASIC olarak üretildiği tesis ([kaynak](https://en.bilgem.tubitak.gov.tr/wp-content/uploads/sites/8/bilgem_teknoloji_dergisi-11.sayi_.pdf)). Daha çok savunma ve stratejik ihtiyaçlara yönelik; bireysel MPW hizmeti sunmaz.
- **Yeni 110 nm tesis:** Sanayi ve Teknoloji Bakanı Mehmet Fatih Kacır, TÜBİTAK Gebze yerleşkesinde inşa edilen 200 mm wafer ve 110 nm üretim tesisinin 2027'de devreye gireceğini açıkladı ([kaynak](https://teknoblog.com/tubitak-cip-uretim-tesisi-2027-yilinda-devreye-alinacak)). Tesisin dış kullanıcılara MPW sunup sunmayacağı henüz belli değil.
- **Devlet destekleri:** HIT-Çip Programı kapsamında 5 milyar dolarlık destek çerçevesi ve yerli tasarım şirketlerini büyük sanayi kuruluşlarıyla buluşturan Rekabet Öncesi İşbirliği Programı (RİP) açıklandı ([kaynak](https://www.24saatgazetesi.com/bakan-kacir-kimlik-karti-ve-savunma-sistemlerinin-cipleri-turkiyede-uretilecek)).
- **Şirket ve girişim destekleri:** TÜBİTAK 1501 (Sanayi Ar-Ge) ve 1507 (KOBİ Ar-Ge Başlangıç) programları çip tasarım projelerinin araç, MPW ve personel giderlerini karşılamak için kullanılabilir; 1812 BİGG programının 2026-1 çağrısında tohum öncesi girişimlere %3 hisse karşılığında 1.350.000 TL yatırım öngörüldü ([kaynak](https://tubitak.gov.tr/tr/arama?page=763)).
- **Öğrenciler için:** TEKNOFEST kapsamında TÜBİTAK BİLGEM'in teknik yürütücülüğünde düzenlenen Çip Tasarım Yarışması'na Türkiye'de ve yurt dışında okuyan ön lisans, lisans ve yüksek lisans öğrencileri başvurabiliyor ([kaynak](https://tubitak.gov.tr/tr/duyuru/cip-tasarim-yarismasi-tasarim-raporu-sonuclari-aciklandi-0)).
- **Avrupa programları:** Türkiye Horizon Europe'a katılıyor; EUROPRACTICE uygunluğu da Horizon Europe KDT JU (bugünkü Chips JU) katılımına bağlanmış durumda. AB ortaklı projeler, IHP ve EUROPRACTICE imkânlarına erişimi kolaylaştırır.

### 16.5 Türkiye'den başlayan biri için pratik yol

1. Araçları kur (Bölüm 5) ve ilk tasarımı GitHub üzerinden yap (Bölüm 14).
2. İlk üretim için **Tiny Tapeout SKY veya GF shuttle'ını** seç; IHP shuttle'ını ancak gönderim koşulları Türkiye'yi kapsıyorsa tercih et.
3. Üniversitedeysen bölümünün veya kurumunun EUROPRACTICE üyeliğini sor; üye değilse üyelik başvurusu için birim sorumlusuyla görüş.
4. Şirket veya girişimsen wafer.space ile küçük seri prototip planla; TÜBİTAK 1501/1507 veya BİGG desteğiyle maliyeti karşılamayı değerlendir.
5. Topluluklara katıl: Tiny Tapeout Discord, FOSSi Foundation, wafer.space Discord/Matrix, Open Source Silicon Slack. Türkçe kaynak az olduğu için bu topluluklar en hızlı yardım kaynağıdır.

## 17. İleri seviye konular

İlk birkaç çipten sonra profesyonel tasarımda karşına çıkacak konular aşağıdadır. Her biri başlı başına bir uzmanlık alanıdır; burada ne oldukları, neden önemli oldukları ve hangi araçlarla çalışıldığı özetlenmiştir.

### 17.1 Test edilebilirlik için tasarım (DFT)

Üretilen her çipte küçük üretim kusurları olabilir; DFT bu kusurları saniyeler içinde bulabilmek için tasarıma eklenen yapılardır.

- **Scan chain (tarama zinciri):** Tüm flip-flop'lar test modunda uzun bir kaydırmalı yazmaca dönüşür; iç durum dışarıdan yüklenip okunabilir.
- **ATPG (otomatik test deseni üretimi):** Kusurları yakalayacak test desenlerini otomatik üretir; kapsama yüzdesi (fault coverage) hedeflenir.
- **BIST (dahili kendini test):** Bellekler (MBIST) ve mantık (LBIST) için çip içinde test devresi.
- **JTAG (IEEE 1149.1):** Test ve hata ayıklama için standart 4–5 pinli arayüz.
- **Araçlar:** Ücretsiz: Fault (açık kaynak DFT araç seti), LibreLane DFT eklentileri, Yosys ile basit scan ekleme. Ücretli: Siemens Tessent, Synopsys TestMAX, Cadence Modus.

### 17.2 Düşük güç tasarımı

- **Clock gating:** Kullanılmayan blokların saatini durdurarak dinamik gücü düşürmek.
- **Power gating:** Kullanılmayan blokların beslemesini tamamen kesmek; şalt anahtarları, izolasyon ve durum saklama (retention) hücreleri gerekir.
- **Multi-Vt:** Kritik olmayan yollarda düşük sızıntılı (yüksek eşikli) hücreler kullanmak.
- **DVFS:** İş yüküne göre gerilim ve frekansı değiştirmek.
- **UPF/CPF:** Güç alanlarını ve stratejileri tanımlayan standart dosya formatları; ticari akışlarda tam desteklenir, açık akışlarda sınırlıdır.

### 17.3 Saat alanları arası geçiş (CDC) ve reset tasarımı

Farklı saatlerle çalışan bloklar arasında sinyal taşımak metastabiliteye yol açabilir. Çözümler: iki flip-flop senkronizatör, gri kodlu asenkron FIFO, el sıkışma (handshake) protokolleri. Reset için "asenkron başlat, senkron bırak" kuralı uygulanır. CDC hataları simülasyonda nadiren görülür; bu yüzden özel CDC analiz araçları (ücretli: SpyGlass CDC, Questa CDC, Real Intent Meridian) kullanılır.

### 17.4 İleri doğrulama

- **UVM:** SystemVerilog tabanlı endüstri standardı doğrulama metodolojisi; tam desteği ticari simülatörlerdedir, Verilator desteği gelişmektedir; Python'da pyuvm alternatifi vardır.
- **Kapsama tabanlı doğrulama:** Kod kapsaması ve fonksiyonel kapsama (covergroup) hedefleriyle "ne kadar test ettim" sorusunu ölçmek.
- **Eşdeğerlik kontrolü:** RTL ile sentez sonrası netlist'in matematiksel olarak aynı olduğunu kanıtlamak (Yosys EQY; ticari Formality, Conformal).
- **Emülasyon:** Milyarlarca saat döngüsünü simüle etmek için FPGA tabanlı büyük donanımlar (Palladium, ZeBu, Veloce).

### 17.5 Güvenilirlik

- **Elektromigrasyon (EM):** Yüksek akım yoğunluğu yıllar içinde metal telleri aşındırır; güç hatları yeterince geniş olmalıdır.
- **IR drop:** Besleme ağındaki gerilim düşümü zamanlamayı bozar.
- **ESD ve latch-up:** Statik elektrik ve parazitik tiristor yapılarına karşı pad ve guard ring tasarımı.
- **Yaşlanma (aging):** Transistör parametrelerinin yıllar içinde kayması (NBTI, HCI).
- **Radyasyon dayanımı:** Uzay ve yüksek irtifa uygulamaları için tek olay bozulmalarına (SEU) karşı üçlü yedekleme (TMR) ve hata düzeltme kodları. Tiny Tapeout'un TT06 çipleri de yüzlerce açık kaynak tasarımı taşıyarak alçak Dünya yörüngesine fırlatıldı ([kaynak](https://tinytapeout.com/news/2025-review/)).

### 17.6 Donanım güvenliği

- **Yan kanal saldırıları:** Güç tüketimi veya elektromanyetik yayılımdan gizli anahtar çıkarma; karşı önlem olarak maskeleme ve sabit zamanlı tasarım.
- **Hata enjeksiyonu (fault injection):** Gerilim veya saat oynamalarıyla çipi yanlış davrandırma.
- **Donanım truva atı ve tedarik zinciri güvenliği:** Açık kaynak tasarım ve tekrarlanabilir akışlar burada şeffaflık sağlar.
- **Açık kaynak örnekler:** OpenTitan (güvenli kök), Tillitis TKey ekosistemi.

### 17.7 Chiplet ve gelişmiş paketleme

Büyük sistemler tek bir dev die yerine, aynı pakette birbirine bağlanan küçük die'lardan (chiplet) oluşturuluyor. Ara yüzey (interposer) üzerinde 2,5B ve üst üste 3B birleştirme, UCIe gibi chiplet arayüz standartları bu alanın temelidir. Açık kaynak tarafta IHP, interposer teknolojisi için açık montaj tasarım kiti (Open ADK) yayımladı ([kaynak](https://www.leibniz-gemeinschaft.de/en/about-us/whats-new/news/forschungsnachrichten-single/newsdetails/offenes-chiplet-design)).

### 17.8 Diğer uzmanlık alanları

| Alan | Ne | Başlangıç noktası |
| --- | --- | --- |
| Yüksek seviye sentez (HLS) | C++/DSLX'ten RTL üretmek | Google XLS (ücretsiz), Siemens Catapult, AMD Vitis HLS (ücretli) |
| SRAM ve bellek derleyicileri | Çip içi bellek üretimi ve entegrasyonu | OpenRAM (ücretsiz), fabrika bellek derleyicileri (ticari) |
| PLL ve saat üretimi | Çip içinde yüksek frekanslı, düşük titreşimli saat | Açık analog projeler, Razavi'nin PLL kitabı |
| Yüksek hızlı seri arayüzler (SerDes) | Gbps seviyesinde veri iletimi | İleri node ve ticari IP ağırlıklı |
| Silisyum fotonık | Işıkla veri taşıyan çipler | gdsfactory (ücretsiz), IHP ve GlobalFoundries fotonık süreçleri |
| eFPGA | ASIC içine programlanabilir mantık | FABulous, OpenFPGA (ücretsiz) |
| DFM ve verim | Üretilebilirlik ve verim artırma | Fabrika kuralları, Calibre DFM (ücretli) |
| ECO (son dakika değişikliği) | Tapeout'a yakın küçük düzeltmeleri tüm akışı tekrarlamadan yapmak | OpenROAD ECO özellikleri, ticari P&R araçları |

## 18. Öğrenme yol haritası ve zaman çizelgesi

Sıfırdan başlayan biri, haftada 8–10 saat ayırarak ilk tasarımını yaklaşık 2–4 ayda Tiny Tapeout'a gönderebilir; çip üretimden dönerken fiziksel tasarımı derinleştirmeye devam eder. Aşağıdaki süreler tahminîdir ve kişinin geçmişine göre değişir.

![Öğrenme yol haritası: 6 faz, her fazın sonunda bir kapı](images/yol-haritasi.png)

Her faz bir "kapı" ile biter: kapıdaki ölçütü karşılamadan bir sonraki faza geçmek, sonraki fazı gereksiz zorlaştırır. Faz 4 (analog) yalnızca analog veya karma sinyal hedefin varsa gereklidir.

### 18.1 Fazlara göre kaynaklar ve araçlar

| Faz | Kullanacağın araçlar | Ana kaynaklar | Somut çıktı |
| --- | --- | --- | --- |
| 0 — Temeller | Tarayıcı (HDLBits), Linux veya WSL2, Git | HDLBits, Harris & Harris, Nand2Tetris | Çözülmüş alıştırmalar, ilk Verilog modüllerin |
| 1 — Simülasyon ve FPGA | Icarus, Verilator, cocotb, GTKWave/Surfer, OSS CAD Suite, iCE40/ECP5 kartı | ZipCPU blogu, Pong Chu'nun kitabı | Test edilmiş UART/PWM/SPI bloğu |
| 2 — İlk tapeout | Tiny Tapeout şablonu, GitHub Actions | Tiny Tapeout dökümantasyonu (Bölüm 14) | Gönderilmiş tasarım; aylar sonra elinde çip |
| 3 — Fiziksel tasarım | IIC-OSIC-TOOLS, LibreLane, OpenROAD, KLayout | LibreLane ve OpenROAD öğreticileri, Weste & Harris | Kendi ayarladığın LibreLane çalıştırması, temiz raporlar |
| 4 — Analog | Xschem, ngspice, CACE, Magic, KLayout, pygmid | JKU Analog dersi, Razavi | Ölçülmeye hazır analog blok |
| 5 — Tam çip | LibreLane + makrolar, KiCad, laboratuvar ekipmanı | wafer.space şablonu ve Discord'u | 1.000 die, test kartı, ölçüm raporu |

### 18.2 Haftalık çalışma düzeni önerisi

- **Hafta içi (3 × 2 saat):** Okuma ve kısa alıştırmalar (HDLBits, kitap bölümleri, öğretici adımları).
- **Hafta sonu (1 × 3–4 saat):** Proje günü: bir bloğu yaz, testini geçir, GitHub'a gönder.
- **Her ay:** Bir bloğu tamamla ve belgele; tamamlanmış projeler portföyünü oluşturur.
- **Her shuttle:** Kapanış tarihini takvimine yaz ve en az iki hafta önceden "yeşil GDS"ye ulaşmayı hedefle.

### 18.3 Kariyer açısından

Açık kaynak araçlarla öğrenilen kavramlar (RTL, doğrulama, STA, DRC/LVS) ticari araçlara doğrudan aktarılır; sadece arayüz ve komutlar değişir. GitHub'da yayımlanmış, üretilmiş ve ölçülmüş tasarımlar, çip tasarımı pozisyonlarına başvururken güçlü bir portföydür.

## 19. Kaynaklar

Dökümandaki güncel bilgiler (fiyatlar, takvimler, sürümler) aşağıdaki sayfalardan Aralık 2026'da derlendi. Fiyat ve tarihler değişebilir; sipariş veya başvuru öncesi resmi sayfayı kontrol et.

**Üretim servisleri**

- [Tiny Tapeout — shuttle takvimi](https://www.tinytapeout.com/runs)
- [Tiny Tapeout — ana sayfa ve fiyat hesaplayıcısı](https://tinytapeout.com/)
- [Tiny Tapeout — müşteri SSS (Efabless sonrası dönem, IHP koşulları)](https://docs.google.com/document/d/12KPutDPBst7FF0ncB1qyxErDYeATmXoQLGjRq38dfjU/mobilebasic)
- [Tiny Tapeout — çevrimiçi atölye](https://tinytapeout.com/online-workshop/)
- [Tiny Tapeout — ChipFoundry sponsorluğu](https://tinytapeout.com/news/chipfoundry-sponsor/)
- [Tiny Tapeout — IHP Verilog şablonu](https://github.com/TinyTapeout/ttihp-verilog-template)
- [wafer.space GF180MCU Run 1](https://www.crowdsupply.com/wafer-space/gf180mcu-run-1)
- [wafer.space GF180MCU Run 2](https://www.crowdsupply.com/wafer-space/gf180mcu-run-2)
- [wafer.space GF180MCU Run 3](https://www.crowdsupply.com/wafer-space/gf180mcu-run-3)
- [wafer.space kurucusu röportajı (Electronics-Lab)](https://www.electronics-lab.com/e-lab-interview-wafer-space-founder-aims-to-make-custom-silicon-accessible-again/)
- [eeNews Europe — Tiny Tapeout ve ChipFoundry](https://www.eenewseurope.com/en/tiny-tapeout-sees-industrial-boost-as-it-recovers-from-efabless-closure/)
- [IHP Open DesignLib / ücretsiz MPW](https://ihp-open-ip.readthedocs.io/en/latest/)
- [Cadence ve SkyWater MPW hizmeti](https://www.design-reuse.com/blog/56209-next-steps-for-the-cadence-and-skywater-mpw-service/)
- [Muse Semiconductor SSS](https://musesemi.com/faq)
- [AnySilicon — 2026 prototip fiyatları ve bütçe modelleri](https://anysilicon.com/?p=133346)

**PDK'lar ve araçlar**

- [IIC-OSIC-TOOLS (JKU)](https://github.com/iic-jku/IIC-OSIC-TOOLS)
- [LibreLane — başlangıç rehberi](https://librelane.readthedocs.io/en/latest/getting_started/index.html)
- [LibreLane 3.0 duyurusu (FOSSi Foundation)](https://fossi-foundation.org/librelane/blog/2026-03-25-website_release_3-0)
- [OpenLane 2'den LibreLane'e geçiş (İssoh, Japonca)](https://www.issoh.co.jp/md/tech/10733)
- [IHP Open PDK dökümantasyonu — LibreLane kurulumu](https://ihp-open-pdk-docs.readthedocs.io/en/latest/digital/librelane_setup.html)
- [IHP — EUROPRACTICE teknoloji broşürü (Şubat 2026)](https://europractice-ic.com/wp-content/uploads/2026/02/IHP_February_2026.pdf)
- [IHP SG13G2 AMS çip şablonu](https://github.com/iic-jku/ihp-sg13g2-ams-chip-template)
- [IHP SG13G2 AMS öğreticisi (PDF)](https://iic-jku.github.io/ihp-sg13g2-ams-chip-template/index.pdf)
- [GF180MCU açık PDK özeti](https://vlsida.github.io/chip-tutorials/gf180mcu.html)
- [ICsprout 55 nm PDK](https://gitee.com/RV4Kids/icsprout55-pdk)
- [FSi — ICsprout fiyat bilgisi](https://mastodon.f-si.org/@fsi/114827906876417229)
- [IHP Open ADK (chiplet)](https://www.leibniz-gemeinschaft.de/en/about-us/whats-new/news/forschungsnachrichten-single/newsdetails/offenes-chiplet-design)

**Öğrenme kaynakları**

- [JKU Analog Circuit Design dersi](https://research.jku.at/en/publications/analog-circuit-design/)
- [JKU Radio-Frequency Integrated Circuits dersi (PDF)](https://iic-jku.github.io/radio-frequency-integrated-circuits/rfic.pdf)
- [RESCHIP4EU Open-Source ASIC Design kursu](https://digital-skills-jobs.europa.eu/en/learning-space/training-catalogue/open-source-asic-design-reschip4eu)

**Ticari araçlar ve erişim programları**

- [SemiAnalysis — EDA pazarı özeti](https://newsletter.semianalysis.com/p/eda-market-primer?open=false)
- [Synopsys — Ansys satın alımının tamamlanması](https://news.synopsys.com/2025-07-17-Synopsys-Completes-Acquisition-of-Ansys)
- [EUROPRACTICE üyelik türleri ve ücretleri](https://www.europractice.stfc.ac.uk/membership/membership.html)
- [EUROPRACTICE uygun ülkeler](https://www.europractice.stfc.ac.uk/membership/eligible.html)
- [Cadence University Program SSS (2025)](https://www.cadence.com/content/dam/cadence-www/global/en_US/documents/terms-and-conditions/2025-university-program-faqs.pdf)
- [Synopsys Cloud Startup Program](https://synopsys.com/cloud/startup-program.html)
- [Synopsys Cloud FlexEDA](https://synopsys.com/blogs/chip-design/ai-chip-startups-cloud-eda-tools.html)

**Yapay zeka ve çip tasarımı**

- [Chip-Chat (arXiv 2305.13243)](https://arxiv.org/pdf/2305.13243)
- [From RTL to Prompt Coding (arXiv 2601.13815)](https://arxiv.org/abs/2601.13815)
- [Multi-Expert LLM Architecture for Verilog (arXiv 2404.08029)](https://arxiv.org/pdf/2404.08029)
- [IEEE Spectrum — LLMs for chip design (OpenAI Jalapeño)](https://spectrum.ieee.org/llms-for-chip-design)
- [ASU — Spesifikasyondan GDS'e AI ajanları (poster)](https://forge.engineering.asu.edu/wp-content/uploads/2026/03/Rauniyar_FURI.pdf)

**Türkiye**

- [TÜBİTAK BILGEM Teknoloji Dergisi (YİTAL)](https://en.bilgem.tubitak.gov.tr/wp-content/uploads/sites/8/bilgem_teknoloji_dergisi-11.sayi_.pdf)
- [Teknoblog — TÜBİTAK 110 nm tesis](https://teknoblog.com/tubitak-cip-uretim-tesisi-2027-yilinda-devreye-alinacak)
- [HIT-Çip ve RİP açıklaması](https://www.24saatgazetesi.com/bakan-kacir-kimlik-karti-ve-savunma-sistemlerinin-cipleri-turkiyede-uretilecek)
- [TÜBİTAK duyuruları (BİGG 2026-1)](https://tubitak.gov.tr/tr/arama?page=763)
- [TEKNOFEST Çip Tasarım Yarışması duyurusu](https://tubitak.gov.tr/tr/duyuru/cip-tasarim-yarismasi-tasarim-raporu-sonuclari-aciklandi-0)
- [Tiny Tapeout 2025 yılı değerlendirmesi](https://tinytapeout.com/news/2025-review/)
