# 📅 LinkedIn Scheduler

LinkedIn postlarını planlamak, düzenlemek ve yönetmek için sıfırdan kurduğum sistem.

Sunucu yok. Abonelik yok. Veriler tamamen sende.

---

## Hikâye

LinkedIn'in yerleşik planlama özelliğini kullanıyordum. Güzel gidiyordu — ta ki araya yeni bir post sokmam gerekene kadar. Yeni postu ilk sıraya almak istiyorum, yani önceki tüm postları elle kaydırmam gerekiyor. 10 post × elle düzenleme = sinir bozucu.

Excel'e geçtim, tarih hücrelerine formül kurdum. Olmadı.

Sonra kendime sordum: Ben bilgisayar mühendisiyim, neden kendi sistemimi kurmayayım?

Bu repo o sorunun cevabı.

<p align="center">
  <img width="500" height="500" alt="logo" src="https://github.com/user-attachments/assets/f7072dd5-a3df-4e68-9f2d-c668fe64cfec" />
</p>

---


## Repo Yapısı

```
linkedin-scheduler/
├── panel/
│   └── linkedin-scheduler.html   # Planlama paneli (tek dosya, lokal çalışır)
└── automation/
    └── n8n-workflow.json          # n8n bildirim sistemi
```

---

## 1. Panel

**Repo:** https://github.com/yasir237/linkedin-scheduler-panel 

HTML, CSS ve JavaScript ile yazılmış tek sayfalık bir uygulama. Kurulum yok, çift tıkla aç.

### Özellikler

- **Post yönetimi** — Oluştur, düzenle, sil, kopyala
- **Durum takibi** — Taslak / Planlanmış / Bugün / Geçmiş / Paylaşıldı
- **Zincir kaydırma** — Bir postu kaydır, sonraki tüm postlar otomatik kayar
- **Takvim görünümü** — Postları takvimde sürükle-bırak ile taşı
- **Medya desteği** — Birden fazla fotoğraf veya video ekle
- **Otomatik JSON kayıt** — Her değişiklik anında `posts.json` dosyasına yazılır (File System Access API)
- **Oturum hafızası** — Klasör bağlantısı IndexedDB'de saklanır, sayfa yenilenince otomatik bağlanır

### Kurulum

```
1. panel/linkedin-scheduler.html dosyasını indir
2. Çift tıkla, Chrome veya Edge ile aç
3. "Klasör Bağla" butonuna tıkla → posts.json'un kaydedileceği klasörü seç
4. Kullanmaya başla
```

### Teknolojiler

| Teknoloji | Kullanım |
|-----------|----------|
| HTML / CSS / JS | Tek dosya, sıfır bağımlılık |
| File System Access API | Tarayıcıdan diske otomatik yazma |
| IndexedDB | Klasör bağlantısını oturumlar arası hatırlama |
| localStorage | Post verilerini saklama |

---

### Ekran Görüntüleri

---

<img width="1919" height="907" alt="Ekran görüntüsü 2026-04-19 180552" src="https://github.com/user-attachments/assets/52b9428e-06ac-4ad3-9c21-24a82f75e617" />

---

<img width="1919" height="910" alt="Ekran görüntüsü 2026-04-19 175048" src="https://github.com/user-attachments/assets/d36e5935-9cc1-4170-a89f-26057386c022" />

---

<img width="1919" height="905" alt="Ekran görüntüsü 2026-04-19 175100" src="https://github.com/user-attachments/assets/f7f0513c-f010-4f90-9e7e-dd531e5fabe3" />

---

<img width="1919" height="901" alt="Ekran görüntüsü 2026-04-19 175222" src="https://github.com/user-attachments/assets/533250c2-3ec6-4c10-9b45-0e4614708469" />

---

## 2. Otomasyon

**Repo:** https://github.com/yasir237/linkedin-scheduler-automation

Panel lokal çalıştığı için zamanı gelen postu otomatik paylaşamaz. Bu sorunu n8n ile çözdüm.

### Nasıl çalışır?

```
Panel → posts.json → n8n → E-posta + Masaüstü Bildirimi
```

n8n belirlenen saatlerde `posts.json` dosyasını okur, yarın paylaşılacak postları bulur ve bildirim gönderir. Bildirime tıklayınca panel otomatik açılır.

### Workflow Adımları

```
[Schedule Trigger]
        ↓
[posts.json Dosyasını Oku]
        ↓
[JSON Ayrıştır ve Filtrele]   → yarınki + status: "scheduled" olanlar
        ↓
[Bugün post var mı?]
    ↓           ↓
   Evet         Hayır → dur
    ↓
[Bildirim İçeriği Hazırla]
    ↓               ↓
[E-posta Gönder]  [Masaüstü Bildirimi]
```

### Kurulum

**Gereksinimler**
- [Node.js](https://nodejs.org) v18+
- [n8n](https://n8n.io) (self-hosted)
- Gmail hesabı

**Adımlar**

```bash
# 1. n8n'i kur
npm install -g n8n

# 2. Başlat
n8n start
# → http://localhost:5678
```

```
3. n8n arayüzünde:
   - Sol menü → Workflows → Import from file
   - automation/n8n-workflow.json dosyasını seç

4. "Read/Write Files from Disk" node'unu aç:
   - File Path: posts.json dosyanın tam yolunu yaz
   - Örnek: C:/Users/KULLANICI_ADINIZ/linkedin-scheduler/posts.json

5. "Bildirim İçeriği Hazırla" node'unu aç:
   - schedulerUrl değişkenini kendi dosya yolunla güncelle

6. "E-posta Gönder" node'unu aç:
   - Gmail OAuth2 credential bağla
   - Send To alanına e-posta adresini yaz

7. Workflow'u "Active" yap
```

**Masaüstü Bildirimi (Windows)**

```powershell
# PowerShell'i yönetici olarak aç
Install-Module -Name BurntToast -Force
```

### Zamanlama

Workflow varsayılan olarak 3 farklı saatte çalışır ve **bir sonraki güne** ait postları bildirir:

| Cron | Saat (UTC+3) |
|------|--------------|
| `0 1 * * *` | 08:00 |
| `0 6 * * *` | 13:00 |
| `0 13 * * *` | 20:00 |

Zamanlamayı Schedule Trigger node'undan değiştirebilirsin.

---

### Ekran Görüntüleri

<img width="1919" height="920" alt="Ekran görüntüsü 2026-04-19 185131" src="https://github.com/user-attachments/assets/41c4d9c2-0b9e-4194-8d82-8fe2ebfa24a9" />

---

<img width="1919" height="912" alt="Ekran görüntüsü 2026-04-19 185219" src="https://github.com/user-attachments/assets/29eb8e5d-9949-4684-ba98-5694d43c77c8" />

---

<img width="400" height="231" alt="Ekran görüntüsü 2026-04-19 185253" src="https://github.com/user-attachments/assets/94a0205f-ee57-4112-840a-82239f65679d" />

---

## Lisans

MIT — dilediğin gibi kullan, değiştir, dağıt.
