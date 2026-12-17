# FalDunyasi — canlı yayıma hazırlıq (pulsuz başlanğıc)

## Arxitektura
- Frontend: Vercel (Vite/React, `client` qovluğu)
- Backend: Render Web Service (Node/Express, `server` qovluğu)
- Database: Neon PostgreSQL
- Domen: əvvəlcə Vercel-in pulsuz `*.vercel.app` ünvanı

## Vacib: bu layihə hazırda tam istehsal versiyası deyil
ZIP-də real AI fal cavabı inteqrasiyası yoxdur. Sifariş endpoint-i sifarişi bazaya yazır, amma AI cavabı yaratmır və müştəriyə göstərmir. SMS OTP də yoxdur. Canlı/VIP baxıcı çatının tam müştəri interfeysi yoxdur. Bunlar istifadəyə açmazdan əvvəl tamamlanmalıdır.

## 1. GitHub-a yüklə
1. GitHub-da yeni, private repository yarat: `faldunyasi`.
2. ZIP-i aç və içindəki layihə fayllarını repository-nin kökünə yüklə.
3. `.env`, parol, API açarı və `DATABASE_URL` heç vaxt GitHub-a yüklənməməlidir. `.gitignore` bunu qorumaq üçündür.

## 2. Neon bazası
1. https://neon.tech/ saytında hesab yarat.
2. Yeni PostgreSQL project/database yarat.
3. Connection string-i götür. Bu dəyər gizlidir; yalnız Render-də `DATABASE_URL` kimi saxla.

## 3. Render backend
1. https://render.com/ saytında GitHub ilə daxil ol.
2. New → Web Service → `faldunyasi` repository seç.
3. Root Directory: `server`
4. Runtime: Node
5. Build Command: `npm install`
6. Start Command: `npm start`
7. Health Check Path: `/api/health`
8. Environment dəyişənləri əlavə et:
   - `DATABASE_URL` = Neon connection string
   - `JWT_SECRET` = uzun, təsadüfi, məxfi dəyər (ən azı 32+ random simvol)
   - `ADMIN_PHONE` = admin telefon nömrəsi, `+994XXXXXXXXX` formatında
   - `ADMIN_PASSWORD` = güclü, unikal admin parolu (ən azı 10 simvol)
   - `CLIENT_ORIGIN` = Vercel frontend ünvanı (frontend yayımlandıqdan sonra)
   - `PORT` = Render avtomatik verir; ayrıca yazmaq lazım deyil
9. Deploy et. Render URL-ni qeyd et, məsələn `https://faldunyasi-api.onrender.com`.

## 4. Verilənlər bazasını qur
Render Dashboard → backend service → Shell bölməsində:
- `npm run db:init`
- `npm run seed:admin`

Bu əmrlərdən əvvəl `DATABASE_URL`, `ADMIN_PHONE`, `ADMIN_PASSWORD` düzgün yazılmalıdır.

## 5. Vercel frontend
1. https://vercel.com/ saytında GitHub ilə daxil ol.
2. Add New → Project → `faldunyasi` repository seç.
3. Root Directory: `client`
4. Framework: Vite
5. Build Command: `npm run build`
6. Output Directory: `dist`
7. Environment Variable əlavə et: `VITE_API_URL` = Render backend URL (məsələn `https://faldunyasi-api.onrender.com`), sondakı `/` olmadan.
8. Deploy et və Vercel URL-ni götür.

## 6. CORS bağlantısı
Render backend Environment bölməsində `CLIENT_ORIGIN` dəyərini Vercel URL-yə yaz (məsələn `https://faldunyasi.vercel.app`) və backend-i redeploy et.

## 7. Admin hesabı
Admin giriş məlumatlarını yalnız Render-in Environment bölməsində saxla. Admin telefon və parolu heç kimlə paylaşma. İlk girişdən sonra təhlükəsiz parol saxla.

## 8. AI-ni qoşmaq üçün tələb
AI hazırda kodda inteqrasiya olunmayıb. AI xidmətini server tərəfdə qoşmaq, API açarını yalnız Render Environment-də saxlamaq, sifarişdən sonra cavabı yaratmaq və sifariş tarixçəsində göstərmək lazımdır. API açarını brauzerə, GitHub-a və ya bu söhbətə yazma.

## 9. Canlıya açmazdan əvvəl yoxlama
- Qeydiyyat/giriş və admin icazələri
- Qəbz yükləmə və admin təsdiqi
- Balansın iki dəfə artırılmasının qarşısı
- Sifarişin yalnız bir dəfə ödəniş tutması
- AI cavabının yaradılması və saxlanması
- Rate limit, giriş cəhdlərinin məhdudlaşdırılması, təhlükəsizlik başlıqları
- Məxfilik siyasəti, istifadə şərtləri və ödəniş qaydaları
- SMS OTP və real ödəniş provayderi (əgər tələb olunursa)

## Pulsuz plan barədə
Pulsuz backend xidmətləri boş qalanda yatızdırıla və ilk sorğuda gecikə bilər. Render-in pulsuz Postgres xidməti daimi istehsal bazası kimi uyğun deyil və müddət limiti ola bilər; bu layihə üçün ayrıca Neon DB seçilir. Pulsuz plan limitləri dəyişə bilər. Sayt real müştərilər və ödənişlər qəbul etməzdən əvvəl backup və daimi işlək hosting planı seçilməlidir.
