# Welcome to the Collection wiki!#

This library gives you methods to handle arrays of data.

## How to use Collection class

You can create a Collection by passing an array, a object that implements Collectible interface, a Collection or empty.

Passing an array
<pre>$collection =  new Collection([1,2,3,4,5]);</pre>

Passing a Collectible instance
<pre>$collectibleInstance = new Arr();
$collection =  new Collection($collectibleInstance);</pre>

Passing a Collection
<pre>$collection =  new Collection($collection);</pre>

Empty
<pre>$collection =  new Collection();</pre>

## Methods available

**Map** method allows you to apply a given function to each collection's items.
<pre>$collection =  new Collection([1,2,3,4]);

$collection->map(function ($value)
{
    return $value+1;
});</pre>

**Reduce** method allows you to reduce an array to a single value.
<pre>$collection =  new Collection([1,2,3,4]);

$collection->reduce(function ($result,$item)
{
    return $result += $item;
},0);</pre>

**SortBy** method allows you to sort the collection's items by a given function
<pre>$array = [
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
});</pre>

**GroupBy** method allows you to group collection's items by a given function

<pre>$collection = new Collection([1,2,3,4,5,6,7,8,9,10]);

$groups = $collection->groupBy(function ($item)
{
    return ($item%2 == 0)?'even':'odd';
});</pre>


