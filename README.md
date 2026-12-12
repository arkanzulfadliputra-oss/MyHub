# CloneX-Hub
**Hello Friends, I have made a hub shaped like an admin panel door. Enjoy!**
# **Window**
```lua
local Library = loadstring(game:HttpGet("URL_SCRIPT_LO_DI_SINI"))() -- Sesuaikan URL

local win = Library:Window({
    Title = "ScriptGaming Hub",
    Subtitle = "Premium Edition",
    Icon = "120644533930913", -- ID atau Link .png
    ToggleUIKeybind = Enum.KeyCode.RightShift, -- Ganti keybind buka/tutup
    SizeUI = UDim2.new(0, 450, 0, 350), -- Lebar, Tinggi
    Shadow = true, -- Efek bayangan
    FolderName = "ScriptGaming/Assets", -- Path folder (bisa dipake buat config)
    
    -- Fitur Tombol "Open Hub" pas window ditutup
    OpenHubEdit = {
        OpenButtonTitle = "Buka Hub",
        OpenButtonIcon = "120644533930913" 
    }
})
```
