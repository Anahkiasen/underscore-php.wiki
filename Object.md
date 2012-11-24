**Available methods**

- **Informations about an object**
  - [keys](#keys)
  - [methods](#methods)
  - [values](#values)
- **Alter an object**
  - [set](#set)
  - [toJSON](#toJSON)
  - [sort](#sort)
  - [group](#group)

## Informations about an object

<a name='set'></a>
### Object::set(array, key, value)

Set an value in an array using dot notation

    $object = new stdClass;
    Object::set($object, 'foo.bar', 'bis') // $object->foo['bar'] = 'bis'

<a name='keys'></a>
### Object::keys(object)

Get the keys from an object

<a name='values'></a>
### Object::values(object)

Get the values from an object

<a name='methods'></a>
### Object::methods(object)

List all methods of an object

<a name='toJSON'></a>
### Object::toJSON(object)

Converts an object to JSON

    Object::toJSON($article) // Returns {"name":"Article","author":"Maxime",...}

<a name='group'></a>
### Object::group(object, grouper)

Group an array by the results of a closure
Instead of a closure a property name can be passed to group by it

    Object::group($articles, function($value) {
      return $articles->created_at->format('Y'); // Returns articles sorted by creation year
    })

<a name='sort'></a>
### Object::sort(object, [sorter], [direction])

Sort an array
The second argument can be a closure returning what to sort by, or a property name
The third argument is the direction (asc or desc)

    Object::sort($articles, function($article) {
      return $article->name; // Returns article sorted by name
    });
    Object::sort($articles, 'author.name', 'desc') // Returns articles sorted by author name, DESC
