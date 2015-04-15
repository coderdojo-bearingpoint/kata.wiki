All the code below can be executed in Lua

```lua
-- This is a comment

print("Hello there!") -- prints out Hello there!
print(25)

-- Variables
name = "John"    -- this is a string variable
age = 14         -- this is a number variable
working = false  -- this is a boolean variable
money = nil      -- this is a variable with no value

print(name) -- Prints the variable name

print("My name is " .. name .. " and I'm " .. age .. " years old") -- concatenate strings and variables
print(2 * age + 10) -- these are arithmetic calculations

-- this is a table with 3 fields
player = {
	name = "Paul O'Connell",
	age = 35,
	captain = true
}
player.weight = 110     -- you can add more fields after the table is created
player["weight"] = 110  -- this is another way of doing the same

player2 = {}            -- this is an empty table

print(player.age)
print(player.name .. " is the same as " .. player["name"])

player.age = nil  -- this deletes the age field

-- Statements


-- this defines a function that sums two numbers "a" and "b"
function sum(a, b)
	return a + b
end

a = 3
result = sum(a, 5)  -- you can call the function with any numbers
print(result)
print(sum(2, 4))
```
