# CloneX-Hub
**Hello Friends, I have made a hub shaped like an admin panel doors. Enjoy!**

# **Window**
```lua
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/arkanzulfadliputra-oss/MyHub/refs/heads/main/CloneX/Source.lua"))()

local win = Library:Window({
    Title = "ScriptGaming Hub",
    Subtitle = "By ScriptGaming",
    Icon = "120644533930913",
    ToggleUIKeybind = Enum.KeyCode.RightShift,
    SizeUI = UDim2.new(0, 450, 0, 350),
    Shadow = true, -- Efek bayangan
    FolderName = "ScriptGaming/Assets",
    
    OpenHubEdit = {
        OpenButtonTitle = "Open Hub",
        OpenButtonIcon = "120644533930913" 
    }
})
```

# **Tab**
```lua
local tab1 = win:Tab("Main Menu", "rbxassetid://6031075937")
local tab2 = win:Tab("Settings", "https://cdn-icons-png.flaticon.com/512/126/126472.png")
local tab3 = win:Tab("Credits")
```

# **Section**
```lua
local sec1 = Library.Section(tab1, "Test")
```

# **Button**
```lua
Library.Button(sec1, "Kill Aura", function()
    print("Clicked")
end)
```

# **Toggle**
```lua
local autoFarm = Library.Toggle(sec1, "Auto Farm", false, function(state)
    if state then
        print("Auto Farm ON")
    else
        print("Auto Farm OFF")
    end
end)

---Opsional
print(autoFarm:GetState())
```

# **Slider**
```lua
Library.Slider(sec1, "Walk Speed", 16, 100, 16, function(value)
    game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = value
end)
```

# **Dropdown**
```lua
local team = Library.Dropdown(sec1, "Select Team", {"Red", "Blue", "Green"}, function(selected)
    print("Team Selecting:", selected)
end)
```

# **InputBox**
```lua
Library.InputBox(sec2, "Custom Text", "Ketik disini...", function(text, enterPressed)
    if enterPressed then
        print("Typing...:", text)
    end
end)
```

# **Keybind**
```lua
Library.Keybind(sec2, "Keybind", Enum.KeyCode.F, function(key)
    print("Keybind:", key.Name)
end)
```

# **Path**
```lua
local path = win._folder .. "/MyConfig.json"
writefile(path, "Check Config")
