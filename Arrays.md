**Available methods**

- count
- each
- filter
- find
- get
- invoke
- map
- matches
- matchesAny
- pluck
- reject

----------

### Arrays::get

Get a value from an array using dot-notation

```php
$array = underscore(array('foo' => array('bar' => 'ter')));
$array->get('foo.bar') // Return 'ter'
```

### Arrays::count

Count the number of items in an array

```php
Underscore::count(array(1, 2, 3)) // Returns 3
```

### Arrays::each

Iterate over an array to execute a callback at each loop

```php
$multiplier = 3;
Underscore::each(array(1, 2, 3), function($value) use ($multiplier) {
  echo $value * $multiplier; // Prints out 3, 6, 9
});
```

### Arrays::map

Iterate over an array and apply a callback to each value

```php
Underscore::map(array(1, 2, 3), function($value) {
  return $value * 3; // Return array(3, 6, 9)
});
```

### Arrays::find

Find the first value in an array that passes a truth test

```php
Underscore::find(array(1, 2, 3), function($value) {
  return $value % 2 == 0; // Returns 2
});
```

### Arrays::filter

Find all values in an array that passes a truth test

```php
Underscore::filter(array(1, 2, 3), function($value) {
  return $value % 2 != 0; // Returns array(1, 3)
});
```

### Arrays::reject

Find all values in an array that are rejected by a truth test

```php
Underscore::filter(array(1, 2, 3), function($value) {
  return $value % 2 != 0; // Returns array(2)
});
```

### Arrays::matches

Check if all items in an array match a truth test

```php
Underscore::matches(array(1, 2, 3), function($value) {
  return $value % 2 == 0; // Returns false
});
```

### Arrays::matchesAny

Same than above but returns true if at least one item matches

```php
Underscore::matchesAny(array(1, 2, 3), function($value) {
  return $value % 2 == 0; // Returns true
});
```

### Arrays::invoke

Invoke a function on all of an array's values

```php
Underscore::invoke(array('   foo'), 'trim'); // Returns array('foo')
```

### Arrays::pluck

Pluck a column from an array

```php
$array = array(
  array('foo' => 'bar', 'bis' => 'ter'),
  array('foo' => 'bar', 'bis' => 'ter'),
);
Underscore::pluck($array, 'foo'); // Returns array('bar', 'bar')
```
