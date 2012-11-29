**Available methods**

- **Informations about an object**
  - [keys](#keys)
  - [methods](#methods)
  - [values](#values)
- **Alter an object**
  - [group](#group)
  - [pluck](#pluck)
  - [remove](#remove)
  - [set](#set)
  - [sort](#sort)
  - [toArray](#toArray)
  - [toJSON](#toJSON)
  - [unpack](#unpack)

## Informations about an object

<a name='keys'></a>
### Object::keys(object)

Get the keys from an object

<a name='values'></a>
### Object::values(object)

Get the values from an object

<a name='methods'></a>
### Object::methods(object)

List all methods of an object

-----

## Alter an object

<a name='set'></a>
### Object::set(array, key, value)

Set an value in an array using dot notation

    $object = new stdClass;
    Object::set($object, 'foo.bar', 'bis') // $object->foo['bar'] = 'bis'

<a name='pluck'></a>
### Object::pluck(object, column)

Pluck a column from an array of objects

    Object::pluck($articles, 'title'); // Returns array('title1', 'title2', ...)

<a name='remove'></a>
### Object::remove(array, key)

Remove attributes from objects using dot notation

    Object::remove($articles, '1.author.name') // Will unset $articles[1]->author->name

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

<a name='toJSON'></a>
### Object::toJSON(object)

Converts an object to JSON

    Object::toJSON($article) // Returns {"name":"Article","author":"Maxime",...}

<a name='toArray'></a>
### Object::toArray(object)

Converts an object to an array

    Object::toArray($article) // Returns array('title' => 'My article', 'content' => ...)

<a name='unpack'></a>
### Object::unpack(object)

Unpack an object's attribute (similar to doing object = object->something) but without
having to know which key to fetch

    $object = (object) array('attributes' => array('name' => 'foo', 'age' => 18))
    $attributes = Object::unpack($object)
