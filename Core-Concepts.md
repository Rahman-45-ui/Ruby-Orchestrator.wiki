<html><head></head><body><h1><span>Core Concepts</span></h1><p><span>Ruby Orchestrator'ın çalışma modelini anlamak için öncelikle dört temel kavramı tanımak gerekir:</span></p><ul><li><p><strong><span>Workflow:</span></strong><span> Yürütülecek işlemlerin tanımıdır.</span></p></li><li><p><strong><span>Run:</span></strong><span> Bir workflow yürütmesine ait çalışma kaydıdır.</span></p></li><li><p><strong><span>Handler:</span></strong><span> Workflow adımlarında tanımlanan işlemi gerçekleştiren bileşendir.</span></p></li><li><p><strong><span>Orchestrator:</span></strong><span> Workflow yürütmesini başlatan ve Run durumunu yöneten bileşendir.</span></p></li></ul><p><span>Bu kavramlar birlikte çalışır; ancak her birinin ayrı bir sorumluluğu vardır.</span></p><h2><span>1. Workflow</span></h2><p><span>Workflow, yapılacak işlemleri tanımlayan yapıdır. Projede workflow tanımları YAML dosyaları üzerinden sağlanır.</span></p><p><span>Bir workflow genel olarak ad, sürüm, açıklama ve adımlardan oluşur.</span></p><h3><span>Örnek workflow</span></h3><pre><code><span>name: hello
version: 1
description: A minimal workflow that returns a greeting.

steps:
  - id: greeting
    uses: core.echo
    with:
      message: Hello from a YAML workflow!</span></code></pre><p><span>Bu örnekte:</span></p>
Alan | Görevi
-- | --
name | Workflow adını belirtir.
version | Workflow sürümünü belirtir.
description | Workflow hakkında açıklama sağlar.
steps | Yürütülecek adımları tanımlar.
id | Adımın kimliğini belirtir.
uses | Kullanılacak handler'ı belirtir.
with | Handler'a iletilecek parametreleri içerir.

<p><span>Run sınıfı, durum geçişlerini ve yürütme verilerini yönetir. Workflow adımlarını kendi başına çalıştırmaz.</span></p><h2><span>3. Handler</span></h2><p><span>Handler, workflow içerisindeki bir adımı gerçekleştiren çağrılabilir bileşendir.</span></p><p><span>Workflow dosyasındaki </span><code><span>uses</span></code><span> alanı, hangi handler'ın kullanılacağını belirler.</span></p><p><span>Projede varsayılan olarak </span><code><span>core.echo</span></code><span> handler'ı bulunur. Bu handler, </span><code><span>with.message</span></code><span> alanındaki mesajı veya mesaj belirtilmemişse giriş verisini döndürür.</span></p><h3><span>Handler kaydı</span></h3><p><span>Özel handler'lar </span><code><span>WorkflowRunner.handler</span></code><span> metodu üzerinden tanımlanır:</span></p><pre><code><span>handler = RubyOrchestrator::WorkflowRunner.handler(
  callable: -&gt;(step:, input:, outputs:) {
    step.fetch("with", {}).fetch("message", input)
  },
  risk: :low
)</span></code></pre><p><span>Handler kaydı iki temel bilgi taşır:</span></p><ul><li><p><code><span>callable</span></code><span>: Çalıştırılacak işlemi temsil eder.</span></p></li><li><p><code><span>risk</span></code><span>: Handler'ın risk seviyesini belirtir.</span></p></li></ul><p><span>Desteklenen risk seviyeleri:</span></p><ul><li><p><code><span>low</span></code></p></li><li><p><code><span>medium</span></code></p></li><li><p><code><span>high</span></code></p></li></ul><p><span>Handler'lar </span><code><span>WorkflowRunner</span></code><span> içerisine kaydedilir. Workflow yürütülürken </span><code><span>uses</span></code><span> alanındaki isim üzerinden ilgili handler bulunur.</span></p><p><span>Ayrıntılar: [[Custom Handlers]]</span></p><h2><span>4. Orchestrator</span></h2><p><code><span>RubyOrchestrator::Orchestrator</span></code><span>, workflow yürütmesinin yönetildiği ana bileşendir.</span></p><p><span>Orchestrator, bir </span><code><span>workflow_runner</span></code><span> alır. İsteğe bağlı olarak bir </span><code><span>run_store</span></code><span> da kullanılabilir.</span></p><p><span>Temel kullanım:</span></p><pre><code><span>orchestrator = RubyOrchestrator::Orchestrator.new(
  workflow_runner: workflow_runner,
  run_store: run_store
)

run = orchestrator.execute(
  workflow: "examples/hello.yml",
  input: {}
)</span></code></pre><p><code><span>execute</span></code><span> metodu şu işlemleri gerçekleştirir:</span></p><ol start="1"><li><p><span>Yeni bir Run oluşturur.</span></p></li><li><p><span>Varsa Run kaydını depoya kaydeder.</span></p></li><li><p><span>Run durumunu </span><code><span>running</span></code><span> olarak değiştirir.</span></p></li><li><p><span>Güncel Run kaydını depoya kaydeder.</span></p></li><li><p><span>Workflow Runner'ı çağırır.</span></p></li><li><p><span>Başarılıysa Run durumunu </span><code><span>succeeded</span></code><span> yapar.</span></p></li><li><p><span>Başarısızsa Run durumunu </span><code><span>failed</span></code><span> yapar ve hatayı tekrar yükseltir.</span></p></li></ol><p><span>Başarılı yürütmede </span><code><span>execute</span></code><span>, tamamlanmış Run nesnesini döndürür.</span></p><h2><span>5. Kavramların birlikte çalışması</span></h2><p><span>Aşağıdaki diyagram temel sorumlulukları gösterir:</span></p><pre><code><span>flowchart TD
    A["Workflow YAML"] --&gt; B["WorkflowLoader"]
    B --&gt; C["Workflow Validation"]
    C --&gt; D["WorkflowRunner"]
    D --&gt; E["Handler Registry"]
    E --&gt; F["Step Execution"]
    G["Orchestrator"] --&gt; H["Run"]
    G --&gt; D
    H --&gt; I["Run State"]
    G --&gt; J["RunStore (Optional)"]
    J --&gt; K["SQLiteStore"]</span></code></pre><p><span>Bu yapı içerisinde:</span></p><ul><li><p><span>Workflow, yürütülecek işlemleri tanımlar.</span></p></li><li><p><span>WorkflowLoader, tanımı yükler ve doğrulatır.</span></p></li><li><p><span>WorkflowRunner, adımları sırayla çalıştırır.</span></p></li><li><p><span>Handler, ilgili adımın işlemini gerçekleştirir.</span></p></li><li><p><span>Orchestrator, yürütme sürecini yönetir.</span></p></li><li><p><span>Run, yürütmenin durumunu ve verilerini tutar.</span></p></li><li><p><span>SQLiteStore, Run verilerini kalıcı olarak saklayabilir.</span></p></li></ul><h2><span>6. İlgili sayfalar</span></h2><p><span>Bu kavramları öğrendikten sonra sistemin teknik yapısına ve yürütme sırasına geçebilirsiniz.</span></p><ul><li><p><span>[[Getting Started]] — Projeyi kurma ve çalıştırma.</span></p></li><li><p><span>[[Architecture]] — Sınıfların ve bileşenlerin mimarideki yerleri.</span></p></li><li><p><span>[[Workflow System]] — YAML workflow yapısı ve adımlar.</span></p></li><li><p><span>[[Execution Lifecycle]] — Bir Run'ın yürütme boyunca geçirdiği aşamalar.</span></p></li><li><p><span>[[Workflow Safety]] — Handler riskleri ve onay mekanizması.</span></p></li><li><p><span>[[Memory &amp; Persistence]] — Run kayıtlarının saklanması.</span></p></li></ul><div><hr></div><p><a href="https://github.com/Rahman-45-ui/Ruby-Orchestrator"><span>Repository</span></a></p></body></html># Core Concepts

Ruby Orchestrator'ın çalışma modelini anlamak için öncelikle dört temel kavramı tanımak gerekir:

- **Workflow:** Yürütülecek işlemlerin tanımıdır.
- **Run:** Bir workflow yürütmesine ait çalışma kaydıdır.
- **Handler:** Workflow adımlarında tanımlanan işlemi gerçekleştiren bileşendir.
- **Orchestrator:** Workflow yürütmesini başlatan ve Run durumunu yöneten bileşendir.

Bu kavramlar birlikte çalışır; ancak her birinin ayrı bir sorumluluğu vardır.

## 1. Workflow

Workflow, yapılacak işlemleri tanımlayan yapıdır. Projede workflow tanımları YAML dosyaları üzerinden sağlanır.

Bir workflow genel olarak ad, sürüm, açıklama ve adımlardan oluşur.

### Örnek workflow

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

Bu örnekte:

| Alan | Görevi |
|---|---|
| `name` | Workflow adını belirtir. |
| `version` | Workflow sürümünü belirtir. |
| `description` | Workflow hakkında açıklama sağlar. |
| `steps` | Yürütülecek adımları tanımlar. |
| `id` | Adımın kimliğini belirtir. |
| `uses` | Kullanılacak handler'ı belirtir. |
| `with` | Handler'a iletilecek parametreleri içerir. |

Workflow dosyalarının yüklenmesi ve doğrulanması `WorkflowLoader` tarafından gerçekleştirilir.

Ayrıntılar: [[Workflow System]]

## 2. Run

`Run`, bir workflow'un belirli bir yürütme sürecini temsil eder.

Her yeni yürütme için `RubyOrchestrator::Run` sınıfından yeni bir nesne oluşturulur. Bu nesne workflow adını, giriş verilerini, durumunu, sonucunu ve zaman bilgilerini tutar.

### Run durumları

Run sınıfı dört durum tanımlar:

| Durum | Açıklama |
|---|---|
| `pending` | Yürütme henüz başlamamıştır. |
| `running` | Workflow yürütülmektedir. |
| `succeeded` | Yürütme başarıyla tamamlanmıştır. |
| `failed` | Yürütme hata ile tamamlanmıştır. |

### Durum geçişleri

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> running
    running --> succeeded
    running --> failed
```

Durum geçişleri sınıfın `start!`, `succeed!` ve `fail!` metotları üzerinden yapılır. Geçersiz bir geçişte `InvalidTransitionError` yükseltilir.

### Run nesnesinin temel alanları

| Alan | Açıklama |
|---|---|
| `id` | Run için benzersiz kimlik. |
| `workflow` | Yürütülecek workflow adı. |
| `input` | Workflow'a verilen giriş verileri. |
| `status` | Güncel yürütme durumu. |
| `result` | Başarılı yürütmenin sonucu. |
| `error` | Başarısız yürütmenin hata bilgisi. |
| `created_at` | Oluşturulma zamanı. |
| `started_at` | Başlangıç zamanı. |
| `finished_at` | Bitiş zamanı. |

Run sınıfı, durum geçişlerini ve yürütme verilerini yönetir. Workflow adımlarını kendi başına çalıştırmaz.

## 3. Handler

Handler, workflow içerisindeki bir adımı gerçekleştiren çağrılabilir bileşendir.

Workflow dosyasındaki `uses` alanı, hangi handler'ın kullanılacağını belirler.

Projede varsayılan olarak `core.echo` handler'ı bulunur. Bu handler, `with.message` alanındaki mesajı veya mesaj belirtilmemişse giriş verisini döndürür.

### Handler kaydı

Özel handler'lar `WorkflowRunner.handler` metodu üzerinden tanımlanır:

```ruby
handler = RubyOrchestrator::WorkflowRunner.handler(
  callable: ->(step:, input:, outputs:) {
    step.fetch("with", {}).fetch("message", input)
  },
  risk: :low
)
```

Handler kaydı iki temel bilgi taşır:

- `callable`: Çalıştırılacak işlemi temsil eder.
- `risk`: Handler'ın risk seviyesini belirtir.

Desteklenen risk seviyeleri:

- `low`
- `medium`
- `high`

Handler'lar `WorkflowRunner` içerisine kaydedilir. Workflow yürütülürken `uses` alanındaki isim üzerinden ilgili handler bulunur.

Ayrıntılar: [[Custom Handlers]]

## 4. Orchestrator

`RubyOrchestrator::Orchestrator`, workflow yürütmesinin yönetildiği ana bileşendir.

Orchestrator, bir `workflow_runner` alır. İsteğe bağlı olarak bir `run_store` da kullanılabilir.

Temel kullanım:

```ruby
orchestrator = RubyOrchestrator::Orchestrator.new(
  workflow_runner: workflow_runner,
  run_store: run_store
)

run = orchestrator.execute(
  workflow: "examples/hello.yml",
  input: {}
)
```

`execute` metodu şu işlemleri gerçekleştirir:

1. Yeni bir Run oluşturur.
2. Varsa Run kaydını depoya kaydeder.
3. Run durumunu `running` olarak değiştirir.
4. Güncel Run kaydını depoya kaydeder.
5. Workflow Runner'ı çağırır.
6. Başarılıysa Run durumunu `succeeded` yapar.
7. Başarısızsa Run durumunu `failed` yapar ve hatayı tekrar yükseltir.

Başarılı yürütmede `execute`, tamamlanmış Run nesnesini döndürür.

## 5. Kavramların birlikte çalışması

Aşağıdaki diyagram temel sorumlulukları gösterir:

```mermaid
flowchart TD
    A["Workflow YAML"] --> B["WorkflowLoader"]
    B --> C["Workflow Validation"]
    C --> D["WorkflowRunner"]
    D --> E["Handler Registry"]
    E --> F["Step Execution"]
    G["Orchestrator"] --> H["Run"]
    G --> D
    H --> I["Run State"]
    G --> J["RunStore (Optional)"]
    J --> K["SQLiteStore"]
```

Bu yapı içerisinde:

- Workflow, yürütülecek işlemleri tanımlar.
- WorkflowLoader, tanımı yükler ve doğrulatır.
- WorkflowRunner, adımları sırayla çalıştırır.
- Handler, ilgili adımın işlemini gerçekleştirir.
- Orchestrator, yürütme sürecini yönetir.
- Run, yürütmenin durumunu ve verilerini tutar.
- SQLiteStore, Run verilerini kalıcı olarak saklayabilir.

## 6. İlgili sayfalar

Bu kavramları öğrendikten sonra sistemin teknik yapısına ve yürütme sırasına geçebilirsiniz.

- [[Getting Started]] — Projeyi kurma ve çalıştırma.
- [[Architecture]] — Sınıfların ve bileşenlerin mimarideki yerleri.
- [[Workflow System]] — YAML workflow yapısı ve adımlar.
- [[Execution Lifecycle]] — Bir Run'ın yürütme boyunca geçirdiği aşamalar.
- [[Workflow Safety]] — Handler riskleri ve onay mekanizması.
- [[Memory & Persistence]] — Run kayıtlarının saklanması.

---

[[Repository](https://github.com/Rahman-45-ui/Ruby-Orchestrator)](https://github.com/Rahman-45-ui/Ruby-Orchestrator)