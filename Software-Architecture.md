We have four layers (which correspond to Python modules):

1. *api* - Provides the rest api using falcon and is responsible for unpacking the json data. This layer calls *service* for any business logic
2. *service* - Combines all other components. It provides the _glue-code_ for the underlying low-level function. Originally this was part of *api*. The reasons for factoring it out are: 
    * Better testability
    * Reduced coupling with the frontend (in this case I mean http by frontend) code
    * This provides a good place to distinguish between different cloud/chain backends in the future
3. *chain_backends* - Provide low-level functions for dealing with different blockchains
4. *clouds* - Provide low-level functions for dealing with different cloud providers
5. *db* - Database abstraction layer using SqlAlchemy

While every component uses the database models from *db* it is encouraged to only call `model.save()` in the *service* layer. This makes it easier to implement atomic updates.

*chain_backends* and *clouds* should work independently from each other. They get integrated in the *service* layer.

![](https://github.com/HewlettPackard/catena/blob/master/doc/Sourcecode%20Components.png)