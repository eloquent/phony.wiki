Some PHP classes can be difficult, if not impossible, to mock. This page lists
classes that may cause issues when mocking with *Phony*.

## Final classes

In general, classes marked as `final` cannot be mocked. However, if the class in
question implements an interface, or extends another class that *can* be mocked,
[proxy mocks] may be a workable solution.

[proxy mocks]: http://eloquent-software.com/phony/latest/#proxy-mocks

## Classes with final constructors

Depending on the version of PHP, classes with `final` constructors can pose
problems, especially if [newInstanceWithoutConstructor()] is not supported.

*Phony* mock classes typically `extend` a mocked class, and provide an empty
constructor that has no side effects. Classes with `final` constructors
interfere with this strategy, and need special treatment.

In order to instantiate a mock of a class with a `final` constructor, *Phony*
(at the time of writing) will attempt the following methods, in this order:

- If PHP 5.6 or greater is available, [newInstanceWithoutConstructor()] is
  always attempted.
- If PHP 5.4 or greater is available, [newInstanceWithoutConstructor()] will
  be attempted **only** if the mocked class is not [internal], and is not a
  descendant of any [internal] class.
- If [newInstanceWithoutConstructor()] fails, or cannot be used, a fake
  serialization string is created, and instantiation is attempted via
  [unserialize()].
- If unserialization fails, and the mock to be created is a [partial mock] that
  is not using [constructor bypass], the original constructor is called with the
  passed arguments.
- If all else fails, the original constructor is called with no arguments. If
  the constructor has no required parameters, this may still succeed.

[internal]: http://php.net/reflectionclass.isinternal
[newinstancewithoutconstructor()]: http://php.net/reflectionclass.newinstancewithoutconstructor
[partial mock]: http://eloquent-software.com/phony/latest/#partial-mocks
[unserialize()]: http://php.net/unserialize

## Problematic internal classes

- [SimpleXMLElement] and [SimpleXMLIterator] can only be mocked via
  [`partialMock()`] without [constructor bypass], in versions of PHP earlier
  than 5.6. This is because of their `final` constructors.
- Mocking [finfo] under HHVM causes warnings once the mock object is garbage
  collected.

[`partialMock()`]: http://eloquent-software.com/phony/latest/#facade.partialMock
[finfo]: http://php.net/finfo
[simplexmlelement]: http://php.net/simplexmlelement
[simplexmliterator]: http://php.net/simplexmliterator

## PHP bugs that prevent mocking

- [DatePeriod] cannot be mocked because of [PHP bug #65672] \(submitted in 2013,
  still open at time of writing)
- [IntlCalendar] and `IntlGregorianCalendar` (undocumented) work fine under PHP
  5, but cannot be mocked under PHP 7.0 because of [PHP bug #72639] \(closed,
  should be fixed in upcoming PHP releases)

[dateperiod]: http://php.net/dateperiod
[intlcalendar]: http://php.net/intlcalendar
[php bug #65672]: https://bugs.php.net/bug.php?id=65672
[php bug #72639]: https://bugs.php.net/bug.php?id=72639

## Unsupported classes

Mocking of the following classes is not supported by *Phony*:

- `__PHP_Incomplete_Class`
- `Closure` (it's `final` under PHP, but not HHVM for some reason)
- `HH\WaitHandle`, `HH\WaitableWaitHandle`, and `HH\ResumableWaitHandle` (they
  seem to have custom instantiation prevention that cannot be bypassed in
  user-land code)

[constructor bypass]: http://eloquent-software.com/phony/latest/#calling-a-constructor-manually
