# Layers

`Client <- - -> Controller <-----> Service <-----> Repository <-----> Database`

## Client
tbd

## Controller
Introduced by: NestJS

### Role
* bridge between frontend and backend
* manages the incoming HTTP requests
* decides what service should do the work
* splits up the work into sizable units
* passes the necessary data from the HTTP requests off to the service(s)
* if the work requires multiple services working on multiple things, orchestrates those service calls
* but does not *do* the work

## Service
Introduced by: NestJS

### Role
* receives the data it needs from the controller in order to perform its tasks
* figures out the algorithms/business logic/database calls/etc involved in completing the request
* is generally only concerned with the tasks it has to complete
* not responsible for orchestrating the different service calls
* does the actual work necessary to complete the tasks/request
* returns a response to the controller

## Repository
Introduced by: TypeORM

### Role
* communicates with the database

## Database
tbd

# DTOs and Entities

## Entities
* Entities are used by Services and Repositories. They embody a row in the database. TypeORM's annotations (`@PrimaryGeneratedColumn()`, `@OneToMany(...)`, etc.) can be attached to the properties.
* Services return entities to according Controllers.
```typescript
@Entity()
export class Folder {
    @PrimaryGeneratedColumn()
    id: number;

    @Column()
    name: string;
    ...
}
```

## DTOs
* DTOs represent the data that is returned to the Client.
* DTOs represent the data that is send from Client to the Server.
* They can contain any attributes from the according entity and additional data attributes as well. Some attributes are optional, e.g. an `id` might not be available when the Client wishes to create a new entity.
* Controllers take entities from the services, map them to DTOs and return them as response to the Client.
```typescript
export class FolderDto implements IFolderDto {
    id: number;
    name: string;
    absolutePath: string;
    ...
}
```

## DTO interfaces
* DTO interfaces embody a contract which must be fullfilled by the implementing DTO.
* They are located in the `shared` folder, so that the Client can import them and use them for the result type of HTTP request.
```typescript
export interface IFolderDto {
    id?: number;
    name: string;
    absolutePath: string;
    ...
}
```

Example usage on Client side:
```typescript
loadImage(id: number): Observable<IImageDto> {
    return this.http.get<IImageDto>(`${baseUrl}/image/${id}`);
}
```