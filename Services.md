# About Services

Services are used to store business logic. Every service must be a subclass of `djservices.BaseService`

# Example

```python
from djservices import BaseService

from .models import Post


class PostService(BaseService):
    model = Post

    def search(self, query):
        return self.model.objects.filter(title__icontains=query)
```

# Service class

`BaseService` class has the following attributes:

* `model` - model using in service logic. This attribute is **required**
* `strategy_class` - A BaseStrategy subclass with mutable functionality. This attribute is **not required**. You can use services without strategies like in previous example

> If you set `strategy_class` attribute, in `BaseService` instance will be awailable `self.strategy` attribute. This attribute is used to work with strategy methods

# Services with strategies

If you use your strategy in your service, in this service you need to define the same interface as in strategy and delegate control to strategy using `self.strategy` attribute

For example, you create a `SearchStrategy` strategy:

```python
from djservices.strategies import BaseStrategy


class SearchStrategy(BaseStrategy):

    def search(self, query):
        return self.model.objects.filter(title__icontains=query)
```

And your service should look like this:

```python
from djservices import BaseService

from .models import Post
from .strategies import SearchStrategy


class PostService(BaseService):
    model = Post
    strategy_class = SearchStrategy

    def search(self, *args, **kwargs):
        return self.strategy.search(*args, **kwargs)
```

# BaseCRUDService

This class is the base for all CRUD services. The subclass of this class should define the following attributes:

* `model` - model service works with
* `strategy_class` - `BaseCRUDStrategy` subclass with CRUD functionality realization

`BaseCRUDService` define the default 5 methods:

* `get_all()` - returns all model entry
* `get_concrete()` - returns a concrete model entry
* `create()` - creates a new model entry
* `change()` - changes a concrete model entry
* `delete()` - deletes a concrete model entry

These methods are delegate control to strategy. To find out what arguments these methods take you can read about [Strategies](https://github.com/artemowkin/dj-services/wiki/Strategies)

# CRUDService

`dj-services` has `CRUDService`. This service subclasses `BaseCRUDService` and works with `FormsCRUDStrategy`. It's simple service with CRUD functionality using forms for validation

`CRUDService` has the following attributes:

* `strategy_class` - by default `FormsCRUDStrategy`. Strategy with CRUD functionality realization using forms to validate data
* `model` - model using in service logic. Inherited from `BaseService`
* `form` - form using to create/change model entries. This attribute is **required**

`CRUDService` inherits 5 methods from `BaseCRUDService`: `get_all()`, `get_concrete()`, `create()`, `change()` and `delete()`. But `FormsCRUDStrategy` defines two more methods:

* `get_create_form()` - returns form instance to create a new model entry
* `get_change_form()` - returns form instance with changing model entry data