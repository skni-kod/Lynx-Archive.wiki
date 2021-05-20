### Base types

Our engine will use many different data types in code. This means we're going to need unified naming for data types.
Due to this we're going to use AbstractPlatformTypes that provide data types that should be constant in length.
Their names also should directly tell how long is given datatype.

```cpp
struct AbstractPlatformTypes
{
	//All basic types used by platform. Please define here all base types we're going to use.

	//~ Unsigned types

	// 8 bit wide unsigned integer
	typedef unsigned char		uint8;
	
	// 16 bit wide unsigned integer
	typedef unsigned short		uint16;
	
	// 32 bit wide unsigned integer
	typedef unsigned int		uint32;
	
	// 64 bit wide unsigned integer
	typedef unsigned long long	uint64;

	//~ Signed types
	// 8 bit wide signed integer
	typedef signed char		int8;

	// 16 bit wide signed integer
	typedef signed short		int16;

	// 32 bit wide signed integer
	typedef signed int		int32;

	// 64 bit wide signed integer
	typedef signed long long	int64;
};
```


