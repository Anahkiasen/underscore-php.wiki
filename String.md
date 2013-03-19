**Available methods**

> Note : A lot of those methods are directly taken from Laravel 3's String class (including the incredible mechanics behind the singular/plural methods). Credit goes to [Taylor Otwell](https://github.com/taylorotwell) for them

- **Generate a string**
  - [accord](#accord)
  - [random](#random)
- **Informations about a string**
  - [endsWith](#endsWith)
  - [length](#length)
  - [startsWith](#startsWith)
  - [isIp](#isIp)
  - [isEmail](#isEmail)
  - [isUrl](#isUrl)
- **Fetch from a string**
  - [find](#find)
  - [slice](#slice)
  - [sliceFrom](#sliceFrom)
  - [sliceTo](#sliceTo)
- **Alter a string**
  - [append](#append)
  - [explode](#explode)
  - [limit](#limit)
  - [lower](#lower)
  - [plural](#plural)
  - [prepend](#prepend)
  - [remove](#remove)
  - [repeat](#repeat)
  - [singular](#singular)
  - [title](#title)
  - [toggle](#toggle)
  - [upper](#upper)
  - [words](#words)
- **Case switchers**
  - [toPascalCase](#toPascalCase)
  - [toSnakeCase](#toSnakeCase)
  - [toCamelCase](#toCamelCase)

-----

## Generate a string

<a name='accord'></a>
### String::accord(integer, many, one, [zero])

Creates a string from a number. You can provide a `%d` placeholder to insert the actual count into the final string.

    String(15, '%d articles', '%d article', 'no articles') // Returns '15 articles'
    String(1, '%d articles', '%d article', 'no articles') // Returns '1 article'
    String(0, 'many articles', 'one article', 'no articles') // Returns 'no articles'

<a name='random'></a>
### String::random(length)

Generates a random string

    String::random(10) // Returns 'anFe48cfRc'

-----

## Informations about a string

<a name='endsWith'></a>
### String::endsWith(string, with)

Check if a string ends with another string

    String::endsWith('foobar', 'bar') // Returns true

<a name='length'></a>
### String::length(string)

Returns the length of a string

    String::length('foobar') // Returns 6

<a name='startsWith'></a>
### String::startsWith(string, with)

Check if a string starts with another string

    String::startsWith('foobar', 'foo') // Returns true

<a name='isIp'></a>
### String::isIp(string)

Check if a string is an IP

    String::isIp('192.168.1.1') // Returns true

<a name='isEmail'></a>
### String::isEmail(string)

Check if a string is an email

    String::isEmail('foo@bar.com') // Returns true

<a name='isUrl'></a>
### String::isUrl(string)

Check if a string is an URL

    String::isUrl('http://www.foo.com/') // Returns true

-----

## Fetch from a string

<a name='find'></a>
### String::find(string, find, [caseSensitive], [absolute])

Find one or more needles in one or more haystacks. The third argument makes the search case sensitive, and the fourth argument
if true ensures that all searchs need to match to return a true result

    String::find('foobar', 'oob') // Returns true
    String::find('foobar', array('foo', 'bar')) // Returns true
    String::find(array('foo', 'bar'), 'foo') // Returns true

    String::find('FOOBAR', 'foobar', false) // Returns false

    String::find('foofoo', array('foo', 'bar'), false, true) // Returns false

<a name='slice'></a>
### String::slice(string, slice)

Slice a string with another string

    String::slice('foobar', 'ba') // Returns array('foo', 'bar')

<a name='sliceFrom'></a>
### String::sliceFrom(string, slice)

Slice a string from a particular point

    String::sliceFrom('foobar', 'ob') // Returns 'obar'

<a name='sliceTo'></a>
### String::sliceTo(string, slice)

Slice a string up to a particular point

    String::sliceTo('foobar', 'ob') // Returns 'fo'

-----

## Alter a string

<a name='append'></a>
### String::append(string, with)

Append a string to another string

    String::append('foo', 'bar') // Returns 'foobar'

<a name='explode'></a>
### String::explode(string, with, [limit])

Explodes a string by $with

    String::explode("Joey doesn't share food", ' ') // Returns array('Joey', "doesn't", 'share', 'food')

<a name='limit'></a>
### String::limit(string, limit, [end])

Limits a string to X characters and append something

    String::limit('This is somehow long', 10, '...') // Returns 'This is so...'

<a name='lower'></a>
### String::lower(string)

Converts a string to lowercase

    String::lower('UNDerScoRe') // Returns 'underscore'
    String::lower('ΆΧΙΣΤΗ') // Returns 'άχιστη'

<a name='plural'></a>
### String::plural(string)

Converts a string to plural

    String::plural('child') // Returns 'children'

<a name='prepend'></a>
### String::prepend(string, with)

Prepend a string with another string

    String::prepend('foo', 'bar') // Returns 'barfoo'

<a name='remove'></a>
### String::remove(string, remove)

Remove one or more parts from a string

    String::remove('foo', 'oo') // Return 'f'
    String::remove('foo bar bis', array('bar', 'foo')) // Returns 'bis'

<a name='repeat'></a>
### String::repeat(string, times)

Repeat a string X times

    String::repeat('foo', 2) // Returns 'foofoo'

<a name='singular'></a>
### String::singular(string)

Converts a string to singular

    String::singular('dogs') // Returns 'dog'

<a name='title'></a>
### String::title(string)

Converts a string to title case

    String::title('my little boat') // Returns 'My Little Boat'

<a name='toggle'></a>
### String::toggle(string, first, second, [loose = false])

Toggles a string between two states. Contains a $loose flag on the last argument
to allow the switching of a string that matches neither states

    String::toggle('foo', 'foo', 'bar') // Returns 'bar'
    String::toggle('bis', 'foo', 'bar', true) // Returns 'foo'

<a name='upper'></a>
### String::upper(string)

Converts a string to uppercase

    String::upper('underscore') // Returns 'UNDERSCORE'
    String::upper('άχιστη') // Returns 'ΆΧΙΣΤΗ'

<a name='words'></a>
### String::words(string, limit, [end])

Limits a string to X words and append something

    String::words('This is somehow long', 3, '...') // Returns 'This is somehow...'

-----

## Case switchers

<a name='toPascalCase'></a>
### String::toPascalCase(string, [limit])

Converts a string to PascalCase, or only the first $limit parts

    String::toPascalCase('my_super_class') // Returns 'MySuperClass'
    String::toPascalCase('my_super_class', 2) // Returns 'MySuper_class'

<a name='toSnakeCase'></a>
### String::toSnakeCase(string, [limit])

Converts a string to snake_case, or only the first $limit parts

    String::toSnakeCase('MySuperClass') // Returns 'my_super_class'
    String::toSnakeCase('MySuperClass', 2) // Returns 'my_superClass'

<a name='toCamelCase'></a>
### String::toCamelCase(string, [limit])

Converts a string to CamelCase, or only the first $limit parts

    String::toCamelCase('my_super_class') // Returns 'mySuperClass'
    String::toCamelCase('my_super_class', 2) // Returns 'mySuper_class'

