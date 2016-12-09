## Array extensions

### Properties:
|Name | Description |
|:--- | :--- |
|**randomItem**| Random item from array. |
|**shuffled**| Shuffled version of array. |
|**average**| Average of all elements in array. |
|**sum**| Sum of all elements in array. |
|**withoutDuplicates**| Array with all duplicates removed from it. |


### Methods:
|Name | Return Type | Description |
|:--- | :---: | :--- |
|**item(at index: Int)**| Element? | Element at the given index if it exists. |
|**firstIndex <Item: Equatable> (of item: Item)**| Int? | First index of a given item in an array. |
|**lastIndex <Item: Equatable> (of item: Item)**| Int? | Last index of element in array. |
|**pop()**| Element? | Remove last element from array and return it. |
|**prepend(_ newElement: Element)**| -- | Insert an element at the beginning of array. |
|**push(_ newElement: Element)**| -- | Insert an element to the end of array. |
|** **|  |  |
|** **|  |  |
|** **|  |  |
|** **|  |  |


|Name | Type | Return Type | Description |
|:--- | :--- | :---: | :--- |
|**average** | Variable | Double | Average of all elements in array |
|**difference(Array)** | Function | -- | Return an array of all items that are in self and not in given array |
|**firstIndex(of Item)** | Function | Int? | Return first index of element in array |
|**indexes(of Item)** | Function | [Int] | Return all indexes of specified item |
|**lastIndex(of Item)** | Function | Int? | Return last index of element in array |
|**pop** | Mutating function | Element? | Remove last item from array and return it |
|**prepend(Item)** | Mutating function | -- | Prepend an element to array |
|**push(Item)** | Mutating function | -- | Append an item to array |
|**randomItem** | Variable | Element | Return random item from array |
|**removeAll(_ Item)** | Mutating function | -- | Remove all instances of an item from array |
|**removeDuplicates()** | Mutating function | -- | Remove duplicates from array |
|**shuffle()** | Mutating function | -- | Shuffle array |
|**shuffled** | Variable | Array | Return shuffled version of array |
|**sum** | Variable | Array | Sum of all elements in the array |
|**uniqueValues** | Variable | Array | Return unique values of array |
