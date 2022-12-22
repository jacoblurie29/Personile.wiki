# Creating new entities

###### These are just notes for future use

## Backend

1. Create Entity (api)
>* Include relationships (parent entity and parent entity id)
>* Naming: [Entity Name]Entity.cs

2. Create DTO (api)
>* Do not include relationships (only child entities)
>* Naming: [EntityName]Dto.cs

3. Edit DbInitializer.cs (api)
>* Add new test data
>* Refactor old data to match changes

4. Add to PersonileContext.cs (api)
>* Override model builder and give relationships (HasOne, WithMany, OnDelete, etc.)
>* Give access: public DbSet<[EntityName]> [TableName] { get; set; }

5. Refactor MappingExtensions.cs
>* Add new data to be mapped correctly

6. Include new data in context queries
>* Use the LINQ syntax to include the new tables in any queries regarding it in the controllers

7. Migrate new data
>* Delete migrations folder
>* Delete database
>* dotnet ef migrations add [Name] -o Data/Migrations
>* dotnet watch run

## Frontend

1. Add model
>* Field must match the names of the entity props in the backend
>* Do not include parent entities
>* Naming: [entityName].ts
>* Use [Json2Ts](http://json2ts.com/) website converter