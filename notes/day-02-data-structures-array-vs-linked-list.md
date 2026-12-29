# Day 02 — Data Structures: Array vs Linked List

> BCA 3rd semester, Data Structure (BCA-324) — exam ke liye sabse basic aur sabse zyada poochha jaane wala comparison.

## Simple shabdon mein

**Array** matlab ek hi line mein lage hue dabbe. Har dabbe ka number (index) fix hai, isliye kisi bhi dabbe tak seedha pahuncha ja sakta hai — jaise hostel ke room number se seedha room mil jaata hai.

**Linked List** matlab ek chain. Har dabba (node) sirf agle dabbe ka pata rakhta hai. Beech wale dabbe tak pahunchne ke liye shuru se ek-ek karke chalna padta hai — jaise treasure hunt ke clues.

## Comparison table (exam mein yahi likhna hai)

| Point | Array | Linked List |
|---|---|---|
| Memory | Ek saath, continuous jagah | Alag-alag jagah, pointer se jude |
| Size | Pehle se fix | Runtime par badha/gata sakte hain |
| Access | Index se direct — O(1) | Shuru se traverse — O(n) |
| Insert/Delete (beech mein) | Elements shift karne padte hain — O(n) | Sirf pointer badalna hai — O(1), agar node mil gaya ho |
| Extra memory | Nahi | Har node mein pointer ki extra jagah |

## Chhota code example (Python, chala kar check kiya)

```python
# Array: index se direct access
marks = [80, 75, 90]
print(marks[1])  # 75

# Linked list: har node agle ko point karta hai
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

head = Node(80)
head.next = Node(75)
head.next.next = Node(90)

current = head
while current:
    print(current.data, end=" -> ")
    current = current.next
print("None")
# Output: 80 -> 75 -> 90 -> None
```

## Yaad rakhne wali baat

- Data fix hai aur baar-baar index se dekhna hai → **Array**
- Data badhta-ghatta rehta hai, beech mein insert/delete zyada hai → **Linked List**

Roz ek chhota genuine step. Perfect nahi, consistent. 💪
