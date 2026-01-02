# İLK PUSH ADIMLARI

## 1. DOSYALARI EKLE

```bash
git add .
```

veya sadece belirli dosyalar:

```bash
git add .gitignore
git add ALGORITMA_PSEUDOCODE.md
git add ALGORITMA_SOZLU_ACIKLAMA.md
git add requirements.txt
git add "Gemini_Generated_Image_dsl04gdsl04gdsl0 (1).png"
```

## 2. COMMIT YAP

```bash
git commit -m "Initial commit: Collatz Cipher algorithm"
```

## 3. BRANCH AYARLA (İlk kez)

```bash
git branch -M main
```

## 4. REMOTE EKLE

GitHub'da repo oluşturduktan sonra URL'yi al ve:

```bash
git remote add origin https://github.com/KULLANICI_ADI/REPO_ADI.git
```

**Örnek:**
```bash
git remote add origin https://github.com/goksu/collatz-cipher.git
```

## 5. PUSH YAP

```bash
git push -u origin main
```

---

## TAM KOMUTLAR (Sırayla)

```bash
# 1. Dosyaları ekle
git add .

# 2. Commit yap
git commit -m "Initial commit: Collatz Cipher algorithm"

# 3. Branch ayarla
git branch -M main

# 4. Remote ekle (GitHub repo URL'sini buraya yaz)
git remote add origin https://github.com/KULLANICI_ADI/REPO_ADI.git

# 5. Push yap
git push -u origin main
```

---

## ÖNEMLİ NOTLAR

- ✅ `.env` dosyası yoksa sorun yok (zaten ignore ediliyor)
- ✅ `collatz_cipher.py` dosyası yoksa, eklemek ister misin?
- ✅ PNG dosyası büyük (963KB), GitHub'a yüklenebilir ama yavaş olabilir

---

## SORUN ÇIKARSA

**Eğer "remote already exists" hatası alırsan:**
```bash
git remote remove origin
git remote add origin https://github.com/KULLANICI_ADI/REPO_ADI.git
```

**Eğer authentication hatası alırsan:**
- GitHub'da Personal Access Token kullan
- veya SSH key kullan

