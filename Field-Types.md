# Types, Constraints, Aliases

Every field in tree-ware needs to specify a type. The type indicates the set of legal values that a field can have. A
field can also specify constraints that further restricts the set of legal values.

This raises the question: why aren't constraints included in the type? Consider fields with string type. We may want one
field to have string values that are no more than 10 characters. We may want another field to have string values that
are no more than 30 characters. And we may want yet another field to contain strings with only lower case characters and
no more than 40 characters. The variation in possible constraints is too large to create specific string types. Hence,
the need to separate constraints from types.

This raises a question of convenience: what if we need to use the same constraints for a large number of fields? For
example, we may have many name fields in different entities and all the names need the same constraints. For this,
tree-ware supports aliases. An alias names a particular combination of a type and constraints and fields can use aliases
as their type.

The example above of constrained-strings is a case where there are too many combinations. But there are other cases
where there will not be too many combinations. For example, the number type. In many programming languages, whether the
number has a decimal value or not is part of the type (`int` vs. `float`), the number of bits used to represent the
number is part of the type name (`int8` vs. `int32`, `float` vs. `double`), whether the values are signed or not is part
of the type (`unit` vs `int`). [Protocol Buffers](https://developers.google.com/protocol-buffers/docs/proto?csw=1#scalar)
go even further with two signed types (`int32` vs. `sint32`) with `sint32` optimized for storing negative numbers.
At the opposite end of the spectrum, there are programming languages and encoding formats (JSON) that have only a single
number type for all types of numbers.

So tree-ware has a choice to make for numbers: (1) use separate types with constraints included, or (2) use a single
number type with constraints defined separately. With option 2, pre-defined aliases will be needed for user convenience.
Since [aliases are not yet supported](https://github.com/tree-ware/tree-ware-kotlin-core/issues/85), and since aliases
are more verbose than pre-defined types, tree-ware chooses option 1, but with constraints for more esoteric types like
`sint32` in proto buffers.

# Primitive Types

## Boolean

Boolean values. No constraints.

### Language Mappings

| tree-ware | JSON              | Kotlin    |
|-----------|-------------------|-----------|
| `boolean` | `true` or `false` | `Boolean` |

## Unsigned Integers

Fixed size unsigned values. No constraints.

### Language Mappings

| tree-ware | JSON     | Kotlin   |
|-----------|----------|----------|
| `uint8`   | `number` | `UByte`  |
| `uint16`  | `number` | `UShort` |
| `uint32`  | `number` | `UInt`   |
| `uint64`  | `string` | `ULong`  |

## Signed Integers

Fixed size signed values.

### Constraints

| Constraint | Values                        | Default | Description                                                 |
|------------|-------------------------------|---------|-------------------------------------------------------------|
| `negative` | `true` or `false`             | `false` | Whether the values are mostly negative                      |

### Language Mappings

| tree-ware | JSON     | Kotlin  |
|-----------|----------|---------|
| `int8`    | `number` | `Byte`  |
| `int16`   | `number` | `Short` |
| `int32`   | `number` | `Int`   |
| `int64`   | `string` | `Long`  |

## Decimal Numbers

Fixed size decimal values. No constraints.

### Language Mappings

| tree-ware | JSON     | Kotlin   |
|-----------|----------|----------|
| `float`   | `number` | `Float`  |
| `double`  | `number` | `Double` |

## Big Numbers

Arbitrary precision numbers. No constraints.

### Language Mappings

| tree-ware     | JSON     | Kotlin       |
|---------------|----------|--------------|
| `big_integer` | `string` | `BigInteger` |
| `big_decimal` | `string` | `BigDecimal` |

## Timestamp

The number of milliseconds since the Unix Epoch (1970-01-01 UTC). No constraints.

### Language Mappings

| tree-ware   | JSON     | Kotlin  |
|-------------|----------|---------|
| `timestamp` | `string` | `ULong` |

## String

String values.

### Constraints

| Constraint | Values           | Default       | Description                               |
|------------|------------------|---------------|-------------------------------------------|
| `length`   | unsigned integer | No constraint | Maximum string length                     |
| `regex`    | string           | No constraint | Regular expression that values must match |

### Language Mappings

| tree-ware | JSON     | Kotlin   |
|-----------|----------|----------|
| `string`  | `string` | `String` |

## UUID

UUID values. No constraints.

### Language Mappings

| tree-ware | JSON     | Kotlin   |
|-----------|----------|----------|
| `uuid`    | `string` | `String` |

## Blob

Binary data. No constraints.

### Language Mappings

| tree-ware | JSON                     | Kotlin      |
|-----------|--------------------------|-------------|
| `blob`    | base-64 encoded `string` | `ByteArray` |

# Passwords

Two types of passwords are supported: 1-way hashes that cannot be decrypted and 2-way encrypted passwords that can be
decrypted.

## Hasher and Cipher

TODO

## JSON Representation

Unhashed 1-way password:

```json
{
  "unhashed": "<unhashed-value>"
}
```

Hashed 1-way password:

```json
{
  "hashed": "<hashed-value>",
  "hash_version": 1
}
```

Unencrypted 2-way password:

```json
{
  "unencrypted": "<unencrypted-value>"
}
```

Encrypted 2-way password:

```json
{
  "encrypted": "<encrypted-value>"
  "cipher_version": 1
}
```

## Constraints

[Password constraints are not yet supported](https://github.com/tree-ware/tree-ware-kotlin-core/issues/86).

## Language Mappings

| tree-ware      | JSON   | Kotlin              |
|----------------|--------|---------------------|
| `password1way` | `json` | `Password1wayModel` |
| `password2way` | `json` | `Password2wayModel` |

# Aliases

[Aliases are not yet supported](https://github.com/tree-ware/tree-ware-kotlin-core/issues/85)

# Enumerations

TODO

# Associations

TODO

# Compositions

TODO