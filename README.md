# 🧠 MiyaFit — miyani rivojlantiruvchi mashqlar

Miyaning uchta tizimini mashq qildiradigan Telegram Mini App. Hammasi bitta `index.html` faylida.
© Sevara projects

## Tizimlar va mashqlar

| Tizim | Nima qiladi | Mashqlar |
|---|---|---|
| 🎯 **MAT** — Muhimlikni aniqlovchi tizim | Muhimni tanlaydi, chalg‘ituvchini filtrlaydi | 🚦 Signalni ushla (Go/No-Go) · 🔍 Boshqachasini top · 🗂️ Muhimini ajrat (Eyzenxauer matritsasi) |
| ⚙️ **MBT** — Markaziy bajaruvchi tizim | Xotira, fokus, rejalash | 🧩 N-back xotira (1/2/3) · 🔢 Shulte jadvali · ⏱️ Fokus taymer (15/25/45 daq) |
| 💤 **MDT** — Miyaning defolt tizimi | Dam, ijod, o‘zini tahlil | 🫁 Kvadrat nafas · 💡 Ijodiy fikr · 📝 Tafakkur daftari (har kuni yangi savol) |

**Kunlik maqsad:** har bir tizimdan bittadan mashq (5–10 daqiqa). Ilova ketma-ket kunlarni, rekordlarni va oxirgi 7 kunlik grafikni ko‘rsatadi.

## Ishga tushirish

1. GitHub’da yangi repozitoriy oching (masalan, `miyafit`) va `index.html` hamda `README.md` ni push qiling.
2. Vercel → **Add New → Project** → repozitoriyni tanlang → **Deploy**.
3. @BotFather → `/mybots` → bot → **Bot Settings → Menu Button** → Vercel havolasini yuboring.

> Fayl nomi aynan `index.html` bo‘lishi kerak: probelsiz va `(1)` qo‘shimchasiz.

## Ma’lumotlar

- Natijalar va tafakkur yozuvlari serverga yuborilmaydi. Ular telefonda (`localStorage`) va Telegram ichida ochilganda foydalanuvchining Telegram akkauntida (CloudStorage) saqlanadi.
- Har bir foydalanuvchi faqat o‘z ma’lumotini ko‘radi.
- ⚙️ **Zaxira** bo‘limida kodni nusxalash va boshqa joyda tiklash mumkin.

## Moslashtirish (`index.html` ichida, Ctrl+F)

| Nima | Qayerda |
|---|---|
| Ranglar | `:root{` (`--mat`, `--mbt`, `--mdt`) |
| Tizim matnlari va maslahatlar | `const SYS` |
| Mashq tavsiflari | `const EX` |
| Eyzenxauer vazifalari | `const MATRIX` |
| Ijodiy fikr buyumlari | `const OBJECTS` |
| Tafakkur savollari | `const PROMPTS` |

---
Mashqlar ilmiy asoslangan usullarga tayangan (Go/No-Go, N-back, Shulte jadvali, Pomodoro, kvadrat nafas, “alternativ qo‘llanish” testi). Lekin bu tibbiy dastur emas.
