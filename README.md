# CloneX-Hub
**Hello Friends, I have made a hub shaped like an admin panel door. Enjoy!**
# **Window**
```lua 
local Library = {}
Library.__index = Library

local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local HttpService = game:GetService("HttpService")

local PEACH = Color3.fromRGB(255, 222, 189)
local BG_DARK = Color3.fromRGB(38, 25, 25)
local BG_MID = Color3.fromRGB(50, 32, 32)
local BG_TAB = Color3.fromRGB(30, 18, 18)
local BG_ELEMENT = Color3.fromRGB(44, 28, 28)
local FONT = Enum.Font.Oswald

local function makeCorner(parent, radius)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(radius or 0.1, 0)
    c.Parent = parent
    return c
end

local function makeStroke(parent, thickness, color)
    local s = Instance.new("UIStroke")
    s.Thickness = thickness or 1.5
    s.Color = color or PEACH
    s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    s.LineJoinMode = Enum.LineJoinMode.Round
    s.Parent = parent
    return s
end

local function makePadding(parent, l, r, t, b)
    local p = Instance.new("UIPadding")
    p.PaddingLeft = UDim.new(l or 0.015, 0)
    p.PaddingRight = UDim.new(r or 0.05, 0)
    p.PaddingTop = UDim.new(t or 0.05, 0)
    p.PaddingBottom = UDim.new(b or 0.05, 0)
    p.Parent = parent
    return p
end

local function makeLabel(parent, text, size, pos, anchor)
    local l = Instance.new("TextLabel")
    l.Text = text
    l.Font = FONT
    l.TextColor3 = PEACH
    l.TextScaled = true
    l.BackgroundTransparency = 1
    l.Size = size or UDim2.new(1, 0, 0, 20)
    l.Position = pos or UDim2.new(0, 0, 0, 0)
    l.AnchorPoint = anchor or Vector2.new(0, 0)
    l.Parent = parent
    return l
end

local function getIconImage(icon)
    if not icon or icon == "" then return "" end
    if string.find(icon, "http") then
        return icon
    elseif string.find(icon, "rbxassetid") then
        return icon
    else
        return "rbxassetid://" .. tostring(icon)
    end
end

function Library:Window(config)
    local self = setmetatable({}, Library)
    self._tabs = {}
    self._activeTab = nil
    self._minimized = false
    
    local title = config.Title or "Library Hub"
    local subtitle = config.Subtitle or ""
    local logoId = config.Icon
    local toggleKey = config.ToggleUIKeybind or Enum.KeyCode.K
    local sizeUI = config.SizeUI or UDim2.new(0, 400, 0, 320)
    local shadowEnabled = config.Shadow or true
    local folderName = config.FolderName or "MyHub"
    
    local openHubConfig = config.OpenHubEdit or {}
    local openTitle = openHubConfig.OpenButtonTitle or "Open Hub"
    local openIcon = openHubConfig.OpenButtonIcon
    
    self._folder = folderName
    
    local sg = Instance.new("ScreenGui")
    sg.Name = "LibraryHub"
    sg.ResetOnSpawn = false
    sg.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    sg.Parent = game:GetService("CoreGui")

    local openBtn = Instance.new("TextButton")
    openBtn.Text = openTitle
    openBtn.Font = FONT
    openBtn.TextColor3 = PEACH
    openBtn.TextScaled = true
    openBtn.Size = UDim2.new(0, 100, 0, 28)
    openBtn.Position = UDim2.new(0, 10, 1, -38)
    openBtn.BackgroundColor3 = BG_TAB
    openBtn.BorderSizePixel = 0
    openBtn.ZIndex = 200
    openBtn.Visible = false
    openBtn.Parent = sg
    makeCorner(openBtn, 0.2)
    makeStroke(openBtn, 1)

    if openIcon then
        openBtn.Text = ""
        openBtn.TextXAlignment = Enum.TextXAlignment.Left
        makePadding(openBtn, 0.25, 0.05, 0, 0)

        local btnIcon = Instance.new("ImageLabel")
        btnIcon.Size = UDim2.new(0, 18, 0, 18)
        btnIcon.Position = UDim2.new(0, 4, 0.5, 0)
        btnIcon.AnchorPoint = Vector2.new(0, 0.5)
        btnIcon.BackgroundTransparency = 1
        btnIcon.Image = getIconImage(openIcon)
        btnIcon.ZIndex = 201
        btnIcon.Parent = openBtn
        
        local btnText = makeLabel(openBtn, openTitle, UDim2.new(1, -24, 1, 0), UDim2.new(0, 24, 0, 0))
        btnText.TextXAlignment = Enum.TextXAlignment.Left
        btnText.ZIndex = 201
    end

    local main = Instance.new("Frame")
    main.Name = "Main"
    main.Size = sizeUI
    main.Position = UDim2.new(0.5, -sizeUI.X.Offset/2, 0.5, -sizeUI.Y.Offset/2)
    main.BackgroundColor3 = BG_DARK
    main.BorderSizePixel = 0
    main.ClipsDescendants = true
    main.Parent = sg
    makeCorner(main, 0.05)
    makeStroke(main, 2)

    if shadowEnabled then
        local shadow = Instance.new("ImageLabel")
        shadow.Name = "Shadow"
        shadow.Size = UDim2.new(1, 30, 1, 30)
        shadow.Position = UDim2.new(0, -15, 0, -15)
        shadow.BackgroundTransparency = 1
        shadow.Image = "rbxassetid://6014261993"
        shadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
        shadow.ImageTransparency = 0.5
        shadow.ScaleType = Enum.ScaleType.Slice
        shadow.SliceCenter = Rect.new(49, 49, 450, 450)
        shadow.ZIndex = 0
        shadow.Parent = main
    end

    local titleBar = Instance.new("Frame")
    titleBar.Size = UDim2.new(1, 0, 0, 32)
    titleBar.Position = UDim2.new(0, 0, 0, 0)
    titleBar.BackgroundColor3 = BG_TAB
    titleBar.BorderSizePixel = 0
    titleBar.ZIndex = 2
    titleBar.Parent = main
    makeCorner(titleBar, 0.08)

    local logoImg = Instance.new("ImageLabel")
    logoImg.Size = UDim2.new(0, 24, 0, 24)
    logoImg.Position = UDim2.new(0, 4, 0.5, 0)
    logoImg.AnchorPoint = Vector2.new(0, 0.5)
    logoImg.BackgroundTransparency = 1
    logoImg.Image = logoId and getIconImage(logoId) or ""
    logoImg.ZIndex = 3
    logoImg.Parent = titleBar

    local titleLabel = makeLabel(titleBar, title,
        UDim2.new(1, -90, 1, 0), UDim2.new(0, 32, 0, 0))
    titleLabel.TextXAlignment = Enum.TextXAlignment.Left
    titleLabel.ZIndex = 3

    if subtitle ~= "" then
        titleLabel.Size = UDim2.new(1, -90, 0.6, 0)
        titleLabel.Position = UDim2.new(0, 32, 0.1, 0)
        local subLabel = makeLabel(titleBar, subtitle,
            UDim2.new(1, -90, 0.4, 0), UDim2.new(0, 32, 0.6, 0))
        subLabel.TextColor3 = Color3.fromRGB(180, 150, 130)
        subLabel.TextXAlignment = Enum.TextXAlignment.Left
        subLabel.ZIndex = 3
    end

    local minBtn = Instance.new("TextButton")
    minBtn.Text = "—"
    minBtn.Font = FONT
    minBtn.TextColor3 = PEACH
    minBtn.TextScaled = true
    minBtn.Size = UDim2.new(0, 24, 0, 20)
    minBtn.Position = UDim2.new(1, -56, 0.5, 0)
    minBtn.AnchorPoint = Vector2.new(0, 0.5)
    minBtn.BackgroundColor3 = BG_ELEMENT
    minBtn.BorderSizePixel = 0
    minBtn.ZIndex = 4
    minBtn.Parent = titleBar
    makeCorner(minBtn, 0.3)
    makeStroke(minBtn, 1)

    local closeBtn = Instance.new("TextButton")
    closeBtn.Text = "✕"
    closeBtn.Font = FONT
    closeBtn.TextColor3 = PEACH
    closeBtn.TextScaled = true
    closeBtn.Size = UDim2.new(0, 24, 0, 20)
    closeBtn.Position = UDim2.new(1, -28, 0.5, 0)
    closeBtn.AnchorPoint = Vector2.new(0, 0.5)
    closeBtn.BackgroundColor3 = BG_ELEMENT
    closeBtn.BorderSizePixel = 0
    closeBtn.ZIndex = 4
    closeBtn.Parent = titleBar
    makeCorner(closeBtn, 0.3)
    makeStroke(closeBtn, 1)

    local dragging, dragStart, frameStart = false, nil, nil
    titleBar.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1
            or i.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = i.Position
            frameStart = main.Position
        end
    end)
    UserInputService.InputChanged:Connect(function(i)
        if dragging and (
            i.UserInputType == Enum.UserInputType.MouseMovement or
            i.UserInputType == Enum.UserInputType.Touch
        ) then
            local delta = i.Position - dragStart
            main.Position = UDim2.new(
                frameStart.X.Scale, frameStart.X.Offset + delta.X,
                frameStart.Y.Scale, frameStart.Y.Offset + delta.Y
            )
        end
    end)
    UserInputService.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1
            or i.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)

    local miniSize = UDim2.new(0, sizeUI.X.Offset, 0, 32)

    minBtn.MouseButton1Click:Connect(function()
        self._minimized = not self._minimized
        if self._minimized then
            minBtn.Text = "+"
            TweenService:Create(main, TweenInfo.new(0.2), {Size = miniSize}):Play()
        else
            minBtn.Text = "—"
            TweenService:Create(main, TweenInfo.new(0.2), {Size = sizeUI}):Play()
        end
    end)

    closeBtn.MouseButton1Click:Connect(function()
        main.Visible = false
        openBtn.Visible = true
    end)
    openBtn.MouseButton1Click:Connect(function()
        main.Visible = true
        openBtn.Visible = false
    end)

    UserInputService.InputBegan:Connect(function(i, gp)
        if gp then return end
        if i.KeyCode == toggleKey then
            main.Visible = not main.Visible
            openBtn.Visible = not main.Visible
        end
    end)

    local searchBar = Instance.new("Frame")
    searchBar.Name = "SearchBar"
    searchBar.Size = UDim2.new(1, -8, 0, 26)
    searchBar.Position = UDim2.new(0, 4, 0, 36)
    searchBar.BackgroundColor3 = BG_TAB
    searchBar.BorderSizePixel = 0
    searchBar.Parent = main
    makeCorner(searchBar, 0.15)
    makeStroke(searchBar, 1)

    local searchIcon = Instance.new("ImageLabel")
    searchIcon.Size = UDim2.new(0, 16, 0, 16)
    searchIcon.Position = UDim2.new(0, 6, 0.5, 0)
    searchIcon.AnchorPoint = Vector2.new(0, 0.5)
    searchIcon.BackgroundTransparency = 1
    searchIcon.Image = "rbxassetid://3926305904"
    searchIcon.ImageColor3 = PEACH
    searchIcon.Parent = searchBar

    local searchBox = Instance.new("TextBox")
    searchBox.Size = UDim2.new(1, -30, 1, 0)
    searchBox.Position = UDim2.new(0, 26, 0, 0)
    searchBox.BackgroundTransparency = 1
    searchBox.PlaceholderText = "Search..."
    searchBox.PlaceholderColor3 = Color3.fromRGB(140, 110, 100)
    searchBox.Text = ""
    searchBox.Font = FONT
    searchBox.TextColor3 = PEACH
    searchBox.TextScaled = true
    searchBox.TextXAlignment = Enum.TextXAlignment.Left
    searchBox.ClearTextOnFocus = false
    searchBox.Parent = searchBar

    local tabPanel = Instance.new("Frame")
    tabPanel.Name = "TabPanel"
    tabPanel.Size = UDim2.new(0, 88, 1, -74)
    tabPanel.Position = UDim2.new(0, 4, 0, 66)
    tabPanel.BackgroundColor3 = BG_TAB
    tabPanel.BorderSizePixel = 0
    tabPanel.Parent = main
    makeCorner(tabPanel, 0.05)

    local tabList = Instance.new("UIListLayout")
    tabList.SortOrder = Enum.SortOrder.LayoutOrder
    tabList.Padding = UDim.new(0, 4)
    tabList.Parent = tabPanel
    makePadding(tabPanel, 0.05, 0.05, 0.03, 0.03)

    local pagePanel = Instance.new("Frame")
    pagePanel.Name = "PagePanel"
    pagePanel.Size = UDim2.new(1, -100, 1, -74)
    pagePanel.Position = UDim2.new(0, 96, 0, 66)
    pagePanel.BackgroundColor3 = BG_MID
    pagePanel.BorderSizePixel = 0
    pagePanel.ClipsDescendants = true
    pagePanel.Parent = main
    makeCorner(pagePanel, 0.05)

    self._sg = sg
    self._main = main
    self._tabPanel = tabPanel
    self._pagePanel = pagePanel
    self._openBtn = openBtn

    searchBox:GetPropertyChangedSignal("Text"):Connect(function()
        local query = string.lower(searchBox.Text)
        if self._activeTab then
            for _, sec in ipairs(self._activeTab._sections) do
                local match = false
                if query == "" then
                    match = true
                else
                    for _, child in ipairs(sec._frame:GetChildren()) do
                        if child:IsA("TextButton") or child:IsA("TextLabel") then
                            if string.find(string.lower(child.Text), query, 1, true) then
                                match = true
                                break
                            end
                        elseif child:IsA("Frame") then
                            for _, subChild in ipairs(child:GetChildren()) do
                                if subChild:IsA("TextLabel") and string.find(string.lower(subChild.Text), query, 1, true) then
                                    match = true
                                    break
                                end
                            end
                        end
                    end
                end
                sec._frame.Visible = match
            end
        end
    end)

    return self
end

function Library:Tab(name, icon)
    local tabData = {_sections = {}}

    local btn = Instance.new("TextButton")
    btn.Text = name
    btn.Font = FONT
    btn.TextColor3 = PEACH
    btn.TextScaled = true
    btn.Size = UDim2.new(1, 0, 0, 28)
    btn.BackgroundColor3 = BG_ELEMENT
    btn.BorderSizePixel = 0
    btn.LayoutOrder = #self._tabs + 1
    btn.Parent = self._tabPanel
    makeCorner(btn, 0.15)
    makeStroke(btn, 1)
    makePadding(btn, 0.2, 0.05, 0, 0)

    if icon then
        local iconImg = Instance.new("ImageLabel")
        iconImg.Size = UDim2.new(0, 16, 0, 16)
        iconImg.Position = UDim2.new(0, 4, 0.5, 0)
        iconImg.AnchorPoint = Vector2.new(0, 0.5)
        iconImg.BackgroundTransparency = 1
        iconImg.Image = getIconImage(icon)
        iconImg.ZIndex = 2
        iconImg.Parent = btn
        btn.TextXAlignment = Enum.TextXAlignment.Left
    else
        btn.TextXAlignment = Enum.TextXAlignment.Center
    end

    local page = Instance.new("ScrollingFrame")
    page.Name = name .. "_Page"
    page.Size = UDim2.new(1, 0, 1, 0)
    page.Position = UDim2.new(0, 0, 0, 0)
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 3
    page.ScrollBarImageColor3 = PEACH
    page.CanvasSize = UDim2.new(0, 0, 0, 0)
    page.ScrollingDirection = Enum.ScrollingDirection.Y
    page.ClipsDescendants = true
    page.Visible = false
    page.Parent = self._pagePanel

    local container = Instance.new("Frame")
    container.Name = "Container"
    container.Size = UDim2.new(1, 0, 0, 0)
    container.AutomaticSize = Enum.AutomaticSize.Y
    container.BackgroundTransparency = 1
    container.BorderSizePixel = 0
    container.Position = UDim2.new(0, 0, 0, 0)
    container.Parent = page

    local pageList = Instance.new("UIListLayout")
    pageList.SortOrder = Enum.SortOrder.LayoutOrder
    pageList.Padding = UDim.new(0, 6)
    pageList.Parent = container

    local pad = Instance.new("UIPadding")
    pad.PaddingLeft = UDim.new(0, 4)
    pad.PaddingRight = UDim.new(0, 4)
    pad.PaddingTop = UDim.new(0, 4)
    pad.PaddingBottom = UDim.new(0, 8)
    pad.Parent = container

    pageList:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        page.CanvasSize = UDim2.new(0, 0, 0, pageList.AbsoluteContentSize.Y + 16)
    end)

    btn.MouseButton1Click:Connect(function()
        for _, t in ipairs(self._tabs) do
            t._page.Visible = false
            t._btn.BackgroundColor3 = BG_ELEMENT
        end
        page.Visible = true
        btn.BackgroundColor3 = BG_TAB
        self._activeTab = tabData
    end)

    tabData._page = page
    tabData._container = container
    tabData._btn = btn
    tabData._window = self

    table.insert(self._tabs, tabData)

    if #self._tabs == 1 then
        page.Visible = true
        btn.BackgroundColor3 = BG_TAB
        self._activeTab = tabData
    end

    return tabData
end

function Library.Section(tab, name)
    local sec = {}
    if not tab._sections then tab._sections = {} end

    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, -6, 0, 0)
    frame.AutomaticSize = Enum.AutomaticSize.Y
    frame.BackgroundColor3 = BG_ELEMENT
    frame.BorderSizePixel = 0
    frame.LayoutOrder = #tab._sections + 1
    frame.Parent = tab._container
    makeCorner(frame, 0.08)
    makePadding(frame, 0.03, 0.03, 0.02, 0.02)

    local sectionList = Instance.new("UIListLayout")
    sectionList.SortOrder = Enum.SortOrder.LayoutOrder
    sectionList.Padding = UDim.new(0, 5)
    sectionList.Parent = frame

    if name then
        local lbl = makeLabel(frame, name, UDim2.new(1, 0, 0, 18))
        lbl.LayoutOrder = 0
    end

    sec._frame = frame
    sec._list = sectionList
    sec._order = 1
    table.insert(tab._sections, sec)
    return sec
end

function Library.Paragraph(sec, title, body)
    local holder = Instance.new("Frame")
    holder.Size = UDim2.new(1, 0, 0, 0)
    holder.AutomaticSize = Enum.AutomaticSize.Y
    holder.BackgroundTransparency = 1
    holder.LayoutOrder = sec._order
    holder.Parent = sec._frame
    sec._order += 1

    local list = Instance.new("UIListLayout")
    list.SortOrder = Enum.SortOrder.LayoutOrder
    list.Padding = UDim.new(0, 2)
    list.Parent = holder

    if title and title ~= "" then
        local t = makeLabel(holder, title, UDim2.new(1, 0, 0, 16))
        t.LayoutOrder = 0
        t.TextXAlignment = Enum.TextXAlignment.Left
        t.Font = Enum.Font.OswaldHeavy
    end

    local b = Instance.new("TextLabel")
    b.Text = body or ""
    b.Font = FONT
    b.TextColor3 = Color3.fromRGB(210, 185, 165)
    b.TextScaled = false
    b.TextSize = 12
    b.TextWrapped = true
    b.TextXAlignment = Enum.TextXAlignment.Left
    b.BackgroundTransparency = 1
    b.Size = UDim2.new(1, 0, 0, 0)
    b.AutomaticSize = Enum.AutomaticSize.Y
    b.LayoutOrder = 1
    b.Parent = holder

    return holder
end

function Library.Label(sec, text)
    local lbl = Instance.new("TextLabel")
    lbl.Text = text or ""
    lbl.Font = FONT
    lbl.TextColor3 = PEACH
    lbl.TextScaled = true
    lbl.BackgroundTransparency = 1
    lbl.Size = UDim2.new(1, 0, 0, 20)
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.LayoutOrder = sec._order
    lbl.Parent = sec._frame
    sec._order += 1

    return {
        SetText = function(_, t) lbl.Text = t end,
        GetText = function() return lbl.Text end,
    }
end

function Library.Button(sec, text, callback)
    local btn = Instance.new("TextButton")
    btn.Text = text
    btn.Font = FONT
    btn.TextColor3 = PEACH
    btn.TextScaled = true
    btn.Size = UDim2.new(1, 0, 0, 26)
    btn.BackgroundColor3 = BG_TAB
    btn.BorderSizePixel = 0
    btn.LayoutOrder = sec._order
    btn.Parent = sec._frame
    makeCorner(btn, 0.15)
    makeStroke(btn, 1)
    sec._order += 1

    btn.MouseButton1Click:Connect(function()
        TweenService:Create(btn, TweenInfo.new(0.1), {BackgroundColor3 = PEACH}):Play()
        task.delay(0.1, function()
            TweenService:Create(btn, TweenInfo.new(0.1), {BackgroundColor3 = BG_TAB}):Play()
        end)
        if callback then callback() end
    end)
    return btn
end

function Library.Toggle(sec, text, default, callback)
    local state = default or false

    local holder = Instance.new("Frame")
    holder.Size = UDim2.new(1, 0, 0, 26)
    holder.BackgroundTransparency = 1
    holder.LayoutOrder = sec._order
    holder.Parent = sec._frame
    sec._order += 1

    makeLabel(holder, text, UDim2.new(0.7, 0, 1, 0))

    local track = Instance.new("Frame")
    track.Size = UDim2.new(0, 44, 0, 20)
    track.Position = UDim2.new(1, -48, 0.5, 0)
    track.AnchorPoint = Vector2.new(0, 0.5)
    track.BackgroundColor3 = BG_TAB
    track.BorderSizePixel = 0
    track.Parent = holder
    makeCorner(track, 0.5)
    makeStroke(track, 1)

    local knob = Instance.new("Frame")
    knob.Size = UDim2.new(0, 14, 0, 14)
    knob.Position = state and UDim2.new(1, -17, 0.5, 0) or UDim2.new(0, 3, 0.5, 0)
    knob.AnchorPoint = Vector2.new(0, 0.5)
    knob.BackgroundColor3 = PEACH
    knob.BorderSizePixel = 0
    knob.Parent = track
    makeCorner(knob, 0.5)

    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 1, 0)
    btn.BackgroundTransparency = 1
    btn.Text = ""
    btn.Parent = holder

    btn.MouseButton1Click:Connect(function()
        state = not state
        TweenService:Create(knob, TweenInfo.new(0.15), {
            Position = state and UDim2.new(1, -17, 0.5, 0) or UDim2.new(0, 3, 0.5, 0)
        }):Play()
        if callback then callback(state) end
    end)
    return {GetState = function() return state end}
end

function Library.Switch(sec, text, default, callback)
    local state = default or false

    local holder = Instance.new("Frame")
    holder.Size = UDim2.new(1, 0, 0, 26)
    holder.BackgroundTransparency = 1
    holder.LayoutOrder = sec._order
    holder.Parent = sec._frame
    sec._order += 1

    makeLabel(holder, text, UDim2.new(0.65, 0, 1, 0))

    local track = Instance.new("Frame")
    track.Size = UDim2.new(0, 50, 0, 22)
    track.Position = UDim2.new(1, -54, 0.5, 0)
    track.AnchorPoint = Vector2.new(0, 0.5)
    track.BackgroundColor3 = BG_MID
    track.BorderSizePixel = 0
    track.Parent = holder
    makeCorner(track, 0.3)
    makeStroke(track, 1.5)

    local knob = Instance.new("Frame")
    knob.Size = UDim2.new(0, 16, 0, 16)
    knob.Position = state and UDim2.new(1, -19, 0.5, 0) or UDim2.new(0, 3, 0.5, 0)
    knob.AnchorPoint = Vector2.new(0, 0.5)
    knob.BackgroundColor3 = PEACH
    knob.BorderSizePixel = 0
    knob.Parent = track
    makeCorner(knob, 0.3)
    makeStroke(knob, 1)

    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 1, 0)
    btn.BackgroundTransparency = 1
    btn.Text = ""
    btn.Parent = holder

    btn.MouseButton1Click:Connect(function()
        state = not state
        TweenService:Create(knob, TweenInfo.new(0.12), {
            Position = state and UDim2.new(1, -19, 0.5, 0) or UDim2.new(0, 3, 0.5, 0)
        }):Play()
        if callback then callback(state) end
    end)
    return {GetState = function() return state end}
end

function Library.Slider(sec, text, min, max, default, callback)
    min = min or 0
    max = max or 100
    local val = default or min

    local holder = Instance.new("Frame")
    holder.Size = UDim2.new(1, 0, 0, 40)
    holder.BackgroundTransparency = 1
    holder.LayoutOrder = sec._order
    holder.Parent = sec._frame
    sec._order += 1

    local labelRow = Instance.new("Frame")
    labelRow.Size = UDim2.new(1, 0, 0, 16)
    labelRow.BackgroundTransparency = 1
    labelRow.Parent = holder

    makeLabel(labelRow, text, UDim2.new(0.7, 0, 1, 0))
    local valLbl = makeLabel(labelRow, tostring(val),
        UDim2.new(0.3, 0, 1, 0), UDim2.new(0.7, 0, 0, 0))
    valLbl.TextXAlignment = Enum.TextXAlignment.Right

    local track = Instance.new("Frame")
    track.Size = UDim2.new(1, 0, 0, 10)
    track.Position = UDim2.new(0, 0, 0, 22)
    track.BackgroundColor3 = BG_TAB
    track.BorderSizePixel = 0
    track.Parent = holder
    makeCorner(track, 0.5)
    makeStroke(track, 1)

    local fill = Instance.new("Frame")
    fill.Size = UDim2.new((val - min) / (max - min), 0, 1, 0)
    fill.BackgroundColor3 = PEACH
    fill.BorderSizePixel = 0
    fill.Parent = track
    makeCorner(fill, 0.5)

    local knob = Instance.new("Frame")
    knob.Size = UDim2.new(0, 14, 0, 14)
    knob.Position = UDim2.new((val - min) / (max - min), -7, 0.5, 0)
    knob.AnchorPoint = Vector2.new(0, 0.5)
    knob.BackgroundColor3 = PEACH
    knob.BorderSizePixel = 0
    knob.Parent = track
    makeCorner(knob, 0.5)
    makeStroke(knob, 1)

    local dragging = false
    local inputBtn = Instance.new("TextButton")
    inputBtn.Size = UDim2.new(1, 0, 3, 0)
    inputBtn.Position = UDim2.new(0, 0, 0.5, 0)
    inputBtn.AnchorPoint = Vector2.new(0, 0.5)
    inputBtn.BackgroundTransparency = 1
    inputBtn.Text = ""
    inputBtn.Parent = track

    local function update(inputPos)
        local rel = math.clamp(
            (inputPos.X - track.AbsolutePosition.X) / track.AbsoluteSize.X, 0, 1)
        val = math.round(min + rel * (max - min))
        fill.Size = UDim2.new(rel, 0, 1, 0)
        knob.Position = UDim2.new(rel, -7, 0.5, 0)
        valLbl.Text = tostring(val)
        if callback then callback(val) end
    end

    inputBtn.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1
            or i.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            update(i.Position)
        end
    end)
    UserInputService.InputChanged:Connect(function(i)
        if dragging and (
            i.UserInputType == Enum.UserInputType.MouseMovement or
            i.UserInputType == Enum.UserInputType.Touch
        ) then
            update(i.Position)
        end
    end)
    UserInputService.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1
            or i.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)

    return {GetValue = function() return val end}
end

function Library.Dropdown(sec, text, options, callback)
    local selected = options[1] or ""
    local open = false
    local sg = sec._frame:FindFirstAncestorOfClass("ScreenGui")

    local holder = Instance.new("Frame")
    holder.Size = UDim2.new(1, 0, 0, 28)
    holder.BackgroundTransparency = 1
    holder.LayoutOrder = sec._order
    holder.Parent = sec._frame
    sec._order += 1

    local btn = Instance.new("TextButton")
    btn.Text = text .. ": " .. selected
    btn.Font = FONT
    btn.TextColor3 = PEACH
    btn.TextScaled = true
    btn.Size = UDim2.new(1, 0, 0, 28)
    btn.BackgroundColor3 = BG_TAB
    btn.BorderSizePixel = 0
    btn.TextXAlignment = Enum.TextXAlignment.Left
    btn.Parent = holder
    makeCorner(btn, 0.1)
    makeStroke(btn, 1)
    makePadding(btn, 0.03, 0.03, 0, 0)

    local dropFrame = Instance.new("Frame")
    dropFrame.BackgroundColor3 = BG_MID
    dropFrame.BorderSizePixel = 0
    dropFrame.Visible = false
    dropFrame.ZIndex = 100
    dropFrame.Parent = sg
    makeCorner(dropFrame, 0.08)
    makeStroke(dropFrame, 1)

    local dropScroll = Instance.new("ScrollingFrame")
    dropScroll.Size = UDim2.new(1, 0, 1, 0)
    dropScroll.BackgroundTransparency = 1
    dropScroll.BorderSizePixel = 0
    dropScroll.ScrollBarThickness = 2
    dropScroll.ScrollBarImageColor3 = PEACH
    dropScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
    dropScroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
    dropScroll.ScrollingDirection = Enum.ScrollingDirection.Y
    dropScroll.ZIndex = 100
    dropScroll.Parent = dropFrame

    local dropList = Instance.new("UIListLayout")
    dropList.SortOrder = Enum.SortOrder.LayoutOrder
    dropList.Parent = dropScroll

    for i, opt in ipairs(options) do
        local optBtn = Instance.new("TextButton")
        optBtn.Text = opt
        optBtn.Font = FONT
        optBtn.TextColor3 = PEACH
        optBtn.TextScaled = true
        optBtn.Size = UDim2.new(1, 0, 0, 24)
        optBtn.BackgroundColor3 = BG_MID
        optBtn.BorderSizePixel = 0
        optBtn.LayoutOrder = i
        optBtn.ZIndex = 101
        optBtn.Parent = dropScroll
        makeCorner(optBtn, 0.1)

        optBtn.MouseButton1Click:Connect(function()
            selected = opt
            btn.Text = text .. ": " .. selected
            dropFrame.Visible = false
            open = false
            if callback then callback(selected) end
        end)
    end

    btn.MouseButton1Click:Connect(function()
        open = not open
        if open then
            local abs = btn.AbsolutePosition
            local siz = btn.AbsoluteSize
            local maxH = math.min(#options * 26, 120)
            dropFrame.Position = UDim2.new(0, abs.X, 0, abs.Y + siz.Y + 2)
            dropFrame.Size = UDim2.new(0, siz.X, 0, maxH)
        end
        dropFrame.Visible = open
    end)

    UserInputService.InputBegan:Connect(function(i)
        if open and i.UserInputType == Enum.UserInputType.MouseButton1 then
            local pos = i.Position
            local abs = dropFrame.AbsolutePosition
            local siz = dropFrame.AbsoluteSize
            if pos.X < abs.X or pos.X > abs.X + siz.X
                or pos.Y < abs.Y or pos.Y > abs.Y + siz.Y then
                dropFrame.Visible = false
                open = false
            end
        end
    end)

    return {GetSelected = function() return selected end}
end

function Library.MultiDropdown(sec, text, options, callback)
    local selected = {}
    local open = false
    local sg = sec._frame:FindFirstAncestorOfClass("ScreenGui")

    local holder = Instance.new("Frame")
    holder.Size = UDim2.new(1, 0, 0, 28)
    holder.BackgroundTransparency = 1
    holder.LayoutOrder = sec._order
    holder.Parent = sec._frame
    sec._order += 1

    local function getLabel()
        if #selected == 0 then return text .. ": None"
        elseif #selected == #options then return text .. ": All"
        else return text .. ": " .. table.concat(selected, ", ") end
    end

    local btn = Instance.new("TextButton")
    btn.Text = getLabel()
    btn.Font = FONT
    btn.TextColor3 = PEACH
    btn.TextScaled = true
    btn.Size = UDim2.new(1, 0, 0, 28)
    btn.BackgroundColor3 = BG_TAB
    btn.BorderSizePixel = 0
    btn.TextXAlignment = Enum.TextXAlignment.Left
    btn.TextTruncate = Enum.TextTruncate.AtEnd
    btn.Parent = holder
    makeCorner(btn, 0.1)
    makeStroke(btn, 1)
    makePadding(btn, 0.03, 0.03, 0, 0)

    local dropFrame = Instance.new("Frame")
    dropFrame.BackgroundColor3 = BG_MID
    dropFrame.BorderSizePixel = 0
    dropFrame.Visible = false
    dropFrame.ZIndex = 100
    dropFrame.Parent = sg
    makeCorner(dropFrame, 0.08)
    makeStroke(dropFrame, 1)

    local dropScroll = Instance.new("ScrollingFrame")
    dropScroll.Size = UDim2.new(1, 0, 1, 0)
    dropScroll.BackgroundTransparency = 1
    dropScroll.BorderSizePixel = 0
    dropScroll.ScrollBarThickness = 2
    dropScroll.ScrollBarImageColor3 = PEACH
    dropScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
    dropScroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
    dropScroll.ScrollingDirection = Enum.ScrollingDirection.Y
    dropScroll.ZIndex = 100
    dropScroll.Parent = dropFrame

    local dropList = Instance.new("UIListLayout")
    dropList.SortOrder = Enum.SortOrder.LayoutOrder
    dropList.Parent = dropScroll

    for i, opt in ipairs(options) do
        local row = Instance.new("Frame")
        row.Size = UDim2.new(1, 0, 0, 26)
        row.BackgroundColor3 = BG_MID
        row.BorderSizePixel = 0
        row.LayoutOrder = i
        row.ZIndex = 101
        row.Parent = dropScroll
        makeCorner(row, 0.1)

        local check = Instance.new("Frame")
        check.Size = UDim2.new(0, 14, 0, 14)
        check.Position = UDim2.new(0, 4, 0.5, 0)
        check.AnchorPoint = Vector2.new(0, 0.5)
        check.BackgroundColor3 = BG_TAB
        check.BorderSizePixel = 0
        check.ZIndex = 102
        check.Parent = row
        makeCorner(check, 0.2)
        makeStroke(check, 1)

        local checkMark = Instance.new("TextLabel")
        checkMark.Text = "✓"
        checkMark.Font = FONT
        checkMark.TextColor3 = PEACH
        checkMark.TextScaled = true
        checkMark.BackgroundTransparency = 1
        checkMark.Size = UDim2.new(1, 0, 1, 0)
        checkMark.Visible = false
        checkMark.ZIndex = 103
        checkMark.Parent = check

        local optLbl = Instance.new("TextLabel")
        optLbl.Text = opt
        optLbl.Font = FONT
        optLbl.TextColor3 = PEACH
        optLbl.TextScaled = true
        optLbl.BackgroundTransparency = 1
        optLbl.Size = UDim2.new(1, -26, 1, 0)
        optLbl.Position = UDim2.new(0, 24, 0, 0)
        optLbl.TextXAlignment = Enum.TextXAlignment.Left
        optLbl.ZIndex = 102
        optLbl.Parent = row

        local optBtn = Instance.new("TextButton")
        optBtn.Size = UDim2.new(1, 0, 1, 0)
        optBtn.BackgroundTransparency = 1
        optBtn.Text = ""
        optBtn.ZIndex = 104
        optBtn.Parent = row

        optBtn.MouseButton1Click:Connect(function()
            local idx = table.find(selected, opt)
            if idx then
                table.remove(selected, idx)
                checkMark.Visible = false
                check.BackgroundColor3 = BG_TAB
            else
                table.insert(selected, opt)
                checkMark.Visible = true
                check.BackgroundColor3 = PEACH
                checkMark.TextColor3 = BG_TAB
            end
            btn.Text = getLabel()
            if callback then callback(table.clone(selected)) end
        end)
    end

    btn.MouseButton1Click:Connect(function()
        open = not open
        if open then
            local abs = btn.AbsolutePosition
            local siz = btn.AbsoluteSize
            local maxH = math.min(#options * 28, 140)
            dropFrame.Position = UDim2.new(0, abs.X, 0, abs.Y + siz.Y + 2)
            dropFrame.Size = UDim2.new(0, siz.X, 0, maxH)
        end
        dropFrame.Visible = open
    end)

    UserInputService.InputBegan:Connect(function(i)
        if open and i.UserInputType == Enum.UserInputType.MouseButton1 then
            local pos = i.Position
            local abs = dropFrame.AbsolutePosition
            local siz = dropFrame.AbsoluteSize
            if pos.X < abs.X or pos.X > abs.X + siz.X
                or pos.Y < abs.Y or pos.Y > abs.Y + siz.Y then
                dropFrame.Visible = false
                open = false
            end
        end
    end)

    return {
        GetSelected = function() return table.clone(selected) end,
        SetSelected = function(_, list)
            selected = list
            btn.Text = getLabel()
        end,
    }
end

function Library.InputBox(sec, text, placeholder, callback)
    local holder = Instance.new("Frame")
    holder.Size = UDim2.new(1, 0, 0, 44)
    holder.BackgroundTransparency = 1
    holder.LayoutOrder = sec._order
    holder.Parent = sec._frame
    sec._order += 1

    local lbl = makeLabel(holder, text, UDim2.new(1, 0, 0, 16))
    lbl.TextXAlignment = Enum.TextXAlignment.Left

    local box = Instance.new("TextBox")
    box.PlaceholderText = placeholder or "Type here..."
    box.PlaceholderColor3 = Color3.fromRGB(140, 110, 100)
    box.Text = ""
    box.Font = FONT
    box.TextColor3 = PEACH
    box.TextScaled = true
    box.ClearTextOnFocus = false
    box.Size = UDim2.new(1, 0, 0, 24)
    box.Position = UDim2.new(0, 0, 0, 20)
    box.BackgroundColor3 = BG_TAB
    box.BorderSizePixel = 0
    box.TextXAlignment = Enum.TextXAlignment.Left
    box.Parent = holder
    makeCorner(box, 0.1)
    makeStroke(box, 1)
    makePadding(box, 0.03, 0.03, 0, 0)

    box.FocusLost:Connect(function(enterPressed)
        if callback then callback(box.Text, enterPressed) end
    end)

    return {
        GetText = function() return box.Text end,
        SetText = function(_, t) box.Text = t end,
    }
end

function Library.Keybind(sec, text, default, callback)
    local key = default or Enum.KeyCode.Unknown
    local listening = false

    local holder = Instance.new("Frame")
    holder.Size = UDim2.new(1, 0, 0, 26)
    holder.BackgroundTransparency = 1
    holder.LayoutOrder = sec._order
    holder.Parent = sec._frame
    sec._order += 1

    makeLabel(holder, text, UDim2.new(0.6, 0, 1, 0))

    local keyBtn = Instance.new("TextButton")
    keyBtn.Text = "[" .. key.Name .. "]"
    keyBtn.Font = FONT
    keyBtn.TextColor3 = PEACH
    keyBtn.TextScaled = true
    keyBtn.Size = UDim2.new(0.38, 0, 0, 22)
    keyBtn.Position = UDim2.new(0.62, 0, 0.5, 0)
    keyBtn.AnchorPoint = Vector2.new(0, 0.5)
    keyBtn.BackgroundColor3 = BG_TAB
    keyBtn.BorderSizePixel = 0
    keyBtn.Parent = holder
    makeCorner(keyBtn, 0.15)
    makeStroke(keyBtn, 1)

    keyBtn.MouseButton1Click:Connect(function()
        listening = true
        keyBtn.Text = "[...]"
        keyBtn.BackgroundColor3 = BG_MID
    end)

    UserInputService.InputBegan:Connect(function(i, gp)
        if gp then return end
        if listening then
            if i.UserInputType == Enum.UserInputType.Keyboard then
                key = i.KeyCode
                keyBtn.Text = "[" .. key.Name .. "]"
                keyBtn.BackgroundColor3 = BG_TAB
                listening = false
                if callback then callback(key) end
            end
        end
    end)

    return {
        GetKey = function() return key end,
        SetKey = function(_, k)
            key = k
            keyBtn.Text = "[" .. k.Name .. "]"
        end,
    }
end```
