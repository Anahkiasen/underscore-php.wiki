**Available methods**

- **Informations about a string**
  - [startsWith](#startsWith)
  - [endsWith](#endsWith)
- **Fetch from a string**
  - [find](#find)
- **Alter a string**
  - [remove](#remove)
  - [repeat](#repeat)
  - [toggle](#toggle)

-----

## Informations about a string

<a name='startsWith'></a>
### String::startsWith(string, with)

Check if a string starts with another string

    String::startsWith('foobar', 'foo') // Returns true

<a name='endsWith'></a>
### String::endsWith(string, with)

Check if a string ends with another string

    String::endsWith('foobar', 'bar') // Returns true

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

-----

## Alter a string

<a name='remove'></a>
### String::remove(string, remove)

Remove one or more parts from a string

    String::remove('foo', 'oo') // Return 'f'
    String::remove('foo bar bis', array('bar', 'foo')) // Returns 'bis'

<a name='repeat'></a>
### String::repeat(string, times)

Repeat a string X times

    String::repeat('foo', 2) // Returns 'foofoo'

<a name='toggle'></a>
### String::toggle(string, first, second, [loose])

Toggles a string between two states. Contains a $loose flag on the last argument
to allow the switching of a string that matches neither states

    String::toggle('foo', 'foo', 'bar') // Returns 'bar'
    String::toggle('bis', 'foo', 'bar') // Returns 'foo'
