# Architecture 
This application follows the famous clean Architecture

## Domain Layer 
Trying to follow the Domain Driven Design here

## Application 
### `Repository` vs `IAppDbContext`
Of course Repository is the most generic and enable easier exchange of the data access layer (Maybe `InMemoryDatabase`). However, it is less probable here to do this exchange and thus `IAppDbContext` was chosen for less code. 
#### Results
`Applicaiton` layer is coupled to `DbSet `Interface