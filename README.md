# KARA backend 2 — fast-secure

یکی از سه خط لوله‌ی مستقل بک‌اند KARA VPN است. هر سه مخزن در یک حساب GitHub زندگی می‌کنند،
منابع سرور را **به‌صورت جداگانه** جمع‌آوری می‌کنند و همه با **یک کلید امضای مشترک**
(ECDSA P-256) امضا می‌کنند تا اپ اندروید هر سه را به‌عنوان یک استخر واحد بپذیرد.

| | |
|---|---|
| نام vantage | `g2` |
| آدرس عمومی | `https://vkarateam1-arch.github.io/kara-backend-2` |
| چرخه انتشار | هر ۱۵ دقیقه (GitHub ممکن است اجرا را به تعویق بیندازد) |
| کشور مجاز | `DE` (آلمان) |
| منابع این خط لوله | ``https://raw.githubusercontent.com/0xRadikal/Free-v2ray-Configs/main/fast/configs.txt`
`https://raw.githubusercontent.com/0xRadikal/Free-v2ray-Configs/main/secure/configs.txt`
`https://raw.githubusercontent.com/Au1rxx/free-vpn-subscriptions/main/output/by-country/singbox-DE.json`
`https://raw.githubusercontent.com/Argh94/V2RayAutoConfig/refs/heads/main/configs/Germany.txt`` |

## معماری

```
منابع (repos) ──► جمع‌آوری ──► تست واقعی با sing-box ──► امتیازدهی ──► امضای ECDSA
                                                                     │
                                    manifest.json + pool-de.json + pool.json + report.json
                                                                     │
                                              GitHub Pages  ◄────────┴────────►  شاخه mirror
```

سه مخزن `kara-backend-1/2/3` دقیقاً همین چرخه را با مجموعه منابع خودشان اجرا می‌کنند.
اپ با خواندن هر سه به‌صورت **هم‌زمان**، استخر امضاشده‌ی هر سه را در یک رفرش ادغام می‌کند.

رای‌گیری چند-mantage: هر مخزن `report.json` دو مخزن دیگر را می‌خواند و امتیاز سرورهای مشترک
را میانگین می‌گیرد (`peers` + `quorum` در `backend/config.actions.json`).

## راه‌اندازی (فقط یک بار)

1. مخزن را **Public** کنید (Actions برای مخزن عمومی رایگان است).
2. `Settings → Secrets and variables → Actions → New repository secret`
   نام `KALAN_SIGNING_KEY` و مقدار **محتوای کامل فایل کلید خصوصی PEM** را بگذارید.
   ⚠️ کلید را هرگز در مخزن کامیت نکنید؛ `backend/.gitignore` مسیر `data/` و `*.pem` را نادیده می‌گیرد.
3. `Settings → Pages → Source: GitHub Actions`.
4. `Actions → KARA backend 2 → Run workflow` برای اولین اجرا.

بعد از آن هر ۱۵ دقیقه به‌طور خودکار اجرا می‌شود.

## بررسی سلامت

- صفحه وضعیت: `https://vkarateam1-arch.github.io/kara-backend-2/status.json`
- خلاصه هر اجرا: تب `Actions` ← آخرین اجرا ← `Summary`
- دروازه انتشار: `python -m kalan verify --dir public --app-json ../app-backend.json`
  هیچ چیزی منتشر نمی‌شود مگر اینکه امضا، کلید و تازگی با `app-backend.json` اپ بخواند.

## تست محلی

```sh
cd backend
pip install -r requirements.txt
PYTHONPATH=. python3 -m unittest discover -s tests -v
```
