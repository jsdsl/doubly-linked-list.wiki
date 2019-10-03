## Table of Contents

 - [Structure](#structure)
 - [Documentation](#documentation)
   - [`constructor`](#constructor)
   - [`#getFirst`](#getfirst)
   - [`#getFirstNode`](#getfirstnode)
   - [`#getLast`](#getlast)
   - [`#getLastNode`](#getlastnode)
   - [`#hasNextNode`](#hasnextnode)
   - [`#getNextNode`](#getnextnode)
   - [`#hasPreviousNode`](#haspreviousnode)
   - [`#getPreviousNode`](#getpreviousnode)
   - [`#insertAfter`](#insertafter)
   - [`#insertNodeAfter`](#insertnodeafter)
   - [`#insertBefore`](#insertbefore)
   - [`#insertNodeBefore`](#insertnodebefore)
   - [`#insertFirst`](#insertfirst)
   - [`#insertNodeFirst`](#insertnodefirst)
   - [`#insertLast`](#insertlast)
   - [`#insertNodeLast`](#insertnodelast)
   - [`#removeFirst`](#removefirst)
   - [`#removeFirstNode`](#removefirstnode)
   - [`#removeLast`](#removelast)
   - [`#removeLastNode`](#removelastnode)
   - [`#removeNode`](#removenode)
   - [`#add`](#add)
   - [`#get`](#get)
   - [`#size`](#size)
   - [`#contains`](#contains)
   - [`#isEmpty`](#isempty)
   - [`#remove`](#remove)
   - [`#clear`](#clear)
   - [`#nodeIterator`](#nodeiterator)
   - [`#iterator`](#iterator)
   - [`#shuffle`](#shuffle)
   - [`#toArray`](#toarray)
 - [Non-Public Properties & Methods](#non-public-properties--methods)
   - [`prologue`](#prologue)
   - [`epilogue`](#epilogue)
   - [`#getEpilogueNode`](#getepiloguenode)
   - [`#getPrologueNode`](#getprologuenode)
   - [`#insertBetween`](#insertbetween)
   - [`#insertNodeBetween`](#insertnodebetween)

## Structure

The internal structure of a doubly-linked list consists of elements that have both backward and forward references to the elements before and after them, respectively.

<p align="center">
<img src="https://raw.githubusercontent.com/jsdsl/doubly-linked-list/master/img/forward-backward-references.png" alt="Forward and backwards references example." width="75%">
</p>

In this particular implementation, this is accomplished with a series of nodes, beginning with a special 'prologue' node, and ending with another special node, the 'epilogue' node.

<p align="center">
<img src="https://raw.githubusercontent.com/jsdsl/doubly-linked-list/master/img/prologue-epilogue-nodes.png" alt="Prologue and epilogue nodes example." width="75%">
</p>

The use of these special nodes allows us to avoid having to check preceding and successive node references against `null` or `undefined`, and allows us to easily check the integrity of a list by ensuring that every internal node (i.e. non-special node, i.e. nodes that are not prologue or epilogue nodes) has a proper preceding and successive node reference. With this configuration, I personally find it much easier to ensure that during iteration, you haven't simply 'fallen off the end' of the list, and if you _have_, you know something has definitively gone wrong.

One of the advantages of using any type of linked list is that we can modify the contents of the list in constant O(1) time, rather than the linear O(n) time that would be required to modify a more traditional list-type (such as an [ArrayList](https://github.com/jsdsl/array-list)).

Examples of operations that have superior time-complexities for doubly-linked lists (or singly-linked lists, for that matter) over traditional lists are [`#insertFirst`](#insertfirst), [`#insertAfter`](#insertafter), or [`#removeFirst`](#removefirst).

Of course, this is not always the case. Doubly-linked lists do have their downsides - random access requires linear time rather than the constant time required for your average array. Accessing the <em>k</em>th element of a doubly-linked list will require _k_ iterations.

## Documentation

#### `constructor`

Initializes a new DoublyLinkedList with the specified elements.

**Parameters**:
 - **elements** The elements to add to the list.

```typescript
public constructor(...elements: E[]) { ... }
```

---

#### `#getFirst`

Returns the first element in this list, or undefined if this list is empty.

**Parameters**:
 - _None_

**Returns** The first element in this list, or undefined if this list is empty.

```typescript
public getFirst(): E | undefined { ... }
```

---

#### `#getFirstNode`

Returns the first node in this list, or undefined if this list is empty.

**Parameters**:
 - _None_

**Returns** The first node in this list, or undefined if this list is empty.

```typescript
public getFirstNode(): DoublyLinkedListNode<E> | undefined { ... }
```

---

#### `#getLast`

Returns the last element in this list, or undefined if this list is empty.

**Parameters**:
 - _None_

**Returns** The last element in this list, or undefined if this list is empty.

```typescript
public getLast(): E | undefined { ... }
```

---

#### `#getLastNode`

Returns the last node in this list, or undefined if this list is empty.

**Parameters**:
 - _None_

**Returns** The last node in this list, or undefined if this list is empty.

```typescript
public getLastNode(): DoublyLinkedListNode<E> | undefined { ... }
```

---

#### `#hasNextNode`

Returns true if the provided node has a successive node.

This method will throw an error if an attempt is made to use a node that does belong to this list.

**Parameters**:
 - **node** The node for which to check for a successive node.

**Returns** true if the provided node has a successive node.

```typescript
public hasNextNode(node: DoublyLinkedListNode<E>): boolean { ... }
```

---

#### `#getNextNode`

Returns the successive node of the provided node, or undefined if the provided node has no successive sibling.

This method will throw an error if an attempt is made to use a node that does belong to this list.

**Parameters**:
 - **node** The node for which to retrieve a successive node.

**Returns** The successive node of the provided node, or undefined if the provided node has no successive sibling.

**See** [`DoublyLinkedList#hasNextNode`](#hasnextnode)

```typescript
public getNextNode(node: DoublyLinkedListNode<E>): DoublyLinkedListNode<E> | undefined { ... }
```

---

#### `#hasPreviousNode`

Returns true if the provided node has a preceding node.

This method will throw an error if an attempt is made to use a node that does belong to this list.

**Parameters**:
 - **node** The node for which to check for a preceding node.

**Returns** true if the provided node has a preceding node.

```typescript
public hasPreviousNode(node: DoublyLinkedListNode<E>): boolean { ... }
```

---

#### `#getPreviousNode`

Returns the preceding node of the provided node, or undefined if the provided node has no preceding sibling.

This method will throw an error if an attempt is made to use a node that does belong to this list.

**Parameters**:
 - **node** The node for which to retrieve a preceding node.

**Returns** The preceding node of the provided node, or undefined if the provided node has no preceding sibling.

**See** [`DoublyLinkedList#hasPreviousNode`](#haspreviousnode)

```typescript
public getPreviousNode(node: DoublyLinkedListNode<E>): DoublyLinkedListNode<E> | undefined { ... }
```

---

#### `#insertAfter`

Creates a new node with the provided content and inserts it after the provided node, returning the newly created node.

This method will throw an error if an attempt is made to use a node that does belong to this list.

**Parameters**:
 - **element** The content that the newly created node should contain.
 - **node** The node after which the newly created node should be inserted.

**Returns** The newly created node.

```typescript
public insertAfter(element: E, node: DoublyLinkedListNode<E>): DoublyLinkedListNode<E> { ... }
```

---

#### `#insertNodeAfter`

Inserts the provided node after the specified preceding node, returning the node that was inserted.

This method will throw an error if an attempt is made to use a node that does belong to this list.

**Parameters**:
 - **node** The node that, after this operation, will be situated after the specified preceding node.
 - **afterNode** The node after which the provided node will be inserted.

**Returns** The inserted node.

```typescript
public insertNodeAfter(node: DoublyLinkedListNode<E>, afterNode: DoublyLinkedListNode<E>): DoublyLinkedListNode<E> { ... }
```

---

#### `#insertBefore`

Creates a new node with the provided content and inserts it before the provided node, returning the newly created node.

This method will throw an error if an attempt is made to use a node that does belong to this list.

**Parameters**:
 - **element** The content that the newly created node should contain.
 - **node** The node before which the newly created node should be inserted.

**Returns** The newly created node.

```typescript
public insertBefore(element: E, node: DoublyLinkedListNode<E>): DoublyLinkedListNode<E> { ... }
```

---

#### `#insertNodeBefore`

Inserts the provided node before the specified succeeding node, returning the node that was inserted.

This method will throw an error if an attempt is made to use a node that does belong to this list.

**Parameters**:
 - **node** The node that, after this operation, will be situated before the specified succeeding node.
 - **beforeNode** The node before which the provided node will be inserted.

**Returns** The inserted node.

```typescript
public insertNodeBefore(node: DoublyLinkedListNode<E>, beforeNode: DoublyLinkedListNode<E>): DoublyLinkedListNode<E> { ... }
```

---

#### `#insertFirst`

Creates a new node with the provided content and inserts it at the beginning of the list, returning the newly created node.

**Parameters**:
 - **element** The content that the newly created node should contain.

**Returns** The newly created node.

```typescript
public insertFirst(element: E): DoublyLinkedListNode<E> { ... }
```

---

#### `#insertNodeFirst`

Inserts the provided node at the beginning of the list, returning the node that was inserted.

**Parameters**:
 - **node** The node that, after this operation, will be situated at the beginning of this list.

**Returns** The inserted node.

```typescript
public insertNodeFirst(node: DoublyLinkedListNode<E>): DoublyLinkedListNode<E> { ... }
```

---

#### `#insertLast`

Creates a new node with the provided content and inserts it at the end of the list, returning the newly created node.

**Parameters**:
 - **element** The content that the newly created node should contain.

**Returns** The newly created node.

```typescript
public insertLast(element: E): DoublyLinkedListNode<E> { ... }
```

---

#### `#insertNodeLast`

Inserts the provided node at the end of the list, returning the node that was inserted.

**Parameters**:
 - **node** The node that, after this operation, will be situated at the end of this list.

**Returns** The inserted node.

```typescript
public insertNodeLast(node: DoublyLinkedListNode<E>): DoublyLinkedListNode<E> { ... }
```

---

#### `#removeFirst`

Removes the first node of the list, returning the removed node's contained element.

**Parameters**:
 - _None_

**Returns** The removed node's contained element.

```typescript
public removeFirst(): E | undefined { ... }
```

---

#### `#removeFirstNode`

Removes the first node of the list, returning the removed node.

**Parameters**:
 - _None_

**Returns** The removed node.

```typescript
public removeFirstNode(): DoublyLinkedListNode<E> | undefined { ... }
```

---

#### `#removeLast`

Removes the last node of the list, returning the removed node's contained element.

**Parameters**:
 - _None_

**Returns** The removed node's contained element.

```typescript
public removeLast(): E | undefined { ... }
```

---

#### `#removeLastNode`

Removes the last node of the list, returning the removed node.

**Parameters**:
 - _None_

**Returns** The removed node.

```typescript
public removeLastNode(): DoublyLinkedListNode<E> | undefined { ... }
```

---

#### `#removeNode`

Removes the specified node from the list, returning the removed node.

This method will throw an error if an attempt is made to use a node that does belong to this list.

**Parameters**:
 - **node** The node that should be removed from the list.

**Returns** The removed node.

```typescript
public removeNode(node: DoublyLinkedListNode<E>): DoublyLinkedListNode<E> { ... }
```

---

#### `#add`

Creates a new node with the provided content and inserts it at the end of the list, returning the newly created node.

Note that this is an alias method for [`DoublyLinkedList#insertLast`](#insertlast).

**Parameters**:
 - **element** The content that the newly created node should contain.

**Returns** The newly created node.

**See** [`DoublyLinkedList#insertLast`](#insertlast)

```typescript
public add(element: E): void { ... }
```

---

#### `#get`

Attempts to retrieve the element at the provided index in this list, returning undefined if the provided index is out-of-bounds.

**Parameters**:
 - **index** The index at which to attempt to retrieve an element from this list.

**Returns** The element in this list at the specified index, or undefined if the provided index is out-of-bounds.

```typescript
public get(index: number): E | undefined { ... }
```

---

#### `#size`

Returns the number of elements in this list.

**Parameters**:
 - _None_

**Returns** The number of elements in this list.

```typescript
public size(): number { ... }
```

---

#### `#contains`

Returns true if this list contains the specified search element.

**Parameters**:
 - **searchElement** The element to search this list for.

**Returns** true if this list contains the specified search element.

```typescript
public contains(searchElement: E): boolean { ... }
```

---

#### `#isEmpty`

Returns true if this list contains no items.

**Parameters**:
 - _None_

**Returns** true if this list contains no items.

**See** [`DoublyLinkedList#size`](#see)

```typescript
public isEmpty(): boolean { ... }
```

---

#### `#remove`

Removes the specified element from this list, returning the removed element or undefined if no such element was present in the list.

Note that this method only removes the first instance occurring in this list (when traversing the list from beginning to end), and does NOT remove all instances of the provided element.

**Parameters**:
 - **element** The element to remove from this list.

**Returns** The removed element or undefined if no such element was present in the list.

```typescript
public remove(element: E): E | undefined { ... }
```

---

#### `#clear`

Removes all elements from this list, rendering the list empty.

**Parameters**:
 - _None_

**Returns**: Void.

```typescript
public clear(): void { ... }
```

---

#### `#nodeIterator`

Returns an iterator over the nodes of this list.

**Parameters**:
 - _None_

**Returns** An iterator over the nodes of this list.

```typescript
public nodeIterator(): AbstractIterator<DoublyLinkedListNode<E>> { ... }
```

---

#### `#iterator`

Returns an iterator over the elements of this list.

**Parameters**:
 - _None_

**Returns** An iterator over the elements of this list.

```typescript
public iterator(): AbstractIterator<E> { ... }
```

---

#### `#shuffle`

Randomizes the order of the elements in the list.

**Parameters**:
 - **iterations** The number of times that the list should be shuffled.

**Returns**: Void.

```typescript
public shuffle(iterations: number = 1): void { ... }
```

---

#### `#toArray`

Returns this list represented as an array of its elements.

**Parameters**:
 - _None_

**Returns** This list represented as an array of its elements.

```typescript
public toArray(): E[] { ... }
```

## Non-Public Properties & Methods

#### `prologue`

The 'prologue' node of this list - the node that occurs before all other nodes.

Note that this node is purely used to maintain the internal structure of this list, and cannot be accessed in any way outside of the scope of this class.

```typescript
private prologue: DoublyLinkedListNode<E>;
```

---

#### `epilogue`

The 'epilogue' node of this list - the node that occurs after all other nodes.

Note that this node is purely used to maintain the internal structure of this list, and cannot be accessed in any way outside of the scope of this class.

```typescript
private epilogue: DoublyLinkedListNode<E>;
```

---

#### `#getEpilogueNode`

Returns the epilogue node of this list.

**Parameters**:
 - _None_

**Returns** The epilogue node of this list.

```typescript
protected getEpilogueNode(): DoublyLinkedListNode<E> { ... }
```

---

#### `#getPrologueNode`

Returns the prologue node of this list.

**Parameters**:
 - _None_

**Returns** The prologue node of this list.

```typescript
protected getPrologueNode(): DoublyLinkedListNode<E> { ... }
```

---

#### `#insertBetween`

Creates a new node with the provided content and inserts it between some specified preceding and successive nodes, returning the newly created middle node.

Note that this method will throw an error if, prior to this method's operation, the specified preceding and successive nodes are not adjacent.

**Parameters**:
 - **content** The content that the newly created node should contain.
 - **previousNode** The node that, after this operation, will be situated just before the 'center' node.
 - **nextNode** The node that, after this operation, will be situated just after the 'center' node.

**Returns** The newly created and placed 'center' node.

```typescript
protected insertBetween(content: E, previousNode: DoublyLinkedListNode<E>, nextNode: DoublyLinkedListNode<E>): DoublyLinkedListNode<E> { ... }
```

---

#### `#insertNodeBetween`

Inserts the provided node between some specified preceding and successive nodes, returning the middle node.

Note that this method will throw an error if, prior to this method's operation, the specified preceding and successive nodes are not adjacent, or if the provided 'center' node already has sibling nodes.

**Parameters**:
 - **centerNode** The node that, after this operation, will be situated between the preceding and successive nodes.
 - **previousNode** The node that, after this operation, will be situated just before the 'center' node.
 - **nextNode** The node that, after this operation, will be situated just after the 'center' node.

**Returns** The newly placed 'center' node.

```typescript
protected insertNodeBetween(centerNode: DoublyLinkedListNode<E>, previousNode: DoublyLinkedListNode<E>, nextNode: DoublyLinkedListNode<E>): DoublyLinkedListNode<E> { ... }
```