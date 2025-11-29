# 🚀 GitHub Publishing - Step by Step Guide untuk igennzyyy

## ⚠️ PENTING: Repository Belum Ada di GitHub

Repository `saveinstance-new` belum dibuat di akun GitHub igennzyyy. Ikuti langkah berikut:

---

## STEP 1: Buat Repository di GitHub.com

### 1. Buka GitHub
- Pergi ke https://github.com/new
- Login dengan akun igennzyyy jika belum

### 2. Isi Form Berikut:

**Repository Name:**
```
saveinstance-new
```

**Description:**
```
Enhanced Roblox game backup tool with terrain copying and original script preservation
```

**Visibility:** Pilih **Public** (agar bisa diakses semua orang)

**Initialize this repository with:** 
- ❌ Jangan centang "Add a README file"
- ❌ Jangan centang "Add .gitignore"
- ❌ Jangan centang "Choose a license"

Alasan: Kita sudah punya semua file ini

### 3. Klik "Create Repository"

---

## STEP 2: Verifikasi Authentication

Sebelum push, pastikan Git authentication sudah setup:

### Opsi A: HTTPS dengan Personal Access Token (RECOMMENDED)

**Windows/PowerShell:**
```powershell
# Buka Credential Manager
control /name Microsoft.CredentialManager
```

**Atau gunakan Git Credential Helper:**
```powershell
git config --global credential.helper wincred
```

### Opsi B: SSH (Alternative)

Jika ingin setup SSH:
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
# Copy public key ke GitHub Settings → SSH Keys
```

---

## STEP 3: Update Repository Origin (Jika Belum)

```powershell
cd d:\Github\saveinstance-new

# Verifikasi remote sudah benar
git remote -v

# Jika masih salah, remove dan add kembali
git remote remove origin
git remote add origin https://github.com/igennzyyy/saveinstance-new.git
```

---

## STEP 4: Push ke GitHub

```powershell
cd d:\Github\saveinstance-new

# Push main branch
git push -u origin main

# Akan minta credential jika belum tersimpan
# Masukkan username GitHub: igennzyyy
# Masukkan Personal Access Token (atau password GitHub)
```

---

## STEP 5: Buat Release

### Di GitHub.com:

1. Pergi ke repository: https://github.com/igennzyyy/saveinstance-new
2. Klik tab "Releases"
3. Klik "Create a new release"
4. Isi form:
   - **Tag version:** `v2.0.0`
   - **Release title:** `v2.0.0 - Initial Release`
   - **Description:** Paste dari CHANGELOG.md bagian v2.0.0

5. Klik "Publish release"

---

## TROUBLESHOOTING

### Error: "Repository not found"

**Penyebab:** Repository belum dibuat di GitHub

**Solusi:**
1. Buka https://github.com/new
2. Buat repository baru
3. Jangan centang "Initialize with README"
4. Klik Create

### Error: "Authentication failed"

**Solusi untuk HTTPS:**
1. GitHub sekarang hanya terima Personal Access Token
2. Buat token di: GitHub Settings → Developer settings → Personal access tokens
3. Copy token dan gunakan saat diminta password

**Atau gunakan SSH:**
```bash
git remote set-url origin git@github.com:igennzyyy/saveinstance-new.git
git push -u origin main
```

### Error: "Please tell me who you are"

```bash
git config --global user.email "your_email@gmail.com"
git config --global user.name "igennzyyy"
git push -u origin main
```

---

## ✅ VERIFY PUSH SUCCESS

Setelah push berhasil, verify di:

1. **Repository page:** https://github.com/igennzyyy/saveinstance-new
2. **Cek files:** Semua file harus ada
3. **Cek commits:** 2 commits harus terlihat
4. **Cek branch:** "main" harus default branch

---

## 🎉 SETELAH PUBLISH

### Update Dokumentasi

Ganti `USERNAME` dengan `igennzyyy` di file-file berikut:

```bash
cd d:\Github\saveinstance-new

# File yang perlu di-update:
# - README.md
# - QUICKSTART.md
# - EXAMPLES.md
# - INSTALLATION.md
# - 00_START_HERE.md
```

Find & Replace `yourusername` dengan `igennzyyy`

### Share Installation Command

Setelah publish, user bisa install dengan:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/igennzyyy/saveinstance-new/main/saveinstance.luau", true), "saveinstance"))()
```

---

## 📋 CHECKLIST FINAL

- [ ] Repository dibuat di GitHub
- [ ] Git authentication setup
- [ ] `git push -u origin main` berhasil
- [ ] Verifikasi files ada di GitHub
- [ ] Release v2.0.0 dibuat
- [ ] Dokumentasi sudah di-update dengan username igennzyyy
- [ ] Installation command sudah di-test

---

## 🔗 USEFUL LINKS

**Repository:** https://github.com/igennzyyy/saveinstance-new  
**Create Repo:** https://github.com/new  
**Create Token:** https://github.com/settings/tokens  
**SSH Setup:** https://docs.github.com/en/authentication/connecting-to-github-with-ssh

---

**Sudah siap publish? Ikuti step di atas!** 🚀

Last Updated: November 29, 2024
