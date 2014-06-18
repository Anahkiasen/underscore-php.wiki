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
- **Array slicers**
  - [diff](#diff)
  - [first](#first)
  - [initial](#initial)
  - [last](#last)
  - [rest](#rest)
- **Get from an array**
  - [clean](#clean)
  - [find](#find)
  - [get](#get)
  - [pluck](#pluck)
  - [random](#random)
  - [without](#without)
- **Generate arrays**
  - [range](#range)
  - [repeat](#repeat)
- **Act upon an array**
  - [at](#at)
- **Alter an array**
  - [append](#append)
  - [each](#each)
  - [filter](#filter)
  - [flatten](#flatten)
  - [group](#group)
  - [implode](#implode)
  - [invoke](#invoke)
  - [merge](#merge)
  - [prepend](#prepend)
  - [reject](#reject)
  - [remove](#remove)
  - [removeFirst](#removeFirst)
  - [removeLast](#removeLast)
  - [replaceKeys](#replaceKeys)
  - [replaceValue](#replaceValue)
  - [set](#set)
  - [sort](#sort)
  - [sortKeys](#sortKeys)

**Methods yet to implement**

- exclude
- intersection
- unique

----------

## Informations about an array

<a name='average'></a>
### Arrays::average(array)

Computes the average value of an array

    Arrays::average(array(1, 2, 3)) // Returns 2

<a name='contains'></a>
### Arrays::contains(array, contains)

Check if an item is in an array

    Arrays::contains(array(1, 2, 3), 2) // Returns true

<a name='has'></a>
### Arrays::has(array, key)

Check if a key exists in an array

    Arrays::has(array('foo' => 'bar'), 'foo') // Returns true

<a name='matches'></a>
### Arrays::matches(array, closure)

Check if all items in an array match a truth test

    Arrays::matches(array(1, 2, 3), function($value) {
        return $value % 2 == 0; // Returns false
    });

<a name='matchesAny'></a>
### Arrays::matchesAny(array, closure)

Same than above but returns true if at least one item matches

    Arrays::matchesAny(array(1, 2, 3), function($value) {
        return $value % 2 == 0; // Returns true
    });

<a name='max'></a>
### Arrays::max(array, [closure])

Get the maximum value from an array. A closure can be passed to evaluate the values a certain way

    Arrays::max(array(1, 2, 3)) // Returns 3
    Arrays::max(array(1, 2, 3), function($value) {
      return $value * -1;
    });

<a name='min'></a>
### Arrays::min(array, [closure])

Similar to Arrays::max but for the lowest value

<a name='size'></a>
### Arrays::size(array)

Get the size of an array

    Arrays::size(array(1, 2, 3)) // Returns 3

<a name='sum'></a>
### Arrays::sum(array)

Computes the sum of an array

    Arrays::sum(array(1, 2, 3)) // Returns 6

-----

## Array slicers

<a name='first'></a>
### Arrays::first(array, [take])

Get the first value from an array. You can also specify a number of elements to return

    Arrays::first(array(1, 2, 3)) // Returns 1
    Arrays::first(array(1, 2, 3), 2) // Returns array(1, 2)

<a name='last'></a>
### Arrays::last(array, [take])
#### alias : getLast

Get the last value from an array. You can also specify a number of elements to return

    Arrays::last(array(1, 2, 3)) // Returns 3
    Arrays::last(array(1, 2, 3), 2) // Returns array(2, 3)

<a name='initial'></a>
### Arrays::initial(array, [ignore])

Exclude the last X elements from an array

    Arrays::initial(array(1, 2, 3), 1) // Returns array(1, 2)

<a name='rest'></a>
### Arrays::rest(array, [from])

Exclude the first X elements from an array

    Arrays::rest(array(1, 2, 3), 2) // Returns 3

<a name='diff'></a>
### Arrays::diff(array*)

Computes the difference between multiple arrays

    Arrays::diff(array(1, 2, 3), array(1, 5)) // Returns array(2, 3)

-----

## Get from an array

<a name='find'></a>
### Arrays::find(array, closure)
#### alias : select

Find the first value in an array that passes a truth test

    Arrays::find(array(1, 2, 3), function($value) {
        return $value % 2 == 0; // Returns 2
    });

<a name='get'></a>
### Arrays::get(array, key)

Get a value from an array using dot-notation

    $array = underscore(array('foo' => array('bar' => 'ter')));
    $array->get('foo.bar') // Return 'ter'

<a name='pluck'></a>
### Arrays::pluck(array, column)

Pluck a column from an array

    $array = array(
        array('foo' => 'bar', 'bis' => 'ter'),
        array('foo' => 'bar', 'bis' => 'ter'),
    );
    Arrays::pluck($array, 'foo'); // Returns array('bar', 'bar')

<a name='clean'></a>
### Arrays::clean(array)

Remove all falsy values from an array

    Arrays::clean(array(true, false, 0, 1, 'string', '')) // Returns array(true, 1, 'string')

<a name='random'></a>
### Arrays::random(array)

Get a random value from an array

    Arrays::random(array(1, 2, 3)) // Returns 1, 2 or 3

<a name='without'></a>
### Arrays::without(array, values*)

Returns the array without all instances of the given values

    $array = array('foo', 'foo', 'bar', 'bis', 'ter')
    Arrays::without($array, 'foo', 'bis') // Returns array('bar', 'ter')

-----

## Generate arrays

<a name='range'></a>
### Arrays::range([start], stop, [step])

Generate an array from a range

    Arrays::range(5) // Returns array(1, 2, 3, 4, 5)
    Arrays::range(-2, 2) // Returns array(-2, -1, 0, 1, 2)
    Arrays::range(1, 10, 2) // Returns array(1, 3, 5, 7, 9)

<a name='repeat'></a>
### Arrays::repeat(data, times)

Fill an array with $times times the $data

    Arrays::repeat('foo', 3) // Returns array('foo', 'foo', 'foo')

-----

## Act upon an array

<a name='at'></a>
### Arrays::at(array, closure)

Iterate over an array to execute a callback at each loop

    $multiplier = 3;
    Arrays::at(array(1, 2, 3), function($value) use ($multiplier) {
        echo $value * $multiplier; // Prints out 3, 6, 9
    });

-----

## Alter an array

<a name='append'></a>
### Arrays::append(array, value)

Append a value to an array

    Arrays::append(array(1, 2, 3), 4) // Returns array(1, 2, 3, 4)

<a name='each'></a>
### Arrays::each(array, closure)

Iterate over an array and apply a callback to each value

    Arrays::each(array(1, 2, 3), function($value) {
        return $value * 3; // Return array(3, 6, 9)
    });

<a name='filter'></a>
### Arrays::filter(array, [closure])

Find all values in an array that passes a truth test
If no closure specified, simply cleans the array (see: Arrays::[clean](#clean))

    Arrays::filter(array(1, 2, 3), function($value) {
        return $value % 2 != 0; // Returns array(1, 3)
    });

<a name='flatten'></a>
### Arrays::flatten(array, [separator = .])

Flattens an array to dot notation or with $separator

    $array = array('foo' => array('bar' => array('bis' => 'ter')))
    Arrays::flatten($array) // Returns array('foo.bar.bis' => 'ter')
    Arrays::flatten($array, '/') // Returns array('foo/bar/bis' => 'ter')

<a name='group'></a>
### Arrays::group(array, grouper)

Group an array by the results of a closure
Instead of a closure a property name can be passed to group by it

    Arrays::group(array(1, 2, 3, 4, 5), function($value) {
      return $value % 2 == 0; // Returns array(array(1, 3, 5), array(2, 4))
    })

<a name='invoke'></a>
### Arrays::invoke(array, function)

Invoke a function on all of an array's values

    Arrays::invoke(array('   foo'), 'trim'); // Returns array('foo')

<a name='implode'></a>
### Arrays::implode(array, with)

Implodes an array into a string

    Arrays::implode(array('foo', 'bar'), ', '); // Returns "foo, bar"

<a name='merge'></a>
### Arrays::merge(array*)

Merge on or more arrays together

    Arrays::merge(array(1, 2), array('foo' => 'bar')) // Returns array(1, 2, 'foo' => 'bar')
    Arrays::from(array(1, 2))->merge(array('foo' => 'bar')) // Same thing

<a name='reject'></a>
### Arrays::reject(array, closure)

Find all values in an array that are rejected by a truth test

    Arrays::filter(array(1, 2, 3), function($value) {
        return $value % 2 != 0; // Returns array(2)
    });

<a name='remove'></a>
### Arrays::remove(array, key)

Remove values from arrays using dot notation

    Arrays::remove($articles, '1.author.name') // Will unset $articles[1]['author']['name']
    });

<a name='removeFirst'></a>
### Arrays::removeFirst(array)

Remove the first value from an array

    Arrays::removeFirst(array(1, 2, 3)) // Will return [2, 3]

<a name='removeLast'></a>
### Arrays::removeLast(array)

Remove the last value from an array

    Arrays::removeLast(array(1, 2, 3)) // Will return [1, 2]

<a name='replaceKeys'></a>
### Arrays::replaceKeys(array, keys)

Replace the keys of an array

    Arrays::replaceKeys(['foo' => 'foo', 'bar' => 'bar'], ['newFoo', 'newBar']) // Will return ['newFoo' => 'foo', 'newBar' => 'bar']

<a name='replaceValue'></a>
### Arrays::replaceValue(array, replace, with)

Replace in the array values

    Arrays::replaceValue(array('foo', 'foo', 'bar'), 'foo', 'bar') // Will return ['foo, 'foo', 'foo']

<a name='prepend'></a>
### Arrays::prepend(array, value)

Prepend a value to an array

    Arrays::prepend(array(1, 2, 3), 4) // Returns array(4, 1, 2, 3)

<a name='set'></a>
### Arrays::set(array, key, value)

Set an value in an array using dot notation

    Arrays::set(array(), 'foo.bar', 'bis') // Returns array('foo' => array('bar' => 'bis'))

<a name='sort'></a>
### Arrays::sort(array, [sorter], [direction])
#### alias : sortBy

Sort an array
The second argument can be a closure returning what to sort by, or a property name
The third argument is the direction (asc or desc)

    Arrays::sort(array(5, 3, 1, 2 ,4), null, 'desc') // Returns array(5, 4, 3, 2, 1)
    Arrays::sort($articles, function($article) {
      return $article->name; // Returns article sorted by name
    });
    Arrays::sort($articles, 'author.name', 'desc') // Returns articles sorted by author name, DESC

<a name='sortKeys'></a>
### Arrays::sortKeys(array, [direction])

Sort an array by keys

    Arrays::sortKeys(array('z' => 0, 'b' => 1, 'r' => 2)) // Returns array('b' => 1, 'r' => 2, 'z' => 0)
    Arrays::sortKeys(array('z' => 0, 'b' => 1, 'r' => 2), 'desc') // Returns array('z' => 0, 'r' => 2, 'b' => 1)