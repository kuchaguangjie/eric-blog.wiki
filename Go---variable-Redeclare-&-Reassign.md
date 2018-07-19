# Go - variable Redeclare & Reassign

## With `var`  

It could only redeclare a local variable in local scope, and hide variable in outer scope if any.  
Could not declare the same variable at the same scope twice.

## With `:=`  
It only sees variable in current local scope.  
Each time use `:=` must have at least one new variable in the list, to be declared in current scope.

**Rules** for `:=` - declare or assign:  
* If a variable already exists in current scope.  
  Then will reassign it, without creating a new variable.
* If a variable not exists in current scope yet.  
  Then will declare a new one in current scope, and hide variable in outer scope if anY.

**Usage: ** 
* Reassign `err` variable multiple times, when check error conditions in the same scope.  

e.g:

	// err is first declared,
	f, err := os.Open(name)
	if err != nil {
	    return err
	}

	// err is reassigned,
	d, err := f.Stat()
	if err != nil {
	    f.Close()
	    return err
	}

	codeUsing(f, d)

## Code example

**variable_reassign_and_redeclare.go:**

	package main

	import "fmt"

	// redeclare or reassign a variable in local scope,
	func varRedeclareAndReassign() {
		var x int = 1
		var y int = 2
		fmt.Printf("outer scope:\tx = %d, y = %d\n\n", x, y)

		{
			fmt.Printf("(%s - via '%s')\n", "redeclare", "var")
			// redeclare via "var" in local scope, it create a new variable visible only in current local scope,
			// could do it only once in the same local scope,
			var x int = 10
			fmt.Printf("local scope:\tx = %d, y = %d\n", x, y)
		}
		fmt.Printf("outer scope:\tx = %d, y = %d\n\n", x, y)

		{
			fmt.Printf("(%s - via '%s')\n", "redeclare", ":=")
			// redeclare via ":=" in local scope, it create new variables visible only in current local scope,
			x, y := 100, 200
			fmt.Printf("local scope:\tx = %d, y = %d\n", x, y)

			fmt.Printf("\n(%s - via '%s')\n", "redeclare or reassign", ":=")
			// redeclare or reassign in local scope, there must be at least 1 new variable,
			// variables already exists in local scope are reassigned,
			// variables not exists yet are declared,
			x, y, z := 1000, 2000, 3000
			fmt.Printf("local scope:\tx = %d, y = %d, z = %d\n", x, y, z)
		}
		fmt.Printf("outer scope:\tx = %d, y = %d\n\n", x, y)

		// redeclare or reassign in local scope, there must be at least 1 new variable,
		x, y, z := -1, -2, -3
		fmt.Printf("outer scope:\tx = %d, y = %d, z = %d\n\n", x, y, z)
	}

	func main() {
		varRedeclareAndReassign()
	}

**Execute:**

> go run variable_reassign_and_redeclare.go 

**Output:**

	outer scope:	x = 1, y = 2

	(redeclare - via 'var')
	local scope:	x = 10, y = 2
	outer scope:	x = 1, y = 2

	(redeclare - via ':=')
	local scope:	x = 100, y = 200

	(redeclare or reassign - via ':=')
	local scope:	x = 1000, y = 2000, z = 3000
	outer scope:	x = 1, y = 2

	outer scope:	x = -1, y = -2, z = -3
