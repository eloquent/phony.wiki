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

At the time of writing, *Phony* uses the following strategy when attempting to
instantiate a mock of a class with a `final` constructor:

1. When available, use of [newInstanceWithoutConstructor()] is attempted, if:
    - The PHP version is 5.6 or greater; or
    - The PHP runtime is HHVM; or
    - The class being mocked is neither [internal], nor descended from any
      [internal] class.
2. Instantiation is attempted by unserializing a string that represents an empty
   instance of the class.
3. The original constructor is called, if:
    - The mock is created via [partialMock()]; and
    - [Constructor bypass] is not being used.
4. Finally, the original constructor is called with no arguments. If the
   constructor has no required parameters, this may still succeed.

[internal]: http://php.net/reflectionclass.isinternal
[newinstancewithoutconstructor()]: http://php.net/reflectionclass.newinstancewithoutconstructor

## Problematic internal classes

- [SimpleXMLElement] and [SimpleXMLIterator] can only be mocked via
  [partialMock()] without [constructor bypass], in versions of PHP earlier
  than 5.6. This is because of their `final` constructors.
- [Phar], [PharData], and [PharFileInfo] *can* be mocked, but in versions of PHP
  earlier than 7, their destructors cannot be mocked without causing segfaults.

[phar]: http://php.net/class.phar
[phardata]: http://php.net/class.phardata
[pharfileinfo]: http://php.net/class.pharfileinfo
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
[partialMock()]: http://eloquent-software.com/phony/latest/#facade.partialMock
