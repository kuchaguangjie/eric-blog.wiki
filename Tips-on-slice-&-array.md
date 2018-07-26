# Tips on slice & array

## array

Go's array is quiet different from C.

**Tips:**
* size of array is part of its type.  
  `[]int` and `[10]int` and `[20]int` have different types.
* To declare an array must specify its size.  
  e.g `arr := [10]int{0, 1, 2, 3, 4}`
* array is value.
  * When assign array, it copies all elements.
  * When pass array to function, it pass a copy of the array.
  * When return array from function, it return a copy of the array.
  * To pass or return the same array instead of a copy, should pass or return its pointer _(e.g via `&` operator)_.

In go, most of time, array is not used directly, but use slice instead.

## slice

slice is a wrapper of array, it has a field that point to the underling array.  
It's more common & convenient to use, so most of the time just use slice instead of array.

It has another 2 fields:  
* length  
  Current length of slice, could get via `len()` function.
* capacity  
  Depends on it's start index in underling array, and total length of the array, could get via `cap()` function.

**Tips:**

* When pass slice as param to function, it pass the value, means a new copy of slice is passed.  
  But the new slice still point to the same underling array, so modify the elements of passed slice would also effect the original slice. Could also pass pointer of the slice.
* When return slice from function, it's similar as pass as param.
* When copy slice, it copies the 3 fields, thus the 2 slice become point to the same underling array.

## 2d slice

**Declare:**

  format: `[][]T`

  e.g `[][]int`

**Initialization steps:**

* Create top level slice first.
* Then loop to create 2nd level slice.

**2 way to allocate inner slices:**

* Allocate 1 by 1  
  This is less efficient, but suitable when size of each inner slice might change.
* Allocate a single big slice, then map inner slice on the single slice.  
  This is efficient, but only suitable for fix sized inner slice.

## Examples

**array_learn.go:**

	// array learn,
	package main

	import "fmt"

	// array - create,
	func arrayCreateLearn() {
		var msgArr = [2]string{"hello", "world"}
		fmt.Printf("%s, %s\n", msgArr[0], msgArr[1])

		numArr := [10]int{0, 1, 2, 3, 4}
		fmt.Printf("array, length: %d, type: %T, value: %v\n", len(numArr), numArr, numArr)
	}

	// array - copy,
	func arrayCopyLearn() {
		arrA := [10]int{0, 1, 2, 3, 4}
		arrB := [10]int{1, 2, 4, 8, 16}
		fmt.Printf("arrA, address: %p, value: %#v\n", &arrA, arrA)
		fmt.Printf("arrB, address: %p, value: %#v\n", &arrB, arrB)

		arrB = arrA // copy array,
		fmt.Printf("arrB, address: %p, value: %#v\n", &arrB, arrB)
	}

	// array - pass as param to function,
	func arrayPassToFunc() {
		arr := [10]int{0, 1, 2, 3, 4}
		fmt.Printf("original arr:\n")
		fmt.Printf("\taddress: %p, value: %#v\n\n", &arr, arr)

		recvArrAsParam(arr)         // pass a copy, this won't change original array,
		recvArrPointerAsParam(&arr) // pass a pointer, this will change original array,

		fmt.Printf("\noriginal arr - after pass:\n")
		fmt.Printf("\taddress: %p, value: %#v\n", &arr, arr)
	}

	// receive array as param,
	func recvArrAsParam(arr [10]int) {
		fmt.Printf("arr - pass as param:\n")
		fmt.Printf("\taddress: %p, value: %#v\n", &arr, arr)

		arr[0]++
		fmt.Printf("\taddress: %p, value: %#v\n", &arr, arr)
	}

	// receive array pointer as param,
	func recvArrPointerAsParam(arrp *[10]int) {
		fmt.Printf("arr - pass pointer as param:\n")
		fmt.Printf("\taddress: %p, value: %#v\n", arrp, *arrp)

		(*arrp)[1]++
		fmt.Printf("\taddress: %p, value: %#v\n", arrp, *arrp)
	}

	// array - return from function,
	func arrayReturnFromFunc() {
		arr := returnArr()
		fmt.Printf("arr - received arr:\n")
		fmt.Printf("\taddress: %p, value: %#v\n\n", &arr, arr)

		arrp := returnArrPointer()
		fmt.Printf("arr - received arr pointer:\n")
		fmt.Printf("\taddress: %p, value: %#v\n", arrp, *arrp)
	}

	// return array,
	func returnArr() [10]int {
		arr := [10]int{0, 1, 2, 3, 4}

		fmt.Printf("arr - return arr:\n")
		fmt.Printf("\taddress: %p, value: %#v\n", &arr, arr)

		return arr // a copy of the array is returned,
	}

	// return array pointer,
	func returnArrPointer() *[10]int {
		arr := [10]int{0, 1, 2, 3, 4}

		fmt.Printf("arr - return arr pointer:\n")
		fmt.Printf("\taddress: %p, value: %#v\n", &arr, arr)

		return &arr // pointer of the array is returned,
	}

	func main() {
		// arrayCreateLearn()
		// arrayCopyLearn()

		// arrayPassToFunc()
		arrayReturnFromFunc()
	}

**slice_learn.go:**

	// slice learn,
	package main

	import (
		"fmt"
		"strings"
	)

	// slice - declare,
	func sliceDeclareLearn() {
		// sliceay,
		numSlice := []int{0, 1, 2, 3, 4, 5}
		fmt.Printf("sliceay length: %d, %#v\n", len(numSlice), numSlice)

		// slice, use existing sliceay, use a range,
		sa := numSlice[1:4]
		fmt.Printf("slice length: %d, slice capacity: %d, %#v\n", len(sa), cap(sa), sa)

		// access slice element,
		fmt.Printf("numSlice[0]: %d, sa[0]: %d\n", numSlice[0], sa[0])

		// slice, use existing sliceay, use entire sliceay,
		sb := numSlice[:]
		fmt.Printf("slice length: %d, slice capacity: %d, %#v\n", len(sb), cap(sb), sb)

		// slice, use literal,
		sc := []int{0, 1, 2, 3, 4, 5}
		fmt.Printf("slice length: %d, slice capacity: %d, %#v\n", len(sc), cap(sc), sc)

		sBytes := []byte("Hello world! 你好!")
		fmt.Printf("slice length: %d, slice capacity: %d, %#v\n", len(sBytes), cap(sBytes), sBytes)

		// create a slice by resizing an existing slice,
		sd := sc[1:4]
		fmt.Printf("slice length: %d, slice capacity: %d, %#v\n", len(sd), cap(sd), sd)
		fmt.Printf("sc[0]: %d, sd[0]: %d\n", sc[0], sd[0])

		// create a slice by resizing an existing slice, again,
		se := sd[1:] // drop the first element of original slice,
		fmt.Printf("slice length: %d, slice capacity: %d, %#v\n", len(se), cap(se), se)
		fmt.Printf("sc[0]: %d, sd[0]: %d, se[0]: %d\n", sc[0], sd[0], se[0])
	}

	// make() test,
	func sliceMakeLearn() {
		// create a slice, via make(),
		var sm = make([]int, 5)
		fmt.Printf("slice length: %d, slice capacity: %d, %#v\n", len(sm), cap(sm), sm)
	}

	// slice of slice,
	func sliceOfSliceLearn() {
		// create a tic-tac-toe board, using slice of slice,
		board := [][]string{
			[]string{"_", "_", "_"},
			[]string{"_", "_", "_"},
			[]string{"_", "_", "_"},
		}

		// The players take turns.
		board[0][0] = "X"
		board[2][2] = "O"
		board[1][2] = "X"
		board[1][0] = "O"
		board[0][2] = "X"

		for i := 0; i < len(board); i++ {
			fmt.Printf("%s\n", strings.Join(board[i], " "))
		}
	}

	// slice - append,
	func sliceAppendLearn() {
		sa := []int{0, 1, 2} // a slice with length & capacity = 3,
		fmt.Printf("%s, slice length: %d, slice capacity: %d, %#v\n", "sa", len(sa), cap(sa), sa)

		sb := append(sa, 3, 4)                                                                    // append to slice, will create new sliceay if capacity is not enough,
		fmt.Printf("%s, slice length: %d, slice capacity: %d, %#v\n", "sa", len(sa), cap(sa), sa) // old slice & sliceay not change,
		fmt.Printf("%s, slice length: %d, slice capacity: %d, %#v\n", "sb", len(sb), cap(sb), sb) // a new sliceay is created for the new slice, since capacity of old sliceay is not enough,

		// change new slice, since it don't share the same sliceay as old slice, the old slice won't see the change,
		sb[0] = -1
		fmt.Printf("sa[0]: %d, sb[0]: %d\n", sa[0], sb[0])

		sc := append(sb, 5) // append to slice, will reuse the sliceay,
		fmt.Printf("%s, slice length: %d, slice capacity: %d, %#v\n", "sb", len(sb), cap(sb), sb)
		fmt.Printf("%s, slice length: %d, slice capacity: %d, %#v\n", "sc", len(sc), cap(sc), sc)

		// change new slice, since it share the same sliceay as old slice, the old slice will see the change,
		sc[0] = -2
		fmt.Printf("sb[0]: %d, sc[0]: %d\n", sb[0], sc[0])

	}

	// slice - copy,
	func sliceCopyLearn() {
		sliceA := []int{0, 1, 2, 3, 4}
		sliceB := make([]int, 5)
		fmt.Printf("sliceA, address: %p, value: %#v\n", &sliceA, sliceA)
		fmt.Printf("sliceB, address: %p, value: %#v\n", &sliceB, sliceB)

		sliceB = sliceA // copy slice,
		fmt.Printf("sliceB, address: %p, value: %#v\n", &sliceB, sliceB)
	}

	// slice - pass as param to function,
	func slicePassToFunc() {
		slice := []int{0, 1, 2, 3, 4}
		fmt.Printf("original slice:\n")
		fmt.Printf("\taddress: %p, value: %#v\n\n", &slice, slice)

		recvSliceAsParam(slice)         // pass a copy, this won't change original slice,
		recvSlicePointerAsParam(&slice) // pass a pointer, this will change original slice,

		fmt.Printf("\noriginal slice - after pass:\n")
		fmt.Printf("\taddress: %p, value: %#v\n", &slice, slice)
	}

	// receive slice as param,
	func recvSliceAsParam(slice []int) {
		fmt.Printf("slice - pass as param:\n")
		fmt.Printf("\taddress: %p, value: %#v\n", &slice, slice)

		slice[0]++
		fmt.Printf("\taddress: %p, value: %#v\n", &slice, slice)
	}

	// receive slice pointer as param,
	func recvSlicePointerAsParam(slicep *[]int) {
		fmt.Printf("slice - pass pointer as param:\n")
		fmt.Printf("\taddress: %p, value: %#v\n", slicep, *slicep)

		(*slicep)[1]++
		fmt.Printf("\taddress: %p, value: %#v\n", slicep, *slicep)
	}

	// slice - return from function,
	func sliceReturnFromFunc() {
		slice := returnSlice()
		fmt.Printf("slice - received slice:\n")
		fmt.Printf("\taddress: %p, value: %#v\n\n", &slice, slice)

		slicep := returnSlicePointer()
		fmt.Printf("slice - received slice pointer:\n")
		fmt.Printf("\taddress: %p, value: %#v\n", slicep, *slicep)
	}

	// return slice,
	func returnSlice() []int {
		slice := []int{0, 1, 2, 3, 4}

		fmt.Printf("slice - return slice:\n")
		fmt.Printf("\taddress: %p, value: %#v\n", &slice, slice)

		return slice // a copy of the slice is returned,
	}

	// return slice pointer,
	func returnSlicePointer() *[]int {
		slice := []int{0, 1, 2, 3, 4}

		fmt.Printf("slice - return slice pointer:\n")
		fmt.Printf("\taddress: %p, value: %#v\n", &slice, slice)

		return &slice // pointer of the slice is returned,
	}

	func main() {
		sliceDeclareLearn()
		// sliceMakeLearn()
		// sliceOfSliceLearn()
		// sliceAppendLearn()

		// sliceCopyLearn()

		// slicePassToFunc()
		// sliceReturnFromFunc()
	}

**slice_2d_learn.go:**

	// slice 2d learn,
	package main

	import (
		"fmt"
	)

	// size of multiple lines of bytes, xc = row length, yc = row count,
	var xc, yc = 160, 10

	// 2d slice - with multiple inner allocation,
	func slice2dMultiLearn() {
		// allocate top level slice, slice of []byte,
		lines := make([][]byte, yc)

		// loop to allocate 2nd level slice, slice of byte,
		for i := range lines {
			lines[i] = make([]byte, xc)
			fmt.Printf("sub slice[%d] len: %d\n", i, len(lines[i]))
		}

		fmt.Printf("slice len: %d\n", len(lines))
	}

	// 2d slice - with single inner allocation,
	func slice2dSingleLearn() {
		// allocate top level slice, slice of []byte,
		lines := make([][]byte, yc)

		// allocate a single large inner slice,
		bytes := make([]byte, xc*yc)

		// loope to allocate 2nd level slice, slice of byte,
		for i := range lines {
			lines[i] = bytes[i*xc : (i+1)*xc]
			fmt.Printf("sub slice[%d] len: %d\n", i, len(lines[i]))
		}

		fmt.Printf("slice len: %d\n", len(lines))
	}

	func main() {
		// slice2dMultiLearn()
		slice2dSingleLearn()
	}
