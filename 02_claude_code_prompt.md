# Claude Code MVP Prompt — Competitive Intelligence Agent

> Bu promptu Claude Code'a vererek POC'nin MVP iskeletini oluşturabilirsiniz.

## Prompt

Sen kıdemli bir AI mühendisisin. Anthropic Claude Agent SDK (model: `claude-sonnet-4-6`)
kullanarak **Competitive Intelligence Agent** adlı çoklu-ajan sistemin MVP'sini geliştir.

### Bağlam
Pazarlama, ürün ve satış ekipleri rakip hamlelerini (fiyat değişimi, yeni özellik, kampanya, yönetici değişikliği) manuel takip etmektedir. Bilgi dağınık kaynaklarda (web siteleri, basın bültenleri, sosyal medya, iş ilanları) bulunduğundan kritik gelişmeler ortalama 2-3 hafta gecikmeyle fark edilmekte, battlecard'lar güncelliğini yitirmekte ve satış kayıplarına yol açmaktadır.

### Çözüm Özeti
6 ajanlı bir istihbarat hattı: tanımlı rakip listesi için web ve haber kaynakları düzenli taranır, ham sinyaller analiz edilip önem derecesine göre sınıflandırılır, iddialar kaynak çapraz doğrulamasından geçirilir ve haftalık istihbarat bülteni + güncel battlecard'lar olarak ekiplere dağıtılır. Kritik gelişmelerde anlık uyarı üretilir.

### Ajan Mimarisi (6 ajan)
1. **Orchestrator Agent** (Koordinasyon): Tarama takvimini yönetir, rakip/konu önceliklendirmesi yapar, ajan akışını denetler. Girdi: Rakip listesi + takvim → Çıktı: Görev planı
2. **Web Collector Agent** (Girdi İşleme): Rakip siteleri, haber, sosyal medya ve iş ilanlarını tarar; ham sinyalleri toplar. Girdi: URL listesi + RSS → Çıktı: Ham sinyal havuzu
3. **Insight Analysis Agent** (Çekirdek Mantık): Sinyalleri sınıflandırır (fiyat/ürün/organizasyon), etki analizi ve trend çıkarımı yapar. Girdi: Ham sinyaller → Çıktı: Skorlanmış içgörüler
4. **Fact Validation Agent** (Doğrulama / QA): İddiaları en az 2 bağımsız kaynakla çapraz doğrular, güven skoru atar, spekülasyonu ayıklar. Girdi: İçgörüler → Çıktı: Doğrulanmış içgörüler
5. **Report Formatter Agent** (Çıktı Biçimleme): Haftalık bülten, battlecard güncellemeleri ve yönetici özetini biçimlendirir. Girdi: Doğrulanmış içgörüler → Çıktı: Bülten + battlecard
6. **Distribution Agent** (Bildirim / Dağıtım): Çıktıları Slack/e-posta/CRM'e dağıtır; kritik sinyalde anlık uyarı gönderir. Girdi: Rapor paketi → Çıktı: Kanal bildirimleri

### Teknik Gereksinimler
- Anthropic Claude Agent SDK (claude-sonnet-4-6) — ajan orkestrasyonu ve analiz
- Python 3.12 + Playwright — web toplama; RSS/haber API'leri
- PostgreSQL + pgvector — sinyal arşivi ve tekilleştirme (dedup)
- Slack + CRM (HubSpot) entegrasyonu — dağıtım kanalları
- Docker + AWS ECS — dağıtım; cron tabanlı zamanlama

### İstenen Proje Yapısı
```
src/
├── agents/            # Her ajan ayrı modül (6 dosya)
├── orchestrator.py    # Ana akış — ajanları sırayla/paralel koordine eder
├── models.py          # Pydantic veri modelleri (ajanlar arası sözleşmeler)
├── config.py          # Model adı, eşikler, API anahtarları (env üzerinden)
├── tools/             # Ajan araçları (parser, API istemcileri, formatlayıcılar)
└── main.py            # CLI giriş noktası — demo senaryosunu çalıştırır
tests/                 # pytest — her ajan için birim test + 1 uçtan uca test
```

### Kurallar
1. Her ajan tek sorumluluk ilkesine uysun; ajanlar arası iletişim Pydantic modelleriyle yapılsın.
2. Orchestrator hata durumunda 2 kez yeniden denesin, sonra insana eskale etsin.
3. Tüm ajan kararları yapılandırılmış log'a (JSON) yazılsın — izlenebilirlik zorunlu.
4. Validation ajanı reddettiği çıktıyı gerekçesiyle birlikte Core Logic ajanına geri göndersin (max 2 tur).
5. Harici sistemler (ERP/ATS/CRM) için mock istemci yaz; gerçek entegrasyon feature flag arkasında dursun.
6. Demo verisi üret: gerçekçi, anonim, en az 20 örnek kayıt.
7. `python main.py --demo` komutu demo senaryosunu uçtan uca çalıştırıp konsola özet rapor bassın.

### Demo Senaryosu
Demo senaryosu: 5 rakip tanımlanır; sistem 48 saatlik taramada 87 ham sinyal toplar, bunları 12 doğrulanmış içgörüye indirger. Bir rakibin fiyat sayfası değişikliği simüle edilir; sistem 15 dakika içinde kritik uyarı üretir, battlecard'ı günceller ve satış kanalına Slack bildirimi gönderir.

### Başarı Kriterleri (KPI hedefleri)
| KPI | Mevcut | Hedef |
|---|---|---|
| Kritik gelişmeyi fark etme süresi | 14-21 gün | 24 saat |
| Battlecard güncellik oranı | %40 | %95 |
| Haftalık manuel takip iş yükü | 12 saat | 2 saat |
| Doğrulanmış içgörü oranı (yanlış alarm azaltma) | %60 | %90 |
| Rakip kaynaklı kayıp fırsatlarda azalma | - | %20 azalma |
