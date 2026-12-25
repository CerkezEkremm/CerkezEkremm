# Merhaba, ben Çerkez Ekrem

Windows için **tamamen yerel çalışan, Türkçe sesli asistan** geliştiriyorum. Ses tanıma, sohbet modeli ve konuşma
buluta gitmeden kendi bilgisayarımda çalışıyor.

*I'm building Mira, a Turkish voice assistant for Windows. Speech recognition, the chat model and speech synthesis
all run locally, with no paid APIs.*

## Mira

"Hey Mira" ya da çift alkışla uyanır, Türkçe komutu anlar, işi yapar ve sesli cevap verir.

- **Bilgisayarı yönetir:** uygulama, pencere, ses, dosya, güncelleme ve müzik.
- **Günü düzenler:** takvim, hatırlatıcı, zamanlayıcı ve sabah özeti.
- **Ekranı okur:** ekrandaki yazıyı okur, "Kaydet düğmesine bas" gibi istekleri yerine getirir.
- **Sınırını bilir:** e-posta göndermez, kalıcı olarak silmez, ödeme düğmesine basmaz.

| | |
|---|---|
| Ses tanıma | Whisper large-v3 (Türkçe ince ayar), faster-whisper, CUDA |
| Uyandırma | Silero VAD, Vosk, Whisper doğrulaması |
| Sohbet | Ollama üzerinde damıtılmış 4B model |
| Konuşma | Pocket TTS (Türkçe) |
| Arayüz | Python, pywebview, HTML / CSS / JavaScript |
| Test | 950'den fazla otomatik test, gerçek mikrofonla denemeler |

İnternet yalnızca hava durumu, haber, müzik ve araştırma gibi işlerde kullanılıyor.

## Nasıl çalışıyorum

- Ölçmeden "çalışıyor" demem; başarısız sonuçları da not ederim.
- Yapay zekâ kodlama araçlarıyla (Claude Code, Codex) geliştiriyorum. Hedefleri ve kararları ben belirliyorum,
  gerçek cihaz denemelerini ben yapıyorum.
- Önce gizlilik: yerelde yapılabilen iş yerelde kalır.

## İlgi alanlarım

Yerel yapay zekâ · Türkçe ses teknolojileri · Windows otomasyonu
