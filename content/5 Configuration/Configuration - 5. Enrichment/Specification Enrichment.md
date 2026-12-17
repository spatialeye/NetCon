---
title: Specification Enrichment
description:
permalink:
aliases:
draft: true
date: 2024-10-01
tags:
---
# Specification Enrichment

See also [[../../8 API/Results/Connection Or Path Results/Specification|Specification]].

For each item in the `Specification` field of a connection, you can add attributes from a business collection. These attributes become part of the specification, so that queries and traces can use them.

The `Specification` field is either a list of ids, such as `4637` or `4637, 4638`, or a list of `table.field=value` entries, such as `protection.id=777,diameter.id=7`. Separate ids or entries with `,` or `;`. Every entry names its table. Quote a value that holds a `,` or `;`. NetCon skips the parts that do not fit, such as `4637.0`, or `.id=2` in `protection.id=777,.id=2`, and logs a warning. This is the same format as in NetCon 3.

Earlier versions also accepted `key=value` pairs without a table, such as `type=1033` or `id=4637`. This form still works, but it is obsolete: NetCon logs a warning, and a later version of NetCon will reject it. Each pair becomes an attribute of the specification, such as `Specification->type=1033`. It is enriched from `NetConSpecification <asset_table_name>` when the first field of that collection has the same name as the key.

For example, the specification `4637` can be enriched to `Id=4637, NumberOfMainCores=4`. The specification `protection.id=777,diameter.id=7` can be enriched to `protection {Id=777, Material="HDPE"}, diameter {Id=7, Inner=0.9}`.

The enrichment data is read when the NetConTrace feature source starts, and is stored once.

To configure the enrichment, create a business collection for each specification table:

| Specification value | Business collection |
| --- | --- |
| A list of ids, such as `4637` | `NetConSpecification <asset_table_name>`, where `<asset_table_name>` is the value of the asset table field of the connection |
| An entry, such as `protection.id=777` | `NetConSpecification <table>`, where `<table>` is the table of the entry, such as `NetConSpecification protection` |

The name may also follow an `_` instead of a space, as in `NetConSpecification_protection`. This is how NetCon 3 names these tables. Names match in any case.

The first field of the business collection is the key, often `id`. For an entry, the key has the name of the field in the entry, such as `id` in `protection.id=777`. After the key, there can be one or more other fields. Supported types are text, numbers, date and time, and time span.

## Fields from related business collections

A field of a specification business collection can be a relation to another business collection, as defined in the data model. NetCon follows the relation and adds the visible fields of the related row to the specification, at the place of the relation field. The related fields keep their own names, without a prefix.

* A relation to one row, such as from a cable type to its material, adds the fields of that row.
* A relation to more than one row adds the fields of every row, so a field name can appear more than once in the specification. A query matches when one of them matches.
* A related row can have relations of its own; NetCon follows those too. A row that is already part of the specification is not added again, so a relation back to an earlier row does nothing.

Give the related fields names that differ from the fields of the specification itself, or the two cannot be told apart in a query. Relations are followed only for specification enrichment, not for asset or asset hierarchy enrichment. Following relations reads the related collections when the NetConTrace feature source starts, which makes the start take longer for large collections.

## Example 1


```mermaid
---
title: Specification enrichment for a cable specification
---
erDiagram
  NetConConnection }o--|| NetConSpecification_Cable : has
  NetConConnection {
    Long Id
    String AssetTableName
    Long AssetId
    String CustomAssetId
    String Specification
  }
  NetConSpecification_Cable {
    Long Id
    Boolean InUse
    Int NumberOfMainCores
    Int NumberOfAuxCores
  }

  
```

E_NetConConnection table:

| Id  | AssetTableName | AssetId | ... | Specification |
| --- | -------------- | ------- | --- | ------------- |
| 1   | Cable          | 11      |     | 4637          |
| 4   | Cable          | 44      |     | 2 x 4637      |

NetConSpecification Cable table:

| Id   | InUse | NumberOfMainCores | NumberOfAuxCores | MainCoreDiameter | MainCoreMaterial | AuxCoreDiameter | AuxCoreMaterial |
| ---- | ----- | ----------------- | ---------------- | ---------------- | ---------------- | --------------- | --------------- |
| 4637 | True  | 4                 | 4                | 60               | AL               | 8               | AL              |

The resulting data is stored efficiently, and looks like this:

| Id  | AssetTableName | AssetId | ... | Specification                                                                                                                                        |
| --- | -------------- | ------- | --- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Cable          | 11      |     | [Id 4637, InUse True, NumberOfMainCores 4, NumberOfAuxCores 4, MainCoreDiameter 60, MainCoreMaterial "AL", AuxCoreDiameter 8, AuxCoreMaterial "AL"] |
| 4   | Cable          | 44      |     | [Id 4637, InUse True, NumberOfMainCores 4, NumberOfAuxCores 4, MainCoreDiameter 60, MainCoreMaterial "AL", AuxCoreDiameter 8, AuxCoreMaterial "AL"] |

In [[../../7 NetConQL/NetConQL - Network Connection Query Language|NetConQL]], the properties of a connection can be queried as follows:

	WHERE Specification->Id=4637

or

	STOP Specification->(NumberOfMainCores=4 AND NumberOfAuxCores=4)

or

	BLOCK Specification->MainCoreMaterial="AL*"

## Example 2


```mermaid
---
title: Specification enrichment for gas_pipe protection and diameter
---
erDiagram
  NetConConnection }o--|| NetConSpecification_protection : has
  NetConConnection }o--|| NetConSpecification_diameter : has
  NetConConnection {
    Long Id
    String AssetTableName
    Long AssetId
    String CustomAssetId
    String Specification
  }
  NetConSpecification_protection {
    Long Id
    Boolean InUse
    String Material
  }
  NetConSpecification_diameter {
    long Id
    Boolean InUse
    Double Inner
    Double Outer
  }
  
```

G_NetConConnection table:

| Id  | AssetTableName | AssetId | ... | Specification                   |
| --- | -------------- | ------- | --- | ------------------------------- |
| 2   | GasPipe        | 22      |     | protection.id=777,diameter.id=7 |
| 3   | GasPipe        | 33      |     | protection.id=777,diameter.id=7 |

NetConSpecification protection table:

| Id  | InUse | Material | ... |
| --- | ----- | -------- | --- |
| 777 | True  | HDPE     |     |

NetConSpecification diameter table:

| Id  | InUse | Inner | Outer | ... |
| --- | ----- | ----- | ----- | --- |
| 7   | False | 0.900 | 0.980 |     |

The resulting data is stored efficiently, and looks like this:

| Id  | AssetTableName | AssetId | ... | Specification                                                                                          |
| --- | -------------- | ------- | --- | ------------------------------------------------------------------------------------------------------ |
| 2   | GasPipe        | 22      |     | protection {Id 777, InUse True, Material "HDPE"}, diameter {Id 7, InUse False, Inner 0.9, Outer 0.98}  |
| 3   | GasPipe        | 33      |     | protection {Id 777, InUse True, Material "HDPE"}, diameter {Id 7, InUse False, Inner 0.9, Outer 0.98}  |

In [[../../7 NetConQL/NetConQL - Network Connection Query Language|NetConQL]], the properties of a connection can be queried as follows:

	WHERE Specification->Diameter->Id=7

or

	STOP Specification->Diameter->(Inner>0.5 OR Outer>0.6)

or

	BLOCK Specification->Protection->Material="*PE"

## More than one row

A specification can refer to more than one row, of the same table (`protection.id=777,protection.id=778`) or of different tables (`protection.id=777,diameter.id=7`). How it is kept, and how the API returns it, depends on its form:

| Specification value | Kept as | JSON in the API result |
| --- | --- | --- |
| `protection.id=777,protection.id=778` | one sub-specification per row | `[{"protection":{"Id":777,...}},{"protection":{"Id":778,...}}]` |
| `protection.id=777,diameter.id=7` | one sub-specification per row | `[{"protection":{"Id":777,...}},{"diameter":{"Id":7,...}}]` |
| `4637, 4638` | flat: all ids and enriched fields side by side | `[{"Id":4637},{"Id":4638},{"NumberOfMainCores":4},{"NumberOfMainCores":3},...]` |

Entries name their table, so each row gets its own object. The ids of a plain list belong to the asset table itself and have no table name to group under, so they are kept flat.

A query matches a connection when one of its rows matches, with or without an index:

| Query | Finds connections with |
| --- | --- |
| `Specification->protection->Id=778` | a `protection` row 778, also when they have other rows |
| `Specification->protection->Material="*PE"` | a `protection` row whose material ends in PE |
| `Specification->(protection->Id=777 AND protection->Id=778)` | both `protection` rows 777 and 778 |
| `Specification->(protection->Id=777 AND diameter->Id=7)` | `protection` row 777 and `diameter` row 7 |
| `Specification->protection->(Id=777 AND Material="*PE")` | one `protection` row that is 777 and has a material ending in PE |

A condition in brackets after a table, as in the last line, must be met by one row. Two rows that each meet part of it do not match.

A plain list of ids, such as `4637, 4638`, does not keep its rows apart: the ids and the enriched fields of both rows sit side by side. A query such as `Specification->(NumberOfMainCores=4 AND NumberOfAuxCores=4)` can then match one field from each row. To keep rows apart, use `table.field=value` entries.
