-- ============================================
-- SAB HUB CUSTOM v4 - Delta Executor
-- Interface com abas + arrastável + minimizar
-- ============================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LP = Players.LocalPlayer

local Cfg = {
    AutoGrab = false,
    GrabRadius = 25,
    AntiRagdoll = false,
    ESPBrainrot = false,
    ESPPlayers = false,
    XRay = false,
    Hidden = false,
    HideDepth = 15,
    InvisibleOnHide = true,
}

local conns = {}
local espBrainrot = {}
local espPlayers = {}
local xrayParts = {}
local savedPos = nil

-- ANTI-KICK
pcall(function()
    LP.Kick = function() warn("[AntiKick] bloqueado") end
end)

-- ANTI RAGDOLL
local function startAntiRagdoll()
    if conns.Ragdoll then return end
    conns.Ragdoll = RunService.Heartbeat:Connect(function()
        if not Cfg.AntiRagdoll then return end
        local char = LP.Character
        if not char then return end
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum and hum.Sit then hum.Sit = false end
        if hum and hum.PlatformStand then hum.PlatformStand = false end
    end)
end

local function stopAntiRagdoll()
    if conns.Ragdoll then
        conns.Ragdoll:Disconnect()
        conns.Ragdoll = nil
    end
end

-- ESP BRAINROT
local function addBrainrotESP(obj)
    if espBrainrot[obj] then return end
    local bb = Instance.new("BillboardGui")
    bb.Size = UDim2.new(0, 100, 0, 30)
    bb.AlwaysOnTop = true
    bb.Adornee = obj
    bb.Parent = obj
    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, 0, 1, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = obj.Name
    lbl.TextColor3 = Color3.fromRGB(255, 220, 0)
    lbl.TextStrokeTransparency = 0
    lbl.Font = Enum.Font.GothamBold
    lbl.TextSize = 14
    lbl.Parent = bb
    espBrainrot[obj] = bb
end

local function refreshBrainrotESP()
    for obj, bb in pairs(espBrainrot) do
        if not obj.Parent then bb:Destroy(); espBrainrot[obj] = nil end
    end
    if not Cfg.ESPBrainrot then return end
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj:IsA("Model") and obj:FindFirstChild("Humanoid") == nil then
            for _, d in ipairs(obj:GetDescendants()) do
                if d:IsA("ProximityPrompt") then
                    local a = (d.ActionText or ""):lower()
                    if a:find("grab") or a:find("steal") then
                        addBrainrotESP(obj)
                        break
                    end
                end
            end
        end
    end
end

-- ESP PLAYERS
local function addPlayerESP(plr)
    if plr == LP or espPlayers[plr] then return end
    local char = plr.Character
    if not char then return end
    local hl = Instance.new("Highlight")
    hl.Adornee = char
    hl.FillColor = Color3.fromRGB(255, 50, 50)
    hl.OutlineColor = Color3.fromRGB(255, 255, 255)
    hl.FillTransparency = 0.5
    hl.Parent = char
    espPlayers[plr] = hl
end

local function refreshPlayerESP()
    for plr, hl in pairs(espPlayers) do
        if not plr.Parent or not plr.Character then hl:Destroy(); espPlayers[plr] = nil end
    end
    if not Cfg.ESPPlayers then return end
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP then addPlayerESP(plr) end
    end
end

-- XRAY
local function applyXRay()
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj:IsA("BasePart") then
            local n = obj.Name:lower()
            if n:find("base") or n:find("plot") or n:find("wall") or n:find("floor") then
                if not xrayParts[obj] then
                    xrayParts[obj] = obj.LocalTransparencyModifier
                    obj.LocalTransparencyModifier = 0.7
                end
            end
        end
    end
end

local function removeXRay()
    for obj, orig in pairs(xrayParts) do
        if obj and obj.Parent then obj.LocalTransparencyModifier = orig end
    end
    xrayParts = {}
end

-- AUTO GRAB
local function grabOnce()
    local char = LP.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    local best, bd = nil, Cfg.GrabRadius
    for _, o in ipairs(workspace:GetDescendants()) do
        if o:IsA("ProximityPrompt") then
            local a = (o.ActionText or ""):lower()
            if a:find("grab") or a:find("steal") then
                local p = o.Parent
                if p and p:IsA("BasePart") then
                    local d = (p.Position - root.Position).Magnitude
                    if d < bd then bd = d; best = o end
                end
            end
        end
    end
    if best and fireproximityprompt then
        pcall(function() fireproximityprompt(best) end)
    end
end

-- HIDE / UNHIDE
local function hideCharacter()
    local char = LP.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    savedPos = root.CFrame
    root.CFrame = root.CFrame - Vector3.new(0, Cfg.HideDepth, 0)
    if Cfg.InvisibleOnHide then
        for _, d in ipairs(char:GetDescendants()) do
            if d:IsA("BasePart") then d.LocalTransparencyModifier = 1
            elseif d:IsA("Decal") then d.Transparency = 1 end
        end
    end
    Cfg.Hidden = true
end

local function unhideCharacter()
    local char = LP.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    if savedPos then
        root.CFrame = savedPos
        savedPos = nil
    else
        root.CFrame = root.CFrame + Vector3.new(0, Cfg.HideDepth, 0)
    end
    for _, d in ipairs(char:GetDescendants()) do
        if d:IsA("BasePart") then d.LocalTransparencyModifier = 0
        elseif d:IsA("Decal") then d.Transparency = 0 end
    end
    Cfg.Hidden = false
end

-- LOOPS
conns.Grab = RunService.Heartbeat:Connect(function()
    if not Cfg.AutoGrab then return end
    task.spawn(grabOnce)
end)

conns.ESP = task.spawn(function()
    while true do
        task.wait(1)
        refreshBrainrotESP()
        refreshPlayerESP()
    end
end)

conns.XRay = task.spawn(function()
    while true do
        task.wait(2)
        if Cfg.XRay then applyXRay() else removeXRay() end
    end
end)

-- ============================================
-- INTERFACE COM ABAS
-- ============================================
local sg = Instance.new("ScreenGui")
sg.Name = "SABHub"
sg.ResetOnSpawn = false
sg.Parent = LP:WaitForChild("PlayerGui")

local main = Instance.new("Frame")
main.Size = UDim2.new(0, 300, 0, 380)
main.Position = UDim2.new(0, 20, 0, 20)
main.BackgroundColor3 = Color3.fromRGB(18, 18, 24)
main.BorderSizePixel = 0
main.Active = true
main.Draggable = true
main.Parent = sg

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 8)
corner.Parent = main

local titleBar = Instance.new("Frame")
titleBar.Size = UDim2.new(1, 0, 0, 34)
titleBar.BackgroundColor3 = Color3.fromRGB(32, 32, 42)
titleBar.BorderSizePixel = 0
titleBar.Parent = main
local tc = Instance.new("UICorner")
tc.CornerRadius = UDim.new(0, 8)
tc.Parent = titleBar

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -40, 1, 0)
title.Position = UDim2.new(0, 12, 0, 0)
title.BackgroundTransparency = 1
title.Text = "SAB Hub Custom"
title.TextColor3 = Color3.new(1, 1, 1)
title.Font = Enum.Font.GothamBold
title.TextSize = 15
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = titleBar

local minBtn = Instance.new("TextButton")
minBtn.Size = UDim2.new(0, 28, 0, 28)
minBtn.Position = UDim2.new(1, -34, 0, 3)
minBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 65)
minBtn.Text = "−"
minBtn.TextColor3 = Color3.new(1, 1, 1)
minBtn.Font = Enum.Font.GothamBold
minBtn.TextSize = 18
minBtn.Parent = titleBar
local mc = Instance.new("UICorner")
mc.CornerRadius = UDim.new(0, 6)
mc.Parent = minBtn

local content = Instance.new("Frame")
content.Size = UDim2.new(1, 0, 1, -34)
content.Position = UDim2.new(0, 0, 0, 34)
content.BackgroundTransparency = 1
content.Parent = main

-- ABAS
local tabBar = Instance.new("Frame")
tabBar.Size = UDim2.new(1, -20, 0, 30)
tabBar.Position = UDim2.new(0, 10, 0, 8)
tabBar.BackgroundColor3 = Color3.fromRGB(28, 28, 38)
tabBar.BorderSizePixel = 0
tabBar.Parent = content
local tbc = Instance.new("UICorner")
tbc.CornerRadius = UDim.new(0, 6)
tbc.Parent = tabBar

local tabLayout = Instance.new("UIListLayout")
tabLayout.FillDirection = Enum.FillDirection.Horizontal
tabLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
tabLayout.VerticalAlignment = Enum.VerticalAlignment.Center
tabLayout.Padding = UDim.new(0, 4)
tabLayout.Parent = tabBar

local pages = {}
local tabBtns = {}

local function makeTab(name, pageName)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0, 80, 0, 24)
    b.BackgroundColor3 = Color3.fromRGB(45, 45, 60)
    b.Text = name
    b.TextColor3 = Color3.new(1, 1, 1)
    b.Font = Enum.Font.Gotham
    b.TextSize = 12
    b.Parent = tabBar
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 4)
    c.Parent = b
    tabBtns[pageName] = b
    return b
end

local function makePage(name)
    local p = Instance.new("ScrollingFrame")
    p.Size = UDim2.new(1, -20, 1, -50)
    p.Position = UDim2.new(0, 10, 0, 44)
    p.BackgroundTransparency = 1
    p.BorderSizePixel = 0
    p.ScrollBarThickness = 4
    p.ScrollBarImageColor3 = Color3.fromRGB(80, 80, 100)
    p.CanvasSize = UDim2.new(0, 0, 0, 0)
    p.AutomaticCanvasSize = Enum.AutomaticSize.Y
    p.Parent = content
    p.Visible = false
    local lay = Instance.new("UIListLayout")
    lay.Padding = UDim.new(0, 8)
    lay.SortOrder = Enum.SortOrder.LayoutOrder
    lay.Parent = p
    pages[name] = p
    return p
end

makePage("Principal")
makePage("ESP")
makePage("Config")

local function selectTab(name)
    for n, p in pairs(pages) do
        p.Visible = (n == name)
    end
    for n, b in pairs(tabBtns) do
        b.BackgroundColor3 = (n == name) and Color3.fromRGB(70, 70, 100) or Color3.fromRGB(45, 45, 60)
    end
end

tabBtns["Principal"].MouseButton1Click:Connect(function() selectTab("Principal") end)
tabBtns["ESP"].MouseButton1Click:Connect(function() selectTab("ESP") end)
tabBtns["Config"].MouseButton1Click:Connect(function() selectTab("Config") end)

-- TOGGLE
local function makeToggle(parent, label, key, callback)
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, -8, 0, 34)
    row.BackgroundColor3 = Color3.fromRGB(26, 26, 34)
    row.BorderSizePixel = 0
    row.Parent = parent
    local rc = Instance.new("UICorner")
    rc.CornerRadius = UDim.new(0, 6)
    rc.Parent = row

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -60, 1, 0)
    lbl.Position = UDim2.new(0, 10, 0, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = label
    lbl.TextColor3 = Color3.new(1, 1, 1)
    lbl.Font = Enum.Font.Gotham
    lbl.TextSize = 13
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = row

    local sw = Instance.new("TextButton")
    sw.Size = UDim2.new(0, 44, 0, 22)
    sw.Position = UDim2.new(1, -52, 0.5, -11)
    sw.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
    sw.Text = ""
    sw.AutoButtonColor = false
    sw.Parent = row
    local sc = Instance.new("UICorner")
    sc.CornerRadius = UDim.new(1, 0)
    sc.Parent = sw

    local dot = Instance.new("Frame")
    dot.Size = UDim2.new(0, 16, 0, 16)
    dot.Position = UDim2.new(0, 3, 0.5, -8)
    dot.BackgroundColor3 = Color3.fromRGB(200, 200, 200)
    dot.BorderSizePixel = 0
    dot.Parent = sw
    local dc = Instance.new("UICorner")
    dc.CornerRadius = UDim.new(1, 0)
    dc.Parent = dot

    local function update()
        local on = Cfg[key]
        sw.BackgroundColor3 = on and Color3.fromRGB(80, 200, 120) or Color3.fromRGB(60, 60, 80)
        dot.Position = on and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)
    end
    update()

    sw.MouseButton1Click:Connect(function()
        Cfg[key] = not Cfg[key]
        update()
        if callback then callback(Cfg[key]) end
    end)
end

-- BOTÃO SIMPLES
local function makeButton(parent, text, callback)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, -8, 0, 34)
    b.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
    b.Text = text
    b.TextColor3 = Color3.new(1, 1, 1)
    b.Font = Enum.Font.Gotham
    b.TextSize = 13
    b.Parent = parent
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 6)
    c.Parent = b
    b.MouseButton1Click:Connect(callback)
    return b
end

-- SLIDER
local function makeSlider(parent, label, key, min, max)
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, -8, 0, 50)
    row.BackgroundColor3 = Color3.fromRGB(26, 26, 34)
    row.BorderSizePixel = 0
    row.Parent = parent
    local rc = Instance.new("UICorner")
    rc.CornerRadius = UDim.new(0, 6)
    rc.Parent = row

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -20, 0, 18)
    lbl.Position = UDim2.new(0, 10, 0, 4)
    lbl.BackgroundTransparency = 1
    lbl.Text = label .. ": " .. Cfg[key]
    lbl.TextColor3 = Color3.new(1, 1, 1)
    lbl.Font = Enum.Font.Gotham
    lbl.TextSize = 12
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = row

    local bar = Instance.new("Frame")
    bar.Size = UDim2.new(1, -20, 0, 8)
    bar.Position = UDim2.new(0, 10, 0, 32)
    bar.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
    bar.BorderSizePixel = 0
    bar.Parent = row
    local bc = Instance.new("UICorner")
    bc.CornerRadius = UDim.new(1, 0)
    bc.Parent = bar

    local fill = Instance.new("Frame")
    fill.Size = UDim2.new((Cfg[key] - min) / (max - min), 0, 1, 0)
    fill.BackgroundColor3 = Color3.fromRGB(80, 140, 220)
    fill.BorderSizePixel = 0
    fill.Parent = bar
    local fc = Instance.new("UICorner")
    fc.CornerRadius = UDim.new(1, 0)
    fc.Parent = fill

    local dragging = false
    bar.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = true end
    end)
    bar.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
            local rel = math.clamp((input.Position.X - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1)
            local val = math.floor(min + (max - min) * rel + 0.5)
            Cfg[key] = val
            lbl.Text = label .. ": " .. val
            fill.Size = UDim2.new(rel, 0, 1, 0)
        end
    end)
end

-- ABA PRINCIPAL
makeToggle(pages["Principal"], "Auto Grab", "AutoGrab")
makeToggle(pages["Principal"], "Anti Ragdoll", "AntiRagdoll", function(on)
    if on then startAntiRagdoll() else stopAntiRagdoll() end
end)
makeToggle(pages["Principal"], "Invisível ao Esconder", "InvisibleOnHide")
makeButton(pages["Principal"], "Esconder", function()
    if not Cfg.Hidden then hideCharacter() end
end)
makeButton(pages["Principal"], "Voltar ao Normal", function()
    if Cfg.Hidden then unhideCharacter() end
end)

-- ABA ESP
makeToggle(pages["ESP"], "ESP Brainrot", "ESPBrainrot")
makeToggle(pages["ESP"], "ESP Jogadores", "ESPPlayers")
makeToggle(pages["ESP"], "XRay Bases", "XRay")

-- ABA CONFIG
makeSlider(pages["Config"], "Raio do Grab", "GrabRadius", 5, 100)
makeSlider(pages["Config"], "Profundidade do Esconder", "HideDepth", 5, 50)

-- MINIMIZAR
local minimized = false
minBtn.MouseButton1Click:Connect(function()
    minimized = not minimized
    content.Visible = not minimized
    main.Size = minimized and UDim2.new(0, 300, 0, 34) or UDim2.new(0, 300, 0, 380)
    minBtn.Text = minimized and "+" or "−"
end)

-- INICIAR
selectTab("Principal")
warn("[SAB Hub Custom v4] carregado")
