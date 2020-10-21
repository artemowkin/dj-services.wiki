# About Services

Services are used to store business logic. Every service must be a subclass of `djservices.BaseService`

# Example

```python
from djservices import BaseService

from .models import Post


class PostService(BaseService):
    model = Post

    def search(self, query)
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

# CRUDService

`dj-services` has `CRUDService` service. This service has basic CRUD functionality. You can use it if you want to Create/Read/Update/Delete your model entries

`CRUDService` has the following attributes:

* `strategy_class` - by default `SimpleCRUDStrategy`. Strategy with CRUD functionality realization
* `model` - model using in service logic. Inherited from `BaseService`
* `form` - form using to create/change model entries. This attribute is **required**

## About strategies for CRUDService

Every strategy using in CRUDService must have the following methods:

* `get_all` - this method using to get all model entries
* `get_concrete` - this method using to get a concrete model entry
* `create` - this method using to create a new model entry
* `change` - this method using to change a concrete model entry
* `delete` - this method using to delete a concrete model entry
* `get_create_form` - this method returns form to create a new model entry
* `get_change_form` - this method returns form to change a concrete entry

## Methods

`CRUDStrategy` has the following methods:

* `get_all()` - returns `QuerySet` with all model entries
* `get_concrete(pk)` - returns a concrete model entry with `pk`
* `create(data)` - create a new model entry from `data`. `data` must be a dict with model fields and their values. This method uses `form` attribute to validate `data`. Returns a new model entry if `data` is valid. Else returns form with errors
* `change(data, pk)` - change a concrete model entry with `pk` using `data`. `data` is a dict with fields and their new or old values. This method also uses `form` attribute to validate `data`. Returns a changed model entry if `data` is valid. Else returns form with errors
* `delete(pk)` - deletes a concrete model entry with `pk`. Returns nothing
* `get_create_form()` - returns blank form to create a new model entry
* `get_change_form(pk)` - returns form with model entry with `pk` fields data