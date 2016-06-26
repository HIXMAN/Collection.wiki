# Welcome to the Collection wiki!#

This library gives you methods to handle arrays of data.

## How to use Collection class

You can create a Collection by passing an array, a object that implements Collectible interface, a Collection or empty.

Passing an array
``` php
$collection =  new Collection([1,2,3,4,5]);
```

Passing a Collectible instance

``` php
$collectibleInstance = new Arr();
$collection =  new Collection($collectibleInstance);
```

Passing a Collection

``` php
$collection =  new Collection($collection);
```

Empty

``` php
$collection =  new Collection();
```

## Methods available

**Map** method allows you to apply a given function to each collection's items.

``` php
$collection =  new Collection([1,2,3,4]);

$collection->map(function ($value)
{
    return $value+1;
});
```

**Reduce** method allows you to reduce an array to a single value.

``` php
$collection =  new Collection([1,2,3,4]);

$collection->reduce(function ($result,$item)
{
    return $result += $item;
},0);
```

**SortBy** method allows you to sort the collection's items by a given function

``` php
$array = [
    ['age' => 50],
    ['age' => 40],
    ['age' => 20],
    ['age' => 30],
    ['age' => 10],
];

$collection = new Collection($array);

$collection->sortBy(function ($item)
{
    return $item['age'];
});
```

**GroupBy** method allows you to group collection's items by a given function


``` php
$collection = new Collection([1,2,3,4,5,6,7,8,9,10]);

$groups = $collection->groupBy(function ($item)
{
    return ($item%2 == 0)?'even':'odd';
});
```


