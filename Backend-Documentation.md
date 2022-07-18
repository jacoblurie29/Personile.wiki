## Creating new entities

### Steps:

1. Create Entity (api)
2. Create DTO (api)
3. Edit DbInitializer.cs (api)
4. Add to PersonileContext.cs (api)
5. Refactor MappingExtensions.cs
6. Migrate new data
> * Delete migrations folder
> * Delete database
> * dotnet ef migrations add [Name] -o Data/Migrations
> * dotnet watch run