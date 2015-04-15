All the code below can be executed in Lua

```lua
-- This is a line comment

print("Hello there!") -- prints out Hello there!
print(25)

-- Variables
name = "John"    -- this is a string variable
age = 14         -- this is a number variable
working = false  -- this is a boolean variable
money = nil      -- this is no-value

-- You can concatenate variables
print("My name is " + name + " and I'm " + age + " years old")

-- this is a table
player = {
	name = "Paul O'Connell",
	age = 35,
	captain = true
}
player.weight = 110

print(player.name)
print(player.age)
print(player.captain)

-- Statements


-- Functions

function sum(a, b)
	return a + b
end

a = 3
result = sum(a, 5)
print(result)
```
