# Five Dark Years

Steam indie korku projesi / Five_Dark_Years

## Proje durumu

Unity projesi iskeleti (Unity `6000.7.1f1`) bu reponun kök dizinindedir:

- `Assets/` — Sahneler, script'ler, prefab'lar, materyaller, dokular, sesler ve ayarlar
- `Packages/manifest.json` — Unity paket bağımlılıkları
- `ProjectSettings/` — Unity proje ayarları (Version Control ve Asset Serialization ayarları aşağıda)
- `Docs/` — Kurulum ve ekip dokümanları

İlk açılışta projeyi Unity Hub ile **repo kök klasörünü** seçerek açın; Unity eksik ProjectSettings alanlarını ve `.meta` dosyalarını otomatik tamamlayacaktır.

## Git / Unity ayarları

| Ayar | Dosya | Beklenen değer |
| --- | --- | --- |
| Version Control | `ProjectSettings/VersionControlSettings.asset` | `m_Mode: Visible Meta Files` |
| Asset Serialization | `ProjectSettings/EditorSettings.asset` | `m_SerializationMode: 2` (Force Text) |

Detaylar: [Docs/UNITY_SETUP.md](Docs/UNITY_SETUP.md)

## Ekip kuralları

Katkı yapmadan önce [CONTRIBUTING.md](CONTRIBUTING.md) dosyasını okuyun (branch isimlendirme, PR öncesi `main` güncelleme, merge conflict çözümü ve büyük medya/binary dosya kuralları).
