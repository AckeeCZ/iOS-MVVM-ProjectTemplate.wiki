### Entities
There is not much included from this part in our project template for more reasons. Each project has different data model and different needs so here is just a short description how we usually do that.

When there is no requirement for storing objects in local database, we use structs as model objects. Most of our server APIs use JSON of course, so model objects are deserialized from JSON using [Marshal](https://github.com/utahiosmac/Marshal). We prefer Marshal to Codable for historical reasons - Marshal was here long before Codable was introduced, we have nice reactive extensions for it and we just know it well. But it's up to you how you will deserialize objects 🙂

When we need local database we use [Realm Database](https://realm.io/products/realm-database). We gave up with CoreData some time ago and we realized Realm is easier to use and understand for us.

### Services and managers