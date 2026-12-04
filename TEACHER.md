# Ustoz uchun yo‘riqnoma

Bu repo barcha jamoalar uchun umumiy boshlang‘ich nuqta. Jamoalar uni fork qiladi, siz esa faqat yakuniy PR’larni qabul qilib baholaysiz.

## Darsdan oldin (bir marta)

1. GitHub’da `pdp-junior-game-night-starter` nomli **public** repo yarating (README qo‘shmasdan, bo‘sh holda).
2. `README.md` ichidagi `USTOZ_USERNAME` so‘zini o‘z GitHub username’ingizga almashtiring. VS Code’da faylni ochib `Ctrl+H` → “USTOZ_USERNAME” → username’ingiz → **Replace All**. Bu fayldagi buyruqlarda ham shu so‘z o‘rniga username’ingizni yozasiz.
3. Starter’ni GitHub’ga yuklang:
   ```bash
   cd pdp-junior-game-night-starter
   git add .
   git commit -m "Username yozildi"
   git remote add origin https://github.com/USTOZ_USERNAME/pdp-junior-game-night-starter.git
   git push -u origin main
   ```
4. GitHub’da README to‘g‘ri ochilishini va maket rasmlari ko‘rinishini tekshiring.

Repo public bo‘lsa, fork qilish o‘z-o‘zidan yoqilgan bo‘ladi.

## Darsni boshlash

1. Guruhni 4 kishilik jamoalarga bo‘ling. Har bir jamoa nom tanlaydi (masalan Team Atlas, Team Nova) va sardor tayinlaydi.
2. Har bir jamoa ichida 4 ta vazifani taqsimlang: `feature/hero`, `feature/games`, `feature/schedule`, `feature/signup`. Sardor ham bitta vazifani oladi.
3. Doskaga ikki PR farqini yozib qo‘ying:
   - **Ichki PR:** `feature/...` → jamoa fork’i `main`
   - **Yakuniy PR:** jamoa fork’i `main` → ustoz reposi `main`
4. O‘quvchilar README’dagi 0–5 qadamlarni bajaradi: git sozlamasi, fork (faqat sardor), collaborator, clone, branch.

Taxminiy reja (90 daqiqa):

| Vaqt | Nima qilinadi |
| --- | --- |
| 10 daq | Maket va vazifalarni tushuntirish |
| 15 daq | Fork, collaborator, clone, branch |
| 40 daq | Har kim o‘z bo‘limini quradi |
| 15 daq | Ichki PR, kod ko‘rib chiqish, merge |
| 10 daq | Jamoa saytni sinaydi, sardor yakuniy PR yuboradi |

Eng ko‘p uchraydigan xato: o‘quvchi ichki PR’ni adashib sizning reposingizga ochadi (GitHub base repository’ni sukut bo‘yicha ustoz reposiga qo‘yadi). Bunday PR’ni izoh bilan yoping: “Bu ichki PR, base repository’ni jamoa fork’iga almashtiring”.

## Yakuniy PR’larni tekshirish

Barcha yakuniy PR’lar: `https://github.com/USTOZ_USERNAME/pdp-junior-game-night-starter/pulls`

Har bir PR uchun:

1. **Sarlavha va shablon.** Sarlavha `[Jamoa nomi] PDP Junior Game Night` ko‘rinishida, skrinshotlar va to‘rtta ichki PR havolasi bor.
2. **TEAM.md.** **Files changed** ichida `TEAM.md` to‘ldirilganini ko‘ring.
3. **Har bir ichki PR.** Havolani ochib qarang:
   - PR’ni kim ochgan — vazifa egasi bo‘lishi kerak;
   - **Conversation**da jamoadoshning review’i (Approve yoki izoh) bormi;
   - PR jamoa `main`iga merge bo‘lganmi.
4. **Shaxsiy hissa.** Yakuniy PR’ning **Commits** bo‘limida kim nima commit qilganini ko‘rasiz. Har bir o‘quvchi asosan o‘z CSS faylini o‘zgartirgan bo‘lishi kerak.
5. **Sayt ishlayaptimi.** Jamoa ishini o‘z kompyuteringizda oching. PR raqami 12 bo‘lsa:
   ```bash
   git fetch origin pull/12/head:team-atlas
   git switch team-atlas
   ```
   `index.html`ni ochib, kompyuter va tor oynada tekshiring. Keyin `git switch main`.
   Git ishlatmasdan ham bo‘ladi: jamoa fork’ida **Code → Download ZIP**.

## Baholash

| Mezon | Nimaga qaraladi | Ball |
| --- | --- | --- |
| Shaxsiy hissa | O‘quvchi o‘z bo‘limini README’dagi “Qachon tayyor hisoblanadi?” ro‘yxati bo‘yicha bajargan, commitlar uning nomidan | 40 |
| Kodni ko‘rib chiqish | O‘quvchi jamoadoshining PR’ini ko‘rib chiqqan: review yoki aniq izoh qoldirgan | 15 |
| Git jarayoni | O‘z branchi, tushunarli commit xabarlari, ichki PR to‘g‘ri yo‘nalishda ochilgan | 15 |
| Jamoa natijasi | To‘rtta bo‘lim bitta sahifada birga ishlaydi: havolalar, forma, telefon ko‘rinishi, maketga yaqinlik | 30 |
| **Jami** | | **100** |

Birinchi uch mezon har bir o‘quvchiga alohida, oxirgisi butun jamoaga bir xil qo‘yiladi.

## Baholangan PR’ni yopish

Bahoni PR ostida izoh qilib yozing, masalan:

> Team Atlas: 92/100. Hero va games juda yaxshi, schedule telefonda biroz siqilib qolgan. Madina review’da yaxshi izoh qoldirgan.

Keyin **Close pull request** ni bosing — **Merge** qilmang. Shunda starter repo toza qoladi va keyingi jamoalar ham bo‘sh starter’dan boshlaydi. Jamoaning ishi o‘z fork’ida saqlanib qoladi.

Starter’ni keyinroq yangilasangiz, eski jamoalar fork’ida **Sync fork** tugmasi bilan yangilanishni olishi mumkin.
