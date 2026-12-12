---
id: model-relasi
title: Relasi
type: panduan
tags: [model, relasi, belongs-to, aggregate, eager-loading, join]
prerequisites: [model]
verified: 2026-12-12
applies_to: Selvi 3.x
---

# Relasi

Model memuat relasi secara eksplisit lewat `with()`. Tidak ada lazy loading:
relasi yang tidak diminta tetap `null` (atau hilang dari `toArray()` bila
memakai `optional: true`).

Ada dua jenis relasi:

- **`BelongsTo`** — model ini memiliki foreign key ke model lain.
- **`Aggregate`** — nilai agregat dari query lain (mis. jumlah kontak per
  departemen).

## Jawaban singkat

```php
#[BelongsTo(Departemen::class, foreignKey: 'id_departemen')]
public ?Departemen $departemen;

$kontak = Kontak::with('departemen')->find(1);
$kontak?->departemen?->nmDepartemen;
```

Tanpa `with()`, properti relasi tetap `null`; tidak ada lazy loading.

## Prasyarat

- [Model](01-model.md) sudah dipahami.
- Tabel relasi tersedia.

## 1. Mendefinisikan `BelongsTo`

```php
use Selvi\Model\Attributes\BelongsTo;

#[BelongsTo(Departemen::class, foreignKey: 'id_departemen')]
public ?Departemen $departemen;

#[BelongsTo(Unit::class, foreignKey: 'id_unit')]
public ?Unit $unit;

#[BelongsTo(Profesi::class, foreignKey: 'id_profesi')]
public ?Profesi $profesi;
```

Parameter:

| Parameter | Arti |
|---|---|
| `$model` | kelas model tujuan |
| `$foreignKey` | kolom foreign key di tabel model ini |
| `$ownerKey` | opsional; disimpan tetapi belum dipakai `ModelQuery` (join selalu memakai kolom `key` model tujuan) |
| `$optional` | `true` membuat relasi yang tidak dimuat dihilangkan dari `toArray()` |

### Relasi opsional

Secara default, relasi yang tidak dimuat tetap muncul sebagai `null` di
`toArray()`. Tambahkan `optional: true` bila kunci itu harus hilang saat
relasi tidak diminta:

```php
#[BelongsTo(Departemen::class, foreignKey: 'id_departemen', optional: true)]
public ?Departemen $departemen;
```

```php
KontakOptionalRelasi::find(5)?->toArray();                      // tanpa kunci "departemen"
KontakOptionalRelasi::with('departemen')->find(5)?->toArray();  // memuat "departemen"
```

Contoh diambil dari
[tests/03.02-relasi/index.php](../../tests/03.02-relasi/index.php).

`optional` hanya berlaku saat properti tidak terinisialisasi. Begitu relasi
dimuat lewat `with()`, kunci selalu ada sesuai hasil join.

## 2. Memuat relasi dengan `with()`

```php
$kontak = Kontak::with('departemen')
    ->with('unit')
    ->find(5);

return jsonResponse($kontak?->toArray());
```

Hasil:

```json
{
    "idKontak": 5,
    "nmKontak": "John Doe",
    "idDepartemen": 1,
    "idUnit": 1,
    "idProfesi": 1,
    "createdAt": "2026-10-21 04:46:48",
    "departemen": {
        "idDepartemen": 1,
        "nmDepartemen": "Programmer",
        "jmlKontak": null
    },
    "unit": {
        "idUnit": 1,
        "nmUnit": "Manager",
        "idDepartemen": 1,
        "departemen": null
    },
    "profesi": null
}
```

`profesi` tetap `null` karena tidak diminta. `unit.departemen` juga `null` untuk
alasan yang sama.

Nama relasi adalah **nama properti** yang diberi attribute, bukan nama tabel.

## 3. Relasi bertingkat

```php
$kontak = Kontak::with('unit', fn($builder) => $builder
    ->with('departemen'))
    ->find(5);
```

Hasil `unit.departemen`:

```json
{
    "unit": {
        "idUnit": 1,
        "nmUnit": "Manager",
        "idDepartemen": 1,
        "departemen": {
            "idDepartemen": 1,
            "nmDepartemen": "Programmer",
            "jmlKontak": null
        }
    }
}
```

Closure pada `with()` menerima `WithBuilder` dan bisa memanggil `with()` lagi.

### Relasi ke diri sendiri (`parent`)

Foreign key yang menunjuk ke tabel yang sama juga didukung. Model `Grup` di
[tests/app/Models/Grup.php](../../tests/app/Models/Grup.php) memakai kolom
`parent_id` dan properti `parent` bertipe kelasnya sendiri:

```php
#[Table('grup', 'main')]
class Grup extends Model {

    #[Column('id_grup', key: true)]
    public int $idGrup;

    #[Column('nm_grup')]
    public ?string $nmGrup = null;

    #[Column('parent_id')]
    public ?int $parentId = null;

    #[BelongsTo(Grup::class, foreignKey: 'parent_id')]
    public ?Grup $parent = null;

}
```

Kedalaman dibuka eksplisit; setiap level menambah satu `with()`. Data uji
`Root` (1) → `Anak` (2) → `Cucu` (3):

```php
$grup = Grup::with('parent', fn($builder) => $builder
    ->with('parent'))
    ->find(3);
```

Hasil (dari `GET /03.02-relasi/parent`, sumber
[tests/03.02-relasi/index.php](../../tests/03.02-relasi/index.php)):

```json
{
    "data": {
        "idGrup": 3,
        "nmGrup": "Cucu",
        "parentId": 2,
        "parent": {
            "idGrup": 2,
            "nmGrup": "Anak",
            "parentId": 1,
            "parent": {
                "idGrup": 1,
                "nmGrup": "Root",
                "parentId": null,
                "parent": null
            }
        }
    }
}
```

Tanpa `with()`, `parent` tetap `null` seperti relasi lain. Relasi ini memakai
subquery berprefix (`parent__id_grup`, `parent_parent__id_grup`), sehingga
tidak bentrok walaupun tabelnya sama.

### Model anak dengan expression

Jika model anak punya `Column` dengan `expression`, relasinya dipaksa memakai
subquery. Resolver memakai `source` dari context, sehingga `unit` tetap benar:

```php
use Selvi\Database\Builder\DML\Clauses\SelectNode;

#[Table('unit', 'main')]
class UnitResolverEkspresi extends Model {

    #[Column('id_unit', key: true)]
    public int $idUnit;

    #[Column('nm_unit', expression: 'namaUnit')]
    public ?string $nmUnit;

    public static function namaUnit(array $context): array {
        return SelectNode::function('COALESCE', [
            SelectNode::column($context['column'], $context['source']),
            SelectNode::literal('Tanpa Unit'),
        ]);
    }

}
```

```sql
LEFT JOIN (
    SELECT unit.id_unit AS unit__id_unit,
           COALESCE(unit.nm_unit, 'Tanpa Unit') AS unit__nm_unit
    FROM unit
) unit ON unit.unit__id_unit = kontak.id_unit
```

Hasil `KontakUnitResolverEkspresi::with('unit')->find(5)` memuat
`"unit": {"idUnit": 1, "nmUnit": "Manager"}`. Ini memastikan fungsi tidak
dievaluasi ulang di query luar.

## 4. `Aggregate`

`Aggregate` mengambil satu nilai dari query agregat. Definisinya terdiri dari
attribute dan method statis dengan nama yang sama:

```php
use Selvi\Database\Builder\DML\QueryBuilder;
use Selvi\Database\DB;
use Selvi\Model\Attributes\Aggregate;

#[Aggregate('summary_kontak', key: 'id_departemen', column: 'jml_kontak')]
public ?int $jmlKontak = null;

public static function summary_kontak(): QueryBuilder {
    return DB::table('kontak')
        ->select(
            'kontak.id_departemen',
            ['COUNT(kontak.id_kontak)', 'jml_kontak'])
        ->group('kontak.id_departemen');
}
```

```php
$data = Departemen::with('jmlKontak')->all()->toArray();
```

Hasil:

```json
{
    "data": [
        { "idDepartemen": 1, "nmDepartemen": "Programmer", "jmlKontak": 5 },
        { "idDepartemen": 2, "nmDepartemen": "Programmer", "jmlKontak": null }
    ]
}
```

Kontrak query agregat:

- Method statis harus bernama sama dengan parameter `query`.
- Hasil `SELECT` harus memuat kolom `key` dan kolom agregat dengan alias sama
  dengan parameter `column`.
- Query harus `GROUP BY` kolom `key`.
- `ownerKey` opsional menentukan kolom join pada tabel model pemilik; jika
  tidak diisi, dipakai kolom key model.
- `optional` opsional menghilangkan kunci agregat dari `toArray()` saat
  properti tidak terinisialisasi.

Departemen 2 tidak memiliki kontak, sehingga LEFT JOIN menghasilkan `null`.

### Agregat opsional

Tambahkan `optional: true` bila kunci agregat harus hilang ketika agregat tidak
dimuat atau tidak punya baris hasil:

```php
#[Aggregate('summary_kontak', key: 'id_departemen', column: 'jml_kontak',
    optional: true)]
public ?int $jmlKontak;
```

```php
DepartemenOptionalAgregat::all()->toArray();                    // tanpa kunci "jmlKontak"
DepartemenOptionalAgregat::with('jmlKontak')->all()->toArray(); // "jmlKontak" = 5
```

Contoh diambil dari
[tests/03.02-relasi/index.php](../../tests/03.02-relasi/index.php). Properti
tanpa initializer juga kehilangan kuncinya saat LEFT JOIN menghasilkan `null`
(mis. departemen tanpa kontak), walau `with()` dipanggil.

### Kolom join pemilik (`ownerKey`)

Secara default sisi kiri join memakai kolom key model. Jika subquery harus
dihubungkan lewat kolom lain, isi `ownerKey`:

```php
#[Aggregate('summary_kontak_per_nama', key: 'nm_departemen',
    column: 'jml_kontak', ownerKey: 'nm_departemen')]
public ?int $jmlKontak = null;

public static function summary_kontak_per_nama(): QueryBuilder {
    return DB::table('kontak')
        ->innerJoin('departemen', 'departemen.id_departemen = kontak.id_departemen')
        ->select(
            'departemen.nm_departemen',
            ['COUNT(kontak.id_kontak)', 'jml_kontak'])
        ->group('departemen.nm_departemen');
}
```

Hasil pada data uji: kedua departemen bernama `Programmer` mendapat
`jmlKontak` `5`, karena join memakai `nm_departemen`, bukan primary key.

```json
{
    "data": [
        { "idDepartemen": 1, "nmDepartemen": "Programmer", "jmlKontak": 5 },
        { "idDepartemen": 2, "nmDepartemen": "Programmer", "jmlKontak": 5 }
    ]
}
```

Contoh ini berasal dari [tests/03.02-relasi/index.php](../../tests/03.02-relasi/index.php)
(model `DepartemenOwnerKey`). Semua `Aggregate` dengan `query` yang sama harus
memakai `ownerKey` yang sama; konflik melempar `InvalidArgumentException`.

### Aggregate dengan expression

```php
use Selvi\Database\Builder\DML\Clauses\SelectNode;

#[Aggregate('summary_kontak', key: 'id_departemen', column: 'jml_kontak',
    expression: 'formatJmlKontak')]
public int $jmlKontak = 0;

public static function formatJmlKontak(array $context): array {
    return SelectNode::function('COALESCE', [
        SelectNode::column($context['column'], $context['source']),
        SelectNode::literal(0),
    ]);
}
```

Hasil:

```json
{
    "data": [
        { "idDepartemen": 1, "nmDepartemen": "Programmer", "jmlKontak": 5 },
        { "idDepartemen": 2, "nmDepartemen": "Programmer", "jmlKontak": 0 }
    ]
}
```

Resolver menerima `source` berisi alias subquery agregat (`summary_kontak`,
atau `unit_summary_kontak` saat bertingkat), sehingga tetap benar tanpa
menulis alias manual. Bentuk array node juga didukung; SQL mentah hanya lewat
node `['type' => 'raw', ...]`.

## 5. Agregat di dalam relasi

```php
$kontak = Kontak::with('unit', fn($builder) => $builder
    ->with('departemen', fn($inner) => $inner->with('jmlKontak')))
    ->find(5);
```

Hasil `unit.departemen.jmlKontak` bernilai `5`.

## 6. Melihat daftar relasi

```php
Kontak::relations();            // ['departemen' => BelongsTo, 'unit' => ..., 'profesi' => ...]
Kontak::relation('departemen'); // BelongsTo
Kontak::relation('tidakAda');   // null
```

`relations()` mengembalikan semua properti bertipe `BelongsTo` atau `Aggregate`.

## Referensi API

- [`Model`](../99-referensi/21-model.md) — `with()`, `relations()`,
  `relation()`.
- [`ModelQuery`](../99-referensi/22-model-query.md) — `with()`.
- [`BelongsTo`](../99-referensi/27-belongs-to.md) dan
  [`Aggregate`](../99-referensi/28-aggregate.md).
- [`QueryBuilder`](../99-referensi/16-query-builder.md) — query untuk agregat.

## Kesalahan umum

| Gejala | Penyebab | Perbaikan |
|---|---|---|
| Relasi selalu `null` | tidak memakai `with()` | tambahkan `with('namaRelasi')` |
| `Call to undefined method ...::nama_relasi()` | method agregat tidak ada | buat method statis dengan nama sama seperti `query` |
| `jmlKontak` selalu `null` | alias kolom agregat tidak cocok dengan `column` | samakan alias `SELECT` dengan parameter `column` |
| Relasi bertingkat `null` | closure tidak memanggil `with()` di level anak | tambahkan `with()` pada closure |
| `Column '...' in where clause is ambiguous` | `find()` dijalankan pada query ber-join yang punya kolom senama | pakai versi framework terbaru; `find()` mengualifikasi kolom key dengan tabel |
| `Unknown column` | `foreignKey`/`key` salah | samakan dengan nama kolom sebenarnya |

## Sumber

- [src/Model.php](../../src/Model.php) — `with()`, `relations()`, `relation()`
- [src/Database/Builder/DML/ModelQuery.php](../../src/Database/Builder/DML/ModelQuery.php) — `buildWith()`, alias join
- [src/Model/Attributes/BelongsTo.php](../../src/Model/Attributes/BelongsTo.php) dan `Aggregate.php`
- [tests/app/Models/](../../tests/app/Models) — contoh model
- [tests/app/Models/Grup.php](../../tests/app/Models/Grup.php) — model relasi ke diri sendiri (`parent`)
- [tests/03.02-relasi/index.php](../../tests/03.02-relasi/index.php) — aplikasi uji halaman ini

## Status verifikasi

> Catatan pengujian pada lingkungan tertentu, bukan spesifikasi API. Perilaku
> yang mengikat ada di bagian sebelumnya.

Diuji 12 Desember 2026 lewat `http://localhost:8089/03.02-relasi/`
(MariaDB 10.7.8, PHP 8.4.14):

| Endpoint | Hasil |
|---|---|
| `GET /03.02-relasi/` | `200`, `departemen` dan `unit` terisi; `profesi` `null` |
| `GET /03.02-relasi/aggregate` | `200`, `jmlKontak` `5` dan `null` |
| `GET /03.02-relasi/owner-key` | `200`, `ownerKey` `nm_departemen`, `jmlKontak` `5` dan `5` |
| `GET /03.02-relasi/nested` | `200`, `unit.departemen` terisi |
| `GET /03.02-relasi/nested-aggregate` | `200`, `unit.departemen.jmlKontak` `5` |
| `GET /03.02-relasi/relations` | `200`, tiga nama relasi; `BelongsTo`; `tidakAda` `null` |
| `GET /03.02-relasi/tanpa-relasi` | `200`, semua relasi `null` |
| `GET /03.02-relasi/aggregate-ekspresi` | `200`, array expression, `jmlKontak` `5` dan `0` |
| `GET /03.02-relasi/aggregate-resolver` | `200`, resolver expression, `jmlKontak` `5` dan `0` |
| `GET /03.02-relasi/nested-ekspresi` | `200`, array expression anak, subquery mode |
| `GET /03.02-relasi/nested-resolver` | `200`, resolver expression anak, subquery mode |
| `GET /03.02-relasi/nested-aggregate-resolver` | `200`, resolver agregat bertingkat, `5` |
| `GET /03.02-relasi/parent` | `200`, `Cucu → Anak → Root`; tanpa `with()` relasi `null` |
| `GET /03.02-relasi/optional` | `200`, tanpa `with()` `departemen` hilang; dengan `with()` terisi |
| `GET /03.02-relasi/aggregate-optional` | `200`, tanpa `with()` `jmlKontak` hilang; dengan `with()` `5` |

Belum diuji: `Aggregate` dengan beberapa kolom, dan relasi bertingkat lebih dari
dua level pada model berbeda.
