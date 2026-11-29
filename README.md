# B0RA M3NU
###### The most sexiest menu around


### Loads the Ui main source 
```lua
local library = loadstring(game:HttpGet("https://pastebin.com/raw/SHJby4rK"))() 
```

### Makes the Menu
```lua
local Window = library:CreateWindow({
	Name = "B0RA",
	BottonToggle = true,
	StartOpen = false,
})
```

### Makes a Folder for more organized stuff (OPTIONAL)
```lua
local Stuff = Window:AddFolder("Stuff")
```

### Makes a Category/Basically a named divider
```lua
Window:AddCategory("Category")
```

### Makes a Divider
```lua
Window:AddDivider()
```

### Makes a Button
```lua
Window:AddButton({
	Name = "Reset Settings",
	Callback = function()
		print("Settings reset")
	end,
})
```

### Makes a Toggle
```lua
Window:AddToggle({
	Name = "Enable Feature",
	["On/Off"] = true,
	Callback = function(v)
		print("Feature enabled:", v)
	end,
})
```

### Makes a TextBox
```lua
Window:AddTextBox({
	Name = "Label",
	Inboxname = "Type a name...",
	Callback = function(t, enterPressed)
		if enterPressed then
			print("Label set to:", t)
		end
	end,
})
```

### Makes a DropDown Menu
```lua
Window:AddDropdown({
	Name = "Mode",
	Values = { "Easy", "Normal", "Hard" },
	StartValue = "Normal",
	Callback = function(c)
		print("Mode:", c)
	end,
})
```

### Makes a Slider
```lua
Window:AddSlider({
	Name = "Intensity",
	Values = { 0, 100 },
	StartingValue = 50,
	Callback = function(sv)
		print("Intensity:", sv)
	end,
})
```

### Refresh all activitys like Bottons, Toggle, Sliders, Textboxes, Dropdown Menus, and Categories.
```lua
Window:Refresh("", "")
```

-- Refresh a control by its Name
Window:Refresh("Enable Feature", false)                  -- toggle: set off
Window:Refresh("Reset Settings", "Reset All")            -- button: rename
Window:Refresh("Label", "Hello")                         -- text box: set text
Window:Refresh("Intensity", 0, 200, 150)                 -- slider: min, max, value
Window:Refresh("Mode", { "Easy", "Hard" }, "Hard")       -- dropdown: new list, pick one
Window:Refresh("General", "Main Settings")               -- category: rename
Window:Refresh()                                         -- refresh everything
