
## Npgsql mappings

In order to send data to/from Postgresql, Npgsql needs to know how to translate the object values in .net to Postgresql representation and vice-versa.

Inside Npgsql, this is done through converters functions which we map to each datatype. Those converter functions are mapped in the NpgsqlTypesHelper class. 

Besides that, Postgresql supports those objects values to be sent/received in text format or in binary format. That's why we have some types which have two converter method: one for text representation and another for binary representation.


### .Net datatype to Postgresql mapping

This mapping is done in `NpgsqlTypesHelper.PrepareDefaultTypeMapping()`

In the case of Json datatype for example, it is similar to text regarding escapes and quoting. So, we will use the same mappers we used for text.

This way, we add the following line:

````
nativeTypeMapping.AddType("json", NpgsqlDbType.Json, DbType.Object, false,
BasicNativeToBackendTypeConverter.StringToTextText,
BasicNativeToBackendTypeConverter.StringToTextBinary);
````

The first parameter specifies the name of the datatype as recognized by the postgresql.
The second parameter is the NpgsqlDbType enum value for this datatype
The third parameter is the DbType enum value. Note that as Json doesn't have a direct mapping to DbType, we use Object 
The fourth parameter specifies if Npgsql should add quotes or not when converting this value. In this specific case, our converter functions will take care of that so we don't need the value to be automatically quoted by Npgsql and thus is pass false here.
Fifth and sixth parameters specify the text and binary representation converters respectively.


### Postgresql mapping to .Net datatype

This mapping is done in the enumerator `TypeInfoList`

As we are handling json datatypes just like text, again we use the text mappers for json.

````
yield return new NpgsqlBackendTypeInfo(0, "json", NpgsqlDbType.Json, DbType.Object, typeof(String),
null,
BasicBackendToNativeTypeConverter.TextBinaryToString);
````

The First parameter is a placeholder value (we always use 0) which will hold the oid value of this type when the user connects for the first time in the server. As there is no guarantee that this value will be the same in future versions of Postgresql, we dynamically fill it when we connect to a server.
The second parameter is the name of the datatype
The third parameter is the NpgsqlDbType enum value of this datatype
The fourth parameter is the DbType enum of this datatype
The fifth parameter is the .Net type this datatype will be mapped to. Note that in the case of Json, we are mapping it to a simple String. But we could map it to a more specialized type. Check NpgsqlInterval, NpgsqlCircle etc for examples of more specific types.
The sixth and seventh parameters are the text and binary converters from postgresql to .Net types. 

On both cases those mappings can be used to implement custom mappings to custom .Net datatypes. You can check examples of custom datatypes mappers by checking some other types like NpgsqlCircle, NpgsqlInterval etc. 


The final thing we have to do is to add the NpgsqlDbType enum member to reflect the new type.

