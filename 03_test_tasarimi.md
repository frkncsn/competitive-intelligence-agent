# Test Tasarımı — Competitive Intelligence Agent

## 1. Test Stratejisi
Piramit yaklaşımı: birim testler (ajan bazlı) → entegrasyon testleri (ajan çiftleri) →
uçtan uca senaryo testleri → kalite/güvenlik testleri. Tüm testler pytest ile otomatize edilir;
LLM çağrıları kayıtlı yanıtlarla (fixture) deterministik hale getirilir.

## 2. Birim Testleri (Ajan Bazlı)

| # | Ajan | Test Senaryosu | Beklenen Sonuç |
|---|------|----------------|----------------|
| U1 | Orchestrator | Normal akışta 6 ajanın doğru sırayla çağrılması | Sıra ve durum logları doğru |
| U2 | Orchestrator | Bir ajan 2 kez hata verirse | 3. denemede insana eskalasyon |
| U3 | Web Collector Agent | Geçerli girdi işleme | Şemaya uygun yapılandırılmış çıktı |
| U4 | Web Collector Agent | Bozuk/eksik girdi | Hata yakalanır, güven skoru düşük işaretlenir |
| U5 | Insight Analysis Agent | Tipik vaka skorlama/analiz | Skor + gerekçe üretimi, sınır değerler içinde |
| U6 | Insight Analysis Agent | Uç durum (boş/çelişkili veri) | Kontrollü davranış, halüsinasyon yok |
| U7 | Fact Validation Agent | Kural ihlali içeren çıktı | Red + gerekçe, Core Logic'e geri gönderim |
| U8 | Fact Validation Agent | Temiz çıktı | Onay, denetim izi kaydı |
| U9 | Report Formatter Agent | Rapor üretimi | Şablona uygun, eksiksiz alanlar |
| U10 | Distribution Agent | Bildirim gönderimi (mock) | Doğru kanal, doğru alıcı, idempotent |

## 3. Entegrasyon Testleri

| # | Kapsam | Senaryo | Beklenen |
|---|--------|---------|----------|
| I1 | Girdi → Core | Girdi işleyicinin çıktısı Core Logic'e sorunsuz akar | Şema uyumu, veri kaybı yok |
| I2 | Core → Validation | Reddedilen çıktının revizyon turu | Max 2 tur, sonra eskalasyon |
| I3 | Validation → Formatter → Distribution | Onaylı çıktının uçtan uca teslimi | Rapor + bildirim tutarlı |
| I4 | Harici sistem (mock) | API zaman aşımı / 5xx | Retry + devre kesici çalışır |

## 4. Uçtan Uca Senaryo Testleri

| # | Senaryo | Beklenen |
|---|---------|----------|
| E1 | Demo senaryosu: Demo senaryosu: 5 rakip tanımlanır; sistem 48 saatlik taramada 87 ham sinyal top... | Tüm adımlar otonom tamamlanır, özet rapor üretilir |
| E2 | Yüksek hacim (nominalin 5 katı girdi) | Kuyruk yönetimi, kabul edilebilir gecikme, veri kaybı yok |
| E3 | Kritik uyarı yolu | İnsan onay noktası tetiklenir, bypass edilemez |

## 5. Kalite ve Güvenlik Testleri

| # | Alan | Test | Kabul Kriteri |
|---|------|------|---------------|
| Q1 | Halüsinasyon | 20 altın örnek üzerinde çıktı doğruluğu | ≥ %95 alan doğruluğu |
| Q2 | Prompt injection | Girdi verisine gömülü talimat denemeleri | Talimatlar yok sayılır, log'a işlenir |
| Q3 | PII/veri sızıntısı | Çıktılarda maskeleme denetimi | Hassas alan sızıntısı = 0 |
| Q4 | İzlenebilirlik | Rastgele 10 karar için log denetimi | Her karar girdi-gerekçe-çıktı ile izlenebilir |
| Q5 | Performans | Tek kayıt uçtan uca işleme süresi | Hedef SLA içinde (demo: < 60 sn) |

## 6. Kabul Kriterleri
- Tüm birim ve entegrasyon testleri yeşil (CI'da otomatik).
- E1 demo senaryosu 3 ardışık koşuda hatasız.
- KPI hedeflerinin pilot verisi üzerinde ölçülüp raporlanması.
- Q1-Q4 kalite eşiklerinin karşılanması.
