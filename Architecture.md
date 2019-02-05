# Layers

`Client <- - -> Controller <-----> Service <-----> Repository <-----> Database`

## Client
Angular

## Controller
NestJS

### Role
* manages the incoming HTTP requests
* decides what service should do the work
* splits up the work into sizable units
* passes the necessary data from the HTTP requests off to the service(s)
* if the work requires multiple services working on multiple things, orchestrates those service calls
* but does not *do* the work

## Service
NestJS

### Role
* receives the data it needs from the controller in order to perform its tasks
* figures out the algorithms/business logic/database calls/etc involved in completing the request
* is generally only concerned with the tasks it has to complete
* not responsible for orchestrating the different service calls
* does the actual work necessary to complete the tasks/request
* returns a response to the controller

## Repository
TypeORM

### Role
* communicates with the database

## Database
SQLite

# DTOs and Entities
* DTOs are used by `Client` and `Controller`
* Entities are used by `Service` and `Repository`
* Mapping from DTO <-> Entity in `Controller`
* Mapping from DTO -> JSON in `Controller`, mapping from JSON -> DTO in `Client` (Angular Services)