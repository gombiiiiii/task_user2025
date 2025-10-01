# Backend 2025.10.01

Frontend és Backend az Útvonallal(végpont) van összekapcsolva (url)

Githubról leszedett projektet hogy kell kezelni:
-Github link
-FACTORY
-Alap lekérdezések + tranzakciók

```shell
shell
```

.env szerkesztése

```sql
SQL
```

Laravel felépítés --MIGRÁLÁS--> mysql ben frissíti az adatokat (PHP myadmin felület)

```shell
cd mappa
git clone url
cd projekt
```

.env beállítása

```shell
composer install
php aritsan migrate
```

[Laravel Factory](https://medium.com/@maulanayusupp/how-to-use-factory-with-laravel-a5f45ddd61d)

```shell
php aritsan make:factory UserFactory --model=User
```

**Az importálás legyen a modelben!** `shell use HasFactory; `

**kiegészítések:**

magyar nyelvű adatok: fake('hu_HU')  
válogatunk meglévő adatokból - Factory.php:

factories és seederes mappaában lévők szereksztése

```shell
php artisan migrate:fresh --seed
```

Frissít és feltölti adatokkal

```shell
php artisan make:factory TaskFactory --model=Task
```

Task táblába bele kell tenni a "use HasFactory;" -t és a importálni a modult:
(use Illuminate\Database\Eloquent\Factories\HasFactory;)

TaskFactory -->

```php
'title' => fake('hu_HU')->title(),
'description' => fake()->sentence(),
'end_date' => now(),
'end_date' => fake()->date(),
'user_id' => User::all()->random()->id,
'status' => rand(0,1)
```

DatabaseSeeder -->

```php
Task::factory(10)->create();
```

```shell
php artisan migrate:fresh --seed
```

legyen új tábla categories

task-ban legyen új mező cat_id és legyen összekötve a categories-al

```shell
php artisan make:model Category -a --api
```

Cyetegory:

```php
protected $fillable = [
	'name'
];
```

categories tábla:

```php
$table->string('name');
```

adatbázis SORREND!!
categories tábla nevének szerkesztése ,hogy feljebb kerüljön.

database seederben a task előtt:

```php
Category::factory(10)->create();
```

task-hoz a +fillable:

```php
'category_id',
```

task_user tábla:

```php
$table->foreignId('category_id')->constrained('categories');
```

taskfactory:

```php
'category_id' => Category::all()->random()->id,
```

### REST API

Kérések
GET -> index (visszatér az adattal)
SHOW -> vissza adja/megmutatja az adatot
POST
store -> létrehoz
DELETE
destroy
PUT és PATCH -> Update (részleges módosításhoz)
Postman ()

CetegorController:

    return Category::all();

```shell
php artisan install:api
```

api.php-be:

```php
Route::get('/categories', [CategoryController::class, 'index']);
```

terminálba

```shell
php artisan key:generate
php artisan serve
```

böngészőbe:

```url
http://127.0.0.1:8000/api/categories
```
