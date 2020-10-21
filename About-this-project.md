# What are services and strategies?

This library has two main objects: **servicces** and **strategies**. Services include strategies using composition. Strategies define mutable functionality. Each strategies for the concrete service have the same interface and various realization. And you can change realization just changing strategy using in service. Or you can create a new strategy, define your realization and use it in services.

# How is this project organized?

This project consist of one package: `djservices`. This package has two modules: `base.py` and `strategies.py`

## base.py

This module includes base classes for services and some most used services like `CRUDService`

## strategies.py

This module includes base classes for strategies and most used strategies for some services like `SimpleCRUDStrategy` for `CRUDService`