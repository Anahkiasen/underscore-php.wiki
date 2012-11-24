**Available methods**

- **Alter a string**
  - [remove](#remove)
  - [repeat](#repeat)
  - [toggle](#toggle)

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
