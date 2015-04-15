All the code below can be executed in Lua

```lua
-- This is a line comment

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

-- this is a table
player = {
	name = "Paul O'Connell",
	age = 35,
	captain = true
}
player.weight = 110     -- you can add more variables after
player["weight"] = 110  -- this is another way of doing the same

print(player.age)
print(player.name .. " is the same as " .. player["name"])

-- Statements


-- Functions

function sum(a, b)
	return a + b
end

a = 3
result = sum(a, 5)
print(result)
```
