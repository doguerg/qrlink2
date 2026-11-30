<p align="center">
  <a href="./README.md">English</a> · <b>Türkçe</b>
</p>

<p align="center">
  <img src="./assets/readme/hero-tr.svg" width="100%" alt="Araç camındaki QR kodun açtığı statik iletişim sayfası, ikinci kart">
</p>

# qrlink2

Aracın camındaki QR kodun açtığı tek sayfa, ikinci kart. Aynı sayfanın ayrı kopyası: farklı numara, farklı kart kimliği, aynı panel.

## Ne var

| Öğe | Davranış |
| :--- | :--- |
| Telefon düğmesi | `tel:` bağlantısı, mobilde doğrudan arama |
| WhatsApp düğmesi | `wa.me` bağlantısı, plaka metni hazır gelir |
| Açılış pingi | `dash.dogu.gen.tr/api/qr-scan?card=peri` — sessiz Telegram bildirimi |

## Yapı

Tek dosya: `index.html`, `qrlink` ile aynı düzen. Ayrı repo tutuluyor çünkü iki kartın numarası ve panel kimliği bağımsız değişiyor.

## Notlar

- `card=peri` parametresi panelde bu kartı ayrı sayar.
- Ping hatası yutulur, panel kapalıyken de sayfa açılır.
