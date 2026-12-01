# Değişiklik günlüğü

Biçim [Keep a Changelog](https://keepachangelog.com/tr-TR/1.1.0/) esas alınarak tutulur.

## [Yayımlanmadı]
### Değişti
- Uygulamanın CDN'den yüklediği kütüphaneler, testlerde kullanılan sürümlerle eşitlendi: `@anthropic-ai/sdk` 1.14.0, `jszip` 3.10.2.
- Service worker önbelleği `dogal-kalem-v2` oldu; eski kütüphane kopyaları temizlenir.

### Düzeltildi
- Sınav sayfası telefonda 5px yana taşıyordu: tablodaki ekran okuyucu etiketi (`.sr-only`) kaydırılabilir tablo kutusunun dışına çıkıyordu. `.table-wrap` artık `position: relative`.

### Güvenlik
- `cross-spawn` 7.1.2 sürümüne yükseltildi (ESLint üzerinden gelen geliştirme bağımlılığı; Windows'ta komut enjeksiyonu açığı, Dependabot uyarısı #2).

## [1.1.0] - 2026-11-18
### Eklendi
- "Örnek metinle dene" düğmesi (TR/EN). Analiz, API anahtarı olmadan denenebilir.
- Yazarken canlı analiz ve klavye kısayolları: `Ctrl/⌘+Enter`, `Ctrl/⌘+Shift+Enter`, `Esc`.
- WAI-ARIA sekme deseni (ok tuşlarıyla gezinme), görünür odak halkası, `prefers-reduced-motion` desteği.
- PWA: yüklenebilir uygulama ve çevrimdışı çalışma (service worker).
- Erişilebilirlik (axe-core, WCAG 2.1 AA), performans ve klavye testleri; ESLint; Dependabot.
- Mimari belgesi, katkı rehberi, güvenlik politikası, issue ve PR şablonları, demo GIF.

### Değişti
- Lisans "Tüm hakları saklıdır" olarak belirlendi: kaynak kodu yalnızca incelenmek için görünür.
- Vurgulama tarama çizgisi algoritmasına geçti: 20.000 kelimede analiz ve çizim 406 ms'den 261 ms'ye indi.

### Düzeltildi
- Markdown temizliğinde `**kalın**` yerine `$1` yazılması.
- Görünmez karakter etiketlerindeki renk kontrastı (WCAG AA).

## [1.0.0] - 2026-11-18
### Eklendi
- Kişisel üslup profili, yapay zekâ izi analizi (6 kategori), Claude ile yeniden yazma.
- Kelime düzeyinde diff, değişiklik bazında kabul/ret, skor karşılaştırması, anlam kontrolü.
- Görünmez karakter ve markdown temizliği, `.docx` meta veri temizliği.
- TR/EN arayüz, açık/koyu tema, son 10 metin geçmişi, `.txt` ve `.docx` dışa aktarma.
