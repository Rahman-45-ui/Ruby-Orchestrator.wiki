<html><head></head><body><h1><span>Architecture</span></h1><p><span>Ruby Orchestrator, Ruby tabanlı bir yürütme ve orkestrasyon katmanını Rust tabanlı workflow doğrulama sistemiyle birleştiren modüler bir mimariye sahiptir.</span></p><p><span>Sistem; workflow yönetimi, AI model bağlantıları, yürütme durumları ve kalıcı veri saklama işlemlerini birbirinden ayrılmış bileşenler üzerinden yürütür.</span></p><h2><span>1. Sistem Mimarisi</span></h2><p><span>Mimari iki temel teknoloji katmanından oluşur:</span></p><ul><li><p><strong><span>Ruby:</span></strong><span> Orkestrasyon, workflow yürütme, model bağlantıları ve veri yönetimi.</span></p></li><li><p><strong><span>Rust:</span></strong><span> Workflow tanımlarının doğrulanması ve güvenlik kontrolleri.</span></p></li></ul><h3><span>Mimari Şema</span></h3><pre><code><span>flowchart TD
    A[Application / User] --&gt; B[Orchestrator]

    B --&gt; C[Run Management]
    B --&gt; D[Workflow Runner]

    D --&gt; E[Workflow Loader]
    E --&gt; F[Rust Workflow Safety]

    F --&gt; E
    E --&gt; D

    D --&gt; G[Handler Registry]
    G --&gt; H[Model Bridge]
    G --&gt; I[Custom Handlers]

    H --&gt; J[AI Providers]

    B --&gt; K[SQLite Store]
    C --&gt; K</span></code></pre><h2><span>2. Temel Bileşenler</span></h2><h3><span>Orchestrator</span></h3><p><span>Sistemin merkezi yürütme bileşenidir.</span></p><p><span>Sorumlulukları:</span></p><ul><li><p><span>Yeni workflow çalıştırması oluşturmak.</span></p></li><li><p><span>Çalıştırma durumunu yönetmek.</span></p></li><li><p><span>Workflow Runner üzerinden yürütmeyi başlatmak.</span></p></li><li><p><span>Sonuçları ve hata durumlarını kaydetmek.</span></p></li></ul><h3><span>Run Management</span></h3><p><span>Her workflow çalıştırması bir </span><code><span>Run</span></code><span> nesnesiyle temsil edilir.</span></p><p><span>Desteklenen durumlar:</span></p>
Durum | Açıklama
-- | --
pending | Henüz başlatılmadı.
running | Yürütülüyor.
succeeded | Başarıyla tamamlandı.
failed | Hata nedeniyle tamamlanamadı.

<p><span>Her Run benzersiz bir UUID ve zaman damgaları taşır.</span></p><h3><span>Workflow Loader</span></h3><p><span>YAML tabanlı workflow dosyalarını yükler.</span></p><p><span>Rust güvenlik modülünü kullanarak doğrulama işlemini gerçekleştirir. Geçersiz workflow tanımları yürütme aşamasına geçirilmez.</span></p><h3><span>Workflow Runner</span></h3><p><span>Doğrulanmış workflow adımlarını sırasıyla yürütür.</span></p><p><span>Başlıca sorumlulukları:</span></p><ul><li><p><span>Handler kayıtlarını yönetmek.</span></p></li><li><p><span>Adımları sırayla çalıştırmak.</span></p></li><li><p><span>Adım çıktılarını toplamak.</span></p></li><li><p><span>Risk seviyelerini kontrol etmek.</span></p></li><li><p><span>Gerektiğinde onay mekanizmasını çalıştırmak.</span></p></li></ul><h3><span>Model Bridge</span></h3><p><span>Farklı AI sağlayıcılarıyla tek bir arayüz üzerinden iletişim kurulmasını sağlar.</span></p><p><span>Desteklenen sağlayıcılar:</span></p><ul><li><p><span>Google Gemini</span></p></li><li><p><span>Anthropic Claude</span></p></li><li><p><span>OpenAI</span></p></li><li><p><span>xAI Grok</span></p></li><li><p><span>Meta Muse</span></p></li></ul><p><span>Sağlayıcıya özgü API istekleri ilgili provider sınıfları tarafından yönetilir.</span></p><h3><span>Memory &amp; Persistence</span></h3><p><span>SQLite tabanlı </span><code><span>SQLiteStore</span></code><span>, workflow çalıştırmalarına ait verileri saklar.</span></p><p><span>Kaydedilen bilgiler:</span></p><ul><li><p><span>Run ID</span></p></li><li><p><span>Workflow adı</span></p></li><li><p><span>Girdi verileri</span></p></li><li><p><span>Yürütme durumu</span></p></li><li><p><span>Sonuç</span></p></li><li><p><span>Hata bilgileri</span></p></li><li><p><span>Oluşturulma, başlatılma ve tamamlanma zamanları</span></p></li></ul><h2><span>3. Yürütme Akışı</span></h2><p><span>Bir workflow çalıştırması aşağıdaki sırayı izler:</span></p><ol start="1"><li><p><span>Orchestrator yeni bir Run oluşturur.</span></p></li><li><p><span>Run başlangıç durumuyla veritabanına kaydedilir.</span></p></li><li><p><span>Run </span><code><span>running</span></code><span> durumuna geçirilir.</span></p></li><li><p><span>Workflow Runner, Workflow Loader üzerinden tanımı yükler.</span></p></li><li><p><span>Rust katmanı workflow tanımını doğrular.</span></p></li><li><p><span>Runner adımları sırasıyla yürütür.</span></p></li><li><p><span>Gereken adımlarda onay kontrolü yapılır.</span></p></li><li><p><span>Çıktılar toplanır.</span></p></li><li><p><span>Run başarılı veya başarısız olarak işaretlenir.</span></p></li><li><p><span>Son durum SQLite Store üzerinden kaydedilir.</span></p></li></ol><h2><span>4. Ruby–Rust Entegrasyonu</span></h2><p><span>Ruby ve Rust arasındaki iletişim </span><code><span>workflow_safety</span></code><span> adlı native extension üzerinden gerçekleştirilir.</span></p><p><span>Rust tarafı:</span></p><ul><li><p><span>YAML doğrulaması yapar.</span></p></li><li><p><span>Workflow yapısını kontrol eder.</span></p></li><li><p><span>Handler izinlerini denetler.</span></p></li><li><p><span>Risk ve onay gereksinimlerini doğrular.</span></p></li><li><p><span>Workflow dosyalarının belirlenen dizin sınırlarında kalmasını sağlar.</span></p></li></ul><p><span>Ruby tarafı:</span></p><ul><li><p><span>Doğrulama sonuçlarını işler.</span></p></li><li><p><span>Workflow yürütmesini yönetir.</span></p></li><li><p><span>Handler fonksiyonlarını çağırır.</span></p></li><li><p><span>Onay mekanizmasını uygular.</span></p></li></ul><p><span>Bu ayrım, doğrulama işlemlerini yürütme mantığından bağımsız tutar.</span></p><h2><span>5. Tasarım Yaklaşımı</span></h2><p><span>Ruby Orchestrator aşağıdaki mimari ilkeleri temel alır:</span></p><ul><li><p><strong><span>Modularity:</span></strong><span> Her bileşen belirli bir sorumluluğa sahiptir.</span></p></li><li><p><strong><span>Provider Abstraction:</span></strong><span> Farklı AI servisleri ortak bir arayüz üzerinden kullanılır.</span></p></li><li><p><strong><span>Controlled Execution:</span></strong><span> Workflow adımları kayıtlı handler'lar üzerinden yürütülür.</span></p></li><li><p><strong><span>Validation Before Execution:</span></strong><span> Workflow tanımları yürütülmeden önce doğrulanır.</span></p></li><li><p><strong><span>Persistent State:</span></strong><span> Çalıştırma verileri SQLite üzerinde saklanır.</span></p></li></ul><h2><span>6. Mevcut Mimari Sınırları</span></h2><p><span>Mevcut kaynak kodunda doğrulanan mimari bileşenler Ruby orkestrasyonu, Rust workflow doğrulaması, Model Bridge ve SQLite kalıcılık katmanıdır.</span></p><p><span>MCP entegrasyonu, merkezi scheduler, dağıtık yürütme ve harici API sunucusu bu mimarinin tamamlanmış parçaları olarak henüz doğrulanmamıştır.</span></p><div><hr></div><p><strong><span>Related Pages</span></strong></p><ul><li><p><a href="app://-/Getting-Started"><span>Getting Started</span></a></p></li><li><p><a href="app://-/Workflow-System"><span>Workflow System</span></a></p></li><li><p><a href="app://-/Safety-Architecture"><span>Safety Architecture</span></a></p></li><li><p><a href="app://-/Model-Bridge"><span>Model Bridge</span></a></p></li><li><p><a href="app://-/Memory-and-Persistence"><span>Memory &amp; Persistence</span></a></p></li></ul></body></html># Architecture

Ruby Orchestrator, Ruby tabanlı bir yürütme ve orkestrasyon katmanını Rust tabanlı workflow doğrulama sistemiyle birleştiren modüler bir mimariye sahiptir.

Sistem; workflow yönetimi, AI model bağlantıları, yürütme durumları ve kalıcı veri saklama işlemlerini birbirinden ayrılmış bileşenler üzerinden yürütür.

## 1. Sistem Mimarisi

Mimari iki temel teknoloji katmanından oluşur:

- **Ruby:** Orkestrasyon, workflow yürütme, model bağlantıları ve veri yönetimi.
- **Rust:** Workflow tanımlarının doğrulanması ve güvenlik kontrolleri.

### Mimari Şema

```mermaid
flowchart TD
    A[Application / User] --> B[Orchestrator]

    B --> C[Run Management]
    B --> D[Workflow Runner]

    D --> E[Workflow Loader]
    E --> F[Rust Workflow Safety]

    F --> E
    E --> D

    D --> G[Handler Registry]
    G --> H[Model Bridge]
    G --> I[Custom Handlers]

    H --> J[AI Providers]

    B --> K[SQLite Store]
    C --> K
```

## 2. Temel Bileşenler

### Orchestrator

Sistemin merkezi yürütme bileşenidir.

Sorumlulukları:

- Yeni workflow çalıştırması oluşturmak.
- Çalıştırma durumunu yönetmek.
- Workflow Runner üzerinden yürütmeyi başlatmak.
- Sonuçları ve hata durumlarını kaydetmek.

### Run Management

Her workflow çalıştırması bir `Run` nesnesiyle temsil edilir.

Desteklenen durumlar:

| Durum | Açıklama |
|---|---|
| `pending` | Henüz başlatılmadı. |
| `running` | Yürütülüyor. |
| `succeeded` | Başarıyla tamamlandı. |
| `failed` | Hata nedeniyle tamamlanamadı. |

Her Run benzersiz bir UUID ve zaman damgaları taşır.

### Workflow Loader

YAML tabanlı workflow dosyalarını yükler.

Rust güvenlik modülünü kullanarak doğrulama işlemini gerçekleştirir. Geçersiz workflow tanımları yürütme aşamasına geçirilmez.

### Workflow Runner

Doğrulanmış workflow adımlarını sırasıyla yürütür.

Başlıca sorumlulukları:

- Handler kayıtlarını yönetmek.
- Adımları sırayla çalıştırmak.
- Adım çıktılarını toplamak.
- Risk seviyelerini kontrol etmek.
- Gerektiğinde onay mekanizmasını çalıştırmak.

### Model Bridge

Farklı AI sağlayıcılarıyla tek bir arayüz üzerinden iletişim kurulmasını sağlar.

Desteklenen sağlayıcılar:

- Google Gemini
- Anthropic Claude
- OpenAI
- xAI Grok
- Meta Muse

Sağlayıcıya özgü API istekleri ilgili provider sınıfları tarafından yönetilir.

### Memory & Persistence

SQLite tabanlı `SQLiteStore`, workflow çalıştırmalarına ait verileri saklar.

Kaydedilen bilgiler:

- Run ID
- Workflow adı
- Girdi verileri
- Yürütme durumu
- Sonuç
- Hata bilgileri
- Oluşturulma, başlatılma ve tamamlanma zamanları

## 3. Yürütme Akışı

Bir workflow çalıştırması aşağıdaki sırayı izler:

1. Orchestrator yeni bir Run oluşturur.
2. Run başlangıç durumuyla veritabanına kaydedilir.
3. Run `running` durumuna geçirilir.
4. Workflow Runner, Workflow Loader üzerinden tanımı yükler.
5. Rust katmanı workflow tanımını doğrular.
6. Runner adımları sırasıyla yürütür.
7. Gereken adımlarda onay kontrolü yapılır.
8. Çıktılar toplanır.
9. Run başarılı veya başarısız olarak işaretlenir.
10. Son durum SQLite Store üzerinden kaydedilir.

## 4. Ruby–Rust Entegrasyonu

Ruby ve Rust arasındaki iletişim `workflow_safety` adlı native extension üzerinden gerçekleştirilir.

Rust tarafı:
- YAML doğrulaması yapar.
- Workflow yapısını kontrol eder.
- Handler izinlerini denetler.
- Risk ve onay gereksinimlerini doğrular.
- Workflow dosyalarının belirlenen dizin sınırlarında kalmasını sağlar.

Ruby tarafı:
- Doğrulama sonuçlarını işler.
- Workflow yürütmesini yönetir.
- Handler fonksiyonlarını çağırır.
- Onay mekanizmasını uygular.

Bu ayrım, doğrulama işlemlerini yürütme mantığından bağımsız tutar.

## 5. Tasarım Yaklaşımı

Ruby Orchestrator aşağıdaki mimari ilkeleri temel alır:

- **Modularity:** Her bileşen belirli bir sorumluluğa sahiptir.
- **Provider Abstraction:** Farklı AI servisleri ortak bir arayüz üzerinden kullanılır.
- **Controlled Execution:** Workflow adımları kayıtlı handler'lar üzerinden yürütülür.
- **Validation Before Execution:** Workflow tanımları yürütülmeden önce doğrulanır.
- **Persistent State:** Çalıştırma verileri SQLite üzerinde saklanır.

## 6. Mevcut Mimari Sınırları

Mevcut kaynak kodunda doğrulanan mimari bileşenler Ruby orkestrasyonu, Rust workflow doğrulaması, Model Bridge ve SQLite kalıcılık katmanıdır.

MCP entegrasyonu, merkezi scheduler, dağıtık yürütme ve harici API sunucusu bu mimarinin tamamlanmış parçaları olarak henüz doğrulanmamıştır.

---

**Related Pages**

- [[Getting Started](app://-/Getting-Started)](Getting-Started)
- [[Workflow System](app://-/Workflow-System)](Workflow-System)
- [[Safety Architecture](app://-/Safety-Architecture)](Safety-Architecture)
- [[Model Bridge](app://-/Model-Bridge)](Model-Bridge)
- [[Memory & Persistence](app://-/Memory-and-Persistence)](Memory-and-Persistence)