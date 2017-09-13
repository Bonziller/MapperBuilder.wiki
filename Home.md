# Mapper Builder
## Description
The Mapper Builder is an API, which creates the DTO's, DAO's and Mapper for your Entities.

## Method explaination
registerClass - 1..n Entities, which need to be mapped.
createDTOs - First Parameter is for creating DTO with getters. Second is create DTO with setters.
             If you dont want any getters and setters, you can just do it without.
withDTOs - List of DTOs, which are already created and need to be used for creating the Mapper.
createDAOs - Need to specify, if you want the CRUD operations only, or some extra methods like "getAll()".
build - The Mapper will be created in your Project Directory under src/mapper. The package "mapper"will be created if it doesn't exist.

Call this, if you want all these files to be created:
`MapperBuilder mapperBuilder = new MapperBuilder();
		mapperBuilder
		.registerClass(TestKlasse.class)
		.createDTOs(null, null)
		.createDAOs(DaoMethodName.CREATE_READ_GETALL_UPDATE_DELETE)
		.build();`

If you dont want to create the DAO's, then simplify it with:
`MapperBuilder mapperBuilder = new MapperBuilder();
		mapperBuilder
		.registerClass(TestKlasse.class)
		.createDTOs(null, null)
		.build();`

The MapperBuilder is highly flexible to your desire, as you can see.
Build only a Mapper with given DTO's? no Problem:
`MapperBuilder mapperBuilder = new MapperBuilder();
		mapperBuilder
		.registerClass(TestKlasse.class)
		.withDTOs(YourDtoList)
		.build();`

Build a Mapper with X Entities and create the DTO-Objects:
`MapperBuilder mapperBuilder = new MapperBuilder();
		mapperBuilder
		.registerClass(YourEntityClassList)
		.createDTOs(null, null)
		.build();`
