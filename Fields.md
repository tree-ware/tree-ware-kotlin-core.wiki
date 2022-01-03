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
tree-ware supports aliases. An alias names a particular combination of a type and constrains. Fields can use aliases as
their type.

The example above of constrained-strings is a case where there are too many combinations. But there are other cases
where there will not be too many combinations. For example, the number type. In many programming languages, whether the
number has a decimal value or not is part of the type (`int` vs. `float`), the number of bits used to represent the
number is part of the type name (`int8` vs. `int32`, `float` vs. `double`), whether the values are signed or not is part
of the type (`unit` vs `int`). [Protocol Buffers](https://developers.google.com/protocol-buffers/docs/proto?csw=1#scalar)
go even further with two signed types (`int32` vs. `sint32`) with `sint32` optimized for storing negative numbers.
At the opposite end of the spectrum, there are programming languages and encoding formats (JSON) that have only a single
number type for all types of numbers.

So tree-ware has a choice to make for numbers: use separate types with constraints included, or use a single number type
with constraints defined separately. tree-ware chooses the latter and uses pre-defined aliases for user convenience.
Aliases are not yet supported (#85), so it is going to be inconvenient for a while. It will be possible to switch
existing field definitions to aliases once they are available.
