# GoFrame Components Reference

Complete reference of all GoFrame framework components.

## Component Categories

| Category | Components | Description |
|----------|------------|-------------|
| **Data Structures** | 10 | Thread-safe containers |
| **OS/System** | 19 | System utilities |
| **Text Processing** | 2 | String/regex |
| **Encoding** | 12 | JSON, XML, etc. |
| **Crypto** | 7 | Encryption |
| **Util** | 7 | Utilities |
| **Network** | 2 | HTTP, TCP |
| **Database** | 2 | ORM, Redis |

---

## Data Structures (`container/`)

| Component | Package | Description |
|-----------|---------|-------------|
| `gmap` | `container/gmap` | Thread-safe map |
| `garray` | `container/garray` | Thread-safe array |
| `gset` | `container/gset` | Thread-safe set |
| `glist` | `container/glist` | Doubly linked list |
| `gvar` | `container/gvar` | Generic variable |
| `gtype` | `container/gtype` | Thread-safe basic types |
| `gqueue` | `container/gqueue` | Dynamic queue |
| `gtree` | `container/gtree` | Tree structures |
| `gpool` | `container/gpool` | Object pool |
| `gring` | `container/gring` | Concurrent ring buffer |

### gmap - Thread-safe Map
```go
import "github.com/gogf/gf/v2/container/gmap"

// HashMap (O(1) lookup, unordered)
m := gmap.New()
m.Set("key", "value")
m.Get("key")                    // Get value
m.Contains("key")               // Check existence
m.Remove("key")                 // Delete
m.Size()                        // Length
m.Keys()                        // All keys
m.Values()                      // All values

// SetIfNotExist - atomic set if not exists
m.SetIfNotExist("newKey", "value")

// GetOrSet - get or set default
m.GetOrSet("key", "default")

// Iterator
m.Iterator(func(k, v interface{}) bool {
    fmt.Println(k, v)
    return true // continue iteration
})

// TreeMap (O(log N), sorted by key)
tm := gmap.NewTreeMap(gutil.ComparatorString)

// ListMap (O(1), maintains insertion order)
lm := gmap.NewListMap()

// Generics (v2.10+)
gm := gmap.NewKVMap[string, int]()
gm.Set("count", 100)
```

### garray - Thread-safe Array
```go
import "github.com/gogf/gf/v2/container/garray"

// Create array
arr := garray.New()
arr.Append(1, 2, 3)
arr.Prepend(0)
arr.InsertBefore(0, -1)
arr.InsertAfter(0, 0.5)

arr.Get(0)          // Get by index
arr.Set(0, 100)     // Set by index
arr.Remove(0)       // Remove by index
arr.Len()           // Length
arr.Slice()         // Convert to []interface{}

// Search and filter
arr.Contains(2)     // Check existence
arr.Search(2)       // Find index (-1 if not found)
arr.Unique()        // Remove duplicates
arr.Reverse()       // Reverse order
arr.Shuffle()       // Random shuffle
arr.Sort()          // Sort

// Sorted array (auto-sorted)
sa := garray.NewSortedArray(gutil.ComparatorInt)
sa.Add(3, 1, 2) // Automatically sorted: [1, 2, 3]

// Typed arrays
intArr := garray.NewIntArray()
strArr := garray.NewStrArray()
```

### gset - Thread-safe Set
```go
import "github.com/gogf/gf/v2/container/gset"

set := gset.New()
set.Add(1, 2, 3)
set.Contains(2)     // true
set.Remove(2)
set.Size()
set.Slice()

// Set operations
set2 := gset.NewFrom(g.Slice{3, 4, 5})
set.Union(set2)         // Union: {1, 2, 3, 4, 5}
set.Intersect(set2)     // Intersect: {3}
set.Diff(set2)          // Difference: {1, 2}
set.Complement(set2)    // Complement

// Typed sets
intSet := gset.NewIntSet()
strSet := gset.NewStrSet()
```

### glist - Doubly Linked List
```go
import "github.com/gogf/gf/v2/container/glist"

list := glist.New()
list.PushBack(1)        // Add to end
list.PushFront(0)       // Add to front
list.PopBack()          // Remove from end
list.PopFront()         // Remove from front

list.Len()              // Length
list.Front()            // First element
list.Back()             // Last element

// Iteration
list.IteratorAsc(func(e *glist.Element) bool {
    fmt.Println(e.Value)
    return true
})
```

### gvar - Generic Variable
```go
import "github.com/gogf/gf/v2/container/gvar"

v := gvar.New("123")

// Type conversions
v.String()              // "123"
v.Int()                 // 123
v.Int64()               // 123
v.Float64()             // 123.0
v.Bool()                // true (non-empty)
v.Bytes()               // []byte("123")
v.Time()                // Parse as time

// Struct conversion
v.Struct(&myStruct)
v.Structs(&myStructSlice)
v.Map()
v.Maps()

// Check
v.IsNil()
v.IsEmpty()
```

### gtype - Thread-safe Basic Types
```go
import "github.com/gogf/gf/v2/container/gtype"

// Atomic int
i := gtype.NewInt(0)
i.Set(10)
i.Add(5)                // 15
i.Cas(15, 20)           // Compare-and-swap
i.Val()                 // Get value

// Other types
gtype.NewInt32(0)
gtype.NewInt64(0)
gtype.NewFloat32(0)
gtype.NewFloat64(0)
gtype.NewBool(false)
gtype.NewString("")
gtype.NewBytes(nil)
gtype.NewInterface(nil)
```

### gqueue - Dynamic Queue
```go
import "github.com/gogf/gf/v2/container/gqueue"

q := gqueue.New()       // Unlimited size
q.Push(1)
q.Push(2)
v := q.Pop()            // 1 (FIFO)
q.Size()

// With max size (blocks when full)
q2 := gqueue.New(100)

// Close queue (signals consumers)
q.Close()
```

### gtree - Tree Structures
```go
import "github.com/gogf/gf/v2/container/gtree"

// Red-Black Tree
tree := gtree.NewRedBlackTree(gutil.ComparatorInt)
tree.Set(3, "three")
tree.Set(1, "one")
tree.Set(2, "two")

tree.Get(1)             // "one"
tree.Keys()             // [1, 2, 3] (sorted)
tree.Left()             // Leftmost (smallest)
tree.Right()            // Rightmost (largest)

// B-Tree (for large datasets)
btree := gtree.NewBTree(3, gutil.ComparatorInt) // degree 3
```


---

## OS/System (`os/`)

| Component | Package | Description |
|-----------|---------|-------------|
| `glog` | `os/glog` | Logging |
| `gfile` | `os/gfile` | File operations |
| `gcfg` | `os/gcfg` | Configuration |
| `gcache` | `os/gcache` | Caching |
| `gcmd` | `os/gcmd` | Command line |
| `gctx` | `os/gctx` | Context utilities |
| `genv` | `os/genv` | Environment variables |
| `gtime` | `os/gtime` | Time utilities |
| `gtimer` | `os/gtimer` | Timer |
| `gcron` | `os/gcron` | Cron jobs |
| `gres` | `os/gres` | Resource management |
| `gview` | `os/gview` | Template engine |
| `gproc` | `os/gproc` | Process management |
| `grpool` | `os/grpool` | Goroutine pool |
| `gfsnotify` | `os/gfsnotify` | File system watch |
| `gmlock` | `os/gmlock` | Memory lock |
| `gmutex` | `os/gmutex` | Mutex |
| `gbuild` | `os/gbuild` | Build info |
| `gstructs` | `os/gstructs` | Struct info |

### Common Usage

### gtime - Time Management
```go
import "github.com/gogf/gf/v2/os/gtime"

// Current time
t := gtime.Now()
t.Format("Y-m-d H:i:s")     // 2024-01-15 10:30:45 (PHP-style)
t.Layout("2006-01-02")      // 2024-01-15 (Go-style)
t.Timestamp()               // Unix timestamp
t.TimestampMilli()          // Milliseconds

// Create from string (auto-parse many formats)
gtime.NewFromStr("2024-01-15")
gtime.NewFromStr("2024-01-15 10:30:45")
gtime.NewFromStr("20240115")

// With custom format
gtime.StrToTimeFormat("15/01/2024", "d/m/Y")

// Time operations
t.AddDate(0, 1, 0)          // Add 1 month
t.Add(time.Hour * 24)       // Add 1 day
t.StartOfDay()              // 00:00:00
t.EndOfDay()                // 23:59:59
t.StartOfMonth()
t.EndOfMonth()

// Timezone
gtime.SetTimeZone("Asia/Shanghai")

// Format patterns (PHP-style)
// Y=4-digit year, m=month, d=day, H=24h, i=minute, s=second
// y=2-digit year, n=month no pad, j=day no pad
```

### gcron - Cron Jobs
```go
import "github.com/gogf/gf/v2/os/gcron"

// CRON expression: second minute hour day month week
// Add task
gcron.Add(ctx, "0 0 * * * *", func(ctx context.Context) {
    // Every hour at :00
}, "taskName")

// Common patterns
gcron.Add(ctx, "* * * * * *", job)      // Every second
gcron.Add(ctx, "0 * * * * *", job)      // Every minute
gcron.Add(ctx, "0 0 * * * *", job)      // Every hour
gcron.Add(ctx, "0 0 0 * * *", job)      // Every day at midnight
gcron.Add(ctx, "0 30 9 * * 1-5", job)   // Weekdays at 9:30

// Singleton (only one instance runs at a time)
gcron.AddSingleton(ctx, "* * * * * *", func(ctx context.Context) {
    // Long-running task
})

// Run once
gcron.AddOnce(ctx, "0 0 0 * * *", job)

// Run N times
gcron.AddTimes(ctx, 10, "* * * * * *", job) // Run 10 times

// Task management
gcron.Stop("taskName")
gcron.Start("taskName")
gcron.Remove("taskName")
entries := gcron.Entries()
```

### gfile - File Operations
```go
import "github.com/gogf/gf/v2/os/gfile"

// Read
gfile.GetContents("/path/file.txt")      // Read all
gfile.GetBytes("/path/file.txt")         // As bytes
gfile.GetContentsN("/path", 1024)        // First N bytes

// Write
gfile.PutContents("/path", "content")    // Overwrite
gfile.PutContentsAppend("/path", "more") // Append

// Check
gfile.Exists("/path")                    // File/dir exists
gfile.IsDir("/path")                     // Is directory
gfile.IsFile("/path")                    // Is file
gfile.IsReadable("/path")
gfile.IsWritable("/path")

// Info
gfile.Size("/path")                      // File size (bytes)
gfile.MTime("/path")                     // Modification time
gfile.Basename("/path/to/file.txt")      // "file.txt"
gfile.Dir("/path/to/file.txt")           // "/path/to"
gfile.Ext("/path/to/file.txt")           // ".txt"
gfile.Name("/path/to/file.txt")          // "file"

// Operations
gfile.Mkdir("/new/dir")                  // Create directory
gfile.Create("/path/file.txt")           // Create file
gfile.Copy("/src", "/dst")               // Copy
gfile.Move("/src", "/dst")               // Move/rename
gfile.Remove("/path")                    // Delete

// Listing
gfile.ScanDir("/path", "*.go", false)    // Scan directory
gfile.ScanDirFile("/path", "*", true)    // Files only, recursive
gfile.ScanDirFunc("/path", "*", true, func(path string) string {
    return path // Filter function
})
```

### gcache - Cache Management
```go
import "github.com/gogf/gf/v2/os/gcache"

cache := gcache.New()

// Set with expiration
cache.Set(ctx, "key", "value", time.Hour)
cache.Set(ctx, "key", "value", 0)        // Never expires

// Get
v, _ := cache.Get(ctx, "key")
v.String()

// GetOrSet (atomic)
cache.GetOrSet(ctx, "key", "default", time.Hour)

// GetOrSetFunc (lazy compute)
cache.GetOrSetFunc(ctx, "key", func(ctx context.Context) (interface{}, error) {
    return computeValue(), nil
}, time.Hour)

// Remove
cache.Remove(ctx, "key")
cache.Removes(ctx, g.Slice{"key1", "key2"})

// Clear all
cache.Clear(ctx)

// Check
cache.Contains(ctx, "key")
cache.Size(ctx)
cache.Keys(ctx)

// Using singleton
g.Cache().Set(ctx, "key", "value", 0)

// With Redis adapter
adapter := gcache.NewAdapterRedis(g.Redis())
cache.SetAdapter(adapter)
```

### grpool - Goroutine Pool
```go
import "github.com/gogf/gf/v2/os/grpool"

// Create pool with worker limit
pool := grpool.New(10)

// Add task
pool.Add(ctx, func(ctx context.Context) {
    // Task code
})

// AddWithRecover (with panic recovery)
pool.AddWithRecover(ctx, func(ctx context.Context) {
    // May panic
}, func(ctx context.Context, err error) {
    // Recover handler
})

// Pool info
pool.Size()  // Current workers
pool.Jobs()  // Pending jobs

// Close pool
pool.Close()
```

### gfsnotify - File System Watch
```go
import "github.com/gogf/gf/v2/os/gfsnotify"

// Watch file/directory
callback, _ := gfsnotify.Add("/path", func(event *gfsnotify.Event) {
    if event.IsCreate() { /* File created */ }
    if event.IsWrite() { /* File modified */ }
    if event.IsRemove() { /* File deleted */ }
    if event.IsRename() { /* File renamed */ }
    if event.IsChmod() { /* Permissions changed */ }
})

// Remove watch
gfsnotify.RemoveCallback(callback.Id)
```

### gmutex - Enhanced Mutex
```go
import "github.com/gogf/gf/v2/os/gmutex"

mu := gmutex.New()

// Basic lock
mu.Lock()
defer mu.Unlock()

// Try lock (non-blocking)
if mu.TryLock() {
    defer mu.Unlock()
    // Critical section
}

// RWMutex
mu.RLock()    // Read lock
mu.RUnlock()

// LockFunc (auto unlock)
mu.LockFunc(func() {
    // Automatically unlocked after return
})
```

### gmlock - Memory Lock (by key)
```go
import "github.com/gogf/gf/v2/os/gmlock"

// Lock by key (dynamic lock creation)
gmlock.Lock("user_123")
defer gmlock.Unlock("user_123")

// Try lock
if gmlock.TryLock("resource") {
    defer gmlock.Unlock("resource")
}

// RWLock
gmlock.RLock("key")
gmlock.RUnlock("key")
```

### gproc - Process Management
```go
import "github.com/gogf/gf/v2/os/gproc"

// Run shell command
result, _ := gproc.ShellExec(ctx, "ls -la")

// Start process
process := gproc.NewProcess("/path/to/binary", []string{"arg1"})
pid, _ := process.Start(ctx)

// Current process info
gproc.Pid()   // Current PID
gproc.PPid()  // Parent PID

// Send signal to process
gproc.Send(pid, []byte("data"))
```


---

## Encoding (`encoding/`)

| Component | Package | Description |
|-----------|---------|-------------|
| `gjson` | `encoding/gjson` | JSON handling |
| `gxml` | `encoding/gxml` | XML handling |
| `gyaml` | `encoding/gyaml` | YAML handling |
| `gtoml` | `encoding/gtoml` | TOML handling |
| `gini` | `encoding/gini` | INI handling |
| `gbase64` | `encoding/gbase64` | Base64 |
| `ghtml` | `encoding/ghtml` | HTML encoding |
| `gurl` | `encoding/gurl` | URL encoding |
| `gcompress` | `encoding/gcompress` | Compression |
| `gbinary` | `encoding/gbinary` | Binary |
| `gcharset` | `encoding/gcharset` | Charset |
| `ghash` | `encoding/ghash` | Hash functions |

### gjson - JSON Handling
```go
import "github.com/gogf/gf/v2/encoding/gjson"

// Create from string
j := gjson.New(`{"name":"john","age":18}`)

// Create from map/struct
j = gjson.New(g.Map{"name": "john"})
j = gjson.New(myStruct)

// Get values (supports nested path)
j.Get("name").String()           // "john"
j.Get("users.0.name").String()   // First user's name
j.Get("config.db.host").String() // Nested access

// Set values
j.Set("age", 20)
j.Set("address.city", "Beijing")  // Auto-creates nested path
j.Remove("age")

// Array operations
j.Append("tags", "new")           // Append to array

// Convert
j.MustToJsonString()              // Compact JSON string
j.MustToJsonIndentString()        // Pretty JSON
j.Map()                           // To map
j.Struct(&myStruct)               // To struct

// Load from file
j, _ = gjson.Load("/path/config.json")
j, _ = gjson.LoadContent([]byte(`{}`))

// Validation
j.IsNil()
j.Contains("key")
j.Len()
```

### gxml - XML Handling
```go
import "github.com/gogf/gf/v2/encoding/gxml"

// Decode
xmlStr := `<user><name>john</name></user>`
data, _ := gxml.Decode([]byte(xmlStr))

// Encode
xmlBytes, _ := gxml.Encode(g.Map{"user": g.Map{"name": "john"}})

// With root element
gxml.EncodeWithIndent(data, "root")
```

### gyaml - YAML Handling
```go
import "github.com/gogf/gf/v2/encoding/gyaml"

// Decode
yamlStr := "name: john\nage: 18"
data, _ := gyaml.Decode([]byte(yamlStr))

// Encode
yamlBytes, _ := gyaml.Encode(g.Map{"name": "john"})

// To JSON
jsonBytes, _ := gyaml.ToJson([]byte(yamlStr))
```

### gbase64 - Base64 Encoding
```go
import "github.com/gogf/gf/v2/encoding/gbase64"

// Encode
encoded := gbase64.EncodeString("hello")      // "aGVsbG8="
encoded = gbase64.Encode([]byte("hello"))

// Decode
decoded, _ := gbase64.DecodeString("aGVsbG8=") // []byte("hello")
decodedStr, _ := gbase64.DecodeToString("aGVsbG8=")

// URL-safe base64
gbase64.EncodeToString(data) // URL-safe encoding
```

### gurl - URL Encoding
```go
import "github.com/gogf/gf/v2/encoding/gurl"

// Encode
encoded := gurl.Encode("hello world")  // "hello+world"
encoded = gurl.RawEncode("hello/path") // "hello%2Fpath"

// Decode
decoded, _ := gurl.Decode("hello+world")

// Build query string
query := gurl.BuildQuery(g.Map{
    "name": "john",
    "age":  18,
}) // "name=john&age=18"

// Parse URL
parsed := gurl.Parse(urlString)
```

### gcompress - Compression
```go
import "github.com/gogf/gf/v2/encoding/gcompress"

// Gzip
compressed, _ := gcompress.Gzip([]byte("data"))
decompressed, _ := gcompress.UnGzip(compressed)

// Zlib
compressed, _ = gcompress.Zlib([]byte("data"))
decompressed, _ = gcompress.UnZlib(compressed)

// Zip files
gcompress.ZipPath("/src/dir", "/dst/archive.zip")
gcompress.UnZipFile("/archive.zip", "/dst/dir")
```

### ghash - Hash Functions
```go
import "github.com/gogf/gf/v2/encoding/ghash"

// Various hash algorithms
ghash.BKDRHash([]byte("data"))
ghash.BKDRHash64([]byte("data"))
ghash.SDBMHash([]byte("data"))
ghash.RSHash([]byte("data"))
ghash.APHash([]byte("data"))
```

---

## Crypto (`crypto/`)

| Component | Package | Description |
|-----------|---------|-------------|
| `gmd5` | `crypto/gmd5` | MD5 hash |
| `gsha1` | `crypto/gsha1` | SHA1 hash |
| `gcrc32` | `crypto/gcrc32` | CRC32 |
| `gaes` | `crypto/gaes` | AES encryption |
| `gdes` | `crypto/gdes` | DES encryption |
| `grsa` | `crypto/grsa` | RSA encryption |

### gmd5 - MD5 Hash
```go
import "github.com/gogf/gf/v2/crypto/gmd5"

// String hash
gmd5.Encrypt("hello")              // String result, error
gmd5.MustEncrypt("hello")          // String result, panic on error
gmd5.MustEncryptString("hello")    // "5d41402abc4b2a76b9719d911017c592"

// Bytes hash
gmd5.EncryptBytes([]byte("hello"))

// File hash
gmd5.EncryptFile("/path/to/file")
```

### gsha1 - SHA1 Hash
```go
import "github.com/gogf/gf/v2/crypto/gsha1"

gsha1.Encrypt("hello")              // SHA1 hash string
gsha1.EncryptFile("/path/to/file")  // File hash
```

### gaes - AES Encryption
```go
import "github.com/gogf/gf/v2/crypto/gaes"

// Key must be 16, 24, or 32 bytes (AES-128, AES-192, AES-256)
key := []byte("1234567890123456") // 16 bytes = AES-128

// Encrypt
encrypted, _ := gaes.Encrypt([]byte("data"), key)

// Decrypt
decrypted, _ := gaes.Decrypt(encrypted, key)

// With IV (CBC mode)
iv := []byte("1234567890123456")
encrypted, _ = gaes.EncryptCBC([]byte("data"), key, iv)
decrypted, _ = gaes.DecryptCBC(encrypted, key, iv)

// CFB mode
encrypted, _ = gaes.EncryptCFB([]byte("data"), key, iv)
decrypted, _ = gaes.DecryptCFB(encrypted, key, iv)
```

### gdes - DES Encryption
```go
import "github.com/gogf/gf/v2/crypto/gdes"

// Key must be 8 bytes for DES
key := []byte("12345678")

gdes.Encrypt([]byte("data"), key)
gdes.Decrypt(encrypted, key)

// Triple DES (key = 24 bytes)
gdes.EncryptECBTriple([]byte("data"), key24)
```

### grsa - RSA Encryption
```go
import "github.com/gogf/gf/v2/crypto/grsa"

// Generate key pair
privKey, pubKey, _ := grsa.GenerateKey(2048)

// Encrypt with public key
encrypted, _ := grsa.Encrypt([]byte("data"), pubKey)

// Decrypt with private key
decrypted, _ := grsa.Decrypt(encrypted, privKey)

// Sign and verify
signature, _ := grsa.SignSHA256([]byte("data"), privKey)
verified := grsa.VerifySHA256([]byte("data"), signature, pubKey)
```

---

## Utilities (`util/`)

| Component | Package | Description |
|-----------|---------|-------------|
| `gconv` | `util/gconv` | Type conversion |
| `gvalid` | `util/gvalid` | Data validation |
| `grand` | `util/grand` | Random utilities |
| `guid` | `util/guid` | UUID generation |
| `gutil` | `util/gutil` | General utilities |
| `gmeta` | `util/gmeta` | Metadata |
| `gtag` | `util/gtag` | Tag parsing |

### gconv - Type Conversion
```go
import "github.com/gogf/gf/v2/util/gconv"

// Basic conversions
gconv.String(123)              // "123"
gconv.Int("456")               // 456
gconv.Int64("789")             // 789
gconv.Float64("3.14")          // 3.14
gconv.Bool("true")             // true
gconv.Bool(1)                  // true
gconv.Bytes("hello")           // []byte

// Slice conversions
gconv.Strings([]int{1, 2, 3})  // []string{"1","2","3"}
gconv.Ints([]string{"1", "2"}) // []int{1, 2}
gconv.SliceAny(anySlice)       // []interface{}

// Map conversions
gconv.Map(structVar)           // Struct to map
gconv.MapStrStr(data)          // map[string]string

// Struct conversions
gconv.Struct(mapData, &structVar)   // Map to struct
gconv.Structs(sliceData, &slice)    // Slice of maps to slice of structs

// Time
gconv.Time("2024-01-01")       // time.Time
gconv.Duration("1h30m")        // time.Duration
```

### grand - Random Utilities
```go
import "github.com/gogf/gf/v2/util/grand"

// Random integers
grand.Intn(100)              // 0-99
grand.N(10, 100)             // 10-100

// Random strings
grand.S(10)                  // 10 random alphanumerics
grand.Letters(6)             // 6 random letters
grand.Digits(6)              // 6 random digits
grand.Symbols(6)             // 6 random symbols

// Random bytes
grand.B(16)                  // 16 random bytes

// Random from slice
grand.Perm(10)               // Permutation of 0-9

// Weighted random
grand.Meet(50, 100)          // 50% chance to return true
```

### guid - UUID Generation
```go
import "github.com/gogf/gf/v2/util/guid"

guid.S()                     // UUID string (36 chars with hyphens)
// Example: "e5e6a4e0-5d5b-11ec-bf63-0242ac130002"
```

### gutil - General Utilities
```go
import "github.com/gogf/gf/v2/util/gutil"

// Comparators (for sorting)
gutil.ComparatorInt             // Compare ints
gutil.ComparatorString          // Compare strings
gutil.ComparatorFloat64         // Compare floats

// Dump (pretty print)
gutil.Dump(anyVar)              // Print to stdout
gutil.DumpWithType(anyVar)      // With type info

// Empty check
gutil.IsEmpty(value)            // Check if value is empty

// Map keys
gutil.Keys(mapVar)              // Get all keys
gutil.Values(mapVar)            // Get all values

// Struct to map
gutil.StructToSlice(structVar)  // Fields to slice
```

---

## Text (`text/`)

| Component | Package | Description |
|-----------|---------|-------------|
| `gstr` | `text/gstr` | String utilities |
| `gregex` | `text/gregex` | Regex utilities |

### gstr - String Utilities
```go
import "github.com/gogf/gf/v2/text/gstr"

// Trim
gstr.Trim(" hello ")                // "hello"
gstr.TrimLeft(" hello", " ")        // "hello"
gstr.TrimRight("hello ", " ")       // "hello"

// Case conversion
gstr.ToLower("HELLO")               // "hello"
gstr.ToUpper("hello")               // "HELLO"
gstr.CaseCamel("hello_world")       // "HelloWorld"
gstr.CaseCamelLower("hello_world")  // "helloWorld"
gstr.CaseSnake("HelloWorld")        // "hello_world"
gstr.CaseKebab("HelloWorld")        // "hello-world"

// Search
gstr.Contains("hello", "ell")       // true
gstr.ContainsI("Hello", "ELL")      // true (case-insensitive)
gstr.HasPrefix("hello", "he")       // true
gstr.HasSuffix("hello", "lo")       // true
gstr.Pos("hello", "l")              // 2 (first occurrence)
gstr.PosR("hello", "l")             // 3 (last occurrence)

// Replace
gstr.Replace("hello", "l", "L")     // "heLLo"
gstr.ReplaceByMap("hello", g.MapStrStr{"h": "H", "o": "O"})  // "HellO"

// Split/Join
gstr.Split("a,b,c", ",")            // []string{"a","b","c"}
gstr.SplitAndTrim(" a , b ", ",")   // []string{"a","b"}
gstr.Join([]string{"a","b"}, "-")   // "a-b"

// Substring
gstr.SubStr("hello", 0, 3)          // "hel"
gstr.StrLimit("hello world", 8, "...") // "hello..."

// Repeat
gstr.Repeat("go", 3)                // "gogogo"

// Count
gstr.Count("hello", "l")            // 2
gstr.LenRune("你好")                  // 2 (Chinese chars)

// Numeric check
gstr.IsNumeric("123")               // true
```

### gregex - Regex Utilities
```go
import "github.com/gogf/gf/v2/text/gregex"

// Match
gregex.IsMatch(`^\d+$`, []byte("123"))       // true
gregex.IsMatchString(`^\d+$`, "123")         // true

// Extract matches
gregex.Match(`(\d+)`, []byte("abc123"))      // [["123", "123"]]
gregex.MatchString(`(\d+)`, "abc123def")     // ["123", "123"]
gregex.MatchAllString(`\d+`, "a1b2c3")       // [["1"],["2"],["3"]]

// Replace
gregex.Replace(`\d+`, []byte("a1b2"), []byte("X"))  // "aXbX"
gregex.ReplaceString(`\d+`, "a1b2", "X")            // "aXbX"
gregex.ReplaceFunc(`\d+`, []byte("a1b2"), func(b []byte) []byte {
    return []byte("[" + string(b) + "]")
})  // "a[1]b[2]"

// Split
gregex.Split(`[,;]`, "a,b;c")  // ["a", "b", "c"]
```

---

## Network (`net/`)

| Component | Package | Description |
|-----------|---------|-------------|
| `ghttp` | `net/ghttp` | HTTP Server/Client |
| `gtcp` | `net/gtcp` | TCP utilities |
| `gudp` | `net/gudp` | UDP utilities |
| `gipv4` | `net/gipv4` | IPv4 utilities |
| `gipv6` | `net/gipv6` | IPv6 utilities |

### ghttp - HTTP Server
```go
import "github.com/gogf/gf/v2/net/ghttp"

// Create server
s := g.Server()

// Basic routing
s.BindHandler("/", func(r *ghttp.Request) {
    r.Response.Write("Hello World")
})

// RESTful routing
s.Group("/api", func(group *ghttp.RouterGroup) {
    group.Middleware(ghttp.MiddlewareHandlerResponse)
    group.Bind(
        controller.User,
        controller.Order,
    )
})

// Get request parameters
r.Get("name")                    // Query param
r.GetForm("name")                // Form param
r.GetBody()                      // Raw body
r.GetJson()                      // JSON body
r.Parse(&structVar)              // Auto-parse to struct

// Response
r.Response.Write("text")
r.Response.WriteJson(g.Map{})
r.Response.WriteJsonExit(data)   // Write and exit

// Start server
s.Run()
```

### ghttp - HTTP Client
```go
import "github.com/gogf/gf/v2/net/ghttp"

// Simple GET
resp, _ := g.Client().Get(ctx, "https://api.example.com")
content := resp.ReadAllString()

// POST with data
resp, _ = g.Client().Post(ctx, "https://api.example.com", g.Map{
    "name": "john",
    "age":  18,
})

// With headers
client := g.Client()
client.SetHeader("Authorization", "Bearer token")
resp, _ = client.Get(ctx, url)

// With timeout
client.SetTimeout(10 * time.Second)

// Parse JSON response
var result struct {
    Code int    `json:"code"`
    Data string `json:"data"`
}
resp.ScanVar(&result)
```

### gtcp - TCP Server/Client
```go
import "github.com/gogf/gf/v2/net/gtcp"

// TCP Server
server := gtcp.NewServer("127.0.0.1:8999", func(conn *gtcp.Conn) {
    defer conn.Close()
    for {
        data, err := conn.Recv(-1)
        if err != nil {
            break
        }
        conn.Send([]byte("Response: " + string(data)))
    }
})
server.Run()

// TCP Client
conn, _ := gtcp.NewConn("127.0.0.1:8999")
conn.Send([]byte("Hello"))
response, _ := conn.Recv(-1)
conn.Close()
```

### gipv4 - IPv4 Utilities
```go
import "github.com/gogf/gf/v2/net/gipv4"

// Get local IP
gipv4.GetIntranetIp()           // Local network IP
gipv4.GetIntranetIpArray()      // All local IPs

// IP validation
gipv4.Validate("192.168.1.1")   // true

// IP to int and back
intIp := gipv4.Ip2long("192.168.1.1")
strIp := gipv4.Long2ip(intIp)

// MAC address
gipv4.GetMac()                  // Get MAC address
```


## Errors (`errors/`)

| Component | Package | Description |
|-----------|---------|-------------|
| `gerror` | `errors/gerror` | Error with stack |
| `gcode` | `errors/gcode` | Error codes |

### gerror - Error with Stack Trace
```go
import "github.com/gogf/gf/v2/errors/gerror"

// Create error
err := gerror.New("something went wrong")
err = gerror.Newf("failed to process %s", name)

// Wrap existing error
err = gerror.Wrap(originalErr, "context message")
err = gerror.Wrapf(originalErr, "failed at step %d", step)

// Error with code
err = gerror.NewCode(gcode.CodeInternalError, "internal error")
err = gerror.WrapCode(gcode.CodeDbOperationError, originalErr, "db failed")

// Get stack trace
gerror.Stack(err)               // Full stack trace string

// Check error
gerror.Cause(err)               // Get root cause
gerror.Current(err)             // Get current level error

// Extract error code
code := gerror.Code(err)
code.Code()                     // Integer code
code.Message()                  // String message

// HasCode check
gerror.HasCode(err, gcode.CodeNotFound)
```

### gcode - Error Codes
```go
import "github.com/gogf/gf/v2/errors/gcode"

// Built-in codes
gcode.CodeNil                   // 0: No error
gcode.CodeOK                    // 0: Success
gcode.CodeInternalError         // 50: Internal error
gcode.CodeValidationFailed      // 51: Validation failed
gcode.CodeDbOperationError      // 52: Database error
gcode.CodeInvalidParameter      // 53: Invalid parameter
gcode.CodeMissingParameter      // 54: Missing parameter
gcode.CodeInvalidOperation      // 55: Invalid operation
gcode.CodeInvalidConfiguration  // 56: Invalid config
gcode.CodeMissingConfiguration  // 57: Missing config
gcode.CodeNotImplemented        // 58: Not implemented
gcode.CodeNotSupported          // 59: Not supported
gcode.CodeOperationFailed       // 60: Operation failed
gcode.CodeNotAuthorized         // 61: Not authorized
gcode.CodeSecurityReason        // 62: Security reason
gcode.CodeServerBusy            // 63: Server busy
gcode.CodeUnknown               // 64: Unknown
gcode.CodeNotFound              // 65: Not found
gcode.CodeInvalidRequest        // 66: Invalid request
gcode.CodeNecessaryPackageNotImport // 67: Package not imported

// Custom error codes
var (
    CodeUserNotFound = gcode.New(1001, "User not found", nil)
    CodeInvalidToken = gcode.New(1002, "Invalid token", nil)
    CodePermissionDenied = gcode.New(1003, "Permission denied", nil)
)

// Use custom code
err := gerror.NewCode(CodeUserNotFound, "user ID: 123 not found")

// With details
code := gcode.New(2001, "Custom Error", g.Map{
    "module": "auth",
    "action": "login",
})
```

---

## Observability (`obs/`) - v2.7+

| Component | Package | Description |
|-----------|---------|-------------|
| `gtrace` | `net/gtrace` | Distributed tracing |
| `gmetric` | `os/gmetric` | Metrics & Monitoring |

### gtrace - Distributed Tracing
```go
import (
    "github.com/gogf/gf/v2/net/gtrace"
    "go.opentelemetry.io/otel/trace"
)

// Create span
ctx, span := gtrace.NewSpan(ctx, "operation_name")
defer span.End()

// Add attributes
span.SetAttributes(
    attribute.String("user.id", "123"),
    attribute.Int("order.count", 5),
)

// Add events
span.AddEvent("processing_started", trace.WithAttributes(
    attribute.String("step", "validation"),
))

// Get current TraceID
traceId := gtrace.GetTraceID(ctx)

// Propagate context (HTTP)
gtrace.CommonLabels()          // Common trace labels

// Supported components with auto-tracing:
// - HTTP Client/Server (ghttp)
// - gRPC Client/Server (grpcx)
// - Database ORM (gdb)
// - Redis (gredis)
// - Logging (glog)
```

### Jaeger Integration
```go
import (
    "github.com/gogf/gf/contrib/trace/otlphttp/v2"
    "github.com/gogf/gf/v2/frame/g"
)

// Initialize Jaeger tracer
shutdown, err := otlphttp.Init(serviceName, endpoint, traceToken)
defer shutdown()

// Or use Jaeger directly
import "github.com/gogf/gf/contrib/trace/jaeger/v2"
shutdown, err := jaeger.Init(serviceName, "http://localhost:14268/api/traces")
```

### gmetric - Metrics & Monitoring
```go
import (
    "github.com/gogf/gf/v2/os/gmetric"
    "github.com/gogf/gf/contrib/metric/otelmetric/v2"
)

// Initialize OpenTelemetry metrics
otelmetric.Init()

// Create meter
meter := gmetric.GetGlobalProvider().Meter(gmetric.MeterOption{
    Instrument:        "my_service",
    InstrumentVersion: "v1.0",
})

// Counter (only increases)
counter := meter.MustCounter(
    "http_requests_total",
    gmetric.MetricOption{
        Help: "Total HTTP requests",
        Unit: "1",
    },
)
counter.Inc(ctx)
counter.Add(ctx, 10)

// UpDownCounter (can increase/decrease)
gauge := meter.MustUpDownCounter(
    "active_connections",
    gmetric.MetricOption{Help: "Active connections"},
)
gauge.Inc(ctx)
gauge.Dec(ctx)

// Histogram (distribution)
histogram := meter.MustHistogram(
    "http_request_duration_seconds",
    gmetric.MetricOption{
        Help:    "Request duration",
        Unit:    "s",
        Buckets: []float64{0.01, 0.05, 0.1, 0.5, 1, 5},
    },
)
histogram.Record(0.125)

// Observable (async) metrics
meter.MustObservableGauge(
    "memory_usage_bytes",
    gmetric.MetricOption{Help: "Memory usage"},
).RegisterCallback(func(ctx context.Context, observer gmetric.Observer) error {
    observer.Observe(getMemoryUsage())
    return nil
})
```

### Prometheus Export
```go
import (
    "github.com/gogf/gf/contrib/metric/otelmetric/v2"
    "github.com/gogf/gf/v2/net/ghttp"
)

// Initialize with Prometheus exporter
otelmetric.InitWithConfig(otelmetric.Config{
    EnableGoRuntimeMetrics: true,
})

// Expose /metrics endpoint
s := g.Server()
s.BindHandler("/metrics", gmetric.HandleMetrics)
```

### Built-in Metrics
```go
// Enable Go runtime metrics
otelmetric.InitWithConfig(otelmetric.Config{
    EnableGoRuntimeMetrics: true,  // go_* metrics
})

// Built-in HTTP Server metrics:
// - http.server.request.duration    (Histogram)
// - http.server.request.body.size   (Histogram)
// - http.server.response.body.size  (Histogram)
// - http.server.active_requests     (UpDownCounter)

// Built-in HTTP Client metrics:
// - http.client.request.duration    (Histogram)
// - http.client.request.body.size   (Histogram)
// - http.client.response.body.size  (Histogram)
```


## Database (Community)

| Component | Package | Description |
|-----------|---------|-------------|
| `gdb` | `database/gdb` | ORM |
| Redis drivers | `contrib/nosql/redis` | Redis client |
| MySQL driver | `contrib/drivers/mysql` | MySQL |
| PostgreSQL | `contrib/drivers/pgsql` | PostgreSQL |
| SQLite | `contrib/drivers/sqlite` | SQLite |

---

## Key Import Paths

```go
// Framework entry point
import "github.com/gogf/gf/v2/frame/g"

// Core components (os/)
import "github.com/gogf/gf/v2/os/glog"
import "github.com/gogf/gf/v2/os/gcfg"
import "github.com/gogf/gf/v2/os/gtime"
import "github.com/gogf/gf/v2/os/gcron"

// Containers
import "github.com/gogf/gf/v2/container/gmap"
import "github.com/gogf/gf/v2/container/gvar"

// Utilities
import "github.com/gogf/gf/v2/util/gconv"
import "github.com/gogf/gf/v2/util/grand"

// Text
import "github.com/gogf/gf/v2/text/gstr"

// Encoding
import "github.com/gogf/gf/v2/encoding/gjson"

// Crypto
import "github.com/gogf/gf/v2/crypto/gmd5"

// Errors
import "github.com/gogf/gf/v2/errors/gerror"

// Network
import "github.com/gogf/gf/v2/net/ghttp"

// Database drivers (community)
import _ "github.com/gogf/gf/contrib/drivers/mysql/v2"
```
