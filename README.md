# Software Roadmap — a Claude Skill

**Get a personal, realistic roadmap to learn software — even if you know nothing yet.**

Claude interviews you first (your goal, time, budget, country, level, how you like to learn), researches real job listings and resources, and then builds a step-by-step roadmap made for you. Works in any language: Claude answers in the language you write in.

[🇹🇷 Türkçe açıklama aşağıda](#türkçe)

## What it does

1. **You choose a test**
   - **Detailed test (recommended):** ~25–35 questions, ~10–15 minutes, much more personal result
   - **Short test:** 8 questions, ~3 minutes
2. **Claude asks questions in small rounds:** goal, deadline, hours per week, budget (free / one-time / monthly), country and target country, current level, English, math, learning style, past attempts, and field-specific questions (e.g. red team vs blue team for cyber security).
3. **Claude researches:** real job listings and junior salaries in your country, your dream company's tech stack, current prices and the best free or paid resources for your budget.
4. **You get a roadmap** with phases, a project at the end of each phase, a "did you pass?" checklist, a weekly schedule, what to do when you're stuck, and your first week's steps.

Fields covered: web, mobile, games, AI / data, cyber security, electronics / embedded, and "I don't know yet" (it helps you explore first).

## Install

### Claude app: add from GitHub (easiest)

1. In Claude, open **Plugins** (or **Customize → Plugins**).
2. Click **Add → Add marketplace** and paste: `https://github.com/Mersbyte/software-roadmap`
3. Add the **Software Roadmap** plugin from that marketplace.

### Claude app: upload a ZIP

1. Download this repo: **Code → Download ZIP**.
2. In Claude, open **Plugins** and click **Add → Upload plugin**, then select the ZIP.

### Claude Code

```bash
claude plugin marketplace add Mersbyte/software-roadmap
claude plugin install software-roadmap@software-roadmap
```

## Data

This plugin contains only instructions for Claude. It sends no data anywhere by itself and stores nothing. Claude may use its own web search to look up job listings, salaries and learning resources for your country. Personal questions (age, country, income goals) are optional.

## Use

Just start a chat and say something like:

> I want a roadmap to learn programming.

> I want to become a cyber security specialist, help me plan.

Claude will ask whether you want the detailed or the short test, and start.

## Contributing

Ideas for better questions, new fields or better resources are welcome. Open an issue or a pull request.

---

## Türkçe

**Yazılım öğrenmek için kişiye özel, gerçekçi bir yol haritası. Hiçbir şey bilmesen bile.**

Claude önce seninle bir mülakat yapar: hedefin, zamanın, bütçen, ülken, seviyen, nasıl öğrenmeyi sevdiğin. Sonra gerçek iş ilanlarını ve kaynakları araştırır ve sana özel adım adım bir roadmap çıkarır. Her dilde çalışır, Claude hangi dilde yazarsan o dilde cevap verir.

### Nasıl çalışır?

1. **Test seçersin:** Detaylı test (önerilen, 10-15 dakika) ya da kısa test (8 soru, yaklaşık 3 dakika).
2. **Claude küçük turlar halinde soru sorar:** hedef, süre, haftalık saat, bütçe (ücretsiz / tek seferlik / aylık), ülke ve gitmek istediğin ülke, seviye, İngilizce, matematik, öğrenme tarzı, daha önce deneyip bırakıp bırakmadığın ve alana özel sorular (ör. siber güvenlikte red team mi, blue team mi).
3. **Claude araştırır:** ülkendeki gerçek iş ilanları ve junior maaşları, hayalindeki şirketin kullandığı teknolojiler, bütçene göre en iyi ücretsiz veya ücretli kaynaklar.
4. **Roadmap'in hazır olur:** aşamalar, her aşamanın sonunda bir proje, "bu aşamayı geçtin mi?" kontrol listesi, haftalık program, takılınca ne yapacağın ve ilk haftanın adımları.

### Kurulum

**GitHub'dan ekle (en kolayı):** Claude'da **Plugins**'i aç, **Add → Add marketplace**'e tıkla ve `https://github.com/Mersbyte/software-roadmap` adresini yapıştır. Sonra **Software Roadmap** plugin'ini ekle.

**ZIP ile:** Repoyu **Code → Download ZIP** ile indir. Claude'da **Plugins → Add → Upload plugin**'e tıklayıp ZIP'i seç.

**Claude Code:** `claude plugin marketplace add Mersbyte/software-roadmap` ve ardından `claude plugin install software-roadmap@software-roadmap` komutlarını çalıştır.

### Kullanım

Yeni bir sohbet aç ve "Yazılım öğrenmek için bana roadmap yap" gibi bir şey yaz. Gerisini Claude halleder.
