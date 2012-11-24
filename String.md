**Available methods**

- remove
- repeat
- toggle

-----

## String::remove

Remove one or more parts from a string

    String::remove('foo', 'oo') // Return 'f'
    String::remove('foo bar bis', array('bar', 'foo')) // Returns 'bis'

## String::repeat

Repeat a string X times

    String::repeat('foo', 2) // Returns 'foofoo'

## String::toggle

Toggles a string between two states. Contains a $loose flag on the last argument
to allow the switching of a string that matches neither states

    String::toggle('foo', 'foo', 'bar') // Returns 'bar'
    String::toggle('bis', 'foo', 'bar') // Returns 'foo'
