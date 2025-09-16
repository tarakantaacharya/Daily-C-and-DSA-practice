
# **C++ STL Vector Methods**

```cpp
vector<int> vec;  
```

---

### **1. Iteration**

```cpp
for(auto it = vec.begin(); it != vec.end(); it++) {
    cout << *it << " ";
}
```

* Iterates through the vector using **iterator**.
* `begin()` → iterator to first element.
* `end()` → iterator **past the last element**.
* `*it` → dereference iterator to access value.

---

### **2. push\_back**

```cpp
vec.push_back(x);
```

* Adds element `x` to the **end** of the vector.
* **Time complexity:** O(1) amortized.

---

### **3. pop\_back**

```cpp
vec.pop_back();
```

* Removes the **last element**.
* Vector size decreases by 1.

---

### **4. emplace\_back**

```cpp
vec.emplace_back(x);
```

* Constructs element **in place** at the end.
* Avoids extra copy/move for complex objects (like `string`, `pair`).

---

### **5. insert**

```cpp
vec.insert(it, x);
vec.insert(it, n, x);        // insert n copies
vec.insert(it, v.begin(), v.end()); // insert a range
```

* Insert element(s) **before the iterator position `it`**.
* **Time complexity:** O(n) for shifting elements.

---

### **6. emplace**

```cpp
vec.emplace(it, x);
```

* Constructs element **in place** at iterator position `it`.
* Works better for objects than primitive types (avoids copy).

---

### **7. erase**

```cpp
vec.erase(it);
vec.erase(it1, it2);  // remove range [it1, it2)
```

* Removes element(s) at iterator(s).
* **Time complexity:** O(n) for shifting elements after erase.

---

### **8. clear**

```cpp
vec.clear();
```

* Removes **all elements**.
* Vector becomes empty but **capacity remains unchanged**.

---

### **9. at**

```cpp
vec.at(i);
```

* Access element at index `i`.
* **Bounds-checked** → throws `out_of_range` if `i >= size()`.

---

### **10. front & back**

```cpp
vec.front(); // first element
vec.back();  // last element
```

---

### **11. data**

```cpp
vec.data();
```

* Returns **pointer to underlying array**.
* Useful for passing to C-style APIs.

---

### **12. size & empty**

```cpp
vec.size();  // number of elements
vec.empty(); // true if size = 0
```

---

### **13. capacity & resize**

```cpp
vec.capacity();      // allocated memory slots
vec.resize(n);       // resize vector to n elements
vec.reserve(n);      // pre-allocate memory
vec.shrink_to_fit(); // reduce capacity to size
```

---

### **14. begin, end, rbegin, rend**

```cpp
vec.begin();  // iterator to first
vec.end();    // iterator past last
vec.rbegin(); // reverse begin
vec.rend();   // reverse end
```

---

### **15. Algorithms**

```cpp
sort(vec.begin(), vec.end());           // sort ascending
reverse(vec.begin(), vec.end());        // reverse vector
*max_element(vec.begin(), vec.end());   // max value
*min_element(vec.begin(), vec.end());   // min value
accumulate(vec.begin(), vec.end(), 0);  // sum
find(vec.begin(), vec.end(), x);        // iterator to x or vec.end()
```

---

# **C++ STL List Methods**

```cpp
list<int> l;
```

---

### **1. Iteration**

```cpp
for(auto it = l.begin(); it != l.end(); it++) {
    cout << *it << " ";
}
```

* `list` supports **bidirectional iterator** (no random access).

---

### **2. push\_back / push\_front**

```cpp
l.push_back(x);   // add at end
l.push_front(x);  // add at beginning
```

* **O(1)** operation.

---

### **3. pop\_back / pop\_front**

```cpp
l.pop_back();    // remove last element
l.pop_front();   // remove first element
```

* **O(1)** operation.

---

### **4. insert**

```cpp
l.insert(it, x);  // insert x before iterator position
```

* Can also insert multiple elements or a range (similar to vector).
* **Requires iterator.**

---

### **5. erase**

```cpp
l.erase(it);       // remove element at iterator
l.erase(it1, it2); // remove range [it1, it2)
```

* O(1) for single erase (just relinks nodes).

---

### **6. clear**

```cpp
l.clear();
```

* Remove **all elements**.

---

### **7. size**

```cpp
l.size();
```

* Returns number of elements (O(1) in most STL implementations).

---

### **8. sort**

```cpp
l.sort();
```

* Sort the list **in place**.
* Complexity O(n log n).

---

### **9. reverse**

```cpp
l.reverse();
```

* Reverse the list **in place**.

---

### **10. remove / remove\_if**

```cpp
l.remove(x);                   // remove all elements equal to x
l.remove_if([](int val){return val%2==0;});  // remove conditionally
```

* Scans the list (O(n)) and removes matching elements.

---

# **Key Differences: vector vs list**

| Feature                  | vector           | list                        |
| ------------------------ | ---------------- | --------------------------- |
| Memory layout            | contiguous       | non-contiguous              |
| Random access            | O(1)             | O(n)                        |
| Insert/erase middle      | O(n)             | O(1) if iterator known      |
| push\_back / pop\_back   | O(1) amortized   | O(1)                        |
| push\_front / pop\_front | O(n)             | O(1)                        |
| Use case                 | Arrays, indexing | Frequent insertion/deletion |

---

If you want, I can create a **full “STL cheat sheet” diagram** showing **vector vs list vs set vs map methods with time complexity and example usage** — super handy for revision.

Do you want me to make that?
