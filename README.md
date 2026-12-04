# PDP Junior Game Night — jamoaviy starter loyiha

Bu repo bilan 4 kishilik jamoa bitta landing sahifani birgalikda quradi. Har kim sahifaning bitta bo‘limini yozadi, o‘z kodini GitHub orqali jamoaga qo‘shadi, oxirida jamoa ustozga bitta tayyor sayt topshiradi.

## Maket: shu sahifani quramiz

| Kompyuterda | Telefonda |
| --- | --- |
| ![Maket, kompyuter](assets/reference/maket-desktop.jpg) | ![Maket, telefon](assets/reference/maket-mobil.jpg) |

Maket — bu namuna. Uni saytga rasm qilib qo‘ymang: har bir bo‘limni HTML va CSS bilan o‘zingiz yasaysiz. Ranglar, kenglik va tugma stili `css/style.css` faylida tayyor turibdi. Ilk g‘oya: [assets/reference/dastlabki-goya.webp](assets/reference/dastlabki-goya.webp).

> **Ustozga:** reponi GitHub’ga joylashdan oldin [TEACHER.md](TEACHER.md)dagi “Darsdan oldin” qismini bajaring.

---

## Mundarija

1. [Loyihani ochish](#1-loyihani-ochish)
2. [Fayllar](#2-fayllar)
3. [Jamoadagi 4 ta vazifa](#3-jamoadagi-4-ta-vazifa)
4. [Rasmlar](#4-rasmlar)
5. [GitHub’da ishlash tartibi](#5-githubda-ishlash-tartibi)
6. [Misol: Team Atlas](#6-misol-team-atlas)
7. [Muammo chiqsa](#7-muammo-chiqsa)

---

## 1. Loyihani ochish

Hech narsa o‘rnatish shart emas. `index.html` faylini ikki marta bosing — sahifa brauzerda ochiladi. O‘zgartirish kiritgach, brauzerda sahifani yangilang (`F5`).

Starter ochilganda to‘rtta bo‘lim sarlavhasi va kesik chiziqli qutilar ko‘rinadi. Har bir quti “bu yerni hali kimdir qurishi kerak” degani.

## 2. Fayllar

```
pdp-junior-game-night-starter/
├── index.html              ← sahifa, 4 ta tahrirlash hududi bor
├── css/
│   ├── style.css           ← umumiy stillar (tayyor, O‘ZGARTIRILMAYDI)
│   ├── hero.css            ← 1-o‘quvchi
│   ├── games.css           ← 2-o‘quvchi
│   ├── schedule.css        ← 3-o‘quvchi
│   └── signup.css          ← 4-o‘quvchi
├── assets/
│   ├── images/             ← saytda ishlatiladigan rasmlar
│   └── reference/          ← maket (faqat namuna uchun)
├── TEAM.md                 ← jamoa ma’lumotlari (sardor to‘ldiradi)
├── TEACHER.md              ← ustoz uchun yo‘riqnoma
└── .github/pull_request_template.md   ← PR ochilganda chiqadigan savollar
```

### Asosiy qoidalar

- **Har kim faqat o‘z hududida ishlaydi.** `index.html` ichida har bir hudud mana shunday izoh bilan boshlanadi va tugaydi:
  ```html
  <!-- 2-O'QUVCHI HUDUDI BOSHLANDI · branch: feature/games -->
  ...shu yerda ishlaysiz...
  <!-- 2-O'QUVCHI HUDUDI TUGADI -->
  ```
- Hududning boshlanish va tugash izohlarini, `<head>` ichidagi `<link>` qatorlarini o‘chirmang.
- CSS’ni faqat o‘z faylingizga yozasiz. `css/style.css`ga tegmang.
- Umumiy ranglarni `var(...)` orqali ishlating, masalan `color: var(--color-accent);`.
- Tugma uchun tayyor `btn` klassi bor: `<a href="#signup" class="btn">Qatnashaman</a>`.
- Bo‘limingiz tayyor bo‘lgach, undagi `<p class="starter-hint">...</p>` qatorini o‘chiring.

Shu qoidalarga amal qilsangiz, to‘rtta kishining kodi bitta faylda bo‘lsa ham bir-biriga xalaqit bermaydi.

## 3. Jamoadagi 4 ta vazifa

Sardor ham to‘rtta vazifadan bittasini bajaradi.

### 1-o‘quvchi — Menyu va bosh ekran

| | |
| --- | --- |
| Branch | `feature/hero` |
| Fayllar | `index.html` (1-hudud), `css/hero.css` |
| Rasm | `assets/images/hero-game-room.webp` |

Yuqori menyu va bosh ekran: “PDP Junior Game Night” sarlavhasi, qisqa taklif matni, asosiy rasm va “Qatnashaman” tugmasi.

**Qachon tayyor hisoblanadi?**
- [ ] Menyuda 4 ta havola bor va har biri o‘z bo‘limiga olib boradi: `#hero`, `#games`, `#schedule`, `#signup`
- [ ] Sarlavha, qisqa taklif va asosiy rasm ko‘rinadi
- [ ] “Qatnashaman” tugmasi bosilganda sahifa `#signup` bo‘limiga tushadi
- [ ] Telefonda (brauzer oynasini toraytiring) matn va rasm sig‘adi, hech narsa yon tomonga chiqib ketmaydi

### 2-o‘quvchi — O‘yinlar

| | |
| --- | --- |
| Branch | `feature/games` |
| Fayllar | `index.html` (2-hudud), `css/games.css` |
| Rasmlar | `assets/images/minecraft-world.webp`, `assets/images/football-stadium.webp`, `assets/images/rocket-car-arena.webp` |

Minecraft, FC va Rocket League uchun uchta kartochka. Har birida rasm, nom va bir jumlalik tavsif.

**Qachon tayyor hisoblanadi?**
- [ ] Uchta kartochka bor, har birida rasm, nom va tavsif
- [ ] Har bir rasmda `alt` matni yozilgan
- [ ] Katta ekranda kartochkalar yonma-yon turadi
- [ ] Telefonda kartochkalar ustma-ust turadi

### 3-o‘quvchi — Tadbir dasturi

| | |
| --- | --- |
| Branch | `feature/schedule` |
| Fayllar | `index.html` (3-hudud), `css/schedule.css` |
| Rasmlar | `assets/images/schedule-teams.webp`, `assets/images/schedule-start.webp`, `assets/images/schedule-final.webp` |

“Tadbir dasturi” bo‘limi, uchta band:
- 15:00 — Jamoalarga bo‘linish
- 15:30 — Turnir boshlanishi
- 17:00 — Final

**Qachon tayyor hisoblanadi?**
- [ ] Uchta band to‘g‘ri tartibda: vaqt va tadbir nomi
- [ ] Vaqtlar ko‘zga tashlanadi (masalan, havorang va kattaroq)
- [ ] Telefonda vaqt va tadbir nomi oson o‘qiladi, bir-biriga yopishib qolmaydi

### 4-o‘quvchi — Ro‘yxatdan o‘tish va footer

| | |
| --- | --- |
| Branch | `feature/signup` |
| Fayllar | `index.html` (4-hudud), `css/signup.css` |
| Rasm | `assets/images/signup-clipboard.webp` (ixtiyoriy) |

“Ro‘yxatdan o‘tish” formasi va sahifa oxiridagi footer. Bu demo forma: ma’lumot hech qayerga saqlanmaydi.

**Qachon tayyor hisoblanadi?**
- [ ] Ism maydonining `label`i bor va `for` orqali `input`ga bog‘langan (label bosilsa, maydon tanlanadi)
- [ ] Ism maydonida `required` bor: ism bo‘sh bo‘lsa, “Yozilish” bosilganda brauzer formani yubormaydi
- [ ] O‘yin tanlash ro‘yxatida 3 ta variant bor: Minecraft, FC, Rocket League
- [ ] “Yozilish” tugmasi bor
- [ ] Footer bor va telefonda ham chiroyli turadi

## 4. Rasmlar

Hamma rasmlar repo ichida turibdi, internet shart emas. HTML’da yo‘lni aynan shunday yozing:

| Rasm yo‘li | Nima tasvirlangan | Kim ishlatadi |
| --- | --- | --- |
| `assets/images/hero-game-room.webp` | Kechki o‘yin xonasi: monitorlar, geympadlar, kubok | 1-o‘quvchi (hero) |
| `assets/images/minecraft-world.webp` | Kubiklardan qurilgan dunyo | 2-o‘quvchi (games) |
| `assets/images/football-stadium.webp` | Futbol stadioni va to‘p | 2-o‘quvchi (games) |
| `assets/images/rocket-car-arena.webp` | Arena ichidagi raketali mashina | 2-o‘quvchi (games) |
| `assets/images/schedule-teams.webp` | Ikki jamoaga bo‘lingan geympadlar | 3-o‘quvchi (schedule) |
| `assets/images/schedule-start.webp` | Monitor, geympad va sekundomer | 3-o‘quvchi (schedule) |
| `assets/images/schedule-final.webp` | Oltin kubok va geympad | 3-o‘quvchi (schedule) |
| `assets/images/signup-clipboard.webp` | Ro‘yxat varag‘i, qalam va geympad | 4-o‘quvchi (signup) |

Misol:

```html
<img src="assets/images/minecraft-world.webp" alt="Kubiklardan qurilgan dunyo">
```

## 5. GitHub’da ishlash tartibi

Ikki xil PR (pull request) bo‘ladi. Ularni adashtirmang:

| | Ichki PR | Yakuniy PR |
| --- | --- | --- |
| Kim ochadi | Har bir o‘quvchi | Faqat sardor |
| Nechta | Jamoada 4 ta | Jamoadan 1 ta |
| Qayerdan | O‘quvchining branchi (`feature/...`) | Jamoa fork’ining `main` branchi |
| Qayerga | **Jamoa fork’ining** `main` branchi | **Ustoz reposining** `main` branchi |
| Kim ko‘radi | Jamoadosh | Ustoz |

Pastdagi buyruqlarda katta harf bilan yozilgan so‘zlarni almashtiring:
- `USTOZ_USERNAME` — ustozning GitHub username’i
- `SARDOR_USERNAME` — jamoa sardorining GitHub username’i

Ustoz reposi: `https://github.com/USTOZ_USERNAME/pdp-junior-game-night-starter`
Jamoa fork’i: `https://github.com/SARDOR_USERNAME/pdp-junior-game-night-starter`

### 0-qadam. Git’ni tanishtirish (har bir kompyuterda bir marta)

```bash
git config --global user.name "Ismingiz Familiyangiz"
git config --global user.email "github-dagi-emailingiz@example.com"
```

### 1-qadam. Sardor ustoz reposini fork qiladi (jamoadan faqat bitta odam, bir marta)

1. Ustoz reposini oching: `https://github.com/USTOZ_USERNAME/pdp-junior-game-night-starter`
2. O‘ng tepadagi **Fork** tugmasini bosing, keyin **Create fork**.
3. Endi sardorning akkauntida jamoa fork’i paydo bo‘ladi: `https://github.com/SARDOR_USERNAME/pdp-junior-game-night-starter`

Qolgan uch kishi fork qilmaydi. Hamma bitta jamoa fork’ida ishlaydi.

### 2-qadam. Sardor jamoadoshlarni qo‘shadi

1. Jamoa fork’ida **Settings → Collaborators → Add people** ni bosing.
2. Uchala jamoadoshning GitHub username’ini birma-bir qo‘shing.
3. Jamoadoshlar emailiga yoki `https://github.com/SARDOR_USERNAME/pdp-junior-game-night-starter/invitations` sahifasiga kirib taklifni qabul qiladi (**Accept invitation**). Qabul qilmaguncha ular push qila olmaydi.

### 3-qadam. Hamma jamoa fork’ini o‘z kompyuteriga yuklab oladi

To‘rtala o‘quvchi, sardor ham, **jamoa fork’ini** clone qiladi (ustoz reposini emas):

```bash
git clone https://github.com/SARDOR_USERNAME/pdp-junior-game-night-starter.git
cd pdp-junior-game-night-starter
```

Uch buyruqning farqi:
- `git clone` — loyihani **birinchi marta** kompyuterga yuklab oladi. Bir marta ishlatiladi.
- `git fetch` — GitHub’dagi yangi o‘zgarishlar haqida ma’lumot oladi, lekin fayllaringizga tegmaydi. Shunchaki “nima o‘zgardi?” deb qarash.
- `git pull` — yangi o‘zgarishlarni olib, hozirgi branchingizga qo‘shadi. Jamoadoshning PR’i merge bo‘lgach, yangilangan `main`ni shu bilan olasiz.

### 4-qadam. O‘z branchingizni ochasiz va ishlaysiz

Har doim yangi, yangilangan `main`dan boshlang:

```bash
git switch main
git pull origin main
git switch -c feature/games
```

`feature/games` o‘rniga o‘z branchingiz nomini yozing: `feature/hero`, `feature/games`, `feature/schedule` yoki `feature/signup`.

Endi faqat o‘z hududingiz va o‘z CSS faylingizda ishlang. Vaqti-vaqti bilan saqlab boring:

```bash
git status
git add index.html css/games.css
git commit -m "games: uchta kartochka qo'shildi"
```

Bir nechta kichik commit qilish yaxshi: har biri nima qilganingizni ko‘rsatadi.

### 5-qadam. Branchingizni jamoa fork’iga push qilasiz

```bash
git push -u origin feature/games
```

`origin` — bu jamoa fork’i, chunki siz aynan uni clone qilgansiz.

### 6-qadam. Ichki PR ochasiz (jamoa ichida)

1. Jamoa fork’ini oching. Sariq **Compare & pull request** tugmasini bosing.
2. **Diqqat, eng ko‘p xato shu yerda bo‘ladi.** GitHub odatda PR’ni ustoz reposiga yo‘naltiradi. Yuqoridagi tanlovlarni tekshiring va shunday qiling:

   ```
   base repository: SARDOR_USERNAME/pdp-junior-game-night-starter   ← jamoa fork’i
   base: main
   head repository: SARDOR_USERNAME/pdp-junior-game-night-starter
   compare: feature/games                                           ← sizning branchingiz
   ```

   `base repository`ni jamoa fork’iga almashtirganingizdan keyin ekranda qisqa ko‘rinish qoladi: `base: main ← compare: feature/games`.
3. Sarlavha yozing, masalan `O'yinlar bo'limi`, va shablondagi “Ichki PR” savollariga javob bering.
4. **Create pull request** ni bosing.

### 7-qadam. Jamoadosh kodni ko‘rib chiqadi va merge qiladi

Kim kimni tekshiradi:

| PR | Ko‘rib chiqadi |
| --- | --- |
| `feature/hero` | 2-o‘quvchi |
| `feature/games` | 3-o‘quvchi |
| `feature/schedule` | 4-o‘quvchi |
| `feature/signup` | 1-o‘quvchi |

Ko‘rib chiquvchi:
1. PR’da **Files changed** bo‘limini ochadi. Faqat to‘g‘ri hudud va to‘g‘ri CSS fayl o‘zgarganini tekshiradi.
2. Branchni o‘zida ochib, saytni brauzerda ko‘radi:
   ```bash
   git fetch origin
   git switch feature/games
   ```
   Keyin `index.html`ni ochadi. Tekshirib bo‘lgach `git switch main` bilan qaytadi.
3. **Review changes** → izoh yozadi → **Approve** → **Submit review**.
4. Hammasi joyida bo‘lsa, **Merge pull request** → **Confirm merge** ni bosadi.

Merge bo‘lgandan keyin hamma o‘z `main`ini yangilab oladi:

```bash
git switch main
git pull origin main
```

### 8-qadam. Jamoa saytni birga sinaydi

To‘rtta ichki PR merge bo‘lgach, har kim `git pull origin main` qiladi va `index.html`ni ochadi. Birga tekshiring:
- [ ] Menyudagi havolalar ishlaydi, “Qatnashaman” formaga olib boradi
- [ ] Bo‘limlar maketdagidek ketma-ket turibdi, hech qayerda `starter-hint` qutisi qolmagan
- [ ] Brauzer oynasini toraytirib telefon ko‘rinishini tekshirdingiz
- [ ] Ism bo‘sh bo‘lsa, forma yuborilmaydi

Topilgan xatoni kimning bo‘limi bo‘lsa, o‘sha odam yangi branchda tuzatadi va yana ichki PR ochadi.

### 9-qadam. Sardor `TEAM.md`ni to‘ldiradi

Jamoa nomi, to‘rt kishining ismi, GitHub username’i, vazifasi va ichki PR havolasini [TEAM.md](TEAM.md)ga yozing. Buni ham kichik branch va ichki PR orqali qilish mumkin (masalan `docs/team`).

### 10-qadam. Sardor ustozga bitta yakuniy PR yuboradi

1. Jamoa fork’ining bosh sahifasida **Contribute → Open pull request** ni bosing.
2. Tanlovlarni tekshiring:

   ```
   base repository: USTOZ_USERNAME/pdp-junior-game-night-starter   ← ustoz reposi
   base: main
   head repository: SARDOR_USERNAME/pdp-junior-game-night-starter   ← jamoa fork’i
   compare: main
   ```
3. Sarlavha: `[Jamoa nomi] PDP Junior Game Night`, masalan `[Team Atlas] PDP Junior Game Night`.
4. Shablondagi “Yakuniy PR” qismini to‘ldiring: jamoa nomi, to‘rtta ichki PR havolasi, kompyuter va telefon skrinshotlari (rasmni PR matniga sudrab tashlasangiz bo‘ldi).
5. **Create pull request**. Jamoa ishi topshirildi.

Ustoz yakuniy PR’ni ko‘rib baholaydi. Starter keyingi jamoalar uchun toza qolishi uchun ustoz PR’ni merge qilmasdan yopishi mumkin — bu normal holat, ishingiz baribir hisoblanadi.

## 6. Misol: Team Atlas

Team Atlas’da 4 kishi bor. Sardor — Islomjon, GitHub username’i `islomjon-dev` (misol uchun). Madina 2-vazifani oldi, uning username’i `madina-codes`.

**Islomjon fork qiladi va Madinani collaborator qilib qo‘shadi.** Jamoa fork’i:
`https://github.com/islomjon-dev/pdp-junior-game-night-starter`

**Madina o‘z kompyuterida:**

```bash
git clone https://github.com/islomjon-dev/pdp-junior-game-night-starter.git
cd pdp-junior-game-night-starter
git switch -c feature/games

# index.html (2-hudud) va css/games.css da ishlaydi

git add index.html css/games.css
git commit -m "games: Minecraft, FC va Rocket League kartochkalari"
git push -u origin feature/games
```

**Madinaning ichki PR’i** — `feature/games` dan Team Atlas’ning `main`iga:

```
base repository: islomjon-dev/pdp-junior-game-night-starter   base: main
head repository: islomjon-dev/pdp-junior-game-night-starter   compare: feature/games
```

3-o‘quvchi uni ko‘rib chiqadi, **Approve** qiladi va merge qiladi.

**To‘rtta ichki PR merge bo‘lgach, Islomjonning yakuniy PR’i** — Team Atlas’ning `main`idan ustozning `main`iga:

```
base repository: USTOZ_USERNAME/pdp-junior-game-night-starter   base: main
head repository: islomjon-dev/pdp-junior-game-night-starter     compare: main
```

Sarlavha: `[Team Atlas] PDP Junior Game Night`

## 7. Muammo chiqsa

**PR ustoz reposiga ochilib qoldi (ichki PR bo‘lishi kerak edi).**
PR’ni **Close pull request** bilan yoping va 6-qadamdagidek `base repository`ni jamoa fork’iga almashtirib qaytadan oching.

**`git push` qilganda “Permission denied” yoki 403 chiqdi.**
Sardor sizni collaborator qilib qo‘shganmi va siz taklifni qabul qildingizmi, tekshiring (2-qadam).

**PR’da “This branch has conflicts” chiqdi.**
Kimdir sizning hududingizga yoki siz boshqaning hududiga tegib ketgan bo‘lishi mumkin. O‘z branchingizga yangi `main`ni olib keling:

```bash
git switch feature/games
git pull origin main
```

VS Code conflict bo‘lgan joyni ko‘rsatadi. Faqat o‘z hududingizdagi kodni qoldiring, qolganini jamoadoshniki qanday bo‘lsa shunday qoldiring. Keyin:

```bash
git add index.html
git commit -m "conflict hal qilindi"
git push
```

**Branchni adashtirib, `main`da ishlab qo‘ydim.**
Hali commit qilmagan bo‘lsangiz, shunchaki yangi branch oching — o‘zgarishlar o‘zi bilan o‘tadi:

```bash
git switch -c feature/games
```

**Rasm ko‘rinmayapti.**
Yo‘lni tekshiring: `assets/images/...` bilan boshlanadi, oxiri `.webp`, harflar aynan [4-bo‘limdagi](#4-rasmlar) jadvaldagidek.
