# Ruby Orchestrator

**Ruby Orchestrator**, Ruby tabanlı bir workflow yürütme ve orkestrasyon sistemidir. Workflow adımlarının tanımlanmasını, doğrulanmasını ve kontrollü biçimde çalıştırılmasını sağlar.

Proje, Ruby ile yürütme ve orkestrasyon işlemlerini yönetirken Rust tabanlı bir doğrulama katmanından yararlanır.

## Özellikler

- **Workflow Execution:** YAML tabanlı workflow tanımları ve sıralı adım yürütme.
- **Handler System:** Workflow adımlarını işleyen kayıtlı handler yapısı.
- **Workflow Validation:** Workflow dosyalarının Rust tabanlı yerel eklenti üzerinden doğrulanması.
- **Risk Management:** Handler risk seviyeleri ve gerektiğinde onay mekanizması.
- **Model Integration:** Farklı yapay zekâ sağlayıcılarına Model Bridge üzerinden erişim.
- **Run Management:** Her yürütmenin durumunun ve sonucunun takip edilmesi.
- **Persistent Storage:** SQLite üzerinden yürütme kayıtlarının saklanması.

## Sistem nasıl çalışır?

Bir workflow, yükleme ve doğrulama aşamalarından geçtikten sonra yürütülür. Workflow Runner adımları sırayla işler. Orchestrator ise bu süreci Run nesnesi üzerinden yönetir.

```mermaid
flowchart TD
    A["Workflow Definition"] --> B["WorkflowLoader"]
    B --> C["Rust Validation"]
    C --> D["WorkflowRunner"]
    D --> E["Handler Execution"]
    E --> F["Orchestrator"]
    F --> G["Run Status"]
    G --> H["SQLiteStore (Optional)"]
```

Bu diyagram temel bileşenlerin ilişkisini gösterir. Ayrıntılı yürütme sırası için [[Execution Lifecycle]] sayfasına bakın.

## Dokümantasyon

### Başlangıç

- [[Getting Started]] — Kurulum ve ilk çalıştırma.
- [[Core Concepts]] — Workflow, Run, Handler ve Orchestrator kavramları.

### Mimari ve çalışma sistemi

- [[Architecture]] — Ruby ve Rust bileşenlerinin görevleri.
- [[Workflow System]] — Workflow dosyalarının yapısı ve yürütülmesi.
- [[Execution Lifecycle]] — Bir Run'ın yaşam döngüsü.

### Güvenlik ve entegrasyon

- [[Workflow Safety]] — Doğrulama, risk seviyeleri ve onay mekanizması.
- [[Model Bridge]] — Yapay zekâ sağlayıcılarıyla bağlantı.
- [[Memory & Persistence]] — SQLite ve kalıcı kayıt sistemi.

### Geliştirici rehberi

- [[Custom Handlers]] — Özel handler tanımlama.
- [[Development & Testing]] — Geliştirme ortamı ve test süreci.
- [[Roadmap]] — Projenin mevcut durumu ve planlanan çalışmalar.

## Proje kaynak kodu

[[GitHub Repository](https://github.com/Rahman-45-ui/Ruby-Orchestrator)](https://github.com/Rahman-45-ui/Ruby-Orchestrator)

---

<sub>Ruby Orchestrator Documentation</sub>