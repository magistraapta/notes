Compared to array linked list have some weakness especially for searching and inserting. Searching in Linked list is slower compared to array because linked list not provide search by index. Unlike array, linked list need to check one by one. The worst case scenario is if the data is at the tail of the linked list.

| **Operation**           | **Array**                                          | **Linked List**                      | **Explanation**                                                                   |
| ----------------------- | -------------------------------------------------- | ------------------------------------ | --------------------------------------------------------------------------------- |
| **Access by index**     | `O(1)`                                             | `O(n)`                               | Arrays can jump to any item instantly. Linked lists must follow links one by one. |
| **Search (unsorted)**   | `O(n)`                                             | `O(n)`                               | Both need to check each item one by one.                                          |
| **Insert at beginning** | `O(n)` (shift items)                               | `O(1)`                               | Arrays must move everything over. Linked lists just change a pointer.             |
| **Insert at end**       | `O(1)` (if space) <br> `O(n)` (if resizing needed) | `O(n)` <br> `O(1)` with tail pointer | Arrays can be fast unless full. Linked lists are slow unless you store the tail.  |
| **Insert in middle**    | `O(n)`                                             | `O(n)`                               | Both need to find the right spot. Arrays also shift items.                        |
| **Delete at beginning** | `O(n)` (shift items)                               | `O(1)`                               | Arrays need to shift everything. Linked lists just move the head.                 |
| **Delete at end**       | `O(1)`                                             | `O(n)`                               | Arrays just reduce size. Linked lists must find second-last item.                 |
| **Delete in middle**    | `O(n)`                                             | `O(n)`                               | Both must find the item and adjust connections.                                   |
## Define Linked List
To define a linked list you need to create Node data structure. Node is a data structure that contains data and next pointer.

```java
// define a node to store the value
class Node {
	int data;
	Node next;

	public Node(int data, Node next) {
		this.data=data;
		this.next=next;
	}
}
```
# Basic Operation in Linked List

## Insert at the head

## Insert at the tail

