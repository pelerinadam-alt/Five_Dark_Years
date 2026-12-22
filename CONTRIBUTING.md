# Katkı Kuralları (CONTRIBUTING)

Five Dark Years ekip geliştirme kuralları.

## 1. Branch isimlendirme

`main` doğrudan değiştirilmez; tüm çalışmalar ayrı bir branch'te yapılır ve PR ile birleştirilir.

| Önek | Kullanım | Örnek |
| --- | --- | --- |
| `feat/` | Yeni özellik / içerik | `feat/player-movement` |
| `fix/` | Hata düzeltme | `fix/lighting-flicker` |
| `chore/` | Repo, araç, yapılandırma, dokümantasyon | `chore/unity-git-setup` |
| `docs/` | Yalnızca dokümantasyon | `docs/git-workflow` |

- Küçük harf, İngilizce, tire ile ayırım; boşluk ve Türkçe özel karakter kullanmayın.
- Her branch tek bir işe odaklansın.

## 2. PR öncesi `main`'i çekme

```bash
git checkout main
git pull origin main
git checkout <branch-adiniz>
git merge main        # veya: git rebase main
```

- PR açmadan önce `main` ile güncel olduğunuzdan emin olun; çakışma varsa önce kendi branch'inizde çözün.
- `.meta` dosyalarını **asla silmeyin ve elle uydurmayın**; Unity'nin üretmesine izin verin, değişiklikleri normal dosya gibi commit'leyin.
- Commit'ler anlamlı olsun: `feat: add ...`, `fix: ...`, `chore: ...`.

## 3. Merge conflict (çakışma) çözümü

1. `git status` ile çakışan dosyaları görün.
2. Unity sahne/prefab/asset çakışmalarında (**YAML metin çakışmaları**):
   - `<<<<<<<`, `=======`, `>>>>>>>` işaretlerini **elle rastgele silmeyin**; iki tarafın `guid`, `fileID` ve bileşen verilerini karşılaştırın.
   - Mümkünse Unity'yi kapatın, metin editöründe her iki sürümü birleştirip geçerli YAML bırakın, ardından projeyi Unity'de açıp sahnenin/asset'in bozulmadığını doğrulayın.
   - Kararsız kaldığınızda dosyanın bir tarafını (`--ours` / `--theirs`) seçmek yerine ekip arkadaşınızla birlikte birleştirin.
3. `.meta` çakışmasında: aynı asset için **farklı GUID'ler** çakışıyorsa ikisinden birini seçmeyin; Unity referanslarının kırılmaması için tüm ekiple hangi GUID'in geçerli olduğunu doğrulayın.
4. Çözüm sonrası:
   ```bash
   git add <çözülen-dosyalar>
   git commit
   ```
   ve Unity'de projeyi açıp derleme/asset hatası olmadığını kontrol edin.

## 4. Büyük medya / binary dosyaları

- `Library/`, `Temp/`, `Obj/`, `Build/`, `Logs/`, `UserSettings/`, `.csproj`, `.sln` ve geçici/cache dosyaları **repoya eklenmez** (`.gitignore` zaten kapsar).
- Büyük medya/binary dosyaları (`.png`, `.jpg`, `.psd`, `.wav`, `.mp3`, `.ogg`, `.fbx`, `.mp4`, `.unitypackage`, 1 MB üstü herhangi bir varlık) **doğrudan commit edilmez**:
  - Gereksizse eklemeyin; geçici çıktıyı `Library/` veya repo dışında tutun.
  - Gerekliyse **Git LFS** kullanın:
    ```bash
    git lfs install
    git lfs track "*.png" "*.wav" "*.fbx" "*.mp4"
    git add .gitattributes
    ```
    `.gitattributes` dosyasını commit'leyin, ardından medya dosyalarını ekleyin.
- Mümkün olduğunda dokuları sıkıştırın, sesleri uygun formatta (ör. `.ogg`) tutun ve gereksiz yüksek çözünürlüklü kaynak dosyaları repoya sokmayın.
- `git status` ve `git diff --cached --stat` ile commit öncesi ne eklendiğini kontrol edin; beklenmedik büyük binary görürseniz commit'i durdurun.
