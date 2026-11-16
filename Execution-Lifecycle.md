<html><head></head><body><h1><span>Execution Lifecycle</span></h1><p><span>Execution Lifecycle, Ruby Orchestrator içerisinde bir workflow yürütmesinin başlangıçtan tamamlanmasına kadar geçtiği aşamaları tanımlar.</span></p><p><span>Bu süreçte üç ana bileşen birlikte çalışır:</span></p><ul><li><p><code><span>Orchestrator</span></code><span>: Yürütme sürecini yönetir.</span></p></li><li><p><code><span>Run</span></code><span>: Yürütme durumunu ve verilerini tutar.</span></p></li><li><p><code><span>WorkflowRunner</span></code><span>: Workflow adımlarını çalıştırır.</span></p></li></ul><h2><span>1. Lifecycle overview</span></h2><p><span>Bir workflow yürütmesi aşağıdaki sırayı izler:</span></p><pre><code><span>flowchart TD
    A["Orchestrator.execute"] --&gt; B["Create Run"]
    B --&gt; C["Save pending (Optional)"]
    C --&gt; D["Run.start!"]
    D --&gt; E["Save running (Optional)"]
    E --&gt; F["WorkflowRunner.call"]
    F --&gt; G["WorkflowLoader.load"]
    G --&gt; H["Rust Workflow Validation"]
    H --&gt; I["Execute Workflow Steps"]
    I --&gt; J["Run.succeed!"]
    J --&gt; K["Save succeeded (Optional)"]
    K --&gt; L["Return Run"]
    F -. "Error" .-&gt; M["Run.fail!"]
    M --&gt; N["Save failed (Optional)"]
    N --&gt; O["Re-raise Error"]</span></code></pre><p><span>Bu diyagram, başarılı yürütme akışını ve hata durumunda izlenen yolu gösterir.</span></p><h2><span>2. Run creation</span></h2><p><span>Yürütme, </span><code><span>Orchestrator#execute</span></code><span> metodu çağrıldığında başlar.</span></p><pre><code><span>run = Run.new(
  workflow: workflow,
  input: input
)</span></code></pre><p><span>Yeni Run oluşturulurken:</span></p><ul><li><p><span>Benzersiz bir UUID oluşturulur.</span></p></li><li><p><span>Workflow adı kaydedilir.</span></p></li><li><p><span>Giriş verileri alınır.</span></p></li><li><p><span>Başlangıç durumu </span><code><span>pending</span></code><span> olarak belirlenir.</span></p></li><li><p><code><span>created_at</span></code><span> zamanı oluşturulur.</span></p></li></ul><p><span>Bu aşamada workflow henüz yürütülmemiştir.</span></p><h2><span>3. Initial persistence</span></h2><p><span>Orchestrator, isteğe bağlı </span><code><span>run_store</span></code><span> kullanıldığında yeni Run nesnesini ilk olarak </span><code><span>pending</span></code><span> durumunda kaydeder.</span></p><pre><code><span>@run_store&amp;.save(run)</span></code></pre><p><span>Bu işlem, yürütme başlamadan önce Run kaydının depoya yazılmasını sağlar.</span></p><p><code><span>run_store</span></code><span> verilmemişse bu aşama atlanır.</span></p><h2><span>4. Run transition: pending → running</span></h2><p><span>Orchestrator, </span><code><span>Run#start!</span></code><span> metodunu çağırır:</span></p><pre><code><span>run.start!</span></code></pre><p><span>Bu metot:</span></p><ul><li><p><span>Run durumunun </span><code><span>pending</span></code><span> olmasını kontrol eder.</span></p></li><li><p><span>Durumu </span><code><span>running</span></code><span> olarak değiştirir.</span></p></li><li><p><code><span>started_at</span></code><span> zamanını oluşturur.</span></p></li></ul><p><span>Ardından Run, isteğe bağlı olarak tekrar depoya kaydedilir.</span></p><h2><span>5. WorkflowRunner execution</span></h2><p><span>Orchestrator, workflow yürütmesini </span><code><span>WorkflowRunner</span></code><span> üzerinden başlatır:</span></p><pre><code><span>result = @workflow_runner.call(run)</span></code></pre><p><span>WorkflowRunner, Run nesnesindeki workflow adını ve giriş verilerini kullanır.</span></p><p><span>İlk olarak kayıtlı handler'ların risk seviyelerinden bir politika haritası oluşturur:</span></p><pre><code><span>handler_risks = @handlers.each_with_object({}) do |(name, handler), risks|
  risks[name] = handler.risk.to_s
end</span></code></pre><p><span>Bu harita, workflow doğrulaması sırasında Rust katmanına iletilir.</span></p><h2><span>6. Workflow loading and validation</span></h2><p><span>WorkflowRunner, </span><code><span>WorkflowLoader#load</span></code><span> metodunu çağırır.</span></p><pre><code><span>definition = @loader.load(
  run.workflow,
  handler_risks: handler_risks
)</span></code></pre><p><span>WorkflowLoader, Rust doğrulama eklentisi üzerinden dosyanın kontrol edilmesini sağlar.</span></p><p><span>Doğrulama başarılı olduğunda workflow tanımı Ruby tarafına döndürülür.</span></p><p><span>Doğrulama başarısız olduğunda yürütme adımlarına geçilmez. Loader kaynaklı hata, WorkflowRunner tarafından </span><code><span>WorkflowExecutionError</span></code><span> olarak yükseltilir.</span></p><h2><span>7. Step execution</span></h2><p><span>WorkflowRunner, doğrulanmış workflow içerisindeki </span><code><span>steps</span></code><span> listesini sırasıyla işler.</span></p><pre><code><span>outputs = {}

definition["steps"].each do |step|
  handler = @handlers.fetch(step["uses"])

  approve!(run, step, handler) if step.fetch("approval_required")

  outputs[step["id"]] = handler.callable.call(
    step: step,
    input: run.input,
    outputs: outputs.dup
  )
end</span></code></pre><p><span>Her adımda gerçekleşen işlemler:</span></p><ol start="1"><li><p><span>Handler kayıt listesinden bulunur.</span></p></li><li><p><code><span>approval_required</span></code><span> doğruysa onay kontrolü yapılır.</span></p></li><li><p><span>Handler çağrılır.</span></p></li><li><p><span>Dönen değer, step ID kullanılarak </span><code><span>outputs</span></code><span> içerisine yazılır.</span></p></li></ol><p><span>Adımlar tanımlandıkları sırayla yürütülür.</span></p><h3><span>Approval gate</span></h3><p><span>Riskli handler'lar için </span><code><span>approve!</span></code><span> metodu çalışır.</span></p><p><span>Onay mekanizması şu bilgileri alır:</span></p><pre><code><span>@approval_gate.call(
  workflow: run.workflow,
  step: step,
  risk: handler.risk
)</span></code></pre><p><span>Onay sonucunun tam olarak </span><code><span>true</span></code><span> olması gerekir.</span></p><p><span>Onay mekanizması bulunmuyorsa </span><code><span>ApprovalRequiredError</span></code><span>, onay verilmezse </span><code><span>ApprovalDeniedError</span></code><span> yükseltilir.</span></p><p><span>Bu iki hata da </span><code><span>WorkflowExecutionError</span></code><span> sınıfından türemiştir.</span></p><h2><span>8. Result construction</span></h2><p><span>Bütün adımlar başarılı şekilde tamamlandığında WorkflowRunner şu yapıyı döndürür:</span></p><pre><code><span>{
  "workflow" =&gt; definition["name"],
  "steps" =&gt; outputs
}</span></code></pre><p><span>Orchestrator bu sonucu Run nesnesine aktarır:</span></p><pre><code><span>run.succeed!(result: result)</span></code></pre><p><span>Run durumu </span><code><span>succeeded</span></code><span> olur ve </span><code><span>finished_at</span></code><span> zamanı kaydedilir.</span></p><h2><span>9. Successful completion</span></h2><p><span>Başarılı yürütmede Orchestrator:</span></p><ol start="1"><li><p><span>Run durumunu </span><code><span>succeeded</span></code><span> yapar.</span></p></li><li><p><span>Sonucu Run nesnesine kaydeder.</span></p></li><li><p><span>Varsa Run kaydını depoya yazar.</span></p></li><li><p><span>Tamamlanmış Run nesnesini döndürür.</span></p></li></ol><p><span>Örnek:</span></p><pre><code><span>run = orchestrator.execute(
  workflow: "examples/hello",
  input: {}
)

puts run.status
# =&gt; :succeeded

puts run.result
# =&gt; {"workflow"=&gt;"hello", "steps"=&gt;{"greeting"=&gt;"Hello from a YAML workflow!"}}</span></code></pre><h2><span>10. Failed execution</span></h2><p><span>Workflow yürütmesi sırasında </span><code><span>StandardError</span></code><span> türünde bir hata oluşursa Orchestrator hata yönetimi bölümüne geçer.</span></p><pre><code><span>rescue StandardError =&gt; error
  if run.status == :running
    run.fail!(error: error)
    @run_store&amp;.save(run)
  end

  raise
end</span></code></pre><p><span>Bu işlem:</span></p><ul><li><p><span>Hatanın Run nesnesine aktarılmasını sağlar.</span></p></li><li><p><span>Run durumunu </span><code><span>failed</span></code><span> olarak değiştirir.</span></p></li><li><p><code><span>finished_at</span></code><span> zamanını kaydeder.</span></p></li><li><p><span>Varsa güncel Run kaydını depoya yazar.</span></p></li><li><p><span>Orijinal hatayı yeniden yükseltir.</span></p></li></ul><p><span>Bu nedenle başarısız yürütmeler sessizce başarılı sonuç olarak döndürülmez.</span></p><h2><span>11. Run state transitions</span></h2><p><span>Run sınıfı durum geçişlerini sınırlar.</span></p><pre><code><span>stateDiagram-v2
    [*] --&gt; pending
    pending --&gt; running
    running --&gt; succeeded
    running --&gt; failed</span></code></pre><p><span>Desteklenen geçişler:</span></p>
Başlangıç | Hedef | Metot
-- | -- | --
pending | running | start!
running | succeeded | succeed!
running | failed | fail!

<h2><span>14. Tests</span></h2><p><span>Lifecycle davranışı aşağıdaki test dosyalarıyla kontrol edilir:</span></p><ul><li><p><code><span>spec/unit/workflow_runner_spec.rb</span></code></p></li><li><p><code><span>spec/unit/workflow_loader_spec.rb</span></code></p></li><li><p><code><span>spec/integration/workflow_execution_spec.rb</span></code></p></li></ul><p><span>Özellikle integration testi, YAML workflow'un yürütülmesini, başarılı Run sonucunu ve SQLite kaydını birlikte kontrol eder.</span></p><p><span>Testleri çalıştırmak için:</span></p><pre><code><span>bundle exec rake test</span></code></pre><h2><span>15. Related documentation</span></h2><ul><li><p><span>[[Core Concepts]] — Run ve Orchestrator kavramları.</span></p></li><li><p><span>[[Workflow System]] — Workflow tanımları ve handler sistemi.</span></p></li><li><p><span>[[Workflow Safety]] — Doğrulama ve onay mekanizması.</span></p></li><li><p><span>[[Memory &amp; Persistence]] — Run kayıtlarının saklanması.</span></p></li><li><p><span>[[Architecture]] — Bileşenler arasındaki teknik bağlantılar.</span></p></li></ul></body></html>