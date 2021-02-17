Some PHP classes can be difficult, if not impossible, to mock. This page lists
classes that may cause issues when mocking with *Phony*.

## Final classes

In general, classes marked as `final` cannot be mocked. However, if the class in
question implements an interface, or extends another class that *can* be mocked,
[proxy mocks] may be a workable solution.

[proxy mocks]: http://eloquent-software.com/phony/latest/#proxy-mocks

## Unsupported classes

Mocking of the following classes is not supported by *Phony*:

- `__PHP_Incomplete_Class`
- `Closure` (because it's `final`)

[constructor bypass]: http://eloquent-software.com/phony/latest/#calling-a-constructor-manually
[partialMock()]: http://eloquent-software.com/phony/latest/#facade.partialMock
