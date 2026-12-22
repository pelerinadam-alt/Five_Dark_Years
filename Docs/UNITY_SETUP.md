# Unity Kurulum ve Git Ayarları

## 1. Projeyi açma

1. Unity Hub → **Add** → repo kök klasörünü (`Five_Dark_Years`) seçin.
2. Unity sürümü: `6000.7.1f1` (`ProjectSettings/ProjectVersion.txt`).
3. Unity ilk açılışta eksik `ProjectSettings` alanlarını, `Packages/packages-lock.json` dosyasını ve `Assets/**/*.meta` dosyalarını oluşturur; bunları commit'leyin.
4. `Assets/Scenes` altında ilk sahnenizi oluşturup `File > Build Settings > Add Open Scenes` ile `EditorBuildSettings.asset` içine ekleyin.

## 2. Zorunlu Git ayarları

Unity → **Edit > Project Settings > Editor**:

| Ayar | Beklenen değer | Dosya / alan |
| --- | --- | --- |
| Version Control | **Visible Meta Files** | `ProjectSettings/VersionControlSettings.asset` → `m_Mode: Visible Meta Files` |
| Asset Serialization | **Force Text** | `ProjectSettings/EditorSettings.asset` → `m_SerializationMode: 2` |

Bu iki ayar olmadan `.meta` dosyaları ve sahne/prefab değişiklikleri takım için güvenli biçimde version control edilemez. İskelet bu değerlerle hazır gelir; Unity'de doğrulayın.

> Not: Unity'nin eski sürümlerinde bu ayarlar `ProjectSettings/ProjectSettings.asset` içinde `m_ExternalVersionControlSupport` / `m_SerializationMode` alanlarında bulunurdu. Unity 6000'de `VersionControlSettings.asset` ve `EditorSettings.asset` dosyalarına taşınmıştır.

## 3. Yok sayılanlar ve Git LFS

`.gitignore` Unity'nin ürettiği `Library/`, `Temp/`, `Obj/`, `Build/`, `Logs/`, `UserSettings/`, `.csproj`, `.sln`, önbellek ve geçici dosyaları hariç tutar; `Assets/**/*.meta` dosyaları **dahil edilir**.

Büyük medya/binary dosyalar için Git LFS kullanın:

```bash
git lfs install
git lfs track "*.png" "*.wav" "*.fbx" "*.mp4"
git add .gitattributes
```

Ayrıntılı ekip kuralları için `CONTRIBUTING.md` dosyasına bakın.
