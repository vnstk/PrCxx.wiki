The full C++ definitions are not easily readable.  These C declaration equivalents of the underlying storage structs provide a _rough but immediately comprehensible_ approximation; in particular, they clearly demarcate stack versus heap storage.  Notes:
* In most cases, padding fields are omitted for clarity.
* Fields which only occur in some cases, such as allocator or policy pointers, are also omitted.
* Where possible, original field names are retained.

***

# Containers
## `std::vector<T>`
The fields of `struct onStack` all point to places within a single contiguous chunk of heap storage.
```
struct onStack {
	T *_start;  //"front"
	T *_finish; //"back"
	T *_endOfStorage;
};
struct onStack x;      //<---  std::vector<T>           x;
```
; and corresponding iterator,
```
struct iter {
	T *_current;
};
struct iter xit;       //<---- std::vector<T>::iterator xit;
```
The "insert" iterators point not to a particular element, but really to the entire vector.
```
struct ins_iter {
	struct onStack *_container;
};
struct ins_iter xfinsit;  //<---- std::vector<T>::front_insert_iterator xfinsit;
struct ins_iter xbinsit;  //<---- std::vector<T>::back_insert_iterator  xbinsit
```

### `std::vector<bool>`
A specialization of `std::vector<T>`.
```
struct node {
	unsigned long *_p;
	int            _offset; // Intranode offset.
};
struct onStack {
	struct node    _start;
	struct node    _finish;
	unsigned long *_end_of_storage;
};
struct onStack x;      //<---  std::vector<bool>           x;
```
; and corresponding iterator,
```
struct node xit;       //<---  std::vector<bool>::iterator xit;
```


## `std::deque<T>`
```
union chunk {
	unsigned char _bytes[512];
	T             _objects[N]; // N = MIN(1, 512 / sizeof(T))
};
struct chunkHandle {
	T             *_cur;   // In range [_first,_last)  // Suffices, for T access.
	T             *_first; // Always *(_chunk)
	T             *_last;  // Always (_first + 512)
	struct chunk **_chunk; // Does not point to a chunk directly.
};
struct onStack {
	struct chunk     **_chunks; // Dyn.alloc. array of at least 8 chunk pointers.
	size_t             _chunksCount;
	struct chunkHandle _start;  // "front"
	struct chunkHandle _finish; // "back"
};
struct onStack x;         //<---  std::deque<T>           x;
```
; and corresponding iterator,
```
struct chunkHandle xit;   //<---- std::deque<T>::iterator xit
```

## `std::list<T>`
```
struct node {
	struct node *_next;
	struct node *_prev;
	T            _payload;
};
struct onStack {
	struct node *_tail; //"front"
	struct node *_head; //"back"
	size_t       _nodesCount;
};
struct onStack x;      //<---  std::list<T>            x;
```
; and corresponding iterator,
```
struct iter {
	struct node *_node;
};
struct iter xit;       //<----  std::list<T>::iterator xit
```

## `std::forward_list<T>`
```
struct node {
	struct node *_next;
	padding_t    _padding__ifAny;
	T            _payload;
};
struct onStack {
	struct node *_tail; //"front"
};
struct onStack x;      //<---  std::forward_list<T>          x;
```
; and corresponding iterator,
```
struct iter {
	struct node *_node;
};
struct iter xit;      //<---  std::forward_list<T>::iterator xit
```

## `std::map<K,V>`
Yup, it's a red-black tree.
```
struct node {
	unsigned int _color; // Always 0x0 or 0x1
	struct node *_parent;
	struct node *_left;
	struct node *_right;
	K            _payload_first;
	V            _payload_second;
};
struct onStack {
	padding_t    _padding__ifAny;
	unsigned int _colorOf_root;
	struct node *_root;
	struct node *_leftmost;  //"front"
	struct node *_rightmost; //"back"
	size_t       _nodesCount;
};
struct onStack x;      //<---  std::map<K,V>          x;
```
; and corresponding iterator,
```
struct iter {
{
	struct node *_node;
};
struct iter xit;      //<---  std::map<K,V>::iterator xit
```

## `std::set<T>`
Almost exactly same as `std::map<K,V>`; only difference is, instead of
```
	K            _payload_first;
	V            _payload_second;
```
here you just have
```
	T            _payload;
```


## `std::unordered_map<K,V>`
A linked list of nodes; a bucket is just a pointer to a node.
```
struct node {
	struct storage {
		struct __data {
			K            _payload_first;
			V            _payload_second;
		};
	};
	long         _hash_code; // If the associated traits says to cache hash codes.
	struct node *_nxt;
};
struct onStack {
	struct {
		struct node *_nxt;
	}             _before_begin;
	size_t        _bucket_count;
	size_t        _element_count;
	struct node  *_single_bucket; // NULL if _bucket_count != 1, natch.
	struct node **_buckets; // Dynamically allocated array of pointers.
};
struct onStack x;      //<---  std::unordered_map<K,V>          x;
```
; and corresponding iterator,
```
struct iter {
{
	struct node *_node;
};
struct iter xit;      //<---  std::unordered_map<K,V>::iterator xit
```

## `std::unordered_set<T>`
Almost exactly same as `std::unordered_map<K,V>`; only difference is, instead of
```
			K            _payload_first;
			V            _payload_second;
```
here you just have
```
			T            _payload;
```


***

# Not-Quite-Containers

## `std::basic_string<CharT>`
A.k.a. `std::`_???_`string`; where _???_ Is "" or "`w`" or "`u8`" or "`u16`" or "`u32`".
```
struct onStack {
	CharT *_p; //If points to within _localBuf, you've got Small Object Optimization!
	size_t _stringLength;
	union {
		CharT  _localBuf[N]; // N = (sizeof(onStack) - 2*WORD_SIZE) / sizeof(CharT)
		size_t _allocatedCapacity;
	};
};
struct onStack x;      //<---  std::???string          x;
```
; and corresponding iterator,
```
struct iter {
	CharT *_current;
};
struct iter xit;      //<---  std::???string::iterator xit
```

## `std::basic_string_view<CharT>`
A.k.a. `std::`_???_`string_view`; where _???_ Is "" or "`w`" or "`u8`" or "`u16`" or "`u32`".
```
struct onStack {
	string_onStack *_str;
	size_t          _len; //A count of characters, not bytes.
};
```
; and corresponding iterator,
```
CharT *xit;         //<---  std::???string_view::iterator xit
```

## `std::array<T,N>`
Of course it's just like a C array: it _is_ a C array!
```
struct onStack {
	T _elems[N];
};
struct onStack x;      //<---  std::array<T,N>           x;
```
; and corresponding iterator,
```
T *xit;                //<---  std::array<T,N>::iterator xit
```

## `std::bitset<M>`
```
struct onStack {
	unsigned long _words[M]; // Max # elements is (M / sizeof unsigned long).
};
struct onStack x;      //<---  std::bitset<M>           x;
```
There are no `std::bitset` iterators, since iterators are ultimately pointers, and pointers can only point to a particular byte --- not to a particular bit within a particular byte!  If you want an iterable sequence of binary-valued elements, there's the `std::vector<bool>` specialization (see above).

***

# Misc. Wrappers

## `std::any`
```
struct onStack {
	union 
		struct buffer {  // If internal storage
			unsigned char _data[];
		};
		uintptr_t  *_ptr; // If external storage
	}
};
```

## `std::optional<T>`
```
struct onStack {
	bool         _engaged;
	padding_t    _padding; // bool is uint8_t underneath, so of course there'll be padding here.
	T            _payload;
};
```

## `std::variant<Ta, Tb, Tc, ...>`
A linked list underneath, but no worries: template magic gives cheap traversal.
```
struct wrapperOfSomeOneType { 
        struct {
		unsigned char _storage[];
        }                                      _first;
	struct wrapperOfSomeOneType           *_rest;
};
struct onStack {
	int                          _index; // If invalid, _index will be -1, i.e. all 1-bits.
	struct wrapperOfSomeOneType *_u; // Points to the first node in the chain.
};
```

## `std::reference_wrapper<T>`
A reference is ultimately a pointer underneath.
```
struct onStack {
	uintptr_t *_data;
};
```

## `std::unique_ptr<T>`
```
struct onStack {
	uintptr_t *_p;
};
```

## `std::shared_ptr<T>` and `std::weak_ptr<T>`
```
struct onStack {
	struct ownerBlock {
		size_t     _use_count;
		size_t     _weak_count;
		uintptr_t *_ptr;
	};
};
```