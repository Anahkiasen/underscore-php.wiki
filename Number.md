**Available methods**

- **Alter a number**
  - [padding](#padding)
  - [paddingLeft](#paddingLeft)
  - [paddingRight](#paddingRight)

-----

## Alter a number

<a name='padding'></a>
### Number::padding(number, padding, direction)

Add 0 padding to a number

    Number::padding(5, 5, STR_PAD_BOTH) // Returns '00500'

<a name='paddingLeft'></a>
### Number::paddingLeft(number, padding)

Add 0 padding to the left of a number

    Number::paddingLeft(5, 5) // Returns '00005'

<a name='paddingRight'></a>
### Number::paddingRight(number, padding)

Add 0 padding to the right of a number

    Number::paddingRight(5, 5) // Returns '50000'