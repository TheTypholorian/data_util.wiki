`net.typho:data_util` is an abstraction layer and library for reading and writing various data formats. 

# Basics

The library revolves around five main interfaces:

## `SerializedData`

Contains raw serialized data, and can be created from a `String`, `byte[]`, `Path`, or `InputStream`. The purpose is to avoid excess boxing of data.
For example, if you're reading the text of a file then giving it to a byte format like NBT or Packet, the string will be converted to a byte array when a raw byte array could have been read directly from the file.

## `DataFormat<V>`

It's exactly what it sounds like. It contains methods for converting between `SerializedData` and `V` (the parsed data), as well as creating `ValueInput` and `ValueOutput` instances for `V`.

There are 6 builtin implementations:
- Json<`Map<String, @Nullable Object>`>
- Toml<`Map<String, @Nullable Object>`>
- XML<`XMLDocument`>
- Properties<`Map<String, String>`>
- NBT<`Map<String, @Nullable Object>`>
- Packets<`byte[]`> (since reading instructions aren't written and depends on both ends having the same codec, the "parsed" object is just a byte array)

## `ValueInput` and `ValueOutput`

Contains methods for reading and writing (respectively) data such as numbers, strings, lists, maps, and optionals.

### Collections

There are two types of lists/maps:
- Dynamic means the size/keys are set by the value. This is used by list/map fields.
- Static means the size/keys are set by the codec. This is used by objects.
This only affects the written value for packets, all other formats write size/keys regardless.

Note that all methods in these classes can only be called once per instance, except for static maps which can be called repeatedly (invocation order does matter for packets). This is used for version values.

### Value Types

Some implementations such as json and nbt that serialize value types have extra functionality. `ValueInput.valueType` is an enum with the entries `NULL`, `BOOLEAN`, `NUMBER`, `STRING`, `ARRAY`, and `MAP`. This can be used to change how the value is read.

Note the difference between the property being null (the type is unknown), and the property being `ValueType.NULL` (the value is null).

`ValueOutput.areTypesWritten` corresponds to `valueType`'s nullability, with true meaning that types will be present.

## `Codec<T>`

Modeled after mojang's codec system.

Contains methods for writing and reading `T` to and from a `ValueInput` and `ValueOutput` instance.

There are builtin codecs, such as `Codec.BOOL`, `Codec.INT`, `Codec.STRING`, `Codec.PATH`, etc.

There are also static methods for creating codecs, such as `Codec.dynamicMap`, `Codec.versioned`, and `Codec.enumCodec`. `Codec.multi` can be used for [`ValueType`](#value-types) behavior.

There are also instance methods, such as `withCondition`, `optional`, `listOf`, and `map`.

Note that all codec methods will return a new codec instance, as codecs are immutable.

### Map Codecs

`MapCodec<T>` extends `Codec<T>`, and is used to define a codec that serializes a *static* map.

### Reflection

A main point of this library is the codec reflection. Call `Codec.reflect` with a `Class<T>` (kotlin users can use the reified method), which will attempt to guess the codecs for each field. It is best to call this with a record class or a kotlin data class, as it calls a constructor rather than the typical approach of creating an uninitialized instance and setting fields.

It checks for the default types (`boolean`, all builtin number types, strings, files, uris, paths, and enums). Lists, Sets, and Maps are also checked for. Jetbrains `@Nullable` annotation and kotlin nullability is also checked.

However, if your field is not a default type (or if you need a custom codec), you need to assign the field a codec instance. `Codec.reflect` has an overload which takes a `Consumer<CodecReflectionConfig<T>>`, where you can set the codecs for fields with the `field` methods.

Java users get the stinky overload which takes a `String` field name and an unchecked `Codec` instance.
Kotlin users get a nice overload taking `KProperty1`, and the `Codec` is checked with type arguments.

**WARNING**: It is never checked that the codec's type matches the field's type (it can't be done without some annoying changes to the `Codec` class), which can lead to some cryptic errors much later. If you are running into odd codec errors, make sure your codec types are correct.

If you don't want a value to be written, make it transient (Java: add the `transient` modifier, Kotlin: add the `@Transient` annotation).

#### Examples

##### Kotlin
```kotlin
data class ExampleObject(
    val exampleArray: List<Int>,
    val otherField: String
) {
    companion object {
        val CODEC = Codec.reflect<ExampleObject> {
            field(ExampleObject::exampleArray, Codec.INT.listOf())
        }
    }
}
```
```kotlin
data class Example(
    val abc: Int,
    val obj: ExampleObject,
    val map: Map<String, String>
) {
    companion object {
        val CODEC = Codec.reflect<Example> {
            field(Example::obj, ExampleObject.CODEC)
            field(Example::map, Codec.dynamicMap(Codec.STRING))
        }
    }
}
```

##### Java
```java
public record ExampleObject(
    List<Integer> exampleArray,
    String otherField
) {
    public static final MapCodec<ExampleObject> CODEC = Codec.reflect(ExampleObject.class, config -> {
        config.field("exampleArray", Codec.INT.listOf());
    });
}
```
```java
public record Example(
    int abc,
    ExampleObject obj,
    Map<String, String> map
) {
    public static final MapCodec<Example> CODEC = Codec.reflect(Example.class, config -> {
        config.field("obj", ExampleObject.CODEC);
    });
}
```