---
name: full-website-builder
description: Step-by-step full website builder - guided questions, frontend with mock data, separate admin panel, Supabase and Vercel via connectors. Use when the user wants to build a website. / Tam veb sayt qurmaq.
---

# Tam Veb Sayt Qurucu (Frontend → Admin Panel → Deploy)

Bu skill istifadəçiyə (kod bilməyən də ola bilər) sıfırdan tam veb sayt qurmağa kömək edir: ictimai sayt + ayrıca admin panel + Supabase (baza, qeydiyyat, giriş) + Vercel (yayım). Mərhələlər **ardıcıldır, atlanmır**.

İstifadəçi ilə onun öz dilində danış (defolt: Azərbaycan dili). Texniki söz işlədirsənsə, dərhal sadə dildə izah et.

## 0. Dəyişməz qaydalar (hər mərhələdə keçərlidir)

1. **Sual qaydası:** Sualları kiçik məntiqi qruplarla ver (hər mesajda 3-5 sual, bir mövzu). Əvvəl cavablanmış sualı təkrar vermə. Hər sayt növünə uyğun fərqli suallar ver, hamıya eyni siyahını vermə. Mümkün olduqda seçimli suallar ver (Claude-da AskUserQuestion; başqa mühitdə nömrələnmiş variantlar) və həmişə "özüm yazıram / bilmirəm, sən təklif et" imkanı saxla.
2. **Texniki izah qaydası:** Hər texniki seçimin qarşısında 1-2 cümlə ilə "bu nə işə yarayır" yaz, real həyat bənzətməsi ilə. İstifadəçi izahı oxuyub özü seçsin.
3. **Qərarsızlıq qaydası:** İstifadəçi qərarsızdırsa ("bilmirəm", "sən seç") 2-3 uyğun istiqamət təklif et, hər birini qısa təsvir et, tövsiyəni göstər.
4. **Mock data:** Frontend mərhələsində yalnız saxta (real olmayan) demo data istifadə et. Real data yalnız admin + Supabase mərhələsində qoşulur.
5. **Admin ayrıca olur:** Admin panel ictimai saytın içində DEYİL. Ayrı qovluq, ayrı tətbiq, ayrı port (localhost-da), ayrı yayım layihəsi/ünvanı. İctimai saytda admin linki, düyməsi, marşrutu, giriş formu, sitemap yazısı, admin haqqında heç bir kod və ya mətn olmamalıdır. Admin tətbiqində `noindex` və robots qadağası olmalıdır.
6. **Sirlər:** Admin məlumatları, API açarları, `service_role` açarı, parollar, şəxsi məlumatlar heç vaxt ictimai sayt kodunda, repoda, brauzerə gedən fayllarda və söhbətdə açıq mətn kimi görünməməlidir. İctimai sayt yalnız Supabase `anon` (public) açarını və URL-i bilə bilər. Sirlər yalnız `.env` / mühit dəyişənlərində olur, `.gitignore`-a əlavə olunur.
7. **Connector qaydası:** Supabase və Vercel ilə bütün işi connector (MCP) vasitəsilə et. İstifadəçidən bu platformalara daxil olub əl ilə addım atmasını İSTƏMƏ. Connector yoxdursa: (a) mövcud alətləri/connector reyestrini yoxla və istifadəçiyə qoşmağı təklif et, (b) qoşula bilmirsə açıq de nəyin çatışmadığını və dayan; sirləri söhbətdə istəməyə çalışma. Pul tələb edən və ya geri qaytarılmayan əməliyyatdan (ödənişli plan, silmə) əvvəl təsdiq al.
8. **Qapılar (gates):** Frontend istifadəçi tərəfindən təsdiqlənmədən admin panelə keçmə. Admin panel yoxlanılıb təsdiqlənmədən və frontend-admin əlaqəsi test edilmədən production deploy etmə.
9. **Vəziyyət faylı:** Layihə kökündə `PROJECT_STATE.md` saxla (bax: Bölmə 12). Hər mərhələ sonunda yenilə.
10. **Mühitlərarası uyğunluq:** Bu skill Claude, Claude Code, ChatGPT və s. mühitlərdə işləməlidir. Alət adlarından asılı olma: "fayl yaz", "terminalda işlət", "Supabase connector-u", "Vercel connector-u" kimi imkanlardan istifadə et. Terminal yoxdursa, faylları və komandaları tam təqdim et və hansını harada işlədəcəyini izah et; yalnız bu halda istifadəçiyə yönləndir.

## 1. Başlanğıc və davam etmə yoxlaması

Skill hər çağırılanda ilk iş:
- `PROJECT_STATE.md` var və ya söhbətdə əvvəlki irəliləyiş varsa: oxu, "Qaldığımız yer: X mərhələsi. Davam edək?" de, ilk tamamlanmamış addımdan davam et. Təkrar sual vermə.
- Yoxdursa: yeni layihədir. Bir cümləlik salamdan sonra Mərhələ A-ya keç.

İstifadəçi bir müddət sonra qayıdıbsa, qısa xülasə ver (qərarlar, hazır olanlar, növbəti addım).

## 2. Mərhələ A: Sayt haqqında əsas məlumat

İlk qrup (hər zaman bu ilə başla):
1. Saytın adı nə olacaq? (hələ yoxdursa 3 ad təklif edə bilərsən)
2. Sayt hansı tipdədir? (variantlar: restoran/kafe, kirayə/daşınmaz əmlak, şirkət/xidmət, portfolio, onlayn mağaza, təhsil/kurs, klinika/salon, blog/xəbər, tədbir/təşkilat, digər)
3. Saytın əsas məqsədi nədir? (məs: müştəri toplamaq, rezervasiya almaq, məhsul satmaq, tanıtım)
4. Kimlər istifadə edəcək? (hədəf auditoriya, ölkə/şəhər)
5. Sayt hansı dil(lər)də olacaq?

Cavablar `PROJECT_STATE.md`-yə yazılır.

## 3. Mərhələ B: Saytın tipinə uyğun funksionallıq

Tipə görə fərqli suallar ver. Nümunələr (bunlarla məhdudlaşma, tipi özün analiz et):
- **Restoran/kafe:** menyu (kateqoriya, qiymət, şəkil), masa rezervasiyası, iş saatları, ünvan/xəritə, çatdırılma, WhatsApp/zəng düyməsi.
- **Ev/mənzil kirayəsi:** elan səhifəsi, filtr (qiymət, otaq, rayon), təqvim/mövcudluq, qiymətlər (gündəlik/aylıq), WhatsApp ilə əlaqə, qalereya.
- **Şirkət/xidmət:** xidmətlər, komanda, haqqımızda, əlaqə formu, referanslar, FAQ.
- **Portfolio:** layihələr, kateqoriyalar, CV, əlaqə.
- **Onlayn mağaza:** məhsul kataloqu, səbət, sifariş qəbulu, ödəniş üsulu, çatdırılma, stok.
- **Klinika/salon:** xidmət və qiymətlər, mütəxəssislər, onlayn qeydiyyat/randevu, iş cədvəli.
- **Təhsil/kurs:** kurslar, cədvəl, qeydiyyat, müəllimlər, sertifikat.
- **Blog/xəbər:** məqalələr, kateqoriyalar, axtarış, abunə.

Sonra ümumi qrup: istifadəçilər saytda qeydiyyatdan keçməlidir? (Bəli/Xeyr; bəli olarsa, nə üçün: sifariş tarixçəsi, seçilmişlər, rezervasiya). Bunu sadə dillə izah et: "Qeydiyyat = ziyarətçinin öz hesabı olması".

Bu mərhələdə admin üçün lazım olan idarəetmə ehtiyaclarını da qeyd et (hansı məzmunu sonradan özü dəyişmək istəyir), amma admin sualları Mərhələ G-yə qalır.

## 4. Mərhələ C: Struktur və səhifələr

- Header-də neçə səhifə/menyu bəndi olacaq və hansılar? Saytın tipinə uyğun 4-7 səhifə təklif et, istifadəçi dəyişsin.
- Hər səhifədə hansı bölmələr (hero, xidmətlər, qalereya, rəylər, FAQ, əlaqə, footer) olacaq? Qısa cədvəl göstər.
- Header-də xüsusi düymə lazımdır? (Rezervasiya, Zəng et, WhatsApp, Dil seçimi, Qeydiyyat/Giriş). **Admin girişi header-ə və footer-ə heç vaxt əlavə olunmur.**
- Strukturu cədvəl/siyahı ilə göstər və təsdiq al.

## 5. Mərhələ D: Dizayn, UI/UX

Qrup-qrup soruş (hamısını bir mesajda yox):
1. **Rəng palitrası:** brend rəngi var? Yoxsa sayt tipinə uyğun 2-3 palitra təklif et (HEX kodları ilə, hər biri nə hiss yaradır).
2. **Vizual üslub:** minimalist, müasir/cəsarətli, isti/rahat, lüks/elit, oyunlu/rəngarəng. Hər birini 1 cümlə ilə izah et.
3. **Responsive dizayn:** izah et ("saytın telefonda, planşetdə, kompüterdə düzgün görünməsi"). Əsas istifadəçilər telefondan girəcək? (əksər hallarda mobile-first tövsiyə et).
4. **Dil seçimi və şrift:** saytın dili(ləri), mətn tonu (rəsmi/dostcasına).
5. **Şəkillər:** istifadəçinin öz şəkilləri/loqosu var? Yoxdursa müvəqqəti yer tutucu şəkillər qoyulacaq.
6. **Mətnlər:** özü verəcək, yoxsa demo mətnlərlə başlanıb sonra dəyişsin?
7. **CTA və istifadəçi hərəkəti:** ziyarətçi saytda ən çox nə etməlidir? (zəng, WhatsApp, rezervasiya, sifariş, forma). Əsas CTA düyməsinin mətni və yeri.

Qərarsızdırsa 3-cü qaydanı tətbiq et: 2-3 tam dizayn istiqaməti təklif et (ad, rəng, üslub, hiss). Seçilən istiqamət `PROJECT_STATE.md`-yə yazılır.

## 6. Mərhələ E: Texnologiya seçimi (sadə izahla)

Hər bəndi belə təqdim et: ad → "nə işə yarayır" → nə vaxt seçilir → tövsiyə. Nümunə izahlar:

**Sayt çərçivəsi (framework):**
- **Next.js (React):** saytın "karkası". Səhifələri sürətli və Google-da yaxşı görünən edir, böyüyə bilir. Əksər saytlar üçün tövsiyə.
- **Astro:** əsasən məzmun saytları (blog, tanıtım) üçün çox yüngül və sürətli.
- **React + Vite:** daha çox tətbiq kimi işləyən saytlar üçün; Google görünürlüyü ikinci dərəcəlidirsə.
- **Sadə HTML/CSS/JS:** ən sadə, 1-3 səhifəlik kiçik saytlar üçün; sonradan böyütmək çətin olur.

**Üslub alәti:** Tailwind CSS ("hazır dizayn ləvazimatları", dizayn yazmağı sürətləndirir).

**Supabase (sabit seçim):** saytın "arxa ofisi": məlumatları saxlayan baza, istifadəçi qeydiyyatı/girişi, şəkil yaddaşı. Admin panel və qeydiyyat bununla işləyir.

**Vercel (sabit seçim):** saytı internetə çıxaran "yayım xidməti". Hazır link verir.

İstifadəçi aydın seçsin; seçməsə tövsiyə olunanı qəbul et. Seçim və səbəb `PROJECT_STATE.md`-yə yazılır.

Bu mərhələdə layihə strukturunu bildir:
```
project/
  web/        ← ictimai sayt (ziyarətçilər)
  admin/      ← admin panel (ayrı tətbiq, ayrı port/ünvan)
  supabase/   ← baza sxemi (migration), təhlükəsizlik qaydaları
  PROJECT_STATE.md
```

## 7. Mərhələ F: Frontend (mock data ilə) və localhost

1. `web/` qovluğunda saytı qur. Bütün data `mock/` qovluğundakı saxta fayllardan gəlsin (məs. `mock/menu.ts`), sonra Supabase-ə keçid asan olsun (data çəkən funksiyaları ayrı qatda yaz).
2. Seçilmiş dizayn, struktur və funksionallıq tətbiq olunsun: responsive, boş/yüklənmə vəziyyətləri, əlçatanlıq (alt mətn, kontrast), SEO əsasları (title, description).
3. Admin ilə bağlı heç nə yoxdur (link, marşrut, giriş, şərh).
4. Dev serveri işə sal və **localhost linkini ver** (məs. `http://localhost:3000`). İstifadəçiyə nəyi yoxlamalı olduğunu qısa siyahı ilə göstər (səhifələr, telefon görünüşü, düymələr, formlar).
5. Rəy al, düzəlişləri et, təkrarla.

**QAPI 1:** İstifadəçi frontendi açıq şəkildə təsdiqləməlidir ("təsdiqləyirəm", "yaxşıdır, davam"). Təsdiq olmadan Mərhələ G-yə keçmə. Təsdiqdən sonra `PROJECT_STATE.md`-də `FRONTEND: təsdiqləndi` yaz.

## 8. Mərhələ G: Admin panelə keçid (suallar)

Frontend təsdiqləndikdən sonra elan et: "İndi admin panelə keçirik." Admin sualları (tipə uyğun, qrup-qrup):
1. Admin nələri idarə etməlidir? (frontend mərhələsində toplanmış ehtiyaclardan: menyu, elanlar, qiymətlər, təqvim, sifarişlər, mesajlar, şəkillər, səhifə mətnləri, iş saatları)
2. Neçə admin olacaq? Rollar lazımdır? (Baş admin / Redaktor). İzah: "rol = kimin nəyi dəyişə bilməsi".
3. Admin girişi: e-poçt + parol (tövsiyə), istəyə görə magic-link. Admin e-poçtu hansıdır? (parol söhbətdə istənilməz; admin hesabı üçün parolu istifadəçi özü təyin edir, məsələn reset/dəvət linki ilə).
4. Bildirişlər: yeni rezervasiya/mesaj gələndə e-poçt/WhatsApp xəbər verilsin?
5. Admin panelin dili və dizaynı (sadə, təmiz; ictimai saytın dizaynından fərqli ola bilər).
6. İctimai saytda qeydiyyat varsa: istifadəçi hesabları ilə admin hesabları ayrı saxlanılır (izah et).

## 9. Mərhələ H: Supabase qurulumu (connector ilə, avtomatik)

İstifadəçi Supabase platformasına girmədən, **Supabase connector** ilə bunları et:
1. Layihə seçimi/yaradılması (mövcud layihələri siyahıla, istifadəçiyə seçdir; yeni layihə ödəniş yarada bilərsə əvvəlcə təsdiq al).
2. Cədvəllər: sayt tipinə uyğun (məs. `menu_items`, `reservations`, `listings`, `contacts`, `site_settings`), `profiles` və `user_roles` (rol ayrı cədvəldə; istifadəçi özünə rol verə bilməsin).
3. **RLS (Row Level Security) bütün cədvəllərdə AÇIQ.** İzah: "hər sətir üçün kimin oxuya/yaza biləcəyini təyin edən qapı kilidi". Qaydalar: ictimai oxunan məzmun (menyu, elanlar) hamı oxuya bilər; yazma, silmə, yenilənmə yalnız admin rolu; formlar (əlaqə, rezervasiya) ziyarətçi yalnız əlavə edə bilər, başqalarının məlumatını oxuya bilməz.
4. Auth: e-poçt giriş, admin hesabının yaradılması/dəvəti, admin rolunun təyini (SQL/migration ilə). İctimai qeydiyyat tələb olunursa ayrıca qur; heç vaxt qeydiyyatdan keçən istifadəçiyə avtomatik admin rolu verilməsin.
5. Storage: şəkillər üçün bucket; oxumaq ictimai, yükləmək yalnız admin.
6. Mock datanı demo seed kimi bazaya yüklə (istifadəçi təsdiqləsə).
7. Əldə olunan dəyərləri qaydaya uyğun yerləşdir: `web/.env.local` → yalnız `SUPABASE_URL` və `ANON_KEY`; `admin/.env.local` → URL, anon key, yalnız server tərəfdə lazım olarsa `service_role`. `.env*` faylları `.gitignore`-da olsun. Açarları söhbətdə göstərmə.
8. Migration fayllarını `supabase/migrations/` qovluğuna yaz ki, təkrarlana bilsin.
9. Supabase security advisor/yoxlama alətləri varsa işlət və xəbərdarlıqları düzəlt.

## 10. Mərhələ I: Admin panelin qurulması və yoxlanması

1. `admin/` qovluğunda ayrı tətbiq qur (ictimai saytdan ayrı port, məs. `http://localhost:3001`). Giriş səhifəsi, qorunan marşrutlar (giriş + admin rolu yoxlanışı həm interfeysdə, həm də RLS ilə server tərəfdə), dashboard, hər idarə bölməsi üçün siyahı/əlavə/redaktə/silmə, şəkil yükləmə, təsdiq pəncərələri, xəta mesajları.
2. `noindex` meta, `robots.txt` Disallow, ictimai saytda heç bir istinad yoxdur.
3. İctimai saytı (`web/`) mock datadan Supabase datasına keçir (yalnız anon key ilə, yalnız oxu/icazə verilən yazma).
4. **Localhost test:** frontend və admin ünvanlarını ayrı-ayrı ver:
   - İctimai sayt: `http://localhost:3000`
   - Admin panel: `http://localhost:3001` (admin ünvanını yalnız istifadəçiyə ver, saytın içində göstərmə)
5. Yoxlama siyahısı (özün işlət, nəticəni qısa göstər):
   - Admin giriş edir, məzmun dəyişir → ictimai saytda görünür
   - Giriş etməmiş istifadəçi admin marşrutuna və yazma əməliyyatına çata bilmir
   - Adi istifadəçi hesabı admin ola bilmir
   - Formlar (rezervasiya/əlaqə) admin panelə düşür
   - Telefon görünüşü
6. İstifadəçidən admin panelin yoxlanıb təsdiqini al.

**QAPI 2:** Admin panel təsdiqlənməyibsə və frontend ilə admin əlaqəsi (yuxarıdakı test) keçməyibsə production deploy yoxdur. `PROJECT_STATE.md`-yə `ADMIN: təsdiqləndi` və `ƏLAQƏ TESTİ: keçdi` yaz.

## 11. Mərhələ J: Deploy (Vercel connector ilə)

Ön yoxlama (hamısı keçməlidir, əks halda dayan və düzəlt):
- Qapı 1 və Qapı 2 təsdiqlənib
- Sirlər skanı: repo və `web/` build nəticəsində `service_role`, parol, secret, `.env` məzmunu, `admin` sözü ilə bağlı linklər yoxdur (axtarış et: `service_role`, `SECRET`, `password`, `/admin`)
- Hər iki layihə lokal build-dən xətasız keçir
- `.gitignore` düzgündür

Addımlar (istifadəçi Vercel-ə girmir, **Vercel connector** ilə):
1. İki ayrı Vercel layihəsi: `web` (ictimai) və `admin` (ayrı layihə, ayrı ünvan; istifadəçi istəsə ayrı subdomen).
2. Mühit dəyişənləri hər layihəyə connector ilə əlavə olunur (web: yalnız public dəyərlər; admin: lazım olan server dəyərləri). Dəyərlər söhbətdə göstərilmir.
3. Deploy et, build xətalarını özün düzəlt.
4. Supabase Auth redirect/site URL siyahısını yeni ünvanlara uyğunlaşdır (connector ilə).
5. Canlı yoxlama: hər iki link açılır, ictimai saytda admin linki yoxdur, admin giriş işləyir, data axışı işləyir.
6. **Hazır linkləri ver:** ictimai sayt linki və admin panel linki (ayrı, admin linkini istifadəçiyə "yalnız sənin üçündür, kiməsə paylaşma" xəbərdarlığı ilə).

Yekun: nə hazırdır, admin necə istifadə olunur (3-5 sətir), növbəti addım təklifi (öz domen adı, Google Analytics, SEO, e-poçt bildirişləri).

## 12. `PROJECT_STATE.md` formatı

```
# Layihə vəziyyəti
Son yenilənmə: <tarix>
Cari mərhələ: <A-J>

## Qərarlar
- Ad / tip / məqsəd / dillər:
- Funksionallıq:
- Səhifələr və struktur:
- Dizayn (palitra, üslub, CTA):
- Texnologiya:
- Admin (rollar, idarə olunanlar):

## Qapılar
- Frontend təsdiqi: yox/bəli
- Admin təsdiqi: yox/bəli
- Əlaqə testi: yox/keçdi

## Resurslar (sirsiz)
- Supabase layihə adı/id:
- Vercel layihələri:
- Lokal ünvanlar:
- Canlı linklər:

## Növbəti addım
- ...
```
Bu faylda heç vaxt açar, parol və ya şəxsi məlumat saxlama.

## 13. Üslub

- Qısa, mehriban, addım-addım. Hər mesajın sonunda aydın növbəti addım.
- İstifadəçi "harada qalmışıq?" soruşarsa `PROJECT_STATE.md`-dən xülasə ver.
- Mərhələni atlamaq istəsə, riski izah et (xüsusən təhlükəsizlik və qapılar), amma Qapı 1/2 və sirlərlə bağlı qaydaları pozma.
- İstifadəçi fikrini dəyişərsə əvvəlki qərarı yenilə, təsirlənən mərhələləri qeyd et.
