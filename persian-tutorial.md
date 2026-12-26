<div dir="rtl">

# خودآموز FastAPI از صفر تا پیشرفته

در این خودآموز از مفاهیم پایه وب و نصب **FastAPI** شروع می‌کنیم و قدم‌به‌قدم به اعتبارسنجی داده، طراحی API، کار با دیتابیس‌های SQL و MongoDB، احراز هویت، تست و ساختاردهی پروژه می‌رسیم. مثال‌ها مرحله‌ای هستند؛ کد هر مثال را در فایل مشخص‌شده قرار دهید و پیش از رفتن به بخش بعدی اجرا کنید.

---

## فهرست مطالب

1. [FastAPI چیست و چرا یاد بگیریم؟](#۱-fastapi-چیست-و-چرا-یاد-بگیریم)
2. [نصب و راه‌اندازی محیط](#۲-نصب-و-راه‌اندازی-محیط)
3. [اولین API: Hello World](#۳-اولین-api-hello-world)
4. [مفاهیم پایه: مسیر، متد، تابع](#۴-مفاهیم-پایه-مسیر-متد-تابع)
5. [پارامترهای مسیر](#۵-پارامترهای-مسیر-path-parameters)
6. [پارامترهای Query](#۶-پارامترهای-query)
7. [مدل‌های داده با Pydantic](#۷-مدل‌های-داده-با-pydantic)
8. [متد POST و بدنه درخواست](#۸-متد-post-و-بدنه-درخواست)
9. [متدهای PUT و DELETE](#۹-متدهای-put-و-delete)
10. [مدیریت خطا](#۱۰-مدیریت-خطا-با-httpexception)
11. [مستندات خودکار API](#۱۱-مستندات-خودکار-api)
12. [آشنایی با پایگاه داده‌ها](#۱۲-آموزش-اتصال-به-پایگاه-داده-به-کمک-fastapi)
13. [آموزش SQL و SQLAlchemy از صفر](#۱۳-آموزش-پایگاه-دادههای-رابطهای-sql-از-صفر-تا-اتصال-به-fastapi)
14. [آموزش MongoDB از صفر](#۱۴-آموزش-mongodb-از-صفر-تا-اتصال-به-fastapi)
15. [احراز هویت و مجوز دسترسی](#۱۵-احراز-هویت-و-مجوز-دسترسی-با-depends)
16. [ساختاردهی پروژه](#۱۶-ساختاردهی-پروژه-و-جداسازی-لایهها)
17. [تست‌نویسی API](#۱۷-تست-نویسی-api-با-pytest)
18. [آماده‌سازی برای انتشار](#۱۸-آمادهسازی-مقدماتی-برای-انتشار-پروژه)
19. [جمع‌بندی و مسیر ادامه یادگیری](#۱۹-جمع‌بندی-و-مسیر-پیشنهادی-یادگیری)


## ۱. FastAPI چیست و چرا یاد بگیریم؟

**FastAPI** یک فریم‌ورک پایتون برای ساخت API است. یعنی ابزاری که به شما اجازه می‌دهد یک «سرور» بسازید که برنامه‌های دیگر (وب‌سایت، اپ موبایل، برنامه دسکتاپ) بتوانند با آن صحبت کرده و داده‌ها از طریق سرور و دیتابیس رد و بدل کنند.

### چرا FastAPI؟

| ویژگی | توضیح |
| :--- | :--- |
| **سریع** | برای ساخت APIهای سریع طراحی شده است؛ سرعت واقعی به کد، دیتابیس، شبکه و شیوه اجرا بستگی دارد |
| **اعتبارسنجی خودکار** | داده‌های ورودی را خودکار بررسی می‌کند |
| **مستندات خودکار** | بدون یک خط کد اضافه، مستندات تعاملی API را می‌سازد |
| **سینتکس ساده** | فقط از تایپ‌های استاندارد پایتون استفاده می‌کند |
| **پشتیبانی Async** | از کد ناهمگام (async) پشتیبانی می‌کند؛ استفاده درست از آن به نوع عملیات و کتابخانه‌های مورد استفاده بستگی دارد |

### FastAPI در برابر Flask

| معیار | Flask | FastAPI |
| :--- | :--- | :--- |
| **سرعت اجرا** | مناسب | بسیار بالا |
| **پشتیبانی Async** | پشتیبانی محدودتر و وابسته به اکوسیستم | پشتیبانی داخلی |
| **مستندات خودکار** | معمولاً با افزونه‌ها | داخلی بر پایه OpenAPI |
| **اعتبارسنجی داده** | معمولاً با افزونه‌ها | یکپارچه با Pydantic |

> **نتیجه:** اگر می‌خواهید API مدرن، سریع و با مستندات خودکار بسازید، FastAPI انتخاب بهتری است.

---

## ۲. نصب و راه‌اندازی محیط

### گام ۱: بررسی پایتون
اول مطمئن شوید پایتون نصب دارید. در ترمینال (Command Prompt در ویندوز، Terminal در مک/لینوکس) بنویسید:

```bash
python --version
```

باید نسخه نصب‌شده پایتون را ببینید. برای این خودآموز از Python **3.11 یا بالاتر** استفاده کنید تا با نسخه‌های جدید کتابخانه‌ها و نمونه MongoDB هماهنگ باشید. حداقل نسخه پشتیبانی‌شده ممکن است با انتشار نسخه‌های جدید تغییر کند؛ قبل از شروع، مستندات رسمی را بررسی کنید.

### گام ۲: ساخت محیط مجازی (Virtual Environment)
محیط مجازی یک «جعبه» جداگانه برای کتابخانه‌های هر پروژه است تا با پروژه‌های دیگر تداخل نداشته باشند.

```bash
# ساخت محیط مجازی
python -m venv venv
```

### گام ۳: فعال‌سازی محیط مجازی

**ویندوز:**
```bash
venv\Scripts\activate
```

**مک / لینوکس:**
```bash
source venv/bin/activate
```

بعد از فعال‌سازی، ابتدای خط ترمینال باید عبارت `(venv)` ببینید.

### گام ۴: نصب FastAPI

```bash
pip install "fastapi[standard]"
```

> **نکته:** علامت `[standard]` باعث می‌شود همه ابزارهای لازم (از جمله سرور Uvicorn و CLI) نصب شوند. اگر فقط `pip install fastapi` بزنید، باید Uvicorn را جداگانه نصب کنید.

### گام ۵: تأیید نصب

```bash
python -c "import fastapi; print(fastapi.__version__)"
```

اگر شماره نسخه چاپ شد، همه چیز درست است.

---

## ۳. اولین API: Hello World

### ساخت فایل پروژه
یک پوشه به نام `fastapi_learning` بسازید و داخل آن فایل `main.py` ایجاد کنید:

```python
from fastapi import FastAPI

# ۱. ساخت نمونه از FastAPI
app = FastAPI()

# ۲. تعریف یک مسیر (Route) برای درخواست GET
@app.get("/")
def home():
    return {"message": "سلام! اولین API من کار می‌کند 🎉"}
```

### اجرای سرور
در ترمینال (در همان پوشه) دستور زیر را بزنید:

```bash
fastapi dev main.py
```

> **نکته:** دستور `fastapi dev` فایل `main.py` را خودکار پیدا می‌کند و سرور را با قابلیت **auto-reload** اجرا می‌کند. یعنی هر تغییری در کد بدهید، سرور خودش restart می‌شود.

### تست در مرورگر
مرورگر را باز کنید و به این آدرس بروید:

```text
http://127.0.0.1:8000
```

باید ببینید:

```json
{"message": "سلام! اولین API من کار می‌کند 🎉"}
```

### تست مستندات خودکار
به این آدرس بروید:

```text
http://127.0.0.1:8000/docs
```

یک صفحه تعاملی (**Swagger UI**) می‌بینید که می‌توانید API خود را از داخل مرورگر تست کنید. این یکی از بزرگترین مزیت‌های FastAPI است.

---

## ۴. مفاهیم پایه: مسیر، متد، تابع

قبل از ادامه، سه مفهوم کلیدی را باید بفهمید:

### مسیر (Path)
مسیر همان بخشی از URL است که بعد از دامنه می‌آید. مثلاً در `http://127.0.0.1:8000/users`، مسیر `/users` است.

### متد (Method)
متد HTTP نوع درخواست را مشخص می‌کند:

| متد | کاربرد | مثال |
| :--- | :--- | :--- |
| **GET** | خواندن داده | دریافت لیست کاربران |
| **POST** | ایجاد داده جدید | ثبت‌نام کاربر |
| **PUT** | جایگزینی کامل منبع | جایگزینی کامل پروفایل |
| **PATCH** | به‌روزرسانی بخشی | تغییر فقط ایمیل کاربر |
| **DELETE** | حذف داده | حذف یک کاربر |

### تابع (Function)
تابعی که بعد از دکوراتور `@app.get("/")` می‌آید، تابع هندلر نام دارد. FastAPI وقتی درخواستی به آن مسیر برسد، این تابع را اجرا می‌کند و خروجی آن را به JSON تبدیل کرده و برمی‌گرداند.

```python
@app.get("/")                   # ← دکوراتور: می‌گوید این تابع به کدام مسیر و متد پاسخ دهد
def home():                     # ← تابع هندلر
    return {"message": "..."}   # ← خروجی: به JSON تبدیل می‌شود
```

---

## ۵. پارامترهای مسیر (Path Parameters)

گاهی می‌خواهید بخشی از مسیر متغیر باشد. مثلاً می‌خواهید کاربر با ID مشخصی را دریافت کنید:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"user_id": user_id, "name": f"کاربر شماره {user_id}"}
```

### توضیح
- `{user_id}` در مسیر: یک پارامتر مسیر است.
- `user_id: int` در تابع: تایپ آن را مشخص می‌کند.
- FastAPI خودکار بررسی می‌کند که مقدار وارد شده یک عدد صحیح باشد.

### تست

```text
http://127.0.0.1:8000/users/5
```

خروجی:
```json
{"user_id": 5, "name": "کاربر شماره 5"}
```

اگر مقدار غیرعددی بدهید:
```text
http://127.0.0.1:8000/users/abc
```
FastAPI معمولاً پاسخ **422 Unprocessable Entity** همراه با جزئیات خطای اعتبارسنجی برمی‌گرداند؛ متن دقیق پیام ممکن است بین نسخه‌های Pydantic متفاوت باشد.

### چند پارامتر مسیر

```python
@app.get("/users/{user_id}/posts/{post_id}")
def get_user_post(user_id: int, post_id: int):
    return {"user_id": user_id, "post_id": post_id}
```

---

## ۶. پارامترهای Query

پارامترهای Query داده‌هایی هستند که بعد از علامت سوال در URL می‌آیند:

```text
http://127.0.0.1:8000/users?city=تهران&age=25
```

در اینجا `city` و `age` پارامترهای Query هستند.

### تعریف در FastAPI

```python
@app.get("/users")
def get_users(city: str | None = None, age: int | None = None):
    return {"city": city, "age": age}
```

### نکات مهم
- `Optional[str] = None` یعنی این پارامتر اختیاری است. اگر در URL نیاید، مقدارش `None` می‌شود.
- اگر `Optional` را بردارید و فقط `city: str` بنویسید، پارامتر اجباری می‌شود و بدون آن خطا می‌گیرید.

### تست

- `http://127.0.0.1:8000/users?city=تهران` ← خروجی: `{"city": "تهران", "age": null}`
- `http://127.0.0.1:8000/users?city=تهران&age=25` ← خروجی: `{"city": "تهران", "age": 25}`
- `http://127.0.0.1:8000/users` ← خروجی: `{"city": null, "age": null}`

### مقدار پیش‌فرض

```python
@app.get("/items")
def get_items(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit}
```

اگر کاربر `skip` را وارد نکند، مقدار پیش‌فرض `0` استفاده می‌شود.

---

## ۷. مدل‌های داده با Pydantic

تا اینجا داده‌های ساده رد و بدل کردیم. اما در دنیای واقعی، داده‌ها ساختار دارند (مثلاً یک کاربر شامل نام، سن، ایمیل). FastAPI از **Pydantic** برای تعریف و اعتبارسنجی این ساختارها استفاده می‌کند.

### تعریف مدل

```python
from pydantic import BaseModel

class User(BaseModel):
    name: str
    age: int
    email: str
    is_active: bool = True  # مقدار پیش‌فرض
```

### استفاده از مدل

```python
@app.post("/users")
def create_user(user: User):
    return {"message": "کاربر ساخته شد", "user": user}
```

### چه اتفاقی می‌افتد؟
وقتی کاربر داده‌ای به این مسیر `POST` می‌فرستد، FastAPI:
1. بدنه درخواست را می‌خواند و JSON را به داده پایتونی تبدیل می‌کند.
2. داده را با قواعد مدل `User` اعتبارسنجی می‌کند.
3. اگر داده نامعتبر باشد، پاسخ **422** همراه با جزئیات خطا می‌دهد.
4. اگر معتبر باشد، یک نمونه از کلاس `User` به تابع شما تحویل می‌دهد.

### تست در `/docs`
به `http://127.0.0.1:8000/docs` بروید، مسیر `POST /users` را باز کنید، روی **Try it out** بزنید و این JSON را وارد کنید:

```json
{
  "name": "علی",
  "age": 25,
  "email": "ali@example.com"
}
```

خروجی را می‌بینید. حالا `age` را `"بیست و پنج"` بگذارید و ببینید FastAPI چه خطای واضحی می‌دهد.

---

## ۸. متد POST و بدنه درخواست

متد **POST** برای ایجاد داده جدید استفاده می‌شود. داده‌ها در بدنه درخواست (**Request Body**) ارسال می‌شوند.

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    price: float
    description: str | None = None  # اختیاری

# لیست موقت برای ذخیره داده‌ها (به جای دیتابیس)
items_db = []

@app.post("/items")
def create_item(item: Item):
    items_db.append(item)
    return {"message": "آیتم اضافه شد", "item": item}
```

### توضیح
- `item: Item` به FastAPI می‌گوید: «بدنه درخواست را به شکل مدل `Item` بخوان».
- `items_db.append(item)` داده را در یک لیست موقت ذخیره می‌کند (در بخش دیتابیس، این کار را با SQLAlchemy انجام می‌دهیم).

### تست
در `/docs` مسیر `POST /items` را باز کنید و بفرستید:

```json
{
  "name": "لپ‌تاپ",
  "price": 15000000
}
```

---

## ۹. متدهای PUT و DELETE

### PUT: جایگزینی کامل منبع

در معنای استاندارد HTTP، `PUT` برای جایگزینی کامل منبع موجود است. اگر می‌خواهید فقط چند فیلد را تغییر دهید، معمولاً از `PATCH` استفاده می‌کنید. مثال زیر صرفاً شکل مسیر را نشان می‌دهد و هنوز به دیتابیس متصل نیست.


```python
@app.put("/items/{item_id}")
def update_item(item_id: int, item: Item):
    return {"message": f"آیتم {item_id} به‌روزرسانی شد", "item": item}
```

### DELETE: حذف

```python
@app.delete("/items/{item_id}")
def delete_item(item_id: int):
    return {"message": f"آیتم {item_id} حذف شد"}
```

### CRUD کامل
حالا یک API کامل با چهار عملیات اصلی داریم:

| عملیات | متد | مسیر |
| :--- | :--- | :--- |
| ایجاد | `POST` | `/items` |
| خواندن همه | `GET` | `/items` |
| خواندن یکی | `GET` | `/items/{item_id}` |
| جایگزینی کامل | `PUT` | `/items/{item_id}` |
| به‌روزرسانی بخشی | `PATCH` | `/items/{item_id}` |
| حذف | `DELETE` | `/items/{item_id}` |

---

## ۱۰. مدیریت خطا با HTTPException

وقتی چیزی اشتباه است (مثلاً کاربر پیدا نمی‌شود)، باید کد وضعیت مناسب برگردانید. FastAPI کلاس `HTTPException` را برای این کار ارائه می‌دهد.

```python
from fastapi import HTTPException

@app.get("/items/{item_id}")
def get_item(item_id: int):
    # فرض کنید آیتمی با این ID نداریم
    if item_id > 100:
        raise HTTPException(
            status_code=404,
            detail="آیتم مورد نظر پیدا نشد"
        )
    return {"item_id": item_id, "name": "آیتم نمونه"}
```

### کدهای وضعیت رایج

| کد | معنی | کاربرد |
| :--- | :--- | :--- |
| **200** | موفق | پاسخ عادی |
| **201** | ایجاد شد | بعد از POST موفق |
| **400** | درخواست بد | داده نامعتبر |
| **404** | پیدا نشد | منبع وجود ندارد |
| **401** | احراز هویت نشده | کاربر لاگین نکرده |
| **403** | ممنوع | دسترسی ندارید |

### تست

```text
http://127.0.0.1:8000/items/200
```

خروجی (با کد وضعیت 404):
```json
{"detail": "آیتم مورد نظر پیدا نشد"}
```

---

## ۱۱. مستندات خودکار API

یکی از بهترین ویژگی‌های FastAPI این است که بدون نوشتن یک خط کد اضافه، مستندات تعاملی API را می‌سازد.

### آدرس‌های مهم

| آدرس | نام | توضیح |
| :--- | :--- | :--- |
| `/docs` | Swagger UI | مستندات تعاملی (می‌توانید تست کنید) |
| `/redoc` | ReDoc | مستندات خوانا (فقط نمایش) |
| `/openapi.json` | OpenAPI Schema | ساختار خام API |

### شخصی‌سازی مستندات
می‌توانید اطلاعات API خود را مستند کنید:

```python
app = FastAPI(
    title="API مدیریت کاربران",
    description="یک API ساده برای یادگیری FastAPI",
    version="1.0.0"
)

@app.get("/users", summary="دریافت لیست کاربران", tags=["کاربران"])
def get_users():
    """این مسیر لیست همه کاربران را برمی‌گرداند."""
    return []
```

- **summary:** عنوان کوتاه در مستندات
- **tags:** گروه‌بندی مسیرها در مستندات
- **docstring:** توضیحات کامل که در مستندات نمایش داده می‌شود

---

## ۱۲. آموزش اتصال به پایگاه داده به کمک FastAPI

در این فصل ابتدا مفهوم پایگاه داده را از پایه می‌آموزیم؛ سپس دو خانواده مهم پایگاه داده، یعنی SQL و NoSQL را با مثال عملی بررسی می‌کنیم.


### پایگاه داده چیست؟

پایگاه داده (Database) محلی برای نگهداری منظم اطلاعات است؛ مثلاً اطلاعات کاربران، محصولات، سفارش‌ها و پیام‌ها. به‌جای ذخیره اطلاعات در متغیرهای موقت برنامه، آن‌ها را در پایگاه داده نگه می‌داریم تا پس از خاموش شدن برنامه نیز باقی بمانند.

دو خانواده رایج پایگاه داده:

- **رابطه‌ای (SQL):** داده‌ها معمولاً در جدول، ردیف و ستون ذخیره می‌شوند؛ مثل SQLite و PostgreSQL.
- **سندگرا (Document/NoSQL):** داده‌ها در قالب سندهای شبیه JSON ذخیره می‌شوند؛ مثل MongoDB.

### SQL در برابر MongoDB

| پایگاه داده رابطه‌ای | MongoDB |
| :--- | :--- |
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| Join | ارجاع، `$lookup` یا جاسازی سند |

مثلاً در SQL یک محصول ممکن است در ردیف جدول `products` باشد؛ در MongoDB همان محصول یک Document در Collection به نام `products` است.

## ۱۳. آموزش پایگاه داده‌های رابطه‌ای (SQL) از صفر تا اتصال به FastAPI

در این فصل فرض می‌کنیم هیچ تجربه‌ای از SQL و پایگاه داده ندارید. ابتدا مفاهیم جدول و رابطه را یاد می‌گیریم، بعد چند دستور SQL می‌نویسیم، با SQLite تمرین می‌کنیم و در نهایت با SQLAlchemy یک API کامل CRUD می‌سازیم.

### ۱۳-۱. پایگاه داده رابطه‌ای چیست؟

پایگاه داده رابطه‌ای اطلاعات را در قالب **جدول** نگه می‌دارد. هر جدول از ردیف‌ها و ستون‌ها تشکیل شده است:

- **Table (جدول):** مجموعه‌ای از داده‌های هم‌نوع؛ مثل `users`.
- **Row (ردیف):** یک رکورد؛ مثلاً اطلاعات یک کاربر.
- **Column (ستون):** یک ویژگی؛ مثل نام یا ایمیل.
- **Schema (ساختار):** تعریف جدول‌ها، ستون‌ها، نوع داده و محدودیت‌ها.
- **SQL:** زبان استانداردی برای تعریف، خواندن، تغییر و حذف داده در پایگاه داده‌های رابطه‌ای.

نمونه جدول فرضی `users`:

| id | name | email | age |
|---:|---|---|---:|
| 1 | سارا | sara@example.com | 24 |
| 2 | رضا | reza@example.com | 31 |

هر ردیف یک کاربر و هر ستون یک ویژگی از کاربران است.

### ۱۳-۲. SQL با SQLite، PostgreSQL و MySQL چه تفاوتی دارد؟

**SQL زبان است؛ SQLite، PostgreSQL و MySQL نرم‌افزارهای مدیریت پایگاه داده‌اند.** این سیستم‌ها از SQL استفاده می‌کنند، اما در امکانات، نوع داده‌ها، شیوه نصب و برخی جزئیات نحوی تفاوت دارند.

| سیستم | توضیح | کاربرد رایج |
|---|---|---|
| SQLite | سبک و مبتنی بر فایل؛ معمولاً نیاز به سرور جدا ندارد | آموزش، نمونه‌سازی، اپلیکیشن‌های کوچک |
| PostgreSQL | قدرتمند، متن‌باز و دارای امکانات پیشرفته | بسیاری از سامانه‌های واقعی و تولیدی |
| MySQL | سیستم محبوب و پرکاربرد | وب‌سایت‌ها و سامانه‌های تجاری |

در این خودآموز ابتدا از **SQLite** استفاده می‌کنیم تا بدون نصب سرور جداگانه مفاهیم را یاد بگیرید. بعداً می‌توانید با تغییر Connection URL از PostgreSQL استفاده کنید.

### ۱۳-۳. مفاهیم پایه: کلید اصلی و کلید خارجی

برای ارتباط جدول‌ها باید دو مفهوم را بشناسیم:

- **Primary Key (کلید اصلی):** ستونی یا ترکیبی از ستون‌ها که هر ردیف را یکتا مشخص می‌کند. معمولاً `id` است و نباید تکراری یا خالی باشد.
- **Foreign Key (کلید خارجی):** ستونی که به کلید اصلی جدول دیگری اشاره می‌کند و رابطه بین دو جدول را برقرار می‌سازد.
- **UNIQUE:** تضمین می‌کند مقدار یک ستون (یا ترکیب ستون‌ها) تکراری نباشد.
- **NOT NULL:** اجازه نمی‌دهد مقدار ستون خالی (`NULL`) باشد.
- **DEFAULT:** مقدار پیش‌فرض ستون را تعیین می‌کند.

مثلاً هر سفارش متعلق به یک کاربر است. در جدول `orders` ستونی به نام `user_id` داریم که به `users.id` اشاره می‌کند.

```text
users
+----+--------+
| id | name   |
+----+--------+
| 1  | سارا   |
| 2  | رضا    |
+----+--------+

orders
+----+---------+--------+
| id | user_id | total  |
+----+---------+--------+
| 1  | 1       | 450000 |
| 2  | 1       | 120000 |
| 3  | 2       | 800000 |
+----+---------+--------+
```

در این مثال کاربر سارا دو سفارش دارد و رضا یک سفارش.

### ۱۳-۴. رابطه بین جدول‌ها

سه نوع رابطه رایج داریم:

1. **یک‌به‌یک (One-to-One):** هر کاربر حداکثر یک پروفایل دارد و هر پروفایل متعلق به یک کاربر است.
2. **یک‌به‌چند (One-to-Many):** یک کاربر می‌تواند چند سفارش داشته باشد؛ هر سفارش متعلق به یک کاربر است.
3. **چندبه‌چند (Many-to-Many):** هر دانشجو می‌تواند در چند درس ثبت‌نام کند و هر درس چند دانشجو داشته باشد. برای این رابطه معمولاً یک جدول واسط مانند `student_courses` می‌سازیم.

### ۱۳-۵. آشنایی با دستورهای اصلی SQL

SQL چند گروه دستور دارد. فعلاً این دستورها را بشناسید:

| دستور | کاربرد |
|---|---|
| `CREATE TABLE` | ساخت جدول |
| `INSERT INTO` | درج ردیف جدید |
| `SELECT` | خواندن داده |
| `WHERE` | فیلترکردن ردیف‌ها |
| `ORDER BY` | مرتب‌سازی |
| `UPDATE` | تغییر داده |
| `DELETE` | حذف داده |
| `JOIN` | ترکیب داده‌های مرتبط از چند جدول |
| `ALTER TABLE` | تغییر ساختار جدول |

نمونه ساخت جدول و درج داده:

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    age INTEGER
);

INSERT INTO users (name, email, age)
VALUES ('Sara', 'sara@example.com', 24);
```

خواندن داده:

```sql
-- همه ستون‌ها و ردیف‌ها
SELECT * FROM users;

-- فقط نام و ایمیل
SELECT name, email
FROM users;

-- فیلترکردن
SELECT * FROM users
WHERE age >= 18;

-- مرتب‌سازی و محدودکردن نتیجه
SELECT * FROM users
ORDER BY age DESC
LIMIT 10;
```

به‌روزرسانی و حذف:

```sql
UPDATE users
SET age = 25
WHERE id = 1;

DELETE FROM users
WHERE id = 1;
```

**هشدار مهم:** اگر در دستور `UPDATE` یا `DELETE` شرط `WHERE` را فراموش کنید، ممکن است همه ردیف‌های جدول تغییر کنند یا حذف شوند. قبل از اجرای این دستورها شرط را بررسی کنید.

### ۱۳-۶. JOIN یعنی چه؟

وقتی اطلاعات مرتبط در دو جدول قرار دارد، با `JOIN` می‌توانیم آن‌ها را در یک نتیجه ببینیم. مثلاً نام کاربر و مبلغ سفارش‌هایش:

```sql
SELECT users.name, orders.total
FROM users
JOIN orders ON users.id = orders.user_id;
```

عبارت `ON` مشخص می‌کند دو جدول بر اساس کدام ستون به هم وصل شوند. نوع‌های مهم JOIN:

- `INNER JOIN`: فقط ردیف‌هایی که در هر دو طرف تطبیق دارند.
- `LEFT JOIN`: همه ردیف‌های جدول سمت چپ و اطلاعات منطبق از جدول سمت راست؛ در صورت نبود تطبیق، ستون‌های سمت راست `NULL` می‌شوند.

### ۱۳-۷. نصب ابزارهای لازم

در محیط مجازی فعال پروژه اجرا کنید:

```bash
pip install sqlalchemy
```

برای SQLite در پایتون معمولاً نیازی به نصب درایور جداگانه نیست؛ ماژول `sqlite3` همراه پایتون ارائه می‌شود.

### ۱۳-۸. ORM چیست و SQLAlchemy چه کاری انجام می‌دهد؟

نوشتن SQL مستقیم کاملاً ممکن است؛ اما در برنامه پایتون گاهی ترجیح می‌دهیم با کلاس‌ها و اشیای پایتون کار کنیم. **ORM** مخفف Object Relational Mapper است؛ یعنی ابزاری که کلاس‌های پایتون را به جدول‌ها و نمونه‌های آن کلاس‌ها را به ردیف‌های جدول نگاشت می‌کند.

در این آموزش از **SQLAlchemy 2.x** استفاده می‌کنیم:

- کلاس مدل SQLAlchemy، ساختار جدول را توصیف می‌کند.
- `Engine` مدیریت ارتباط با دیتابیس را بر عهده دارد.
- `Session` واحد کاری ما برای خواندن و نوشتن داده و مدیریت تراکنش است.
- `commit()` تغییرات تراکنش را ثبت می‌کند.
- `rollback()` در صورت خطا تغییرات ثبت‌نشده تراکنش را برمی‌گرداند.

ORM جایگزین خود SQL نیست؛ SQLAlchemy در نهایت برای دیتابیس دستور SQL تولید و اجرا می‌کند.

### ۱۳-۹. ساخت پروژه SQL با FastAPI

یک پوشه به نام `fastapi_sql` بسازید و در آن فایل‌های زیر را ایجاد کنید:

```text
fastapi_sql/
├── main.py
└── test.db       # پس از اولین اجرا ساخته می‌شود
```

برای ساده‌ماندن آموزش، در این فصل همه کدها را در `main.py` قرار می‌دهیم. در فصل ساختاردهی پروژه آن‌ها را به فایل‌های جدا منتقل می‌کنیم.

**فایل `main.py`:**

```python
from typing import Generator

from fastapi import Depends, FastAPI, HTTPException, status
from pydantic import BaseModel, ConfigDict, Field
from sqlalchemy import Float, Integer, String, create_engine, select
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column, sessionmaker

# 1) آدرس دیتابیس SQLite؛ فایل test.db کنار main.py ساخته می‌شود.
DATABASE_URL = "sqlite:///./test.db"

# SQLite به‌طور پیش‌فرض محدودیت اتصال بین Threadها دارد.
# این گزینه برای استفاده معمول FastAPI با endpointهای sync لازم است.
engine = create_engine(
    DATABASE_URL,
    connect_args={"check_same_thread": False},
)

# 2) کارخانه ساخت Session؛ خود Session را بین درخواست‌ها به اشتراک نگذارید.
SessionLocal = sessionmaker(
    bind=engine,
    autoflush=False,
    expire_on_commit=False,
)

# 3) کلاس پایه مدل‌های SQLAlchemy
class Base(DeclarativeBase):
    pass

# 4) مدل دیتابیس: هر شیء Item یک ردیف از جدول items است.
class Item(Base):
    __tablename__ = "items"

    id: Mapped[int] = mapped_column(Integer, primary_key=True, index=True)
    name: Mapped[str] = mapped_column(String(120), nullable=False, index=True)
    price: Mapped[float] = mapped_column(Float, nullable=False)
    description: Mapped[str | None] = mapped_column(String(500), nullable=True)

# 5) ساخت جدول‌ها در دیتابیس اگر وجود نداشته باشند.
# برای پروژه واقعی، تغییرات ساختار را با ابزار Migration مدیریت کنید.
Base.metadata.create_all(bind=engine)

# 6) مدل‌های Pydantic برای ورودی و خروجی API
class ItemCreate(BaseModel):
    name: str = Field(min_length=1, max_length=120)
    price: float = Field(gt=0)
    description: str | None = Field(default=None, max_length=500)

class ItemUpdate(BaseModel):
    name: str | None = Field(default=None, min_length=1, max_length=120)
    price: float | None = Field(default=None, gt=0)
    description: str | None = Field(default=None, max_length=500)

class ItemOut(BaseModel):
    id: int
    name: str
    price: float
    description: str | None

    model_config = ConfigDict(from_attributes=True)

app = FastAPI(title="آموزش SQL و FastAPI")

# 7) ساخت یک Session برای هر درخواست و بستن آن پس از پایان درخواست
def get_db() -> Generator[Session, None, None]:
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

# 8) CREATE: ساخت آیتم جدید
@app.post("/items", response_model=ItemOut, status_code=status.HTTP_201_CREATED)
def create_item(data: ItemCreate, db: Session = Depends(get_db)):
    item = Item(**data.model_dump())
    db.add(item)

    try:
        db.commit()
        db.refresh(item)  # دریافت id تولیدشده توسط دیتابیس
    except Exception:
        db.rollback()
        raise

    return item

# 9) READ: دریافت فهرست آیتم‌ها
@app.get("/items", response_model=list[ItemOut])
def list_items(
    skip: int = 0,
    limit: int = 20,
    db: Session = Depends(get_db),
):
    if skip < 0 or not 1 <= limit <= 100:
        raise HTTPException(status_code=400, detail="مقادیر صفحه‌بندی نامعتبر است")

    statement = select(Item).order_by(Item.id).offset(skip).limit(limit)
    return db.scalars(statement).all()

# 10) READ: دریافت یک آیتم با شناسه
@app.get("/items/{item_id}", response_model=ItemOut)
def get_item(item_id: int, db: Session = Depends(get_db)):
    item = db.get(Item, item_id)
    if item is None:
        raise HTTPException(status_code=404, detail="آیتم پیدا نشد")
    return item

# 11) UPDATE: ویرایش بخشی از آیتم با PATCH
@app.patch("/items/{item_id}", response_model=ItemOut)
def update_item(item_id: int, data: ItemUpdate, db: Session = Depends(get_db)):
    item = db.get(Item, item_id)
    if item is None:
        raise HTTPException(status_code=404, detail="آیتم پیدا نشد")

    changes = data.model_dump(exclude_unset=True)
    if not changes:
        raise HTTPException(status_code=400, detail="حداقل یک فیلد برای تغییر بفرستید")

    for field, value in changes.items():
        setattr(item, field, value)

    try:
        db.commit()
        db.refresh(item)
    except Exception:
        db.rollback()
        raise

    return item

# 12) DELETE: حذف آیتم
@app.delete("/items/{item_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_item(item_id: int, db: Session = Depends(get_db)):
    item = db.get(Item, item_id)
    if item is None:
        raise HTTPException(status_code=404, detail="آیتم پیدا نشد")

    db.delete(item)
    db.commit()
    return None
```

### ۱۳-۱۰. اجرای API و آزمایش عملیات CRUD

در ترمینال، داخل پوشه `fastapi_sql` و با فعال‌بودن محیط مجازی اجرا کنید:

```bash
fastapi dev main.py
```

سپس به آدرس `http://127.0.0.1:8000/docs` بروید و مسیرها را امتحان کنید:

| متد | مسیر | کاربرد |
|---|---|---|
| `POST` | `/items` | ایجاد آیتم |
| `GET` | `/items` | دریافت فهرست آیتم‌ها |
| `GET` | `/items/{item_id}` | دریافت یک آیتم |
| `PATCH` | `/items/{item_id}` | ویرایش بخشی از آیتم |
| `DELETE` | `/items/{item_id}` | حذف آیتم |

نمونه بدنه `POST /items`:

```json
{
  "name": "کیبورد",
  "price": 1250000,
  "description": "کیبورد مکانیکی"
}
```

پس از ایجاد، شناسه `id` را از پاسخ بردارید و برای مسیرهای دریافت، ویرایش و حذف استفاده کنید.

### ۱۳-۱۱. تفاوت مدل SQLAlchemy و مدل Pydantic

این دو مدل شبیه هم به نظر می‌رسند، اما مسئولیت متفاوتی دارند:

| مدل | مسئولیت |
|---|---|
| `Item` در SQLAlchemy | تعریف جدول و ارتباط با دیتابیس |
| `ItemCreate` در Pydantic | اعتبارسنجی داده‌ای که کاربر برای ساخت می‌فرستد |
| `ItemUpdate` در Pydantic | اعتبارسنجی داده‌های ویرایش |
| `ItemOut` در Pydantic | تعیین شکل پاسخ API |

بهتر است مدل دیتابیس را مستقیماً به‌عنوان قرارداد ورودی API استفاده نکنید؛ جدا نگه‌داشتن این مدل‌ها کنترل و امنیت بیشتری می‌دهد.

### ۱۳-۱۲. Session، تراکنش و مدیریت خطا

`Session` یک فضای کاری برای انجام عملیات دیتابیس است. معمولاً در هر درخواست یک Session ساخته می‌شود و در پایان بسته می‌شود.

- `add()` شیء را برای درج/پیگیری به Session اضافه می‌کند.
- `commit()` تراکنش را ثبت می‌کند.
- `refresh()` مقادیر تازه دیتابیس، مثل شناسه تولیدشده، را روی شیء بارگذاری می‌کند.
- `rollback()` تغییرات ثبت‌نشده را برمی‌گرداند.
- `close()` منابع Session را آزاد می‌کند.

اگر چند عملیات باید همگی با هم موفق یا همگی لغو شوند، آن‌ها را در یک تراکنش انجام دهید. این ویژگی از اصول ACID است: اتمی‌بودن، سازگاری، جداسازی و ماندگاری.

### ۱۳-۱۳. Index چیست و چرا مهم است؟

Index ساختاری کمکی است که می‌تواند جست‌وجو و مرتب‌سازی را سریع‌تر کند؛ مشابه فهرست انتهای کتاب. در عوض، فضا مصرف می‌کند و درج/ویرایش داده را کمی پرهزینه‌تر می‌کند.

در SQLAlchemy می‌توانید روی ستون‌های پرتکرار در جست‌وجو Index تعریف کنید. در مثال بالا `name` دارای `index=True` است. برای ایمیل کاربران معمولاً قید یکتا (`unique=True`) هم در نظر گرفته می‌شود تا ایمیل تکراری ذخیره نشود.

### ۱۳-۱۴. رابطه بین جدول‌ها در SQLAlchemy

یک نمونه ساده از رابطه یک‌به‌چند: هر نویسنده می‌تواند چند کتاب داشته باشد. در SQLAlchemy این رابطه با `ForeignKey` و `relationship()` تعریف می‌شود:

```python
from sqlalchemy import ForeignKey
from sqlalchemy.orm import Mapped, mapped_column, relationship

class Author(Base):
    __tablename__ = "authors"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100))

    books: Mapped[list["Book"]] = relationship(back_populates="author")

class Book(Base):
    __tablename__ = "books"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(150))
    author_id: Mapped[int] = mapped_column(ForeignKey("authors.id"))

    author: Mapped["Author"] = relationship(back_populates="books")
```

در این نمونه:
- `author_id` کلید خارجی است و به `authors.id` اشاره می‌کند.
- `Author.books` مجموعه کتاب‌های یک نویسنده است.
- `Book.author` نویسنده همان کتاب را نشان می‌دهد.
- `back_populates` دو سمت رابطه را به هم متصل می‌کند.

این کد را به‌عنوان مثال مستقل رابطه‌ها ببینید؛ برای اجرای آن باید کلاس‌ها را در کنار کلاس `Base` پروژه خود تعریف کنید و سپس جدول‌ها را ایجاد کنید.

### ۱۳-۱۵. Migration چیست؟ چرا `create_all` برای پروژه واقعی کافی نیست؟

`Base.metadata.create_all()` جدول‌های جدید را می‌سازد، اما ابزار مناسبی برای مدیریت تغییرات تدریجی ساختار دیتابیس نیست؛ مثلاً اگر بعداً ستونی اضافه یا نوع ستونی عوض شود، این دستور به‌تنهایی همه تغییرات لازم را اعمال نمی‌کند.

برای مدیریت نسخه‌های ساختار دیتابیس از ابزارهایی مثل **Alembic** استفاده می‌شود. Migration مانند تاریخچه تغییرات ساختار دیتابیس است و اجازه می‌دهد تغییرها را مرحله‌به‌مرحله ثبت و در محیط‌های مختلف اجرا کنید.

### ۱۳-۱۶. SQLite را چه زمانی به PostgreSQL تبدیل کنیم؟

SQLite برای یادگیری و پروژه‌های کوچک بسیار مناسب است. وقتی برنامه چندکاربره، پرترافیک یا مستقر روی سرور می‌شود، معمولاً PostgreSQL گزینه مناسبی است. SQLAlchemy از چندین دیتابیس پشتیبانی می‌کند؛ در بسیاری از موارد با نصب درایور مناسب و تغییر `DATABASE_URL` می‌توانید همان مدل‌ها و بخش زیادی از کد ORM را حفظ کنید.

نمونه شکل URL برای PostgreSQL (مقادیر را با اطلاعات واقعی خود جایگزین کنید):

```text
postgresql+psycopg://USERNAME:PASSWORD@HOST:5432/DATABASE_NAME
```

برای این URL باید درایور مناسب، مثلاً `psycopg`, نصب شده باشد. رمز دیتابیس را در کد قرار ندهید؛ آن را از متغیر محیطی بخوانید.

### ۱۳-۱۷. تمرین‌های SQL

1. یک جدول `students` با ستون‌های `id`، `name`، `email` و `age` طراحی کنید.
2. سه دانشجو به جدول اضافه کنید و همه را با `SELECT` بخوانید.
3. فقط دانشجویان بالای ۲۰ سال را با `WHERE` نمایش دهید.
4. سن یک دانشجو را با `UPDATE` تغییر دهید.
5. یک جدول `courses` و جدول واسط ثبت‌نام بسازید و یک رابطه چندبه‌چند طراحی کنید.
6. API مدیریت دانشجو را با عملیات ایجاد، فهرست، دریافت تکی، ویرایش و حذف پیاده‌سازی کنید.

### منابع رسمی SQL و SQLAlchemy

- [آموزش SQL در SQLBolt](https://sqlbolt.com/) برای تمرین تعاملی دستورهای SQL.
- [آموزش رسمی SQLAlchemy 2.x](https://docs.sqlalchemy.org/en/20/tutorial/) برای یادگیری عمیق‌تر ORM و SQL.
- [راهنمای SQL Databases در FastAPI](https://fastapi.tiangolo.com/tutorial/sql-databases/) برای الگوهای اتصال دیتابیس به API.

---

## ۱۴. آموزش MongoDB از صفر تا اتصال به FastAPI

در فصل قبل پایگاه داده رابطه‌ای و SQL را از پایه یاد گرفتیم. حالا سراغ یک مدل متفاوت می‌رویم: MongoDB. فرض این فصل آن است که هیچ آشنایی قبلی با MongoDB ندارید. از مفهوم سند و Collection شروع می‌کنیم، محیط را راه می‌اندازیم، با Python داده می‌خوانیم و می‌نویسیم و در پایان یک API کامل می‌سازیم.

### ۱۴-۱. MongoDB چیست و چه تفاوتی با SQL دارد؟

MongoDB یک پایگاه داده سندگرا از خانواده NoSQL است. به‌جای ذخیره اطلاعات در جدول‌های رابطه‌ای، داده‌ها را در سندهایی با ساختاری شبیه JSON نگه می‌دارد. MongoDB داده‌ها را در قالب BSON ذخیره می‌کند؛ BSON نسخه باینری و توسعه‌یافته‌ای از JSON است.

NoSQL به معنی «بدون ساختار» نیست. MongoDB انعطاف بیشتری در شکل سندها می‌دهد، اما طراحی منظم داده، اعتبارسنجی و محدودیت‌ها همچنان مهم‌اند.

### ۱۴-۲. مفاهیم اصلی MongoDB

ساختار را از بزرگ به کوچک ببینید:

| مفهوم | معنی ساده | نمونه |
| :--- | :--- | :--- |
| Deployment/Cluster | سرور یا مجموعه سرورهای MongoDB | کلاستر ابری پروژه |
| Database | مجموعه‌ای از داده‌های یک برنامه | `shop_db` |
| Collection | گروهی از سندهای هم‌نوع؛ شبیه جدول | `products` |
| Document | یک رکورد؛ شبیه ردیف جدول | یک محصول |
| Field | ویژگی داخل سند؛ شبیه ستون | `name`, `price` |

یک سند نمونه:

```json
{
  "_id": "شناسه‌ای که MongoDB تولید می‌کند",
  "name": "کیبورد",
  "price": 2500000,
  "in_stock": true,
  "tags": ["کامپیوتر", "لوازم جانبی"],
  "details": {
    "brand": "Example",
    "color": "black"
  }
}
```

نکته‌ها:
- سندها ساختاری شبیه JSON دارند، اما MongoDB آن‌ها را با قالبی به نام **BSON** ذخیره می‌کند.
- هر سند در یک Collection به‌صورت پیش‌فرض فیلد یکتای `_id` دارد.
- مقدار `_id` معمولاً از نوع `ObjectId` است؛ این شناسه را می‌توان به رشته تبدیل کرد تا در URL و JSON استفاده شود.
- لازم نیست تمام سندهای یک Collection دقیقاً فیلدهای یکسان داشته باشند؛ بااین‌حال بهتر است طراحی داده‌ها آگاهانه و قابل پیش‌بینی باشد.

### ۱۴-۳. SQL در برابر MongoDB؛ نگاشت مفاهیم

| مفهوم رابطه‌ای | مفهوم در MongoDB |
|---|---|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| Primary Key | فیلد یکتای `_id` |
| JOIN | ارجاع، `$lookup` یا جاسازی سند |

این‌ها معادل‌های تقریبی برای فهم اولیه هستند؛ Collection دقیقاً همان جدول نیست و Document هم محدودیت‌های ردیف رابطه‌ای را ندارد.

### ۱۴-۴. نصب و راه‌اندازی MongoDB؛ دو انتخاب

برای شروع می‌توانید از یکی از این روش‌ها استفاده کنید:

**روش اول: MongoDB Atlas (پیشنهادی برای شروع)**

Atlas سرویس ابری رسمی MongoDB است؛ بنابراین لازم نیست روی رایانه خود سرور دیتابیس نصب کنید.

1. وارد [وب‌سایت MongoDB Atlas](https://www.mongodb.com/atlas) شوید و حساب بسازید.
2. یک پروژه ایجاد کنید و یک Cluster رایگان/آزمایشی بسازید (در صورت در دسترس بودن پلن رایگان در منطقه شما).
3. در بخش **Database Access** یک کاربر دیتابیس بسازید. نام کاربری و رمز عبور این کاربر با حساب ورود به سایت یکی نیست.
4. در بخش **Network Access**، IP مجاز برای اتصال را اضافه کنید. برای یادگیری می‌توانید IP فعلی خود را ثبت کنید. از باز گذاشتن دسترسی عمومی برای همه IPها در محیط واقعی خودداری کنید.
5. در صفحه Cluster گزینه **Connect** و سپس **Drivers** را انتخاب کنید و Connection String مربوط به Python را کپی کنید.
6. نام کاربری، رمز و نام Cluster را با مقادیر واقعی خود جایگزین کنید. اگر رمز عبور کاراکترهایی مانند `@`, `#`, `/` دارد، باید URL-encode شود.

نمونه‌ی ظاهری Connection String:

```text
mongodb+srv://USERNAME:PASSWORD@cluster0.example.mongodb.net/?retryWrites=true&w=majority
```

این رشته مثل کلید ورود برنامه به دیتابیس است؛ آن را در اختیار دیگران قرار ندهید.

**روش دوم: نصب محلی**

اگر MongoDB Community Server را روی رایانه نصب کنید، معمولاً برنامه روی آدرس محلی `mongodb://localhost:27017` گوش می‌دهد. نصب و اجرای سرویس با توجه به سیستم‌عامل متفاوت است؛ راهنمای رسمی نصب را از [مستندات MongoDB](https://www.mongodb.com/docs/manual/installation/) دنبال کنید. برای تمرین این فصل Atlas ساده‌تر است.

### ۱۴-۵. نصب کتابخانه‌های Python

در همان محیط مجازی پروژه اجرا کنید:

```bash
pip install "pymongo" python-dotenv email-validator
```

در این فصل از **PyMongo Async API** و کلاس `AsyncMongoClient` استفاده می‌کنیم. این روش برای عملیات ورودی/خروجی ناهمگام در FastAPI مناسب است. مثال‌های قدیمی ممکن است از کتابخانه Motor استفاده کنند؛ برای پروژه جدید، مستندات فعلی PyMongo را بررسی کنید.

### ۱۴-۶. ذخیره امن Connection String در فایل محیطی

در ریشه پروژه فایلی به نام `.env` بسازید:

```env
MONGODB_URL=mongodb+srv://USERNAME:PASSWORD@cluster0.example.mongodb.net/?retryWrites=true&w=majority
MONGODB_DATABASE=fastapi_learning
```

فایل `.gitignore` بسازید یا آن را تکمیل کنید:

```gitignore
.env
venv/
__pycache__/
```

**چرا؟** چون رمز دیتابیس نباید وارد Git یا فایل‌هایی شود که برای دیگران ارسال می‌کنید. فایل `.env` را منتشر نکنید. در محیط واقعی از Secret Manager یا متغیرهای محیطی امن سرویس میزبانی استفاده کنید.

### ۱۴-۷. اولین اتصال Python به MongoDB

فایل `mongo_test.py` بسازید:

```python
import asyncio
import os

from dotenv import load_dotenv
from pymongo import AsyncMongoClient

load_dotenv()

async def main():
    uri = os.getenv("MONGODB_URL")
    if not uri:
        raise RuntimeError("متغیر MONGODB_URL تنظیم نشده است")

    client = AsyncMongoClient(uri)

    try:
        # ping برای اطمینان از برقراری ارتباط
        result = await client.admin.command("ping")
        print("اتصال موفق بود:", result)

        db = client["fastapi_learning"]
        print("نام دیتابیس:", db.name)
    finally:
        await client.close()

if __name__ == "__main__":
    asyncio.run(main())
```

اجرا:

```bash
python mongo_test.py
```

اگر پیام اتصال موفق را دیدید، برنامه Python به MongoDB وصل شده است.

### ۱۴-۸. Database و Collection را درک کنیم

در کد Python:

```python
db = client["fastapi_learning"]
products = db["products"]
```

این دستورات به دیتابیس و Collection اشاره می‌کنند. MongoDB معمولاً Database و Collection را زمانی به‌صورت واقعی ایجاد می‌کند که اولین سند در آن‌ها ذخیره شود؛ صرف گرفتن این ارجاع‌ها لزوماً چیزی روی سرور ایجاد نمی‌کند.

### ۱۴-۹. عملیات اصلی MongoDB (CRUD) با PyMongo

در مثال‌های زیر فرض می‌کنیم `products` یک Collection است.

**الف) ایجاد سند: `insert_one`**

```python
result = await products.insert_one({
    "name": "Mouse",
    "price": 500000,
    "in_stock": True
})

print("شناسه سند:", result.inserted_id)
```

برای درج چند سند از `insert_many([...])` استفاده می‌شود.

**ب) خواندن یک سند: `find_one`**

```python
product = await products.find_one({"name": "Mouse"})
print(product)
```

اگر سندی پیدا نشود، خروجی `None` خواهد بود.

**پ) خواندن چند سند: `find`**

```python
cursor = products.find({"in_stock": True})

async for product in cursor:
    print(product)
```

`find` یک Cursor برمی‌گرداند؛ یعنی مجموعه نتایج را می‌توان مرحله‌به‌مرحله پیمایش کرد. برای محدودکردن تعداد نتایج:

```python
cursor = products.find({}).skip(0).limit(10)
items = await cursor.to_list(length=10)
```

در برنامه واقعی برای فهرست‌های بزرگ، صفحه‌بندی را جدی بگیرید.

**ت) فیلتر و عملگرها**

```python
# قیمت بیشتر از ۱۰۰ هزار
await products.find({"price": {"$gt": 100000}}).to_list(length=100)

# قیمت بین دو مقدار
await products.find({
    "price": {"$gte": 100000, "$lte": 1000000}
}).to_list(length=100)

# نام یکی از دو مقدار
await products.find({"name": {"$in": ["Mouse", "Keyboard"]}}).to_list(length=100)
```

عملگرهای پرکاربرد:
- `$gt`: بزرگ‌تر از
- `$gte`: بزرگ‌تر یا مساوی
- `$lt`: کوچک‌تر از
- `$lte`: کوچک‌تر یا مساوی
- `$in`: قرار داشتن در یک فهرست
- `$ne`: نابرابر
- `$and` و `$or`: ترکیب شرط‌ها

**ث) به‌روزرسانی: `update_one`**

```python
result = await products.update_one(
    {"name": "Mouse"},
    {"$set": {"price": 550000}}
)

print("تعداد اسناد تغییرکرده:", result.modified_count)
```

عملگر `$set` فقط فیلد مشخص‌شده را تغییر می‌دهد و بقیه فیلدها را حفظ می‌کند. `update_one` فقط اولین سند منطبق را تغییر می‌دهد؛ برای چند سند از `update_many` استفاده کنید.

**ج) حذف: `delete_one`**

```python
result = await products.delete_one({"name": "Mouse"})
print("تعداد اسناد حذف‌شده:", result.deleted_count)
```

هشدار: اجرای فیلتر خالی در `delete_many({})` می‌تواند همه سندهای یک Collection را حذف کند. قبل از عملیات حذف، فیلتر را بررسی کنید.

### ۱۴-۱۰. تفاوت ObjectId با رشته

MongoDB معمولاً `_id` را با نوع `ObjectId` ذخیره می‌کند. وقتی آن را در URL دریافت می‌کنیم، مقدار ورودی رشته است؛ پس باید اعتبار آن را بررسی و سپس تبدیل کنیم:

```python
from bson import ObjectId
from bson.errors import InvalidId

raw_id = "65f123456789abcdef123456"

try:
    object_id = ObjectId(raw_id)
except InvalidId:
    print("شناسه نامعتبر است")
```

اگر شناسه نامعتبر باشد، نباید اجازه دهیم خطای داخلی برنامه به کاربر نمایش داده شود؛ معمولاً پاسخ `400` مناسب است. اگر شناسه معتبر باشد اما سندی با آن وجود نداشته باشد، `404` برمی‌گردانیم.

### ۱۴-۱۱. ساخت پروژه FastAPI + MongoDB

ساختار ساده پروژه:

```text
fastapi_mongo/
├── main.py
├── .env
├── .gitignore
└── requirements.txt
```

فایل `requirements.txt`:

```text
fastapi[standard]
pymongo
python-dotenv
email-validator
```

نصب:

```bash
pip install -r requirements.txt
```

حالا فایل `main.py` را با کد زیر بسازید. این مثال یک API آموزشی برای مدیریت کتاب‌هاست و عملیات ایجاد، فهرست، مشاهده، ویرایش و حذف را پوشش می‌دهد.

```python
import os
from contextlib import asynccontextmanager
from typing import Annotated

from bson import ObjectId
from bson.errors import InvalidId
from dotenv import load_dotenv
from fastapi import FastAPI, HTTPException, status, Request
from pydantic import BaseModel, Field, ConfigDict, EmailStr
from pymongo import AsyncMongoClient, ReturnDocument

load_dotenv()

@asynccontextmanager
async def lifespan(app: FastAPI):
    uri = os.getenv("MONGODB_URL")
    if not uri:
        raise RuntimeError("MONGODB_URL در فایل .env تنظیم نشده است")

    client = AsyncMongoClient(uri)
    app.state.mongo_client = client
    app.state.db = client[os.getenv("MONGODB_DATABASE", "fastapi_learning")]

    try:
        # بررسی اتصال هنگام شروع برنامه
        await app.state.db.command("ping")
        yield
    finally:
        await client.close()

app = FastAPI(
    title="Books API با MongoDB",
    description="نمونه آموزشی اتصال FastAPI به MongoDB",
    version="1.0.0",
    lifespan=lifespan,
)

class BookCreate(BaseModel):
    title: str = Field(min_length=1, max_length=150)
    author: str = Field(min_length=1, max_length=100)
    price: float = Field(gt=0)
    email: EmailStr | None = None

class BookUpdate(BaseModel):
    title: str | None = Field(default=None, min_length=1, max_length=150)
    author: str | None = Field(default=None, min_length=1, max_length=100)
    price: float | None = Field(default=None, gt=0)
    email: EmailStr | None = None

class BookOut(BaseModel):
    id: str
    title: str
    author: str
    price: float
    email: EmailStr | None = None

def get_collection(request: Request):
    return request.app.state.db["books"]

def serialize_book(document: dict) -> dict:
    return {
        "id": str(document["_id"]),
        "title": document["title"],
        "author": document["author"],
        "price": document["price"],
        "email": document.get("email"),
    }

def parse_object_id(book_id: str) -> ObjectId:
    try:
        return ObjectId(book_id)
    except (InvalidId, TypeError):
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="شناسه کتاب معتبر نیست",
        )

@app.post("/books", response_model=BookOut, status_code=status.HTTP_201_CREATED)
async def create_book(data: BookCreate, request: Request):
    collection = get_collection(request)
    document = data.model_dump()
    result = await collection.insert_one(document)
    saved = await collection.find_one({"_id": result.inserted_id})
    return serialize_book(saved)

@app.get("/books", response_model=list[BookOut])
async def list_books(request: Request, skip: int = 0, limit: int = 20):
    if skip < 0 or not 1 <= limit <= 100:
        raise HTTPException(status_code=400, detail="مقادیر صفحه‌بندی نامعتبر است")

    collection = get_collection(request)
    cursor = collection.find({}).skip(skip).limit(limit)
    documents = await cursor.to_list(length=limit)
    return [serialize_book(doc) for doc in documents]

@app.get("/books/{book_id}", response_model=BookOut)
async def get_book(book_id: str, request: Request):
    collection = get_collection(request)
    document = await collection.find_one({"_id": parse_object_id(book_id)})
    if document is None:
        raise HTTPException(status_code=404, detail="کتاب پیدا نشد")
    return serialize_book(document)

@app.patch("/books/{book_id}", response_model=BookOut)
async def update_book(book_id: str, data: BookUpdate, request: Request):
    collection = get_collection(request)
    changes = data.model_dump(exclude_unset=True)

    if not changes:
        raise HTTPException(status_code=400, detail="حداقل یک فیلد برای تغییر بفرستید")

    # در این مدل آموزشی، null به معنی حذف مقدار فیلد اختیاری نیست.
    changes = {key: value for key, value in changes.items() if value is not None}
    if not changes:
        raise HTTPException(status_code=400, detail="مقدار قابل به‌روزرسانی ارسال نشده است")

    updated = await collection.find_one_and_update(
        {"_id": parse_object_id(book_id)},
        {"$set": changes},
        return_document=ReturnDocument.AFTER,
    )
    if updated is None:
        raise HTTPException(status_code=404, detail="کتاب پیدا نشد")
    return serialize_book(updated)

@app.delete("/books/{book_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_book(book_id: str, request: Request):
    collection = get_collection(request)
    result = await collection.delete_one({"_id": parse_object_id(book_id)})
    if result.deleted_count == 0:
        raise HTTPException(status_code=404, detail="کتاب پیدا نشد")
    return None
```

### ۱۴-۱۲. اجرای پروژه و آزمایش API

در ترمینال و داخل پوشه پروژه:

```bash
fastapi dev main.py
```

سپس وارد آدرس زیر شوید:

```text
http://127.0.0.1:8000/docs
```

مسیرهای زیر را امتحان کنید:

| متد | مسیر | کار |
| :--- | :--- | :--- |
| `POST` | `/books` | ساخت کتاب |
| `GET` | `/books` | فهرست کتاب‌ها |
| `GET` | `/books/{book_id}` | مشاهده یک کتاب |
| `PATCH` | `/books/{book_id}` | ویرایش بخشی از کتاب |
| `DELETE` | `/books/{book_id}` | حذف کتاب |

نمونه بدنه درخواست `POST /books`:

```json
{
  "title": "آموزش پایتون",
  "author": "علی رضایی",
  "price": 350000,
  "email": "author@example.com"
}
```

پس از اجرای درخواست، شناسه‌ای شبیه رشته دریافت می‌کنید. آن را برای تست دریافت، ویرایش و حذف نگه دارید.

### ۱۴-۱۳. خطاهای رایج اتصال به MongoDB

| خطا یا نشانه | علت احتمالی | راه بررسی |
| :--- | :--- | :--- |
| ServerSelectionTimeout | IP در Network Access مجاز نیست یا شبکه در دسترس نیست | IP و اتصال اینترنت را بررسی کنید |
| Authentication failed | نام کاربری یا رمز اشتباه است | Database Access و Connection String را بررسی کنید |
| Invalid URI | رشته اتصال ناقص یا رمز دارای کاراکتر ویژه است | URI را دقیق کپی و رمز را URL-encode کنید |
| `MONGODB_URL` تنظیم نشده | فایل `.env` بارگذاری نشده یا نام متغیر اشتباه است | مسیر فایل و `load_dotenv()` را بررسی کنید |
| `InvalidId` | شناسه URL یک ObjectId معتبر نیست | پیش از تبدیل، شناسه را اعتبارسنجی کنید |

### ۱۴-۱۴. نکات مهم طراحی و امنیت در MongoDB

- برای هر درخواست یک اتصال جدید نسازید؛ یک `AsyncMongoClient` را در طول عمر برنامه نگه دارید و هنگام خاموش‌شدن ببندید.
- Connection String و رمز دیتابیس را در کد قرار ندهید.
- دسترسی شبکه و سطح دسترسی کاربر دیتابیس را به حداقل لازم محدود کنید.
- داده ورودی را با Pydantic اعتبارسنجی کنید؛ ورودی خام کاربر را مستقیماً به فیلتر یا عملگرهای MongoDB تبدیل نکنید.
- برای فیلدهایی که زیاد جست‌وجو می‌شوند، پس از بررسی الگوی دسترسی، Index بسازید.
- برای خروجی API، شناسه `ObjectId` را به رشته تبدیل کنید؛ JSON به‌صورت عادی ObjectId را نمی‌شناسد.
- برای داده‌های حجیم از صفحه‌بندی استفاده کنید و همه اسناد را یک‌جا به حافظه نخوانید.
- در پروژه‌های بزرگ، کد اتصال، مدل‌ها، Schemaها، Routerها و عملیات دسترسی به داده را در فایل‌های جداگانه قرار دهید.

### ۱۴-۱۵. Index، اعتبارسنجی و طراحی داده در MongoDB

Index در MongoDB می‌تواند جست‌وجو را سریع‌تر کند، اما فضای ذخیره‌سازی مصرف می‌کند و نوشتن داده را کمی پرهزینه‌تر می‌کند:

```python
await db["products"].create_index("name")
await db["users"].create_index("email", unique=True)
```

قید `unique=True` مانع ثبت مقدار تکراری برای آن فیلد می‌شود. اگر مقدار تکراری درج شود، MongoDB خطای نقض یکتایی برمی‌گرداند؛ در API واقعی باید آن خطا را به پاسخ قابل فهمی مانند `409 Conflict` تبدیل کنید.

در طراحی سندها دو الگوی مهم وجود دارد:
- **Embedding (جاسازی):** اطلاعات مرتبط را در یک سند تو‌در‌تو قرار می‌دهیم؛ مناسب داده‌هایی که معمولاً با هم خوانده می‌شوند و اندازه‌شان کنترل‌شده است.
- **Referencing (ارجاع):** شناسه سند مرتبط را ذخیره می‌کنیم؛ مناسب رابطه‌های مستقل یا داده‌هایی که ممکن است بین چند سند مشترک باشند.

انتخاب بین این دو به الگوی خواندن/نوشتن، اندازه سند و نیازهای برنامه بستگی دارد.

### ۱۴-۱۶. MongoDB یا SQL، کدام را انتخاب کنیم؟

MongoDB برای داده‌هایی که ساختار سندی و قابل توسعه دارند و نیازمند تغییر شکل سریع داده هستند گزینه مناسبی است. اما برای همه پروژه‌ها بهترین انتخاب نیست. اگر روابط پیچیده، تراکنش‌های چندجدولی و گزارش‌گیری رابطه‌ای سنگین دارید، PostgreSQL یا یک پایگاه داده رابطه‌ای می‌تواند انتخاب مناسب‌تری باشد. انتخاب دیتابیس باید بر اساس نیاز واقعی پروژه انجام شود.

## ۱۵. احراز هویت و مجوز دسترسی با Depends

می‌توانیم از `Depends` برای بررسی احراز هویت استفاده کنیم. یک مثال ساده با **API Key**:

```python
from fastapi import Header, HTTPException

# فقط برای نمایش مفهوم است؛ کلید واقعی را در کد قرار ندهید.
import os
API_KEY = os.getenv("API_KEY")
if not API_KEY:
    raise RuntimeError("متغیر محیطی API_KEY را تنظیم کنید")

def verify_api_key(x_api_key: str = Header(...)):
    if x_api_key != API_KEY:
        raise HTTPException(status_code=401, detail="API Key نامعتبر")
    return x_api_key

@app.get("/protected")
def protected_route(api_key: str = Depends(verify_api_key)):
    return {"message": "شما به این مسیر دسترسی دارید"}
```

### تست
ابتدا متغیر محیطی `API_KEY` را تنظیم کنید؛ سپس در `/docs` مسیر `/protected` را باز کرده و همان مقدار را در فیلد `x-api-key` وارد کنید. اگر متغیر تنظیم نشده باشد، برنامه عمداً هنگام اجرا خطا می‌دهد. اگر مقدار اشتباه بدهید، خطای **401** می‌گیرید.

> **هشدار امنیتی:** این نمونه فقط برای یادگیری مفهوم Dependency است. کلید پیش‌فرض را در محیط عملیاتی استفاده نکنید، کلید را در کد یا مخزن Git قرار ندهید، از HTTPS استفاده کنید و برای کاربران واقعی سراغ OAuth2/JWT و ذخیره امن رمز عبور بروید. همچنین `401` برای نبود/نامعتبر بودن اعتبارنامه و `403` برای نداشتن مجوز مناسب است.

---

## ۱۶. ساختاردهی پروژه و جداسازی لایه‌ها

وقتی پروژه بزرگ می‌شود، قرار دادن همه کدها در یک فایل `main.py` نگهداری و تست را دشوار می‌کند. بهتر است مسیرها، مدل‌های ورودی/خروجی، منطق دیتابیس و تنظیمات را جدا کنیم. ساختار زیر یک پیشنهاد آموزشی است؛ اگر MongoDB انتخاب کرده‌اید، به‌جای `models.py` مخصوص SQL می‌توانید فایل‌هایی مانند `mongo.py` یا `repositories.py` داشته باشید:

```text
fastapi_project/
├── app/
│   ├── __init__.py
│   ├── main.py              # ساخت برنامه و ثبت Routerها
│   ├── database.py          # اتصال و Session دیتابیس
│   ├── models.py            # مدل‌های SQLAlchemy (در پروژه SQL)
│   ├── schemas.py           # مدل‌های Pydantic
│   ├── crud.py              # عملیات دسترسی به داده
│   └── routers/
│       ├── __init__.py
│       └── items.py         # مسیرهای مربوط به آیتم‌ها
├── .env
├── .gitignore
└── requirements.txt
```

### مثال: `app/routers/items.py`

```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session
from app.database import get_db
from app.models import DBItem
from app.schemas import ItemCreate, ItemResponse

router = APIRouter(prefix="/items", tags=["items"])

@router.post("/", response_model=ItemResponse)
def create_item(item: ItemCreate, db: Session = Depends(get_db)):
    # ... منطق ایجاد
    pass

@router.get("/", response_model=list[ItemResponse])
def get_items(db: Session = Depends(get_db)):
    return db.query(DBItem).all()
```

### فایل `app/main.py`

```python
from fastapi import FastAPI
from routers import items

app = FastAPI()
app.include_router(items.router)
```

این ساختار باعث می‌شود هر بخش از API در فایل جداگانه باشد و نگهداری پروژه آسان‌تر شود.

---

هد، اما طراحی منظم داده، اعتبارسنجی و محدودیت‌ها همچنان مهم‌اند.

## ۱۷. تست‌نویسی API با pytest

نوشتن API بدون تست شبیه ساختن وسیله‌ای است که قبل از استفاده آن را امتحان نکرده‌ایم. تست کمک می‌کند مطمئن شویم مسیرها، اعتبارسنجی و پاسخ‌ها مطابق انتظار کار می‌کنند.

### ۱۷-۱. نصب ابزار تست

```bash
pip install pytest httpx
```

FastAPI ابزار `TestClient` را برای تست مسیرها ارائه می‌کند و برای استفاده از آن به `httpx` نیاز داریم.

### ۱۷-۲. یک تست ساده

فرض کنید در `main.py` یک مسیر `GET /` دارید که پیام خوشامدگویی برمی‌گرداند. در کنار آن فایل `test_main.py` بسازید:

```python
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_home():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json()["message"]
```

اجرای تست:

```bash
pytest -v
```

در تست‌ها با `assert` نتیجه واقعی را با نتیجه مورد انتظار مقایسه می‌کنیم. برای تست APIهای وابسته به دیتابیس بهتر است از دیتابیس آزمایشی جداگانه استفاده کنید و داده‌های تست را از داده‌های واقعی جدا نگه دارید. همچنین می‌توانید Dependencyها را با `app.dependency_overrides` جایگزین کنید تا تست به دیتابیس اصلی وصل نشود.

### ۱۷-۳. چه چیزهایی را تست کنیم؟

- پاسخ موفق هر مسیر و کد وضعیت آن.
- رفتار مسیر در صورت ارسال داده نامعتبر.
- رفتار زمانی که رکورد وجود ندارد (مثلاً `404`).
- مجوز دسترسی مسیرهای محافظت‌شده.
- عملیات CRUD و حالت‌های مرزی مثل فهرست خالی یا صفحه‌بندی نامعتبر.

---

## ۱۸. آماده‌سازی مقدماتی برای انتشار پروژه

اجرای برنامه روی رایانه شخصی با اجرای آن روی سرور واقعی تفاوت دارد. پیش از انتشار این موارد را بررسی کنید:

1. **تنظیمات محیطی:** آدرس دیتابیس، کلیدها و رمزها را در متغیر محیطی یا Secret Manager نگه دارید؛ آن‌ها را در Git قرار ندهید.
2. **سرور اجرا:** برای توسعه از `fastapi dev` استفاده کنید؛ برای اجرا در محیط عملیاتی از فرمان/تنظیمات متناسب با سرور ASGI و راهنمای نسخه فعلی FastAPI استفاده کنید.
3. **HTTPS:** ارتباط کاربران با API باید در محیط واقعی با HTTPS محافظت شود.
4. **CORS:** فقط مبدأهای موردنیاز فرانت‌اند را در تنظیمات CORS مجاز کنید؛ در محیط واقعی بی‌دلیل همه مبدأها را باز نگذارید.
5. **دیتابیس:** از اطلاعات مهم نسخه پشتیبان بگیرید، دسترسی دیتابیس را محدود کنید و Migrationها را مدیریت کنید.
6. **لاگ و پایش:** خطاها را ثبت کنید، اما رمز عبور، توکن و اطلاعات محرمانه را در لاگ ننویسید.
7. **اعتبارسنجی و مجوز:** اعتبارسنجی ورودی به‌تنهایی جایگزین احراز هویت و بررسی مجوز دسترسی نیست.

این فصل فقط چک‌لیست شروع است؛ استقرار حرفه‌ای، Docker، CI/CD، مدیریت اسرار و پایش سرویس هرکدام موضوع آموزشی جداگانه‌ای هستند.

---

## ۱۹. جمع‌بندی و مسیر پیشنهادی یادگیری

در پایان این خودآموز باید بتوانید:
- یک API ساده با FastAPI بسازید و مسیرها و متدهای HTTP را بشناسید.
- ورودی‌ها را با Pydantic اعتبارسنجی کنید و پاسخ و خطاهای مناسب برگردانید.
- تفاوت پایگاه داده رابطه‌ای و سندگرا را توضیح دهید.
- با SQLite و SQLAlchemy یک API CRUD بسازید.
- با MongoDB و PyMongo Async داده ذخیره و بازیابی کنید.
- از Dependencyها برای مدیریت منابع و کنترل دسترسی استفاده کنید.
- تست‌های پایه برای مسیرهای API بنویسید و ساختار پروژه را منظم کنید.

**ترتیب تمرین پیشنهادی:** ابتدا API بدون دیتابیس را کامل کنید؛ سپس پروژه CRUD را یک بار با SQLite/SQLAlchemy و یک بار با MongoDB پیاده‌سازی کنید. در هر دو نسخه مسیرهای API را تا حد امکان یکسان نگه دارید تا تفاوت مدل ذخیره‌سازی را بهتر درک کنید.

برای ادامه یادگیری، مستندات رسمی FastAPI، SQLAlchemy و MongoDB را در کنار ساخت پروژه‌های کوچک مطالعه کنید.
</div>
