---
id: ref-aggregate
title: Selvi\Model\Attributes\Aggregate
type: referensi
class: Selvi\Model\Attributes\Aggregate
tags: [model, attribute, aggregate, relasi, group-by]
prerequisites: [model-relasi]
verified: 2026-12-12
applies_to: Selvi 3.x
---

# Referensi: `Selvi\Model\Attributes\Aggregate`

Relasi nilai agregat dari query lain, mis. jumlah anak per induk.

```php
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

## Konstruktor

### `new Aggregate($query, $key, $column, $cast, $serialize, $expression, $ownerKey, $optional)`

| Parameter | Tipe | Default | Keterangan |
|---|---|---|---|
| `$query` | `string` | wajib | nama method statis yang mengembalikan query agregat |
| `$key` | `string` | wajib | kolom penghubung di hasil query agregat |
| `$column` | `string` | wajib | kolom agregat yang diambil |
| `$cast` | `?ICast` | `null` | cast nilai agregat |
| `$serialize` | `?ISerializesCast` | `null` | serializer output |
| `$expression` | `array\|string\|null` | `null` | expression SELECT; string = nama resolver, array = node `SelectNode` |
| `$ownerKey` | `?string` | `null` | kolom join pada tabel model pemilik; `null` = kolom key model |
| `$optional` | `?bool` | `false` | bila `true`, agregat yang tidak terisi dihilangkan dari `toArray()` |

Konstruktor juga mengisi `$name = $column`.

Aturan:

- Method statis dengan nama `$query` wajib ada dan mengembalikan
  `QueryBuilder`.
- Query harus memilih kolom `$key` dan kolom agregat dengan alias `$column`,
  lalu `GROUP BY` kolom `$key`.
- `with('namaProperti')` menambahkan `LEFT JOIN (subquery) alias`.
- Alias nilai mengikuti `{query}__{column}`; pada relasi bertingkat menjadi
  `{prefix}{query}__{column}`.
- Induk tanpa baris anak menghasilkan `null`.
- Bila `$ownerKey` diisi, sisi kiri join memakai kolom itu; bila `null`,
  dipakai kolom key model (`getKeyColumn()`).
- Semua `Aggregate` dengan `$query` yang sama harus memakai `$ownerKey` yang
  sama. Konflik antar-attribute akan melempar `InvalidArgumentException`.
- Dengan `optional: true`, properti agregat yang tidak diinisialisasi
  dihilangkan dari `toArray()`. Tanpa `optional`, properti yang tidak
  terinisialisasi tampil sebagai `null` (atau nilai default properti bila
  diberi initializer).

### Agregat opsional

Properti agregat tidak diinisialisasi saat `with()` tidak meminta relasi itu,
atau saat LEFT JOIN tidak menemukan baris agregat. Tambahkan `optional: true`
bila kunci tersebut harus hilang dari `toArray()` pada kondisi itu:

```php
#[Aggregate('summary_kontak', key: 'id_departemen', column: 'jml_kontak',
    optional: true)]
public ?int $jmlKontak;

public static function summary_kontak(): QueryBuilder {
    return DB::table('kontak')
        ->select(
            'kontak.id_departemen',
            ['COUNT(kontak.id_kontak)', 'jml_kontak'])
        ->group('kontak.id_departemen');
}
```

```php
DepartemenOptionalAgregat::all()->toArray();                    // tanpa kunci "jmlKontak"
DepartemenOptionalAgregat::with('jmlKontak')->all()->toArray(); // "jmlKontak" = 5
```

Contoh ini berasal dari
[tests/03.02-relasi/index.php](../../tests/03.02-relasi/index.php). Perhatikan
bahwa properti tanpa initializer dan tanpa baris agregat (mis. departemen tanpa
kontak) tetap kehilangan kuncinya walau `with()` dipanggil, karena LEFT JOIN
menghasilkan `null`.

### Kolom join pemilik (`ownerKey`)

Isi `ownerKey` bila subquery harus dihubungkan lewat kolom selain key model:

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

Contoh ini berasal dari [tests/03.02-relasi/index.php](../../tests/03.02-relasi/index.php)
(model `DepartemenOwnerKey`).

Join yang dihasilkan:

```sql
LEFT JOIN (
    SELECT departemen.nm_departemen, COUNT(kontak.id_kontak) AS jml_kontak
    FROM kontak
    INNER JOIN departemen ON departemen.id_departemen = kontak.id_departemen
    GROUP BY departemen.nm_departemen
) summary_kontak_per_nama
  ON summary_kontak_per_nama.nm_departemen = departemen.nm_departemen
```

`ownerKey` harus berupa identifier kolom fisik dan divalidasi saat attribute
dibaca. Bila model tidak punya kolom key dan `ownerKey` tidak diisi, query
melempar `InvalidArgumentException`.

## Expression

`expression` membungkus kolom agregat sebelum dipetakan ke properti.

### String: resolver method (disarankan)

String adalah nama **static method public** pada model yang sama. Method
menerima context dan mengembalikan node `SelectNode`.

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

Context yang diterima resolver:

| Key | Isi |
|---|---|
| `alias` | alias hasil, `{prefix}{query}__{column}` |
| `column` | nama kolom agregat `$column` |
| `source` | alias subquery agregat, mis. `summary_kontak` |
| `prefix` | prefix relasi (string kosong pada query utama) |
| `model` | nama kelas model |

Karena `source` berasal dari context, resolver tetap benar saat relasi
bertingkat mengubah alias subquery. Node kolom tanpa `table` dikualifikasi
dengan `source`. Resolver harus `public static` dan mengembalikan array node
dengan key `type`.

### Array node

```php
#[Aggregate('summary_kontak', key: 'id_departemen', column: 'jml_kontak', expression: [
    'type' => 'function',
    'name' => 'COALESCE',
    'arguments' => [
        ['type' => 'column', 'column' => 'jml_kontak'],
        ['type' => 'literal', 'value' => 0],
    ],
])]
public int $jmlKontak = 0;
```

- Node kolom tanpa `table` otomatis memakai alias subquery agregat
  (`summary_kontak`, atau `unit_summary_kontak` saat bertingkat).
- Literal disanitasi Grammar.
- Alias output tetap `{prefix}{query}__{column}`; alias node diabaikan.
- PHP tidak mengizinkan pemanggilan method di argumen attribute, jadi gunakan
  string resolver atau array literal.

### SQL mentah

SQL mentah hanya lewat node `raw`:

```php
#[Aggregate('summary_kontak', key: 'id_departemen', column: 'jml_kontak',
    expression: ['type' => 'raw', 'sql' => 'COALESCE(summary_kontak.jml_kontak, 0)'])]
public int $jmlKontak = 0;
```

`raw` tidak disanitasi dan tidak dikualifikasi otomatis. Untuk relasi
bertingkat, alias subquery berubah sehingga resolver atau array canonical lebih
aman.

## Method instance warisan

| Method | Kembalian |
|---|---|
| `propertyName()` | `string` |
| `propertyType()` | `string` |
| `allowsNull()` | `bool` |
| `getOwner()` | `string` |
| `assign($target, $row)` | `void` — internal hydration, dipanggil `DataObject` |

## Sumber

- [src/Model/Attributes/Aggregate.php](../../src/Model/Attributes/Aggregate.php)
- [src/Database/Builder/DML/ModelQuery.php](../../src/Database/Builder/DML/ModelQuery.php) — `buildWith()`
- [src/Model/Attributes/Aggregate.php](../../src/Model/Attributes/Aggregate.php) — `assign()`
- [src/Data/DataRow.php](../../src/Data/DataRow.php) — pembacaan prefix agregat
- [tests/app/Models/Departemen.php](../../tests/app/Models/Departemen.php) — aplikasi uji
- [tests/03.02-relasi/index.php](../../tests/03.02-relasi/index.php) — model uji `ownerKey`

## Status verifikasi

> Catatan pengujian pada lingkungan tertentu, bukan spesifikasi API. Perilaku
> yang mengikat ada di bagian sebelumnya.

Diuji 12 Desember 2026 lewat `tests/03.02-relasi`:

| Kasus | Hasil |
|---|---|
| `Departemen::with('jmlKontak')->all()` | `5` dan `null` |
| `Kontak::with('unit', ... with('departemen', ... with('jmlKontak')))` | `unit.departemen.jmlKontak` `5` |
| `DepartemenEkspresi` + array `COALESCE(jml_kontak, 0)` | `5` dan `0` |
| `DepartemenResolverEkspresi` + resolver `formatJmlKontak` | `5` dan `0` |
| Resolver agregat pada relasi bertingkat | `unit.departemen.jmlKontak` `5` |
| Relasi ke model anak dengan expression column | subquery mode terbentuk |
| `DepartemenOwnerKey` + `ownerKey: 'nm_departemen'` | `5` dan `5`; join memakai `nm_departemen` |
| Dua `Aggregate` dengan `query` sama dan `ownerKey` berbeda | `InvalidArgumentException` |
| `DepartemenOptionalAgregat` tanpa `with()` | kunci `jmlKontak` hilang |
| `DepartemenOptionalAgregat::with('jmlKontak')` | `5` untuk departemen berisi kontak; kunci hilang untuk hasil `null` |

Belum diuji: `cast`/`serialize` pada `Aggregate`, lebih dari satu kolom agregat,
dan `query` tanpa `GROUP BY`.
