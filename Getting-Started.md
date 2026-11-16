<html><head></head><body><h1><span>Getting Started</span></h1><p><span>Bu rehber, Ruby Orchestrator projesini yerel geliştirme ortamında kurmak, Rust doğrulama eklentisini derlemek ve ilk workflow yürütmesini gerçekleştirmek için hazırlanmıştır.</span></p><h2><span>Gereksinimler</span></h2><p><span>Kuruluma başlamadan önce aşağıdaki araçların sisteminizde bulunması gerekir:</span></p>
Araç | Kullanım amacı
-- | --
Ruby | Ana uygulamanın çalıştırılması
Bundler | Ruby bağımlılıklarının yüklenmesi
Rust | Yerel doğrulama eklentisinin derlenmesi
Cargo | Rust derleme sürecinin yönetilmesi

<p><span>Derleme tamamlandığında </span><code><span>WorkflowLoader</span></code><span>, yerel </span><code><span>workflow_safety</span></code><span> eklentisini yükleyebilir.</span></p><h2><span>4. Testleri çalıştırma</span></h2><p><span>Projenin test görevini çalıştırmak için:</span></p><pre><code><span>bundle exec rake test</span></code></pre><p><span>Bu görev otomatik olarak önce </span><code><span>compile</span></code><span> görevini çalıştırır. Ardından </span><code><span>spec</span></code><span> klasöründeki </span><code><span>*_spec.rb</span></code><span> dosyalarını sıralı biçimde çalıştırır.</span></p><p><span>Testlerin kapsadığı başlıca alanlar:</span></p><ul><li><p><span>Workflow yükleme ve doğrulama</span></p></li><li><p><span>Workflow adımlarının yürütülmesi</span></p></li><li><p><span>Handler kayıt sistemi</span></p></li><li><p><span>Risk ve onay kontrolleri</span></p></li><li><p><span>Model Bridge sağlayıcıları</span></p></li><li><p><span>Run kayıtlarının saklanması</span></p></li><li><p><span>Workflow yürütme entegrasyonu</span></p></li></ul><p><span>Test dosyalarının konumları:</span></p><pre><code><span>spec/
├── unit/
│   ├── workflow_loader_spec.rb
│   ├── workflow_runner_spec.rb
│   └── model_bridge_spec.rb
└── integration/
    └── workflow_execution_spec.rb</span></code></pre><h2><span>5. İlk workflow yürütmesini gerçekleştirme</span></h2><p><span>Kurulum ve derleme işlemlerinden sonra projenin örnek workflow dosyasını çalıştırabilirsiniz.</span></p><p><span>Örnek dosya:</span></p><p><code><span>workflows/examples/hello.yml</span></code></p><pre><code><span>name: hello
version: 1
description: A minimal workflow that returns a greeting.

steps:
  - id: greeting
    uses: core.echo
    with:
      message: Hello from a YAML workflow!</span></code></pre><h3><span>Ruby üzerinden çalıştırma</span></h3><p><span>Proje dizininde aşağıdaki Ruby kodunu çalıştırın:</span></p><pre><code><span>bundle exec ruby -Ilib &lt;&lt;'RUBY'
require "ruby_orchestrator"

runner = RubyOrchestrator::WorkflowRunner.new

orchestrator = RubyOrchestrator::Orchestrator.new(
  workflow_runner: runner
)

run = orchestrator.execute(
  workflow: "examples/hello.yml"
)

puts "Status: #{run.status}"
puts "Result: #{run.result}"
RUBY</span></code></pre><h3><span>Beklenen sonuç</span></h3><pre><code><span>Status: succeeded
Result: {"workflow"=&gt;"hello", "steps"=&gt;{"greeting"=&gt;"Hello from a YAML workflow!"}}</span></code></pre><p><span>Bu örnekte:</span></p><ol start="1"><li><p><code><span>WorkflowRunner</span></code><span> oluşturulur.</span></p></li><li><p><code><span>Orchestrator</span></code><span> içerisine aktarılır.</span></p></li><li><p><code><span>execute</span></code><span> çağrısı yeni bir Run oluşturur.</span></p></li><li><p><span>Workflow yüklenir ve doğrulanır.</span></p></li><li><p><code><span>core.echo</span></code><span> handler'ı çalıştırılır.</span></p></li><li><p><span>Sonuç Run nesnesi üzerinden döndürülür.</span></p></li></ol><h2><span>6. İsteğe bağlı SQLite kayıt sistemi</span></h2><p><span>Run kayıtlarını SQLite üzerinde saklamak için </span><code><span>SQLiteStore</span></code><span> kullanılabilir.</span></p><pre><code><span>store = RubyOrchestrator::Memory::SQLiteStore.new(
  path: "ruby_orchestrator.db"
)

orchestrator = RubyOrchestrator::Orchestrator.new(
  workflow_runner: runner,
  run_store: store
)</span></code></pre><p><span>Bu yapı, yürütme durumunun ve sonuç bilgilerinin veritabanına kaydedilmesini sağlar.</span></p><p><span>Veritabanı kullanımı ve kayıt alanları hakkında daha fazla bilgi için [[Memory &amp; Persistence]] sayfasına bakın.</span></p><h2><span>7. Sorun giderme</span></h2><h3><span>Rust eklentisi bulunamadı</span></h3><p><span>Aşağıdaki hata alınırsa:</span></p><pre><code><span>Rust workflow safety extension is not built</span></code></pre><p><span>Öncelikle Rust eklentisini derleyin:</span></p><pre><code><span>bundle exec rake compile</span></code></pre><h3><span>Ruby bağımlılıkları eksik</span></h3><p><span>Gerekli paketler bulunamıyorsa:</span></p><pre><code><span>bundle install</span></code></pre><p><span>komutunu yeniden çalıştırın.</span></p><h3><span>Workflow bulunamadı</span></h3><p><span>Workflow dosyasının </span><code><span>workflows</span></code><span> dizini altında bulunduğunu ve </span><code><span>execute</span></code><span> metoduna verilen yolun bu dizine göre tanımlandığını kontrol edin.</span></p><h2><span>8. Sonraki adımlar</span></h2><p><span>Kurulum tamamlandıktan sonra aşağıdaki sayfalardan devam edebilirsiniz:</span></p><ul><li><p><span>[[Core Concepts]] — Workflow, Run, Handler ve Orchestrator kavramları.</span></p></li><li><p><span>[[Architecture]] — Projenin bileşen yapısı.</span></p></li><li><p><span>[[Workflow System]] — Kendi workflow dosyalarınızı hazırlama.</span></p></li><li><p><span>[[Custom Handlers]] — Yeni handler tanımlama.</span></p></li><li><p><span>[[Workflow Safety]] — Doğrulama ve risk kontrolleri.</span></p></li><li><p><span>[[Model Bridge]] — Yapay zekâ sağlayıcılarını kullanma.</span></p></li></ul><div><hr></div><p><a href="https://github.com/Rahman-45-ui/Ruby-Orchestrator"><span>GitHub Repository</span></a></p></body></html># Getting Started

Bu rehber, Ruby Orchestrator projesini yerel geliştirme ortamında kurmak, Rust doğrulama eklentisini derlemek ve ilk workflow yürütmesini gerçekleştirmek için hazırlanmıştır.

## Gereksinimler

Kuruluma başlamadan önce aşağıdaki araçların sisteminizde bulunması gerekir:

| Araç | Kullanım amacı |
|---|---|
| Ruby | Ana uygulamanın çalıştırılması |
| Bundler | Ruby bağımlılıklarının yüklenmesi |
| Rust | Yerel doğrulama eklentisinin derlenmesi |
| Cargo | Rust derleme sürecinin yönetilmesi |

> **Not:** Depoda doğrulanmış bir minimum Ruby veya Rust sürüm şartı belirtilmediği için burada belirli bir sürüm numarası verilmemiştir.

## 1. Repository'yi indirme

Projeyi GitHub üzerinden klonlayın:

```bash
git clone https://github.com/Rahman-45-ui/Ruby-Orchestrator.git
```

Proje dizinine geçin:

```bash
cd Ruby-Orchestrator
```

## 2. Ruby bağımlılıklarını yükleme

Projenin `Gemfile` dosyasında tanımlanan bağımlılıkları yükleyin:

```bash
bundle install
```

Mevcut Gemfile içerisinde şu paketler tanımlanmıştır:

- `sqlite3`
- `minitest`
- `rake`

Bu paketler sırasıyla SQLite işlemleri, test altyapısı ve görev yönetimi için kullanılır.

## 3. Rust doğrulama eklentisini derleme

Ruby Orchestrator, workflow doğrulaması için yerel bir Rust eklentisi kullanır.

Bu eklenti `rust/workflow_safety/Cargo.toml` dosyasındaki Cargo yapılandırması üzerinden derlenir.

Derleme işlemini başlatın:

```bash
bundle exec rake compile
```

Bu görev iki işlem gerçekleştirir:

1. Cargo üzerinden Rust projesini release modunda derler.
2. Oluşturulan dinamik kütüphaneyi Ruby'nin `lib` dizinine kopyalar.

Oluşturulan dosyanın uzantısı işletim sistemine göre değişir:

| İşletim sistemi | Kütüphane uzantısı |
|---|---|
| macOS | `.dylib` |
| Windows | `.dll` |
| Linux | `.so` |

Derleme tamamlandığında `WorkflowLoader`, yerel `workflow_safety` eklentisini yükleyebilir.

## 4. Testleri çalıştırma

Projenin test görevini çalıştırmak için:

```bash
bundle exec rake test
```

Bu görev otomatik olarak önce `compile` görevini çalıştırır. Ardından `spec` klasöründeki `*_spec.rb` dosyalarını sıralı biçimde çalıştırır.

Testlerin kapsadığı başlıca alanlar:

- Workflow yükleme ve doğrulama
- Workflow adımlarının yürütülmesi
- Handler kayıt sistemi
- Risk ve onay kontrolleri
- Model Bridge sağlayıcıları
- Run kayıtlarının saklanması
- Workflow yürütme entegrasyonu

Test dosyalarının konumları:

```text
spec/
├── unit/
│   ├── workflow_loader_spec.rb
│   ├── workflow_runner_spec.rb
│   └── model_bridge_spec.rb
└── integration/
    └── workflow_execution_spec.rb
```

## 5. İlk workflow yürütmesini gerçekleştirme

Kurulum ve derleme işlemlerinden sonra projenin örnek workflow dosyasını çalıştırabilirsiniz.

Örnek dosya:

`workflows/examples/hello.yml`

```yaml
name: hello
version: 1
description: A minimal workflow that returns a greeting.

steps:
  - id: greeting
    uses: core.echo
    with:
      message: Hello from a YAML workflow!
```

### Ruby üzerinden çalıştırma

Proje dizininde aşağıdaki Ruby kodunu çalıştırın:

```bash
bundle exec ruby -Ilib <<'RUBY'
require "ruby_orchestrator"

runner = RubyOrchestrator::WorkflowRunner.new

orchestrator = RubyOrchestrator::Orchestrator.new(
  workflow_runner: runner
)

run = orchestrator.execute(
  workflow: "examples/hello.yml"
)

puts "Status: #{run.status}"
puts "Result: #{run.result}"
RUBY
```

### Beklenen sonuç

```text
Status: succeeded
Result: {"workflow"=>"hello", "steps"=>{"greeting"=>"Hello from a YAML workflow!"}}
```

Bu örnekte:

1. `WorkflowRunner` oluşturulur.
2. `Orchestrator` içerisine aktarılır.
3. `execute` çağrısı yeni bir Run oluşturur.
4. Workflow yüklenir ve doğrulanır.
5. `core.echo` handler'ı çalıştırılır.
6. Sonuç Run nesnesi üzerinden döndürülür.

## 6. İsteğe bağlı SQLite kayıt sistemi

Run kayıtlarını SQLite üzerinde saklamak için `SQLiteStore` kullanılabilir.

```ruby
store = RubyOrchestrator::Memory::SQLiteStore.new(
  path: "ruby_orchestrator.db"
)

orchestrator = RubyOrchestrator::Orchestrator.new(
  workflow_runner: runner,
  run_store: store
)
```

Bu yapı, yürütme durumunun ve sonuç bilgilerinin veritabanına kaydedilmesini sağlar.

Veritabanı kullanımı ve kayıt alanları hakkında daha fazla bilgi için [[Memory & Persistence]] sayfasına bakın.

## 7. Sorun giderme

### Rust eklentisi bulunamadı

Aşağıdaki hata alınırsa:

```text
Rust workflow safety extension is not built
```

Öncelikle Rust eklentisini derleyin:

```bash
bundle exec rake compile
```

### Ruby bağımlılıkları eksik

Gerekli paketler bulunamıyorsa:

```bash
bundle install
```

komutunu yeniden çalıştırın.

### Workflow bulunamadı

Workflow dosyasının `workflows` dizini altında bulunduğunu ve `execute` metoduna verilen yolun bu dizine göre tanımlandığını kontrol edin.

## 8. Sonraki adımlar

Kurulum tamamlandıktan sonra aşağıdaki sayfalardan devam edebilirsiniz:

- [[Core Concepts]] — Workflow, Run, Handler ve Orchestrator kavramları.
- [[Architecture]] — Projenin bileşen yapısı.
- [[Workflow System]] — Kendi workflow dosyalarınızı hazırlama.
- [[Custom Handlers]] — Yeni handler tanımlama.
- [[Workflow Safety]] — Doğrulama ve risk kontrolleri.
- [[Model Bridge]] — Yapay zekâ sağlayıcılarını kullanma.

---

[[GitHub Repository](https://github.com/Rahman-45-ui/Ruby-Orchestrator)](https://github.com/Rahman-45-ui/Ruby-Orchestrator)