# B0RA M3NU
###### The most sexiest menu around

### Loads the main sorce
```lua
local library = loadstring(game:HttpGet("https://pastebin.com/raw/SHJby4rK"))() 
```

### Creating the Menu
```lua
local Window = library:CreateWindow({
    Name = "B0RA",
    BottonToggle = true,
    StartOpen = false,
})
```

### Creating a Folder for more organized stuff (OPTIONAL)
```lua
local Stuff = Window:AddFolder({
    Name = "Stuff",
    Description = "A Folder",
})
```

### Creating a Category/Basically a named divider
```lua
Window:AddCategory("Category")
```

### Creating a Divider
```lua
Window:AddDivider()
```

### Creating a Button
```lua
Window:AddButton({
    Name = "Reset Settings",
    Description = "A Button",
    Callback = function()
        print("Settings reset")
    end,
})
```

### Creating a Toggle
```lua
Window:AddToggle({
    Name = "Enable Feature",
    Description = "A Toggle",
    ["Start On"] = false,
    Callback = function(v)
        print("Feature enabled:", v)
    end,
})
```

### Creating a DropDown Menu
```lua
Window:AddDropdown({
    Name = "Mode",
    Description = "A DropDown",
    MultiSelect = true,
    Values = { "Easy", "Normal", "Hard" },
    StartValue = { "Normal" },
    Callback = function(c)
        print("Mode:", table.concat(c, ", "))
    end,
})
```

### Creating a TextBox
```lua
Window:AddTextBox({
    Name = "Label",
    Description = "A TextBox",
    Inboxname = "Type a name...",
    Callback = function(t, enterPressed)
        if enterPressed then
            print("Label set to:", t)
        end
    end,
})
```

### Creating a Slider
```lua
Window:AddSlider({
    Name = "Intensity",
    Description = "A Slider",
    Values = { 0, 100 },
    StartingValue = 50,
    Callback = function(sv)
        print("Intensity:", sv)
    end,
})
```

### Refresh all elements like Bottons, Toggle, Sliders, Textboxes, Dropdown Menus, and Categories.
```lua
Window:Refresh("", "")
```

### EXAMPLES OF REFRESH
```lua
-- Toggle
Window:Refresh("Enable Feature")          -- redraw it
Window:Refresh("Enable Feature", false)   -- turn it off

-- Button
Window:Refresh("Reset Settings", "Reset All")   -- rename it

-- Text box
Window:Refresh("Label")                   -- clear it
Window:Refresh("Label", "Hello")          -- fill it with "Hello"

-- Slider
Window:Refresh("Intensity")               -- redraw it
Window:Refresh("Intensity", 0, 200, 150)  -- range 0-200, jump to 150

-- Dropdown
Window:Refresh("Mode", { "Easy", "Normal", "Hard", "Insane" })             -- new list
Window:Refresh("Mode", { "Easy", "Normal", "Hard", "Insane" }, "Insane")   -- new list, pick Insane

-- Category
Window:Refresh("General", "Main Settings")   -- rename the heading

-- Everything at once
Window:Refresh()
```
