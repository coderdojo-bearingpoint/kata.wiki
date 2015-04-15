# Lua Cheat Sheet

## Hello world!

``lua
-- This is a comment

print("Hello there!") -- prints out Hello there!
```

## Variables

```lua
name = "John" -- this is a string
age = 14
working = false
money = nil

print("My name is " + name + " and I'm " + age + " years old")
```

```lua
player = {
	name = "Paul O'Connell",
	age = 35,
	captain = true
}
player.weight = 110

print(player.name)
print(player.age)
print(player.captain)
```

## Statements


## Functions

```lua
function sum(a, b)
	return a + b
end

a = 3
result = sum(a, 5)
print(result)
```