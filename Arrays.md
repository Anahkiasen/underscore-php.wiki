**Available methods**

- **Informations about an array**
  - [average](#average)
  - [contains](#contains)
  - [has](#has)
  - [matches](#matches)
  - [matchesAny](#matchesAny)
  - [max](#max)
  - [min](#min)
  - [size](#size)
  - [sum](#sum)
- **Get from an array**
  - [find](#find)
  - [first](#first)
  - [get](#get)
  - [last](#last)
  - [pluck](#pluck)
- **Act upon an array**
  - [at](#at)
- **Alter an array**
  - [each](#each)
  - [filter](#filter)
  - [invoke](#invoke)
  - [reject](#reject)
  - [toJSON](#toJSON)

**Methods yet to implement**

- reduce
- group
- sort
- shuffle
- exclude
- clean
- flatten
- without
- unique
- merge
- diff
- intersection
- indexOf
- range
- repeat

----------

## Informations about an array

<a name='average'></a>
### Arrays::average

Computes the average value of an array

    Arrays::average(array(1, 2, 3)) // Returns 2

<a name='contains'></a>
### Arrays::contains

Check if an item is in an array

    Arrays::contains(array(1, 2, 3), 2) // Returns true

<a name='has'></a>
### Arrays::has

Check if a key exists in an array

    Arrays::has(array('foo' => 'bar'), 'foo') // Returns true

<a name='matches'></a>
### Arrays::matches

Check if all items in an array match a truth test

    Arrays::matches(array(1, 2, 3), function($value) {
        return $value % 2 == 0; // Returns false
    });

<a name='matchesAny'></a>
### Arrays::matchesAny

Same than above but returns true if at least one item matches

    Arrays::matchesAny(array(1, 2, 3), function($value) {
        return $value % 2 == 0; // Returns true
    });

<a name='max'></a>
### Arrays::max

Get the maximum value from an array. A closure can be passed to evaluate the values a certain way

    Arrays::max(array(1, 2, 3)) // Returns 3
    Arrays::max(array(1, 2, 3), function($value) {
      return $value * -1;
    });

<a name='min'></a>
### Arrays::min

Similar to Arrays::max but for the lowest value

<a name='size'></a>
### Arrays::size

Get the size of an array

    Arrays::size(array(1, 2, 3)) // Returns 3

<a name='sum'></a>
### Arrays::sum

Computes the sum of an array

    Arrays::sum(array(1, 2, 3)) // Returns 6

-----

## Get from an array

<a name='find'></a>
### Arrays::find

Find the first value in an array that passes a truth test

    Arrays::find(array(1, 2, 3), function($value) {
        return $value % 2 == 0; // Returns 2
    });

<a name='first'></a>
### Arrays::first

Get the first value from an array. You can also specify a number of elements to return

    Arrays::first(array(1, 2, 3)) // Returns 1
    Arrays::first(array(1, 2, 3), 2) // Returns array(1, 2)

<a name='last'></a>
### Arrays::last

Get the last value from an array

    Arrays::last(array(1, 2, 3)) // Returns 3

<a name='get'></a>
### Arrays::get

Get a value from an array using dot-notation

    $array = underscore(array('foo' => array('bar' => 'ter')));
    $array->get('foo.bar') // Return 'ter'

<a name='pluck'></a>
### Arrays::pluck

Pluck a column from an array

    $array = array(
        array('foo' => 'bar', 'bis' => 'ter'),
        array('foo' => 'bar', 'bis' => 'ter'),
    );
    Arrays::pluck($array, 'foo'); // Returns array('bar', 'bar')

-----

## Act upon an array

<a name='at'></a>
### Arrays::at

Iterate over an array to execute a callback at each loop

    $multiplier = 3;
    Arrays::at(array(1, 2, 3), function($value) use ($multiplier) {
        echo $value * $multiplier; // Prints out 3, 6, 9
    });

-----

## Alter an array

<a name='each'></a>
### Arrays::each

Iterate over an array and apply a callback to each value

    Arrays::each(array(1, 2, 3), function($value) {
        return $value * 3; // Return array(3, 6, 9)
    });

<a name='filter'></a>
### Arrays::filter

Find all values in an array that passes a truth test

    Arrays::filter(array(1, 2, 3), function($value) {
        return $value % 2 != 0; // Returns array(1, 3)
    });

<a name='reject'></a>
### Arrays::reject

Find all values in an array that are rejected by a truth test

    Arrays::filter(array(1, 2, 3), function($value) {
        return $value % 2 != 0; // Returns array(2)
    });

<a name='invoke'></a>
### Arrays::invoke

Invoke a function on all of an array's values

    Arrays::invoke(array('   foo'), 'trim'); // Returns array('foo')

<a name='toJSON'></a>
### Arrays::toJSON

Converts an array to JSON

    Arrays::toJSON(array(1, 2, 3)) // Returns [1, 2, 3]
