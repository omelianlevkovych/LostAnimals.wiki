# Challenge overview
Divide the solution into layers to prevent strong-coupling.  
The CQRS should not be used in current solution. Lets imagine it comes from the requirements.  

# Why (reasoning)
The layers give us boundaries and loose coupling.

# Possible solution
Use the Jason Taylor Clean Architecture template without the Mediator and CQRS.  
We still can divide our application by the source files and tests. The source code solution can be layered:
- Domain
- Application
- UI
- maybe an Infrastructure layer above the application layer


# Repositories on top UnitOfWork are not a good idea
https://rob.conery.io/2014/03/04/repositories-and-unitofwork-are-not-a-good-idea/
https://nhibernate.info/doc/patternsandpractices/nhibernate-and-the-unit-of-work-pattern
