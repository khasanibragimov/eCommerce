# eCommerce: 0 dan production gacha roadmap

Bu fayl `TEACHME.md` dagi 5 ta qadamning davomi. U shu repo uchun yozilgan: `apps/user`, `apps/category`, `apps/product`, `apps/order`, Django 6.1, Python 3.14.

## Qanday foydalanasan

Har bir mavzu bir xil tuzilgan:

- **Nima va nega**: mavzuning qisqa tushuntirishi.
- **Kodda nima o'zgaradi**: qaysi faylga nima yoziladi.
- **Prompt**: AI ga nusxalab tashlaydigan matn.
- **Tayyor, agar**: keyingi mavzuga o'tish sharti.

Ish tartibi:

1. Mavzuni o'qi.
2. Yangi chatda avval **asosiy prompt**ni, keyin mavzu promptini yubor.
3. Kodni o'zing yoz. Nusxalab qo'ysang, o'rganmaysan.
4. "Tayyor, agar" shartini tekshir.
5. Commit qil va keyingi mavzuga o't.

### Asosiy prompt (har yangi chat boshida)

```text
Sen mening Django mentorimsan. Men boshlovchi backend dasturchiman, o'zbek tilida sodda tushuntir.

Loyiha: eCommerce. Python 3.14, Django 6.1, DRF. App'lar apps/ papkasida: user, category, product, order.
Sozlamalar: config/settings.py. Roadmap: ROADMAP.md.

Qoidalar:
1. Avval tushunchani real hayotiy misol bilan tushuntir, keyin kodga o't.
2. Birdaniga hamma kodni berma. Kichik qadamlarga bo'l, har qadamda qaysi faylga nima yozishimni ayt.
3. Har bir yangi qator nima qilishini va nega kerakligini tushuntir.
4. Kod sodda va clean bo'lsin, hozir kerak bo'lmagan narsani qo'shma.
5. Har qadamdan keyin qanday tekshirishimni ayt va javobimni kut.
6. Oxirida mavzu bo'yicha 5 ta savol ber va javoblarimni tekshir.
```

### Har doim kerak bo'ladigan promptlar

**Xato chiqqanda:**

```text
Menda xato chiqdi. Avval traceback'ni qanday o'qishni ko'rsat, keyin sababini tushuntir, oxirida yechimini ayt.
Nima qilmoqchi edim: <...>
Xato: <to'liq traceback>
Tegishli kod: <...>
```

**Kodimni tekshirtirish:**

```text
Kodimni senior Django dasturchi sifatida review qil. Xatolar, xavfsizlik, ortiqcha SQL query va clean code bo'yicha qara.
Har bir muammo uchun: qayerda, nega yomon, qanday tuzataman. Muhimidan boshla. Kodni mening o'rnimga qayta yozma.
<kod>
```

## Mavzular ro'yxati

| Bosqich | Mavzular |
|---|---|
| **A. Poydevor** | 1. Tahlil · 2. Git · 3. Settings va `.env` · 4. Fayl arxitekturasi |
| **B. Ma'lumotlar** | 5. Modellar · 6. PostgreSQL va Docker · 7. Admin panel · 8. ORM |
| **C. API** | 9. API nima · 10. Serializer · 11. Views · 12. Service qatlami |
| **D. API ni to'ldirish** | 13. JWT auth · 14. Rollar · 15. Filter · 16. Swagger · 17. CORS va frontend |
| **E. Tezlik va fon ishlari** | 18. Query optimization · 19. Template, email, chek · 20. Redis va Celery |
| **F. Production** | 21. Testlar · 22. Docker image · 23. Deployment · 24. CI va kuzatuv |

Tartibni buzma, chunki har mavzu oldingisiga tayanadi.

## Hoziroq qilinadigan ishlar

Repo'da migratsiya hali qilinmagan va `config/` commit qilinmagan. Shuning uchun quyidagilarni hozir tuzatish oson, keyin esa qiyin:

1. **Birinchi `migrate` dan oldin custom User yoz** (5-mavzu). Keyin almashtirish juda og'riqli.
2. **`config/` ni commit qilishdan oldin `SECRET_KEY` ni `.env` ga chiqar** (3-mavzu). Git tarixiga tushgan kalit u yerda qoladi.
3. **`STATIC_ROOT` ni `BASE_DIR / 'staticfiles'` qil.** Hozirgi `static` nomi odatda o'zing yozgan CSS/JS uchun ishlatiladi, `STATIC_ROOT` esa `collectstatic` natijasi uchun.
4. **`.gitignore` ga `.idea/`, `media/`, `staticfiles/` qo'sh.**

---

# A. Poydevor

## 1. Loyihani tahlil qilish

**Nima va nega.** Kod yozishdan oldin uch savolga javob kerak: kim ishlatadi, nima qila oladi, qanday ma'lumot saqlanadi.

| Kim | Nima qila oladi |
|---|---|
| Mehmon | Mahsulotlarni ko'radi, qidiradi |
| Mijoz | Buyurtma beradi, o'z buyurtmalarini ko'radi, emailga chek oladi |
| Menejer | Mahsulot qo'shadi va o'zgartiradi |
| Admin | Admin panelda hammasini boshqaradi |

Bog'lanishlar:

```text
User 1 ──< Order 1 ──< OrderItem >── 1 Product >── 1 Category
```

`──<` belgisi "bittasiga ko'pi" degani: bitta userda ko'p order bor.

Birinchi versiyada (MVP) faqat shular bo'lsin. Savat, to'lov tizimi, chegirma va sharhlar keyinga qoladi.

**Kodda nima o'zgaradi.** Kod yo'q. `README.md` ga loyiha maqsadi, rollar jadvali va bog'lanishlar sxemasini yoz.

**Prompt:**

```text
eCommerce loyihamni tahlil qilishga yordam ber. Rollar: mehmon, mijoz, menejer, admin.
Mendan savollar so'rab talablarni aniqlashtir. Keyin birga user story'lar, MVP chegarasi va ER diagramma tuzamiz.
ER diagrammada 1-1, 1-ko'p va ko'p-ko'p bog'lanishlarni shu loyiha misolida tushuntir. Kod yozma.
```

**Tayyor, agar:** README ni o'qigan begona odam sayt nima qilishini tushunsa.

## 2. Git

**Nima va nega.** Git kod tarixini saqlaydi. Xato qilsang, orqaga qaytasan, jamoada esa bir-biringga xalaqit bermaysan.

```bash
git switch -c feature/product-models   # yangi branch
git status                             # nima o'zgardi
git add apps/product                   # commitga tayyorlash
git commit -m "feat: add product model"
git push -u origin feature/product-models
# GitHub'da Pull Request ochasan, tekshirasan, main ga merge qilasan
git switch main
git pull
```

Commit nomlari: `feat:` yangi imkoniyat, `fix:` xato tuzatish, `refactor:` tuzilishni yaxshilash, `docs:` hujjat, `test:` test.

Migratsiya fayllari **commit qilinadi**. `.env`, `.venv`, `db.sqlite3` va `media/` **commit qilinmaydi**.

**Kodda nima o'zgaradi.** `.gitignore` to'ldiriladi. Har bir mavzu uchun alohida branch ochiladi.

**Prompt:**

```text
Menga Git ni amalda o'rgat: working directory, staging area, commit, branch, merge, pull request, conflict.
Har birini o'z eCommerce repo'mda bajaradigan mashq bilan ko'rsat. Ataylab conflict yaratib, uni hal qilishni ham o'rgat.
git restore, git revert va git reset farqini va qaysi biri xavfli ekanini tushuntir.
```

**Tayyor, agar:** branch ochib, PR orqali merge qilib, bitta conflictni o'zing hal qilgan bo'lsang.

## 3. Settings va `.env`

**Nima va nega.** Maxfiy va muhitga bog'liq qiymatlar kodda turmaydi. Lokal kompyuter va server bir xil kodni har xil `.env` bilan ishlatadi.

**Kodda nima o'zgaradi.**

```bash
pip install django-environ
pip freeze > requirements.txt
```

`.env` (commit qilinmaydi):

```ini
SECRET_KEY=bu-yerga-yangi-uzun-kalit
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///db.sqlite3
```

`config/settings.py`:

```python
import environ

BASE_DIR = Path(__file__).resolve().parent.parent

env = environ.Env()
environ.Env.read_env(BASE_DIR / '.env')

SECRET_KEY = env('SECRET_KEY')
DEBUG = env.bool('DEBUG', default=False)
ALLOWED_HOSTS = env.list('ALLOWED_HOSTS', default=[])
DATABASES = {'default': env.db('DATABASE_URL')}
```

`DEBUG` ning default qiymati `False`. Serverda `.env` ga yozish esdan chiqsa ham, sayt ochiq debug rejimida qolmaydi.

Yonida `.env.example` ham bo'lsin: kalit nomlari bor, haqiqiy qiymatlari yo'q. Bu fayl commit qilinadi.

Yangi kalit yaratish:

```bash
python -c "import secrets; print(secrets.token_urlsafe(50))"
```

Bu kalitda `$` va `#` bo'lmaydi. Ular `.env` va Docker Compose'da maxsus ma'noga ega.

Har yangi paketdan keyin `pip freeze > requirements.txt` ni qayta bajar.

**Prompt:**

```text
config/settings.py faylimni bo'lim-bo'lim tushuntir: INSTALLED_APPS, MIDDLEWARE, TEMPLATES, DATABASES, STATIC, MEDIA.
Keyin django-environ bilan SECRET_KEY, DEBUG, ALLOWED_HOSTS va DATABASE_URL ni .env ga chiqarishni qadam-baqadam o'rgat.
SECRET_KEY oshkor bo'lsa nima bo'ladi, DEBUG=True production'da nega xavfli? STATIC_ROOT bilan STATICFILES_DIRS farqi nima?
<settings.py ni shu yerga qo'y, SECRET_KEY qiymatini o'chirib>
```

**Tayyor, agar:** `python manage.py check` xatosiz o'tsa va `settings.py` da birorta ham maxfiy qiymat qolmasa.

## 4. Fayl arxitekturasi

**Nima va nega.** Har bir faylning bitta vazifasi bo'lsa, kodni qayerdan qidirishni bilasan.

```text
eCommerce/
├── apps/
│   ├── common/            # umumiy: permissions.py, middleware.py
│   ├── user/
│   ├── category/
│   ├── product/
│   └── order/
│       ├── models.py      # jadvallar
│       ├── serializers.py # kiruvchi/chiquvchi ma'lumot
│       ├── services.py    # biznes logika
│       ├── views.py       # HTTP so'rov va javob
│       ├── urls.py        # manzillar
│       ├── tasks.py       # Celery fon ishlari
│       ├── admin.py
│       ├── tests.py
│       └── migrations/
├── config/                # settings, urls, celery
├── templates/             # email va admin HTML
└── manage.py
```

So'rovning yo'li:

```text
Frontend → middleware → urls.py → view → serializer (tekshiradi)
         → service (logika) → model/ORM → PostgreSQL
Javob shu yo'l bilan orqaga qaytadi.
```

Clean code qoidalari:

- Nom o'zini tushuntirsin: `x` emas, `total_price`.
- Bitta funksiya bitta ish qilsin.
- Takror uchinchi marta chiqqanda uni umumiy funksiyaga chiqar, oldinroq emas.
- Bo'sh fayllarni oldindan ochma. `services.py` ni logika paydo bo'lganda yarat.
- `pip install ruff`, keyin `ruff check .` va `ruff format .`. Hozir u bo'sh fayllardagi ishlatilmagan importlarni (`render` va boshqalar) ko'rsatadi, ularni o'chir.

**Prompt:**

```text
Django loyihamning fayl arxitekturasini tushuntir: models, serializers, services, views, urls, tasks nima uchun alohida?
"Mijoz buyurtma berdi" so'rovini brauzerdan bazagacha va orqaga har bir faylda kuzatib ko'rsat.
Clean code qoidalarini yomon va yaxshi kod misolida solishtir. ruff ni sozlashni ham ko'rsat.
```

**Tayyor, agar:** "chegirma hisoblash kodi qaysi faylda turadi?" degan savolga darrov javob bersang (`services.py`).

---

# B. Ma'lumotlar

## 5. Modellar va to'g'ri field tanlash

**Nima va nega.** Model bazadagi jadval, field esa ustun. Field tanlashda o'zingdan so'ra: **bu qiymat bilan nima qilaman?**

| Ma'lumot | Field | Nega |
|---|---|---|
| Qisqa matn (nom) | `CharField(max_length=200)` | Uzunligi cheklangan |
| Uzun matn (tavsif) | `TextField` | Cheklov kerak emas |
| **Pul** | `DecimalField(max_digits=12, decimal_places=2)` | `FloatField` yaxlitlashda xato qiladi: `0.1 + 0.2 != 0.3` |
| Soni (ombor) | `PositiveIntegerField` | Manfiy bo'lmaydi |
| Ha/yo'q | `BooleanField(default=...)` | Ikki holat |
| Telefon | `CharField` | `+998` va boshidagi nol saqlanadi, telefon ustida hisob qilinmaydi |
| Email | `EmailField(unique=True)` | Formatini tekshiradi |
| URL uchun nom | `SlugField(unique=True)` | `/products/iphone-15` |
| Tayyor variantlar | `CharField` + `TextChoices` | Noto'g'ri status kiritilmaydi |
| Yaratilgan vaqt | `DateTimeField(auto_now_add=True)` | Faqat yaratilganda yoziladi |
| O'zgargan vaqt | `DateTimeField(auto_now=True)` | Har `save()` da yangilanadi |
| Rasm | `ImageField(upload_to='products/')` | Faylning o'zi `media/` da, bazada faqat yo'li |

Bog'lanishni tanlash:

| Savol | Field |
|---|---|
| Bitta kategoriyada ko'p mahsulotmi? | `ForeignKey`, "ko'p" tomonda (Product'da) turadi |
| Bitta userga bitta profilmi? | `OneToOneField` |
| Ikki tomondan ham ko'pmi (mahsulot va teglar)? | `ManyToManyField` |

`on_delete` ota obyekt o'chsa nima bo'lishini aytadi:

- `CASCADE`: birga o'chadi (Order o'chsa, OrderItem ham).
- `PROTECT`: o'chirishga yo'l qo'ymaydi (sotilgan Product).
- `SET_NULL`: bo'sh qoladi, `null=True` kerak.

`null=True` bazada NULL bo'lishi mumkinligini, `blank=True` esa formada bo'sh qoldirish mumkinligini bildiradi. Matnli fieldlarda odatda faqat `blank=True` yetadi.

**Kodda nima o'zgaradi.** Birinchi navbatda User, `apps/user/models.py`:

```python
from django.contrib.auth.models import AbstractUser
from django.db import models


class User(AbstractUser):
    class Role(models.TextChoices):
        CUSTOMER = 'customer', 'Mijoz'
        MANAGER = 'manager', 'Menejer'

    email = models.EmailField(unique=True)
    phone = models.CharField(max_length=20, blank=True)
    role = models.CharField(max_length=20, choices=Role.choices, default=Role.CUSTOMER)
```

`config/settings.py`:

```python
AUTH_USER_MODEL = 'user.User'
```

`apps/category/models.py`:

```python
class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(max_length=120, unique=True)
    parent = models.ForeignKey(
        'self', on_delete=models.PROTECT, null=True, blank=True, related_name='children'
    )

    class Meta:
        verbose_name_plural = 'categories'
        ordering = ['name']

    def __str__(self):
        return self.name
```

`apps/product/models.py`:

```python
from django.core.validators import MinValueValidator
from django.db import models


class Product(models.Model):
    category = models.ForeignKey(
        'category.Category', on_delete=models.PROTECT, related_name='products'
    )
    name = models.CharField(max_length=200)
    slug = models.SlugField(max_length=220, unique=True)
    description = models.TextField(blank=True)
    price = models.DecimalField(max_digits=12, decimal_places=2, validators=[MinValueValidator(0)])
    stock = models.PositiveIntegerField(default=0)
    image = models.ImageField(upload_to='products/', blank=True)
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ['-created_at']

    def __str__(self):
        return self.name
```

`apps/order/models.py`:

```python
from django.conf import settings
from django.db import models


class Order(models.Model):
    class Status(models.TextChoices):
        NEW = 'new', 'Yangi'
        PAID = 'paid', "To'langan"
        DELIVERED = 'delivered', 'Yetkazilgan'
        CANCELLED = 'cancelled', 'Bekor qilingan'

    user = models.ForeignKey(
        settings.AUTH_USER_MODEL, on_delete=models.PROTECT, related_name='orders'
    )
    status = models.CharField(max_length=20, choices=Status.choices, default=Status.NEW)
    total_price = models.DecimalField(max_digits=14, decimal_places=2, default=0)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ['-created_at']

    def __str__(self):
        return f'Order #{self.pk}'


class OrderItem(models.Model):
    order = models.ForeignKey(Order, on_delete=models.CASCADE, related_name='items')
    product = models.ForeignKey(
        'product.Product', on_delete=models.PROTECT, related_name='order_items'
    )
    quantity = models.PositiveIntegerField()
    price = models.DecimalField(max_digits=12, decimal_places=2)  # sotib olingan paytdagi narx

    @property
    def subtotal(self):
        return self.price * self.quantity
```

`OrderItem.price` nega kerak? Ertaga mahsulot narxi o'zgaradi, lekin eski chekdagi narx o'zgarmasligi kerak.

```bash
python manage.py makemigrations user category product order   # reja fayli yaratiladi
python manage.py migrate                                      # reja bazaga qo'llanadi
python manage.py createsuperuser
```

**Prompt:**

```text
Menga Django modellarni to'g'ri tuzishni o'rgat. Loyihamda User, Category, Product, Order, OrderItem bor.
Har bir field uchun avval mendan "qaysi type'ni tanlaysan va nega?" deb so'ra, keyin javobimni tekshir.
Albatta tushuntir: DecimalField va FloatField farqi, null va blank, on_delete turlari, related_name, TextChoices,
Meta, migratsiya nima, nega custom User birinchi migrate'dan oldin yoziladi, OrderItem'da narx nega alohida saqlanadi.
Oxirida 5 ta yangi ma'lumot ber (masalan: chegirma foizi, tug'ilgan sana), field'ini men tanlayman.
```

**Tayyor, agar:** `migrate` xatosiz o'tsa va har bir fieldni nega tanlaganingni aytib bera olsang.

## 6. PostgreSQL va Docker asoslari

**Nima va nega.** SQLite bitta fayl, o'rganishga qulay. Production'da ko'p odam bir vaqtda yozadi, buning uchun PostgreSQL kerak. Uni Windows'ga alohida o'rnatmasdan, Docker orqali ishga tushirasan.

- **Image**: tayyor qolip (`postgres:17`).
- **Container**: shu qolipdan ishlab turgan jarayon.
- **Volume**: container o'chsa ham qoladigan ma'lumot.
- **Compose**: bir nechta containerni bitta fayl bilan boshqarish.

**Kodda nima o'zgaradi.** Avval [Docker Desktop](https://www.docker.com/products/docker-desktop/) ni o'rnat. Keyin `compose.yml`:

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_DB: ecommerce
      POSTGRES_USER: ecommerce
      POSTGRES_PASSWORD: ecommerce
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7
    ports:
      - "127.0.0.1:6379:6379"

volumes:
  pgdata:
```

Redis 20-mavzuda kerak bo'ladi.

```bash
pip install "psycopg[binary]"
docker compose up -d
docker compose ps
```

`.env`:

```ini
DATABASE_URL=postgres://ecommerce:ecommerce@localhost:5432/ecommerce
```

So'ng `migrate` va `createsuperuser` ni qayta bajar, chunki bu yangi, bo'sh baza. Baza ichiga kirish:

```bash
docker compose exec db psql -U ecommerce
```

`\dt` jadvallar ro'yxati, `\d product_product` bitta jadval tuzilishi, `\q` chiqish.

**Prompt:**

```text
SQLite'dan PostgreSQL'ga o'tmoqchiman, Windows'da Docker Desktop orqali. Docker'ni umuman bilmayman.
Image, container, volume, port va compose'ni tushuntir, keyin compose.yml dagi har bir qatorni izohla.
Django'ni ulashni, psql ichida \dt, \d, SELECT, WHERE, JOIN ni o'z jadvallarimda mashq qildir.
docker compose down va down -v farqini tushuntir. Transaction va index nima ekanini sodda ayt.
```

**Tayyor, agar:** admin orqali kiritgan ma'lumotingni `psql` da `SELECT` bilan ko'rsang.

## 7. Admin panel

**Nima va nega.** Django tayyor boshqaruv paneli beradi. Menejerlar uchun alohida sayt yozmasdan ishni boshlaysan.

**Kodda nima o'zgaradi.** `apps/user/admin.py`. `UserAdmin` dan meros olish shart, aks holda parol hash qilinmasdan saqlanadi:

```python
from django.contrib import admin
from django.contrib.auth.admin import UserAdmin

from .models import User


@admin.register(User)
class CustomUserAdmin(UserAdmin):
    list_display = ('username', 'email', 'role', 'is_staff')
    list_filter = ('role', 'is_staff')
    fieldsets = UserAdmin.fieldsets + (("Qo'shimcha", {'fields': ('phone', 'role')}),)
    add_fieldsets = UserAdmin.add_fieldsets + (
        ("Qo'shimcha", {'fields': ('email', 'phone', 'role')}),
    )
```

`apps/order/admin.py`: order ichida itemlar va **yangi sahifa** (statistika):

```python
from django.contrib import admin
from django.db.models import Count, Sum
from django.template.response import TemplateResponse
from django.urls import path

from .models import Order, OrderItem


class OrderItemInline(admin.TabularInline):
    model = OrderItem
    extra = 0


@admin.register(Order)
class OrderAdmin(admin.ModelAdmin):
    list_display = ('id', 'user', 'status', 'total_price', 'created_at')
    list_filter = ('status', 'created_at')
    search_fields = ('user__username', 'user__email')
    list_select_related = ('user',)
    inlines = [OrderItemInline]

    def get_urls(self):
        custom = [path('stats/', self.admin_site.admin_view(self.stats_view), name='order_stats')]
        return custom + super().get_urls()

    def stats_view(self, request):
        stats = (
            Order.objects.values('status')
            .annotate(count=Count('id'), total=Sum('total_price'))
            .order_by('status')
        )
        context = {**self.admin_site.each_context(request), 'title': 'Statistika', 'stats': stats}
        return TemplateResponse(request, 'admin/order_stats.html', context)
```

`templates/admin/order_stats.html`:

```html
{% extends "admin/base_site.html" %}
{% block content %}
  <table>
    <tr><th>Holat</th><th>Soni</th><th>Summa</th></tr>
    {% for row in stats %}
      <tr><td>{{ row.status }}</td><td>{{ row.count }}</td><td>{{ row.total }}</td></tr>
    {% endfor %}
  </table>
{% endblock %}
```

Sahifa manzili: `/admin/order/order/stats/`. `admin_view(...)` sahifaga faqat staff foydalanuvchilarni kiritadi, uni unutma.

Category va Product'ni o'zing ro'yxatdan o'tkaz. Maslahat: `prepopulated_fields = {'slug': ('name',)}` slugni nomdan avtomatik yozadi.

**Prompt:**

```text
Django admin'ni o'rgat: list_display, list_filter, search_fields, list_editable, readonly_fields, inlines, prepopulated_fields, actions.
Category, Product, Order uchun admin'ni qadam-baqadam yozdir. "Tanlangan buyurtmalarni yetkazildi qilish" action'ini ham qo'shaylik.
Keyin get_urls orqali yangi statistika sahifasi qo'shishni va unga menyudan havola qo'yishni tushuntir.
Permission va Group orqali menejerga faqat Product'ni boshqarish huquqini berishni ko'rsat.
```

**Tayyor, agar:** 3 ta kategoriya va 10 ta mahsulot kiritgan bo'lsang, statistika sahifasi ochilsa.

## 8. Django ORM

**Nima va nega.** ORM Python kodini SQL ga aylantiradi. QuerySet **dangasa**: ma'lumot haqiqatan kerak bo'lmaguncha bazaga bormaydi.

```python
from django.db.models import Count, F, Q, Sum

Product.objects.filter(price__lte=500, is_active=True)           # WHERE
Product.objects.exclude(stock=0).order_by('-price')[:10]         # eng qimmat 10 ta
Product.objects.filter(category__slug='telefon')                 # JOIN
Product.objects.filter(Q(name__icontains='a1') | Q(stock=0))     # OR
Category.objects.annotate(product_count=Count('products'))       # har kategoriyada nechta
Order.objects.filter(status='paid').aggregate(total=Sum('total_price'))  # jami summa
Product.objects.filter(id=1).update(stock=F('stock') + 5)        # bazaning o'zida qo'shish

print(Product.objects.filter(price__lte=500).query)              # SQL ni ko'rish
```

- `get()` bitta obyekt qaytaradi. Topilmasa yoki bir nechta chiqsa, xato beradi.
- `filter()` doim QuerySet qaytaradi, u bo'sh ham bo'lishi mumkin.
- `annotate` har qatorga ustun qo'shadi, `aggregate` hammasidan bitta natija chiqaradi.

**Kodda nima o'zgaradi.** Hech nima. `python manage.py shell` da mashq qilasan.

**Prompt:**

```text
Django ORM bo'yicha shell'da mashq qildir. Modellarim: User, Category, Product, Order, OrderItem.
Osondan qiyinga 20 ta topshiriq ber, bittadan. Javobimni tekshir va qanday SQL hosil bo'lishini ko'rsat.
Mavzular: filter, exclude, get, lookup'lar (__gte, __icontains, __in), bog'liq model bo'yicha filter, Q, F, annotate, aggregate, values, exists.
QuerySet lazy ekanini va qachon bazaga borishini isbotlab ko'rsat.
```

**Tayyor, agar:** "eng ko'p sotilgan 5 ta mahsulot" so'rovini o'zing yozsang.

---

# C. API

## 9. API nima va uni chiqarishdan oldin nima qilinadi

**Nima va nega.** API ikki dastur kelishilgan qoida bilan gaplashadigan joy. Restoran misoli: frontend mijoz, backend oshxona, API esa ofitsiant va menyu. Mijoz oshxonaga kirmaydi, menyudan tanlaydi.

REST API'da manzil **nima** ekanini, HTTP metod esa **nima qilishni** bildiradi:

| Metod | Manzil | Ish | Kimga | Status |
|---|---|---|---|---|
| GET | `/api/v1/products/` | Ro'yxat | Hamma | 200 |
| GET | `/api/v1/products/5/` | Bittasi | Hamma | 200, 404 |
| POST | `/api/v1/products/` | Yaratish | Menejer | 201, 400 |
| PATCH | `/api/v1/products/5/` | Qisman o'zgartirish | Menejer | 200, 400 |
| DELETE | `/api/v1/products/5/` | O'chirish | Menejer | 204 |
| POST | `/api/v1/orders/` | Buyurtma berish | Mijoz | 201, 400 |
| GET | `/api/v1/orders/` | O'z buyurtmalari | Mijoz | 200 |

Statuslar: `2xx` yaxshi, `4xx` mijoz xatosi (`400` ma'lumot noto'g'ri, `401` kimligi noma'lum, `403` ruxsat yo'q, `404` topilmadi), `5xx` server xatosi.

**API chiqarish ketma-ketligi:**

1. Vazifani tushunish: kim va nima uchun ishlatadi.
2. Kontrakt: manzil, metod, so'rov va javob JSON'i. Frontend dasturchi bilan shu yerda kelishiladi.
3. Model va migratsiya.
4. Serializer: qanday ma'lumot kiradi va chiqadi.
5. Service: logika bo'lsa.
6. View va permission.
7. URL.
8. Swagger'da tekshirish.
9. Test.
10. Commit va PR.

**Kodda nima o'zgaradi.** Yuqoridagi jadvalni `README.md` ga yoz, keyin:

```bash
pip install djangorestframework
```

`INSTALLED_APPS` ga `'rest_framework'` qo'sh.

**Prompt:**

```text
API, REST, HTTP metod, status code, header, body, JSON nima ekanini hayotiy misol bilan tushuntir.
Keyin eCommerce API kontraktini birga tuzaylik: har endpoint uchun manzil, metod, ruxsat, so'rov JSON'i, javob JSON'i, mumkin bo'lgan xatolar.
Avval men taklif qilaman, sen xatolarimni ko'rsatasan. PUT va PATCH, 401 va 403 farqini so'rab tekshir. Kod yozma.
```

**Tayyor, agar:** har bir endpoint uchun so'rov va javob misoli yozilgan bo'lsa.

## 10. Serializer

**Nima va nega.** Serializer tarjimon va nazoratchi:

```text
Chiqish: Product obyekti → serializer → dict → JSON
Kirish:  JSON → request.data → serializer.is_valid() → validated_data → save() → Product
```

Model bazani biladi, view HTTP ni biladi, serializer ularning o'rtasida turadi.

**Kodda nima o'zgaradi.** `apps/product/serializers.py`:

```python
from rest_framework import serializers

from .models import Product


class ProductSerializer(serializers.ModelSerializer):
    category_name = serializers.CharField(source='category.name', read_only=True)

    class Meta:
        model = Product
        fields = ['id', 'name', 'slug', 'price', 'stock', 'category', 'category_name']

    def validate_price(self, value):
        if value <= 0:
            raise serializers.ValidationError("Narx 0 dan katta bo'lishi kerak.")
        return value
```

**Real case.** Menejer `{"name": "A1", "slug": "a1", "price": "-5", "category": 1}` yubordi:

1. View `ProductSerializer(data=request.data)` yaratadi.
2. `is_valid()` modeldagi qoidalarni (`max_length`, `unique`, validator) va `validate_price` ni tekshiradi.
3. Narx noto'g'ri, shuning uchun `400` va `{"price": ["..."]}` qaytadi. Bazaga hech narsa yozilmaydi.
4. Narx to'g'ri bo'lganda `save()` `Product.objects.create(**validated_data)` ni chaqiradi.

Bilish kerak:

- `read_only`: faqat javobda. `write_only`: faqat so'rovda (masalan, parol).
- `save()` obyekt berilmagan bo'lsa `create()`, berilgan bo'lsa `update()` ni chaqiradi.
- `fields = '__all__'` ishlatma. Ertaga modelga qo'shilgan maxfiy field o'zi API ga chiqib ketadi.

Buyurtmada kirish va chiqish shakli boshqa-boshqa, shuning uchun alohida serializerlar, `apps/order/serializers.py`:

```python
from rest_framework import serializers

from apps.product.models import Product

from .models import Order, OrderItem


class OrderItemInputSerializer(serializers.Serializer):
    product = serializers.PrimaryKeyRelatedField(queryset=Product.objects.filter(is_active=True))
    quantity = serializers.IntegerField(min_value=1)


class OrderCreateSerializer(serializers.Serializer):
    items = OrderItemInputSerializer(many=True, allow_empty=False)

    def validate_items(self, items):
        ids = [item['product'].id for item in items]
        if len(ids) != len(set(ids)):
            raise serializers.ValidationError('Bir mahsulot ikki marta yozilgan.')
        return items


class OrderItemSerializer(serializers.ModelSerializer):
    product_name = serializers.CharField(source='product.name', read_only=True)

    class Meta:
        model = OrderItem
        fields = ['product', 'product_name', 'quantity', 'price']


class OrderSerializer(serializers.ModelSerializer):
    items = OrderItemSerializer(many=True, read_only=True)

    class Meta:
        model = Order
        fields = ['id', 'status', 'total_price', 'created_at', 'items']
```

Mijoz narxni yubormaydi. Narxni server bazadan oladi, aks holda mijoz telefonni 1 so'mga sotib oladi.

**Prompt:**

```text
DRF serializer qanday ishlashini shell'da ko'rsat: obyekt → data va data → is_valid → validated_data → save.
Product misolida serializer model va view bilan qanday bog'lanishini har qadamda print qilib kuzataylik.
Tushuntir: Serializer va ModelSerializer, read_only/write_only, source, SerializerMethodField, validate_<field> va validate, nested serializer, create/update.
Nega Order uchun kirish va chiqish serializerlari alohida? Mijoz narxni yuborsa nima xavf bor?
```

**Tayyor, agar:** shell'da noto'g'ri ma'lumot berib, `serializer.errors` ni o'qib tushuntirsang.

## 11. Views va APIView

**Nima va nega.** View so'rovni qabul qiladi va javob qaytaradi. DRF'da uch daraja bor, tepadan pastga kod kamayadi, "sehr" ko'payadi:

| Class | Qachon |
|---|---|
| `APIView` | Maxsus ish: buyurtma berish, to'lov. Hammasini o'zing yozasan |
| `ListCreateAPIView`, `RetrieveUpdateDestroyAPIView` va boshqalar | Oddiy CRUD'ning bir qismi |
| `ModelViewSet` + `Router` | To'liq CRUD, URL'lar ham avtomatik |

O'rganish tartibi ham shu. Avval Product'ni `APIView` da yoz, keyin generic'da, oxirida `ModelViewSet` da. Shunda sehr nima qilayotganini tushunasan.

**Kodda nima o'zgaradi.** `APIView` ichidan qanday ko'rinadi:

```python
from rest_framework import status
from rest_framework.response import Response
from rest_framework.views import APIView

from .models import Product
from .serializers import ProductSerializer


class ProductListCreateAPIView(APIView):
    def get(self, request):
        products = Product.objects.filter(is_active=True).select_related('category')
        return Response(ProductSerializer(products, many=True).data)

    def post(self, request):
        serializer = ProductSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)  # xato bo'lsa, o'zi 400 qaytaradi
        serializer.save()
        return Response(serializer.data, status=status.HTTP_201_CREATED)
```

Yakuniy variant, `apps/product/views.py`:

```python
from rest_framework.viewsets import ModelViewSet

from .models import Product
from .serializers import ProductSerializer


class ProductViewSet(ModelViewSet):
    queryset = Product.objects.filter(is_active=True).select_related('category')
    serializer_class = ProductSerializer
```

`apps/product/urls.py`:

```python
from rest_framework.routers import DefaultRouter

from .views import ProductViewSet

router = DefaultRouter()
router.register('products', ProductViewSet, basename='product')

urlpatterns = router.urls
```

`config/urls.py`:

```python
from django.urls import include, path

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/v1/', include('apps.product.urls')),
]
```

**Diqqat:** hozircha mahsulotni hamma o'zgartira oladi. Ruxsatlar 13 va 14-mavzularda qo'shiladi, undan oldin saytni internetga chiqarma.

**Prompt:**

```text
DRF view'larni o'rgat. Product CRUD'ni uch marta yozamiz: APIView, keyin generic class'lar, keyin ModelViewSet + Router.
Har bosqichda qaysi kod yo'qolganini va uni endi kim bajarayotganini DRF manba kodidan ko'rsat.
So'rov APIView ichida qanday yurishini tushuntir: as_view → dispatch → authentication → permission → get/post.
get_queryset, get_serializer_class, perform_create va @action ni qachon ishlataman? Category uchun CRUD'ni o'zim yozay, sen tekshir.
```

**Tayyor, agar:** Product va Category CRUD `/api/v1/` da ishlasa va uch daraja farqini aytib bersang.

## 12. Service qatlami

**Nima va nega.** Buyurtma berish: ombor tekshiriladi, sonini kamaytirish kerak, jami hisoblanadi, chek yuboriladi. Bularni view'ga yozsang, kod chigallashadi, boshqa joydan (admin, Celery) chaqirib bo'lmaydi va test qilish qiyin.

- **View**: HTTP. So'rovni oladi, javob qaytaradi.
- **Serializer**: ma'lumot shakli to'g'rimi?
- **Service**: biznes qoidalari.

Oddiy CRUD uchun service **kerak emas**. Logika bo'lmasa, `serializer.save()` yetadi.

**Kodda nima o'zgaradi.** `apps/order/services.py`:

```python
from django.db import transaction
from rest_framework.exceptions import ValidationError

from apps.product.models import Product

from .models import Order, OrderItem


@transaction.atomic
def create_order(*, user, items):
    product_ids = [item['product'].id for item in items]
    # Qatorlarni qulflaymiz: ikki mijoz oxirgi tovarni bir vaqtda ololmaydi
    locked = Product.objects.select_for_update().filter(id__in=product_ids).order_by('id')
    products = {product.id: product for product in locked}

    order = Order.objects.create(user=user)
    total = 0
    for item in items:
        product = products[item['product'].id]
        quantity = item['quantity']
        if product.stock < quantity:
            raise ValidationError({'items': f'{product.name}: omborda {product.stock} ta qolgan.'})

        product.stock -= quantity
        product.save(update_fields=['stock'])
        OrderItem.objects.create(
            order=order, product=product, quantity=quantity, price=product.price
        )
        total += product.price * quantity

    order.total_price = total
    order.save(update_fields=['total_price'])
    return order
```

`transaction.atomic`: yoki hammasi bajariladi, yoki hech biri. Ikkinchi mahsulot yetmasa, birinchisining ombori ham joyiga qaytadi.

`apps/order/views.py` yupqa qoladi:

```python
from rest_framework import status
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response
from rest_framework.views import APIView

from .models import Order
from .serializers import OrderCreateSerializer, OrderSerializer
from .services import create_order


class OrderListCreateAPIView(APIView):
    permission_classes = [IsAuthenticated]

    def get(self, request):
        orders = Order.objects.filter(user=request.user).prefetch_related('items__product')
        return Response(OrderSerializer(orders, many=True).data)

    def post(self, request):
        serializer = OrderCreateSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        order = create_order(user=request.user, items=serializer.validated_data['items'])
        return Response(OrderSerializer(order).data, status=status.HTTP_201_CREATED)
```

`filter(user=request.user)` juda muhim. U bo'lmasa, mijoz boshqalarning buyurtmalarini ko'radi.

`apps/order/urls.py` (va `config/urls.py` ga `include('apps.order.urls')`):

```python
from django.urls import path

from .views import OrderListCreateAPIView

urlpatterns = [path('orders/', OrderListCreateAPIView.as_view(), name='order-list')]
```

**Prompt:**

```text
View, serializer va service qatlamlarini ajratishni o'rgat. Avval buyurtma logikasi hammasi view'da yozilgan yomon variantni ko'rsat, keyin birga refactor qilaylik.
create_order service'ini qadam-baqadam yozdir. transaction.atomic va select_for_update ni "oxirgi bitta tovarni ikki mijoz oldi" misolida tushuntir.
Qachon service yozish ortiqcha? Keyin cancel_order service'ini o'zim yozay (ombor qaytishi kerak), sen review qil.
```

**Tayyor, agar:** `cancel_order` ishlasa va ikki marta bekor qilganda ombor ikki marta ko'paymasa.

---

# D. API ni to'ldirish

## 13. Auth va JWT

**Nima va nega.**

- **Authentication**: sen kimsan? (`401`)
- **Authorization**: senga mumkinmi? (`403`)

JWT serverda imzolangan ruxsatnoma, uch qismdan iborat: `header.payload.signature`.

```json
{"token_type": "access", "exp": 1796753979, "user_id": "1"}
```

Payload **shifrlanmagan**, uni istalgan odam o'qiy oladi ([jwt.io](https://jwt.io) da ko'r). Ichiga maxfiy narsa solma. Imzo esa uni o'zgartirib bo'lmasligini ta'minlaydi: `user_id` ni almashtirsang, imzo mos kelmay qoladi.

```text
1. POST /auth/token/ (username, parol)        → access (15 daqiqa) + refresh (7 kun)
2. GET /orders/  Authorization: Bearer <access> → 200
3. access muddati tugadi                       → 401
4. POST /auth/token/refresh/ (refresh)         → yangi access
```

Nega ikkita token? Access har so'rovda yuboriladi, shuning uchun o'g'irlansa ham tez eskirishi kerak. Refresh kam ishlatiladi va uzoq yashaydi.

**Kodda nima o'zgaradi.**

```bash
pip install djangorestframework-simplejwt
```

`config/settings.py`:

```python
from datetime import timedelta

INSTALLED_APPS += ['rest_framework_simplejwt.token_blacklist']  # keyin migrate qil

REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework_simplejwt.authentication.JWTAuthentication',
    ],
    'DEFAULT_PERMISSION_CLASSES': ['rest_framework.permissions.IsAuthenticatedOrReadOnly'],
}

SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': timedelta(minutes=15),
    'REFRESH_TOKEN_LIFETIME': timedelta(days=7),
    'ROTATE_REFRESH_TOKENS': True,
    'BLACKLIST_AFTER_ROTATION': True,
}
```

`apps/user/serializers.py`:

```python
from django.contrib.auth.password_validation import validate_password
from rest_framework import serializers

from .models import User


class RegisterSerializer(serializers.ModelSerializer):
    password = serializers.CharField(write_only=True, validators=[validate_password])

    class Meta:
        model = User
        fields = ['id', 'username', 'email', 'phone', 'password']

    def create(self, validated_data):
        return User.objects.create_user(**validated_data)  # parolni hash qiladi
```

`fields` da `role` **yo'q**. Aks holda har kim o'zini menejer qilib ro'yxatdan o'tkazadi.

`apps/user/views.py`:

```python
from rest_framework.generics import CreateAPIView
from rest_framework.permissions import AllowAny

from .serializers import RegisterSerializer


class RegisterAPIView(CreateAPIView):
    serializer_class = RegisterSerializer
    permission_classes = [AllowAny]
```

`config/urls.py`:

```python
from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView

from apps.user.views import RegisterAPIView

urlpatterns += [
    path('api/v1/auth/register/', RegisterAPIView.as_view(), name='register'),
    path('api/v1/auth/token/', TokenObtainPairView.as_view(), name='token'),
    path('api/v1/auth/token/refresh/', TokenRefreshView.as_view(), name='token-refresh'),
]
```

**Prompt:**

```text
JWT ni noldan tushuntir: session auth bilan farqi, header/payload/signature, imzo qanday tekshiriladi, access va refresh nega alohida.
Tushunishim uchun avval PyJWT bilan shell'da token yasab, uni buzib, tekshirib ko'raylik.
Keyin loyihamga SimpleJWT ni qo'shamiz: register, login, refresh, logout (blacklist), /auth/me/.
Tushuntir: parol nega hash qilinadi, create va create_user farqi, frontend tokenni qayerda saqlagani ma'qul, login'ga throttling qanday qo'yiladi.
```

**Tayyor, agar:** tokensiz `/orders/` `401`, token bilan `200` qaytarsa va logout qilingan refresh ishlamasa.

## 14. Rollar va ruxsatlar

**Nima va nega.** Tekshirishning bir nechta joyi bor, soddasidan boshla:

| Usul | Qachon |
|---|---|
| Tayyor permission: `IsAuthenticated`, `IsAdminUser` | Oddiy holat |
| **O'z permission class'ing** | API'da rol tekshirish, asosiy usul |
| `get_queryset` da filter | "Faqat o'zinikini ko'rsin" |
| Django Group va Permission | Admin paneldagi huquqlar |
| Middleware | Butun bir bo'limga umumiy qoida |

**Kodda nima o'zgaradi.** `apps/common/permissions.py` (papkada `__init__.py` ham bo'lsin):

```python
from rest_framework.permissions import SAFE_METHODS, BasePermission


class IsManagerOrReadOnly(BasePermission):
    def has_permission(self, request, view):
        if request.method in SAFE_METHODS:  # GET, HEAD, OPTIONS
            return True
        return request.user.is_authenticated and request.user.role == 'manager'
```

`ProductViewSet` ga qo'sh:

```python
permission_classes = [IsManagerOrReadOnly]
```

Middleware har bir so'rovdan oldin va keyin ishlaydi, `apps/common/middleware.py`:

```python
from django.http import JsonResponse


class ManagerPanelMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        if request.path.startswith('/panel/'):
            user = request.user
            if not (user.is_authenticated and user.role == 'manager'):
                return JsonResponse({'detail': "Ruxsat yo'q"}, status=403)
        return self.get_response(request)
```

Uni `MIDDLEWARE` da `AuthenticationMiddleware` dan **keyin** qo'y.

**Muhim tuzoq:** bu middleware faqat session bilan kirganlarni (Django sahifalari) taniydi. JWT esa keyinroq, DRF view ichida o'qiladi. Shuning uchun JWT foydalanuvchisi middleware'da `AnonymousUser` bo'lib ko'rinadi. API uchun permission class ishlat.

**Prompt:**

```text
Loyihamda User.role bor: customer, manager. Ruxsatlarni osondan qiyinga o'rgat:
1) tayyor DRF permission'lar, 2) custom BasePermission, has_permission va has_object_permission farqi,
3) get_queryset orqali faqat o'z buyurtmasini ko'rsatish, 4) Django Group/Permission, 5) middleware.
Middleware qanday ishlashini har so'rov vaqtini o'lchaydigan misolda yozdir. MIDDLEWARE tartibi nega muhim?
JWT ishlatganda middleware'da request.user nega Anonymous bo'lishini amalda isbotla.
```

**Tayyor, agar:** mahsulot yaratish mehmonga `401`, mijozga `403`, menejerga `201` qaytarsa.

## 15. Filter, qidiruv, pagination

**Nima va nega.** 10 000 ta mahsulotni birdaniga yuborib bo'lmaydi. Frontend keraklisini so'raydi:

```text
/api/v1/products/?category=1&min_price=100&max_price=500&search=telefon&ordering=-price&page=2
```

**Kodda nima o'zgaradi.**

```bash
pip install django-filter
```

`INSTALLED_APPS` ga `'django_filters'`, `REST_FRAMEWORK` ichiga:

```python
'DEFAULT_FILTER_BACKENDS': [
    'django_filters.rest_framework.DjangoFilterBackend',
    'rest_framework.filters.SearchFilter',
    'rest_framework.filters.OrderingFilter',
],
'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
'PAGE_SIZE': 20,
```

`apps/product/filters.py`:

```python
import django_filters

from .models import Product


class ProductFilter(django_filters.FilterSet):
    min_price = django_filters.NumberFilter(field_name='price', lookup_expr='gte')
    max_price = django_filters.NumberFilter(field_name='price', lookup_expr='lte')

    class Meta:
        model = Product
        fields = ['category']
```

`ProductViewSet` ga:

```python
filterset_class = ProductFilter
search_fields = ['name']
ordering_fields = ['price', 'created_at']
```

Bu sozlamalar generic view va ViewSet'larda o'zi ishlaydi. Oddiy `APIView` da (bizning order view) filter va pagination avtomatik qo'llanmaydi.

**Prompt:**

```text
django-filter, SearchFilter, OrderingFilter va pagination'ni Product API'imga qo'shishni o'rgat.
Avval filter'ni request.query_params orqali qo'lda yozaylik, keyin django-filter'ga o'tkazib farqini ko'raylik.
"Faqat omborda bori" va "kategoriya slug bo'yicha" filterlarini o'zim yozay. Har so'rovning SQL'ini ko'rsat.
OrderListCreateAPIView oddiy APIView, unga pagination qanday qo'shiladi?
```

**Tayyor, agar:** yuqoridagi uzun URL to'g'ri natija va `count`, `next`, `previous`, `results` qaytarsa.

## 16. Swagger

**Nima va nega.** Swagger API hujjatini koddan avtomatik yasaydi. Frontend dasturchi sendan so'ramasdan endpointlarni ko'radi va sinaydi.

**Kodda nima o'zgaradi.**

```bash
pip install drf-spectacular
```

`INSTALLED_APPS` ga `'drf_spectacular'`, `REST_FRAMEWORK` ichiga:

```python
'DEFAULT_SCHEMA_CLASS': 'drf_spectacular.openapi.AutoSchema',
```

`config/urls.py`:

```python
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView

urlpatterns += [
    path('api/schema/', SpectacularAPIView.as_view(), name='schema'),
    path('api/docs/', SpectacularSwaggerView.as_view(url_name='schema'), name='docs'),
]
```

ViewSet'lar o'zi chiqadi. `APIView` da esa serializer noma'lum, uni sen aytasan:

```python
from drf_spectacular.utils import extend_schema


class OrderListCreateAPIView(APIView):
    @extend_schema(responses=OrderSerializer(many=True))
    def get(self, request): ...

    @extend_schema(request=OrderCreateSerializer, responses={201: OrderSerializer})
    def post(self, request): ...
```

JWT bilan sinash: `/auth/token/` dan access ol, **Authorize** tugmasini bosib, tokenni qo'y.

**Prompt:**

```text
drf-spectacular bilan Swagger'ni sozlashni o'rgat. OpenAPI va Swagger UI farqi nima?
APIView'larim uchun extend_schema yozdir: summary, tags, request, responses, xato javoblari, misollar (OpenApiExample).
python manage.py spectacular --validate chiqargan ogohlantirishlarni tuzatishni ko'rsat.
Production'da docs sahifasini faqat staff ko'radigan qilish kerakmi va qanday?
```

**Tayyor, agar:** `/api/docs/` da ro'yxatdan o'tish, login va buyurtma berishni boshidan oxirigacha bajarsang.

## 17. CORS va frontend dasturchi bilan ishlash

**Nima va nega.** Frontend `http://localhost:3000` da, backend `http://localhost:8000` da. Port boshqa bo'lsa ham, brauzer uchun bu boshqa **origin**, shuning uchun JavaScript'ga javobni o'qishga ruxsat bermaydi. CORS bu server brauzerga "shu originga mumkin" deb aytishi.

Bilish kerak:

- CORS'ni **brauzer** tekshiradi. Postman'da ishlab, brauzerda ishlamasa, sabab ko'pincha shu.
- CORS himoya yoki auth emas. Ruxsatlarni baribir permission tekshiradi.
- Brauzer ba'zi so'rovlardan oldin `OPTIONS` (preflight) yuboradi, bu normal.

**Kodda nima o'zgaradi.**

```bash
pip install django-cors-headers
```

```python
INSTALLED_APPS += ['corsheaders']

MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',  # iloji boricha tepada
    # qolganlari
]

CORS_ALLOWED_ORIGINS = env.list('CORS_ALLOWED_ORIGINS', default=[])
```

`.env`: `CORS_ALLOWED_ORIGINS=http://localhost:3000`. `CORS_ALLOW_ALL_ORIGINS = True` ni production'da ishlatma.

**Frontend dasturchiga nima berasan:**

1. Swagger manzili va test server manzili.
2. Har rol uchun test login.
3. Auth tartibi: access qancha yashaydi, `401` kelganda refresh qilinadi.
4. Xato formati: `{"price": ["..."]}` yoki `{"detail": "..."}`.
5. O'zgarish qoidasi: field nomini ogohlantirmasdan o'zgartirma. Katta o'zgarish `/api/v2/` ga chiqadi.

Frontend tomondagi so'rov:

```javascript
const response = await fetch('http://localhost:8000/api/v1/orders/', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    Authorization: `Bearer ${accessToken}`,
  },
  body: JSON.stringify({ items: [{ product: 1, quantity: 2 }] }),
});
```

**Prompt:**

```text
CORS, origin, same-origin policy va preflight'ni sodda tushuntir. CORS bilan CSRF farqi nima?
Bitta HTML fayl yozdir: login qiladi, mahsulotlarni ko'rsatadi, buyurtma beradi (oddiy fetch, framework'siz).
Avval CORS'siz xatoni brauzer konsolida ko'raylik, keyin django-cors-headers bilan tuzataylik.
Frontend dasturchiga topshiradigan qisqa hujjat shablonini ham birga yozaylik.
```

**Tayyor, agar:** boshqa portdagi HTML sahifang login qilib, buyurtma bersa.

---

# E. Tezlik va fon ishlari

## 18. Query optimization: debug_toolbar va silk

**Nima va nega.** Eng ko'p uchraydigan muammo **N+1**: 100 ta mahsulot uchun 1 ta so'rov, keyin har birining kategoriyasi uchun yana 100 ta.

```python
Product.objects.all()                              # 101 query (category_name uchun)
Product.objects.select_related('category')         # 1 query, JOIN
Order.objects.prefetch_related('items__product')   # 3 query, buyurtmalar soniga bog'liq emas
```

- `select_related`: bitta obyektga bog'lanish (`ForeignKey`, `OneToOne`).
- `prefetch_related`: ko'p obyektga bog'lanish (teskari FK, `ManyToMany`).
- `only()`, `values()`: faqat kerakli ustunlar.
- `exists()`: "bormi?" savoli uchun, `len(queryset)` emas.
- `bulk_create()`: ko'p yozuvni bitta so'rovda yaratish.
- `Meta.indexes`: ko'p filter qilinadigan ustunga index. `ForeignKey`, `unique` va `SlugField` da index allaqachon bor.

Qoida: **avval o'lcha, keyin optimallashtir.**

**Kodda nima o'zgaradi.**

```bash
pip install django-debug-toolbar django-silk
```

`config/settings.py` oxirida (tepada `import sys` bo'lsin):

```python
if DEBUG and 'test' not in sys.argv:
    INSTALLED_APPS += ['debug_toolbar', 'silk']
    MIDDLEWARE.insert(0, 'silk.middleware.SilkyMiddleware')
    MIDDLEWARE.insert(0, 'debug_toolbar.middleware.DebugToolbarMiddleware')
    INTERNAL_IPS = ['127.0.0.1']
```

`config/urls.py` oxirida:

```python
from django.conf import settings

if 'silk' in settings.INSTALLED_APPS:
    from debug_toolbar.toolbar import debug_toolbar_urls

    urlpatterns += [path('silk/', include('silk.urls', namespace='silk'))]
    urlpatterns += debug_toolbar_urls()
```

Keyin `python manage.py migrate` (silk o'z jadvallarini yaratadi).

- **debug_toolbar** HTML sahifalarda yon panel chiqaradi: admin va DRF'ning brauzer sahifasi.
- **silk** JSON API so'rovlarini ham yozib boradi: `/silk/` da har so'rovning vaqti va SQL'lari.

**Prompt:**

```text
N+1 muammosini o'z loyihamda ko'rsat: ProductViewSet'dan select_related'ni olib tashlab, silk va debug_toolbar'da query sonini solishtiraylik.
Ma'lumot ko'p bo'lishi uchun 1000 ta mahsulot yaratadigan management command yozdir.
select_related, prefetch_related, Prefetch, only, annotate, exists, bulk_create va index'ni har birini o'lchov bilan (oldin/keyin) ko'rsat.
EXPLAIN natijasini o'qishni o'rgat. Index qachon zarar qiladi?
```

**Tayyor, agar:** mahsulot va buyurtma ro'yxatida query soni elementlar sonidan qat'i nazar o'zgarmasa.

## 19. Django template, email va chek

**Nima va nega.** Template bu HTML va Python ma'lumotlarini birlashtirish. API loyihada u email, chek va admin sahifalari uchun kerak. `{{ }}` qiymat chiqaradi, `{% %}` esa mantiq (`for`, `if`).

**Kodda nima o'zgaradi.** `templates/emails/receipt.html`:

```html
<h2>Buyurtma #{{ order.id }}</h2>
<p>Salom, {{ order.user.username }}! Xaridingiz uchun rahmat.</p>
<table>
  {% for item in order.items.all %}
    <tr>
      <td>{{ item.product.name }}</td>
      <td>{{ item.quantity }} x {{ item.price }}</td>
      <td>{{ item.subtotal }}</td>
    </tr>
  {% endfor %}
</table>
<p><b>Jami: {{ order.total_price }} so'm</b></p>
```

Emailni yuborish:

```python
from django.core.mail import send_mail
from django.template.loader import render_to_string

html = render_to_string('emails/receipt.html', {'order': order})
send_mail(
    subject=f'Buyurtma #{order.id} cheki',
    message=f'Buyurtma #{order.id}. Jami: {order.total_price}',
    from_email=None,  # DEFAULT_FROM_EMAIL ishlatiladi
    recipient_list=[order.user.email],
    html_message=html,
)
```

`settings.py` da hozir `console` backend turibdi: xat terminalda chiqadi, hech kimga ketmaydi. O'rganishga shu yetadi. Haqiqiy yuborish uchun:

```python
DEFAULT_FROM_EMAIL = env('EMAIL_USER')
MAILERS = {
    'default': {
        'BACKEND': 'django.core.mail.backends.smtp.EmailBackend',
        'OPTIONS': {
            'host': 'smtp.gmail.com',
            'port': 587,
            'username': env('EMAIL_USER'),
            'password': env('EMAIL_PASSWORD'),  # Gmail paroli emas, "App password"
            'use_tls': True,
        },
    },
}
```

`MAILERS` Django 6.1 dagi yangi usul. Internetdagi eski darslarda `EMAIL_HOST`, `EMAIL_PORT` ko'rasan, ularni `MAILERS` bilan aralashtirma.

**Prompt:**

```text
Django template'ni o'rgat: o'zgaruvchi, for, if, filter, extends/block, include, autoescape nega xavfsizlik uchun muhim.
Keyin buyurtma chekini yasaymiz: 1) chekni brauzerda ko'rsatadigan oddiy view (faqat buyurtma egasi ko'radi), 2) uni email qilib yuborish.
Men Django 6.1 dagi MAILERS sozlamasini ishlataman, eski EMAIL_HOST usulini emas. Avval console backend, keyin Gmail app password.
Oxirida chekni PDF qilish yo'llarini solishtir va Docker'da ishlashi osonini tavsiya qil.
```

**Tayyor, agar:** chek terminalda to'g'ri chiqsa va bitta haqiqiy emailga yetib borsa.

## 20. Redis, Celery va fon ishlari

**Nima va nega.** Email yuborish 3 soniya olsa, mijoz ham 3 soniya kutadi. Yechim: ishni navbatga qo'yib, darrov javob qaytarish. Restoran misoli: ofitsiant (Django) buyurtma qog'ozini taxtaga (Redis) iladi va keyingi mijozga o'tadi, oshpaz (Celery worker) qog'ozni olib, tayyorlaydi.

```text
Django ── task.delay(5) ──> Redis (navbat) ──> Celery worker ──> email
   └── mijozga darrov 201
```

- **Redis**: xotirada ishlaydigan tez baza. Bu yerda navbat (broker), kesh sifatida ham ishlatiladi.
- **Worker**: Django'dan alohida jarayon. Uni o'zing ishga tushirasan.
- **Beat**: jadval bo'yicha ish beruvchi (har kuni soat 9 da hisobot).

**Kodda nima o'zgaradi.**

```bash
pip install celery redis
```

`config/celery.py`:

```python
import os

from celery import Celery

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'config.settings')

app = Celery('config')
app.config_from_object('django.conf:settings', namespace='CELERY')
app.autodiscover_tasks()
```

`config/__init__.py`:

```python
from .celery import app as celery_app

__all__ = ('celery_app',)
```

`config/settings.py`:

```python
CELERY_BROKER_URL = env('REDIS_URL', default='redis://localhost:6379/0')
```

`apps/order/tasks.py`:

```python
from celery import shared_task
from django.core.mail import send_mail
from django.template.loader import render_to_string

from .models import Order


@shared_task(autoretry_for=(OSError,), retry_backoff=True, max_retries=3)
def send_order_receipt(order_id):
    order = (
        Order.objects.select_related('user').prefetch_related('items__product').get(id=order_id)
    )
    html = render_to_string('emails/receipt.html', {'order': order})
    send_mail(
        subject=f'Buyurtma #{order.id} cheki',
        message=f'Buyurtma #{order.id}. Jami: {order.total_price}',
        from_email=None,
        recipient_list=[order.user.email],
        html_message=html,
    )
```

`apps/order/services.py` da `return order` dan oldin:

```python
from functools import partial

from .tasks import send_order_receipt

transaction.on_commit(partial(send_order_receipt.delay, order.id))
```

(Importlar fayl tepasida turadi.)

Ikki qoida:

- Taskka obyektni emas, **id** ni ber. Navbatga JSON yoziladi, obyekt esa eskirib qolishi mumkin.
- `on_commit` ishlat. Aks holda worker transaction tugashidan oldin ishga tushib, buyurtmani topolmaydi.

Ishga tushirish, uchta terminal:

```bash
docker compose up -d
python manage.py runserver
celery -A config worker -l info --pool=solo
```

`--pool=solo` Windows uchun kerak, Linux serverda yozilmaydi. Task kodini o'zgartirsang, workerni qayta ishga tushir.

**Prompt:**

```text
Background task, broker, worker, queue, result backend va beat nima ekanini restoran misolida tushuntir. Redis aynan nima qiladi?
Avval time.sleep(5) li oddiy task yozib, .delay() bilan va usiz farqini ko'raylik. Redis ichida navbatni redis-cli bilan ko'rsat.
Keyin send_order_receipt taskini create_order service'iga ulaymiz. transaction.on_commit nega kerakligini xatosi bilan isbotla.
Retry, idempotency (bitta chek ikki marta ketib qolmasligi) va worker o'chib qolsa nima bo'lishini tushuntir.
Oxirida: Celery beat bilan kunlik hisobot va Redis'da mahsulotlar ro'yxatini keshlash. Men Windows'daman.
```

**Tayyor, agar:** buyurtma darrov `201` qaytarsa va chek worker terminalida chiqsa.

---

# F. Production

## 21. Testlar

**Nima va nega.** Test yangi kod eskisini buzmaganini tekshiradi. Hammasini emas, avval eng qimmatga tushadigan joylarni yoz: pul, ombor, ruxsatlar.

**Kodda nima o'zgaradi.** `apps/order/tests.py`:

```python
from django.contrib.auth import get_user_model
from django.core import mail
from django.urls import reverse
from rest_framework.test import APITestCase

from apps.category.models import Category
from apps.product.models import Product


class OrderCreateTests(APITestCase):
    def setUp(self):
        self.user = get_user_model().objects.create_user('ali', 'ali@example.com', 'StrongPass123')
        category = Category.objects.create(name='Telefon', slug='telefon')
        self.product = Product.objects.create(
            category=category, name='A1', slug='a1', price='100.00', stock=5
        )
        self.client.force_authenticate(self.user)

    def create_order(self, quantity):
        data = {'items': [{'product': self.product.id, 'quantity': quantity}]}
        return self.client.post(reverse('order-list'), data, format='json')

    def test_order_decreases_stock_and_sends_receipt(self):
        with self.captureOnCommitCallbacks(execute=True):
            response = self.create_order(2)

        self.assertEqual(response.status_code, 201)
        self.assertEqual(response.data['total_price'], '200.00')
        self.product.refresh_from_db()
        self.assertEqual(self.product.stock, 3)
        self.assertEqual(len(mail.outbox), 1)

    def test_not_enough_stock(self):
        response = self.create_order(99)

        self.assertEqual(response.status_code, 400)
        self.product.refresh_from_db()
        self.assertEqual(self.product.stock, 5)
```

Testda Redis kerak bo'lmasligi uchun task shu joyning o'zida bajarilsin. `settings.py` ga:

```python
CELERY_TASK_ALWAYS_EAGER = 'test' in sys.argv
```

```bash
python manage.py test
```

**Prompt:**

```text
Django va DRF'da test yozishni o'rgat: setUp, arrange-act-assert, APITestCase, force_authenticate, mail.outbox, captureOnCommitCallbacks.
Loyiham uchun nimani test qilish muhimligini ro'yxat qilib ber, keyin bittadan men yozaman, sen tekshirasan:
omborda yetmaslik, birovning buyurtmasini ko'ra olmaslik, rollar (401/403/201), ro'yxatdan o'tishda role yuborib menejer bo'la olmaslik.
assertNumQueries bilan N+1 qaytib kelmasligini tekshirishni ham ko'rsat.
```

**Tayyor, agar:** testlar o'tsa, service'dan ombor tekshiruvini olib tashlaganda esa yiqilsa.

## 22. Docker image va production sozlamalari

**Nima va nega.** "Menda ishlayapti" muammosi yo'qoladi: server aynan sen yig'gan imageni ishga tushiradi. `runserver` faqat development uchun, production'da **gunicorn** ishlaydi.

**Kodda nima o'zgaradi.**

```bash
pip install gunicorn whitenoise
```

Gunicorn Windows'da ishlamaydi, u container ichida (Linux) ishlaydi. `requirements.txt` da `debug_toolbar` va `silk` ni alohida `requirements-dev.txt` ga chiqarsang bo'ladi, chunki ular faqat `DEBUG=True` da kerak.

`Dockerfile`:

```dockerfile
FROM python:3.14-slim

ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
RUN SECRET_KEY=build DATABASE_URL=sqlite:///tmp.sqlite3 EMAIL_USER=x EMAIL_PASSWORD=x \
    python manage.py collectstatic --noinput

RUN useradd --create-home app && mkdir -p media && chown app media
USER app

CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000", "--workers", "3"]
```

`requirements.txt` koddan oldin nusxalanadi: kod o'zgarsa ham, paketlar qayta o'rnatilmaydi.

`.dockerignore` (`.env` image ichiga tushmasligi shart):

```text
.git
.venv
.idea
.env
db.sqlite3
media
staticfiles
```

`config/settings.py`:

```python
# MIDDLEWARE da SecurityMiddleware dan keyin: 'whitenoise.middleware.WhiteNoiseMiddleware'
STATIC_URL = '/static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'

if not DEBUG:
    CSRF_TRUSTED_ORIGINS = env.list('CSRF_TRUSTED_ORIGINS', default=[])
    SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
    SESSION_COOKIE_SECURE = True
    CSRF_COOKIE_SECURE = True
```

`SECURE_PROXY_SSL_HEADER` faqat sayt proxy (keyingi mavzudagi Caddy) orqasida tursa to'g'ri.

**Prompt:**

```text
Django loyiham uchun Dockerfile'ni qatorma-qator tushuntir: layer, cache, slim image, root bo'lmagan user, .dockerignore.
gunicorn, WSGI va runserver farqi nima? Static va media fayllar production'da qanday beriladi, whitenoise nima qiladi?
Image'ni lokal yig'ib, PostgreSQL va Redis bilan ishga tushiraylik.
Keyin python manage.py check --deploy natijasidagi har bir ogohlantirishni tushuntir va hal qilaylik.
```

**Tayyor, agar:** image yig'ilsa, `DEBUG=False` bilan ishlasa va admin panel CSS bilan ochilsa.

## 23. Deployment

**Nima va nega.** Kerak bo'ladi: VPS (Ubuntu, 2 GB RAM yetadi), domen va domenning A yozuvi server IP'siga qaratilgan bo'lishi.

```text
Internet ─ HTTPS ─> Caddy ──> gunicorn (Django) ──> PostgreSQL
                                   └──> Redis ──> Celery worker
```

Caddy HTTPS sertifikatini o'zi oladi va yangilaydi, shuning uchun boshlanishiga Nginx'dan osonroq. Nginx'ni keyin o'rgansang bo'ladi.

**Kodda nima o'zgaradi.** `compose.prod.yml`:

```yaml
services:
  web:
    build: .
    image: ecommerce
    env_file: .env
    volumes:
      - media:/app/media
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    restart: unless-stopped

  worker:
    image: ecommerce
    command: celery -A config worker -l info
    env_file: .env
    depends_on: [web]
    restart: unless-stopped

  db:
    image: postgres:17
    environment:
      POSTGRES_DB: ecommerce
      POSTGRES_USER: ecommerce
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ecommerce"]
      interval: 5s
      retries: 10
    volumes:
      - pgdata:/var/lib/postgresql/data
    restart: unless-stopped

  redis:
    image: redis:7
    restart: unless-stopped

  caddy:
    image: caddy:2
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - media:/srv/media:ro
      - caddy_data:/data
    restart: unless-stopped

volumes:
  pgdata:
  media:
  caddy_data:
```

`db` va `redis` da `ports` yo'q: ular internetdan ko'rinmaydi, faqat containerlar o'zaro ko'radi.

`Caddyfile`:

```text
example.uz {
    handle_path /media/* {
        root * /srv/media
        file_server
    }
    handle {
        reverse_proxy web:8000
    }
}
```

Serverdagi `.env`. Host `localhost` emas, service nomi:

```ini
SECRET_KEY=<yangi kalit, lokaldagisi emas>
DEBUG=False
ALLOWED_HOSTS=example.uz
CSRF_TRUSTED_ORIGINS=https://example.uz
CORS_ALLOWED_ORIGINS=https://frontend-domen.uz
DB_PASSWORD=<kuchli parol, faqat harf va raqam>
DATABASE_URL=postgres://ecommerce:<shu parol>@db:5432/ecommerce
REDIS_URL=redis://redis:6379/0
EMAIL_USER=<email>
EMAIL_PASSWORD=<app password>
```

Serverda (har yangilanishda ham shu):

```bash
git pull
docker compose -f compose.prod.yml build
docker compose -f compose.prod.yml run --rm web python manage.py migrate
docker compose -f compose.prod.yml up -d
docker compose -f compose.prod.yml logs -f web
```

Zaxira nusxa:

```bash
docker compose -f compose.prod.yml exec -T db pg_dump -U ecommerce ecommerce > backup.sql
```

**Prompt:**

```text
Loyihamni Ubuntu VPS'ga birinchi marta deploy qilyapman. Docker Compose, Caddy, PostgreSQL, Redis, Celery ishlataman.
Qadam-baqadam yur va har qadamda natijamni kut: SSH kalit, root bo'lmagan user, firewall (22, 80, 443), Docker o'rnatish,
domen DNS, .env, migrate, createsuperuser, HTTPS tekshirish.
Reverse proxy nima uchun kerak? Yangi versiya buzilsa, eskisiga qanday qaytaman?
pg_dump bilan har kungi backup va uni qayta tiklashni mashq qildir. Parol va kalitlarni senga yubormayman.
```

**Tayyor, agar:** `https://domening/api/docs/` telefonda ochilsa, buyurtma berilsa, chek emailga kelsa va backupdan bazani tiklab ko'rgan bo'lsang.

## 24. CI va kuzatuv

**Nima va nega.** CI har push'da testlarni avtomatik ishga tushiradi, shunda buzuq kod `main` ga tushmaydi. Kuzatuv esa xatoni mijozdan oldin bilish uchun kerak.

**Kodda nima o'zgaradi.** `.github/workflows/ci.yml`:

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_PASSWORD: postgres
        ports: ["5432:5432"]
        options: >-
          --health-cmd pg_isready --health-interval 5s --health-retries 10
    env:
      SECRET_KEY: ci-only-key-that-is-long-enough-for-jwt
      DATABASE_URL: postgres://postgres:postgres@localhost:5432/postgres
      EMAIL_USER: ci@example.com
      EMAIL_PASSWORD: ci
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.14"
      - run: pip install -r requirements.txt ruff
      - run: ruff check .
      - run: python manage.py makemigrations --check --dry-run
      - run: python manage.py test
```

Keyingi qadamlar: `LOGGING` sozlamasi, Sentry (xatolar haqida xabar), `/health/` endpoint, uptime tekshiruvchi.

**Prompt:**

```text
CI/CD nima ekanini tushuntir va GitHub Actions faylimni qatorma-qator izohla.
Ataylab testni buzib, PR qizil bo'lishini ko'raylik. main branch'ni himoyalashni ham ko'rsat.
Keyin Django LOGGING, Sentry va /health/ endpoint'ini qo'shaylik. Log'ga nimani yozish mumkin emas?
Oxirida main'ga merge bo'lganda serverga avtomatik deploy qilishning sodda va xavfsiz yo'lini ko'rsat.
```

**Tayyor, agar:** buzuq testli PR ni merge qilib bo'lmasa va serverdagi xato senga xabar bo'lib kelsa.

---

# Yakuniy tekshiruv

Kodga qaramasdan javob bera olsang, loyihani tushungansan:

1. Mijoz "Sotib olish" ni bosdi. So'rov brauzerdan bazagacha qaysi fayllardan o'tadi?
2. Nega narx `DecimalField` da va nega `OrderItem` da ham saqlanadi?
3. Access token o'g'irlansa nima bo'ladi?
4. Ikki mijoz oxirgi tovarni bir soniyada buyurtma qildi. Nima bo'ladi?
5. Redis o'chib qolsa, saytning qaysi qismi ishlamaydi?
6. Ro'yxat sahifasi sekin. Birinchi bo'lib nimani tekshirasan?
7. Postman'da ishlaydi, brauzerda yo'q. Nega?

```text
ROADMAP.md bo'yicha eCommerce loyihamni tugatdim. Junior Django backend lavozimiga texnik suhbat o'tkaz.
Savollarni bittadan ber: modellar, ORM, DRF, JWT, ruxsatlar, Celery, Docker, deployment. Savollar mening loyiham misolida bo'lsin.
Har javobdan keyin baho ber va nimani qo'shish kerakligini ayt. Oxirida zaif mavzularim ro'yxatini tuz.
```

**Loyihani davom ettirish uchun g'oyalar:** savat, to'lov tizimi (Payme, Click), sharh va reyting, promokod, sevimlilar, Telegram bot orqali xabarnoma.
