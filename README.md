-- =============================================================
--    BLOCKSPIN MASTER HUB v2.3 (FIXED CACHE RE-RENDER)
--    Binds: Z = Cerrar/Abrir Menu | F = Aimbot Lock-On
--    V = Pausar aimbot (modo vehiculo)
--    Features: ESP, Aura Verde para Amigos, Escaneo Avanzado de Objetos
-- =============================================================

print("[BlockSpin] Cargando Master Hub v2.3...")

-- ==================== SERVICIOS ====================
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local StarterPack = game:GetService("StarterPack")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local CoreGuiService = game:GetService("CoreGui")
local TweenService = game:GetService("TweenService")

local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer
local CoreGui = type(cloneref) == "function" and cloneref(CoreGuiService) or CoreGuiService

-- ==================== CONFIGURACION CENTRALIZADA ====================
local Config = {
    Theme = {
        Background      = Color3.fromRGB(15, 15, 25),
        Header          = Color3.fromRGB(28, 22, 45),
        Stroke          = Color3.fromRGB(110, 60, 240),
        GradientStart   = Color3.fromRGB(22, 16, 40),
        GradientEnd     = Color3.fromRGB(8, 8, 20),
        PlayerRow       = Color3.fromRGB(35, 25, 55),
        PlayerRowPinned = Color3.fromRGB(55, 30, 80),
        ToolRow         = Color3.fromRGB(22, 16, 36),
        TextPrimary     = Color3.fromRGB(255, 255, 255),
        TextSecondary   = Color3.fromRGB(220, 220, 255),
        TextMuted       = Color3.fromRGB(150, 150, 150),
        PinActive       = Color3.fromRGB(200, 140, 0),
        PinInactive     = Color3.fromRGB(60, 50, 95),
        TeamActive      = Color3.fromRGB(40, 180, 100),
        EspNormal       = Color3.fromRGB(240, 90, 255),
        EspPinned       = Color3.fromRGB(255, 215, 0),
        EspTeam         = Color3.fromRGB(50, 255, 130), 
        AuraFill        = Color3.fromRGB(255, 170, 0),
        AuraTeamFill    = Color3.fromRGB(0, 255, 100), 
        AuraOutline     = Color3.fromRGB(255, 255, 255),
        BtnOn           = Color3.fromRGB(60, 200, 100),
        BtnOff          = Color3.fromRGB(255, 60, 60),
        BtnVehicle      = Color3.fromRGB(255, 170, 0),
        CloseBtn        = Color3.fromRGB(50, 25, 40),
        CloseBtnText    = Color3.fromRGB(255, 90, 90),
        Equipped        = Color3.fromRGB(45, 140, 75),
        ScrollBar       = Color3.fromRGB(110, 80, 220),
    },
    ToggleMenuKey = Enum.KeyCode.Z,
    AimKey = Enum.KeyCode.F,
    VehicleKey = Enum.KeyCode.V,
    AimTarget = "Head",
    AimFOV = 350,
    DefaultToolIcon = "rbxassetid://4483345998",
    InvUpdateInterval = 0.4,
}

-- ==================== ESTADO ====================
local State = {
    aimEnabled = false,
    espEnabled = true,
    vehicleMode = false,
    lockedTarget = nil,
    expandedPlayer = nil,
    pinnedPlayers = {},
    teamPlayers = {}, 
    connections = {},
    listConnections = {},
    alive = true,
}

-- ==================== UTILIDADES ====================
local nameCounter = 0
local function generateName()
    nameCounter = nameCounter + 1
    return string.char(math.random(65, 90))
        .. string.char(math.random(97, 122))
        .. tostring(math.random(100, 999))
        .. tostring(nameCounter)
end

local function safeConnect(signal, callback)
    local conn = signal:Connect(callback)
    table.insert(State.connections, conn)
    return conn
end

-- Forward declarations
local AimToggleBtn
local EspToggleBtn
local VehicleBtn

local function setAimEnabled(enabled)
    State.aimEnabled = enabled
    if not enabled then State.lockedTarget = nil end
    if AimToggleBtn then
        AimToggleBtn.BackgroundColor3 = enabled and Config.Theme.BtnOn or Config.Theme.BtnOff
        AimToggleBtn.Text = enabled and "AIMBOT: ON [F]" or "AIMBOT: OFF [F]"
    end
end

local function setEspEnabled(enabled)
    State.espEnabled = enabled
    if EspToggleBtn then
        EspToggleBtn.BackgroundColor3 = enabled and Config.Theme.BtnOn or Config.Theme.BtnOff
        EspToggleBtn.Text = enabled and "ESP JUGADORES: ON" or "ESP JUGADORES: OFF"
    end
    if not enabled then
        for _, p in ipairs(Players:GetPlayers()) do
            if p.Character then
                local head = p.Character:FindFirstChild("Head")
                if head then
                    local esp = head:FindFirstChild("BsEsp")
                    if esp then esp:Destroy() end
                end
                local aura = p.Character:FindFirstChild("BsAura")
                if aura then aura:Destroy() end
            end
        end
    end
end

local function setVehicleMode(enabled)
    State.vehicleMode = enabled
    if VehicleBtn then
        VehicleBtn.BackgroundColor3 = enabled and Config.Theme.BtnVehicle or Config.Theme.PinInactive
        VehicleBtn.Text = enabled and "AUTO: ON [V]" or "AUTO: OFF [V]"
    end
end

-- ==================== INTERFAZ BASE ====================
local gui = Instance.new("ScreenGui", CoreGui)
gui.Name = generateName()
gui.IgnoreGuiInset = true
gui.DisplayOrder = 1000

local isMobile = UserInputService.TouchEnabled
local winSize = isMobile and UDim2.new(0, 260, 0, 340) or UDim2.new(0, 430, 0, 520)
local winPos = isMobile and UDim2.new(0, 15, 0.5, -170) or UDim2.new(0, 30, 0.4, -260)

local MainFrame = Instance.new("Frame", gui)
MainFrame.Name = generateName()
MainFrame.Size = winSize
MainFrame.Position = winPos
MainFrame.BackgroundColor3 = Config.Theme.Background
MainFrame.ClipsDescendants = true
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 15)

local stroke = Instance.new("UIStroke", MainFrame)
stroke.Color = Config.Theme.Stroke
stroke.Thickness = 2

local gradient = Instance.new("UIGradient", MainFrame)
gradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Config.Theme.GradientStart),
    ColorSequenceKeypoint.new(1, Config.Theme.GradientEnd),
})

-- Header
local header = Instance.new("Frame", MainFrame)
header.Size = UDim2.new(1, 0, 0, 45)
header.BackgroundColor3 = Config.Theme.Header
Instance.new("UICorner", header).CornerRadius = UDim.new(0, 15)

local title = Instance.new("TextLabel", header)
title.Font = Enum.Font.GothamBold
title.TextSize = 16
title.TextColor3 = Config.Theme.TextPrimary
title.Size = UDim2.new(1, -100, 1, 0)
title.Position = UDim2.new(0, 15, 0, 0)
title.BackgroundTransparency = 1
title.Text = "BLOCKSPIN: Master Hub v2.3"
title.TextXAlignment = Enum.TextXAlignment.Left

local closeBtn = Instance.new("TextButton", header)
closeBtn.Size = UDim2.new(0, 32, 0, 32)
closeBtn.Position = UDim2.new(1, -40, 0.5, -16)
closeBtn.Text = "X"
closeBtn.Font = Enum.Font.GothamBold
closeBtn.TextSize = 18
closeBtn.TextColor3 = Config.Theme.CloseBtnText
closeBtn.BackgroundColor3 = Config.Theme.CloseBtn
Instance.new("UICorner", closeBtn).CornerRadius = UDim.new(0, 8)

-- Panel Superior
local QuickPanel = Instance.new("Frame", MainFrame)
QuickPanel.Size = UDim2.new(1, -20, 0, 30)
QuickPanel.Position = UDim2.new(0, 10, 0, 52)
QuickPanel.BackgroundTransparency = 1

AimToggleBtn = Instance.new("TextButton", QuickPanel)
AimToggleBtn.Size = UDim2.new(0.48, 0, 1, 0)
AimToggleBtn.BackgroundColor3 = Config.Theme.BtnOff
AimToggleBtn.Font = Enum.Font.GothamBold
AimToggleBtn.TextSize = 11
AimToggleBtn.TextColor3 = Config.Theme.TextPrimary
AimToggleBtn.Text = "AIMBOT: OFF [F]"
Instance.new("UICorner", AimToggleBtn).CornerRadius = UDim.new(0, 6)

EspToggleBtn = Instance.new("TextButton", QuickPanel)
EspToggleBtn.Size = UDim2.new(0.48, 0, 1, 0)
EspToggleBtn.Position = UDim2.new(0.52, 0, 0, 0)
EspToggleBtn.BackgroundColor3 = Config.Theme.BtnOn
EspToggleBtn.Font = Enum.Font.GothamBold
EspToggleBtn.TextSize = 11
EspToggleBtn.TextColor3 = Config.Theme.TextPrimary
EspToggleBtn.Text = "ESP JUGADORES: ON"
Instance.new("UICorner", EspToggleBtn).CornerRadius = UDim.new(0, 6)

local QuickPanel2 = Instance.new("Frame", MainFrame)
QuickPanel2.Size = UDim2.new(1, -20, 0, 25)
QuickPanel2.Position = UDim2.new(0, 10, 0, 86)
QuickPanel2.BackgroundTransparency = 1

VehicleBtn = Instance.new("TextButton", QuickPanel2)
VehicleBtn.Size = UDim2.new(1, 0, 1, 0)
VehicleBtn.BackgroundColor3 = Config.Theme.PinInactive
VehicleBtn.Font = Enum.Font.GothamBold
VehicleBtn.TextSize = 10
VehicleBtn.TextColor3 = Config.Theme.TextPrimary
VehicleBtn.Text = "AUTO: OFF [V]"
Instance.new("UICorner", VehicleBtn).CornerRadius = UDim.new(0, 6)

-- Scroll
local scroll = Instance.new("ScrollingFrame", MainFrame)
scroll.Size = UDim2.new(1, -20, 1, -125)
scroll.Position = UDim2.new(0, 10, 0, 118)
scroll.BackgroundTransparency = 1
scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
scroll.ScrollBarThickness = 6
scroll.ScrollBarImageColor3 = Config.Theme.ScrollBar

local layout = Instance.new("UIListLayout", scroll)
layout.SortOrder = Enum.SortOrder.LayoutOrder
layout.Padding = UDim.new(0, 8)

-- ==================== MOTOR DE ARMAS AVANZADO ====================
local function getToolTexture(tool)
    if not tool then return Config.DefaultToolIcon end
    if typeof(tool.TextureId) == "string" and tool.TextureId ~= "" then
        return tool.TextureId
    end
    local imageAttr = tool:GetAttribute("ImageId")
    if imageAttr then return imageAttr end
    local handle = tool:FindFirstChild("Handle")
    if handle then
        if handle:IsA("MeshPart") and handle.TextureID ~= "" then
            return handle.TextureID
        end
        for _, decal in ipairs(handle:GetChildren()) do
            if decal:IsA("Decal") and decal.Texture ~= "" then
                return decal.Texture
            end
        end
    end
    return Config.DefaultToolIcon
end

local function matchToolName(tool)
    if not tool then return "Unknown", Config.DefaultToolIcon end
    local handle = tool:FindFirstChild("Handle")
    if not handle then return tool.Name, getToolTexture(tool) end

    local childNames = {}
    for _, child in ipairs(handle:GetChildren()) do
        childNames[child.Name] = true
    end

    local sources = {
        ReplicatedStorage:FindFirstChild("Items"),
        StarterPack,
        ReplicatedStorage,
        workspace
    }

    for _, source in ipairs(sources) do
        if source then
            for _, item in ipairs(source:GetDescendants()) do
                if item:IsA("Tool") and item:FindFirstChild("Handle") then
                    local allMatch = true
                    for name in pairs(childNames) do
                        if not item.Handle:FindFirstChild(name) then
                            allMatch = false
                            break
                        end
                    end
                    if allMatch then
                        return item.Name, getToolTexture(item)
                    end
                end
            end
        end
    end
    return tool.Name, getToolTexture(tool)
end

local function getPlayerTools(player)
    local tools = {}
    if not player then return tools end
    local containers = { player:FindFirstChild("Backpack"), player.Character }
    for _, container in ipairs(containers) do
        if container then
            for _, obj in ipairs(container:GetChildren()) do
                if obj:IsA("Tool") then
                    table.insert(tools, obj)
                end
            end
        end
    end
    return tools
end

-- ==================== RENDERIZADO CORREGIDO (FIX BUG) ====================
local invCache = {}

local function getToolsHash(tools, playerChar)
    local parts = {}
    for _, t in ipairs(tools) do
        local equipped = (playerChar and t.Parent == playerChar) and "E" or "B"
        table.insert(parts, t.Name .. equipped)
    end
    table.sort(parts)
    return table.concat(parts, "|")
end

local function renderToolsUnderneath(player, containerFrame, forceRefresh)
    local tools = getPlayerTools(player)
    local currentHash = getToolsHash(tools, player.Character)
    local cached = invCache[player.Name]

    -- FIX: Si el contenedor está vacío internamente, ignora el caché y fuerza el dibujado
    if not forceRefresh and cached and cached.hash == currentHash and #containerFrame:GetChildren() > 1 then
        return cached.height
    end

    for _, child in ipairs(containerFrame:GetChildren()) do
        if not child:IsA("UIListLayout") then child:Destroy() end
    end

    if #tools == 0 then
        local noTools = Instance.new("TextLabel", containerFrame)
        noTools.Size = UDim2.new(1, 0, 0, 30)
        noTools.BackgroundTransparency = 1
        noTools.Font = Enum.Font.GothamSemibold
        noTools.TextSize = 12
        noTools.TextColor3 = Config.Theme.TextMuted
        noTools.Text = "   Sin objetos en inventario"
        noTools.TextXAlignment = Enum.TextXAlignment.Left
        invCache[player.Name] = { hash = currentHash, height = 40 }
        return 40
    end

    local totalHeight = 5
    for _, tool in ipairs(tools) do
        local toolName, toolImage = matchToolName(tool)

        local itemRow = Instance.new("Frame", containerFrame)
        itemRow.Size = UDim2.new(1, -10, 0, 40)
        itemRow.BackgroundColor3 = Config.Theme.ToolRow
        Instance.new("UICorner", itemRow).CornerRadius = UDim.new(0, 6)

        local toolIcon = Instance.new("ImageLabel", itemRow)
        toolIcon.Size = UDim2.new(0, 30, 0, 30)
        toolIcon.Position = UDim2.new(0, 5, 0.5, -15)
        toolIcon.BackgroundTransparency = 1
        toolIcon.Image = toolImage

        local toolLabel = Instance.new("TextLabel", itemRow)
        toolLabel.Size = UDim2.new(1, -85, 1, 0)
        toolLabel.Position = UDim2.new(0, 42, 0, 0)
        toolLabel.BackgroundTransparency = 1
        toolLabel.Font = Enum.Font.GothamBold
        toolLabel.TextSize = 12
        toolLabel.TextColor3 = Config.Theme.TextSecondary
        toolLabel.Text = toolName
        toolLabel.TextXAlignment = Enum.TextXAlignment.Left

        if player.Character and tool.Parent == player.Character then
            local eqLabel = Instance.new("TextLabel", itemRow)
            eqLabel.Size = UDim2.new(0, 65, 0, 18)
            eqLabel.Position = UDim2.new(1, -70, 0.5, -9)
            eqLabel.BackgroundColor3 = Config.Theme.Equipped
            eqLabel.Font = Enum.Font.GothamBold
            eqLabel.TextSize = 8
            eqLabel.TextColor3 = Config.Theme.TextPrimary
            eqLabel.Text = "EQUIPADO"
            Instance.new("UICorner", eqLabel).CornerRadius = UDim.new(0, 4)
        end

        totalHeight = totalHeight + 46
    end

    invCache[player.Name] = { hash = currentHash, height = totalHeight }
    return totalHeight
end

local function renderPlayerList()
    for _, conn in pairs(State.listConnections) do
        conn:Disconnect()
    end
    State.listConnections = {}

    for _, child in ipairs(scroll:GetChildren()) do
        if child:IsA("GuiObject") then child:Destroy() end
    end

    local playerList = {}
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            table.insert(playerList, player)
        end
    end

    table.sort(playerList, function(a, b)
        local aPinned = State.pinnedPlayers[a.Name] and 1 or 0
        local bPinned = State.pinnedPlayers[b.Name] and 1 or 0
        if aPinned ~= bPinned then return aPinned > bPinned end
        return a.Name < b.Name
    end)

    for order, player in ipairs(playerList) do
        local isPinned = State.pinnedPlayers[player.Name]
        local isTeam = State.teamPlayers[player.Name]

        local playerWrapper = Instance.new("Frame", scroll)
        playerWrapper.Size = UDim2.new(1, 0, 0, 45)
        playerWrapper.BackgroundColor3 = isPinned
            and Config.Theme.PlayerRowPinned
            or Config.Theme.PlayerRow
        playerWrapper.ClipsDescendants = true
        playerWrapper.LayoutOrder = order
        Instance.new("UICorner", playerWrapper).CornerRadius = UDim.new(0, 8)

        local userBtn = Instance.new("TextButton", playerWrapper)
        userBtn.Size = UDim2.new(1, -110, 0, 45)
        userBtn.BackgroundTransparency = 1
        userBtn.Font = Enum.Font.GothamBold
        userBtn.TextSize = 13
        
        if isTeam then
            userBtn.TextColor3 = Config.Theme.EspTeam
        elseif isPinned then
            userBtn.TextColor3 = Config.Theme.EspPinned
        else
            userBtn.TextColor3 = Config.Theme.TextPrimary
        end
        
        local prefix = ""
        if isTeam then prefix = "[TEAM] " elseif isPinned then prefix = "[PIN] " end
        userBtn.Text = prefix .. player.DisplayName .. " (@" .. player.Name .. ")"
        userBtn.TextXAlignment = Enum.TextXAlignment.Left
        userBtn.Position = UDim2.new(0, 10, 0, 0)

        local teamBtn = Instance.new("TextButton", playerWrapper)
        teamBtn.Size = UDim2.new(0, 45, 0, 28)
        teamBtn.Position = UDim2.new(1, -98, 0.5, -14)
        teamBtn.BackgroundColor3 = isTeam and Config.Theme.TeamActive or Config.Theme.PinInactive
        teamBtn.Font = Enum.Font.GothamBold
        teamBtn.TextSize = 9
        teamBtn.Text = isTeam and "No Team" or "Team"
        teamBtn.TextColor3 = Config.Theme.TextPrimary
        Instance.new("UICorner", teamBtn).CornerRadius = UDim.new(0, 5)

        local pinBtn = Instance.new("TextButton", playerWrapper)
        pinBtn.Size = UDim2.new(0, 40, 0, 28)
        pinBtn.Position = UDim2.new(1, -48, 0.5, -14)
        pinBtn.BackgroundColor3 = isPinned and Config.Theme.PinActive or Config.Theme.PinInactive
        pinBtn.Font = Enum.Font.GothamBold
        pinBtn.TextSize = 10
        pinBtn.Text = isPinned and "Unpin" or "Pin"
        pinBtn.TextColor3 = Config.Theme.TextPrimary
        Instance.new("UICorner", pinBtn).CornerRadius = UDim.new(0, 5)

        local invContainer = Instance.new("Frame", playerWrapper)
        invContainer.Size = UDim2.new(1, -10, 1, -50)
        invContainer.Position = UDim2.new(0, 10, 0, 48)
        invContainer.BackgroundTransparency = 1

        local invLayout = Instance.new("UIListLayout", invContainer)
        invLayout.SortOrder = Enum.SortOrder.LayoutOrder
        invLayout.Padding = UDim.new(0, 6)

        -- Si el jugador ya estaba expandido antes del re-render de la lista, forzar dibujado
        if State.expandedPlayer == player then
            local invHeight = renderToolsUnderneath(player, invContainer, true)
            playerWrapper.Size = UDim2.new(1, 0, 0, 50 + invHeight)
        end

        local function toggleExpand()
            if State.expandedPlayer == player then
                State.expandedPlayer = nil
                TweenService:Create(playerWrapper, TweenInfo.new(0.2), {
                    Size = UDim2.new(1, 0, 0, 45)
                }):Play()
            else
                State.expandedPlayer = player
                local invHeight = renderToolsUnderneath(player, invContainer, false)
                TweenService:Create(playerWrapper, TweenInfo.new(0.2), {
                    Size = UDim2.new(1, 0, 0, 50 + invHeight)
                }):Play()

                local lastInvUpdate = 0
                local loopConn
                loopConn = RunService.Heartbeat:Connect(function()
                    if not State.alive then loopConn:Disconnect() return end
                    if State.expandedPlayer ~= player then
                        loopConn:Disconnect()
                        return
                    end
                    local now = tick()
                    if now - lastInvUpdate < Config.InvUpdateInterval then return end
                    lastInvUpdate = now

                    local ok, h = pcall(renderToolsUnderneath, player, invContainer, false)
                    if ok then
                        playerWrapper.Size = UDim2.new(1, 0, 0, 50 + h)
                    end
                end)
                table.insert(State.listConnections, loopConn)
            end
        end

        userBtn.MouseButton1Click:Connect(toggleExpand)
        
        teamBtn.MouseButton1Click:Connect(function()
            State.teamPlayers[player.Name] = not State.teamPlayers[player.Name] or nil
            if State.lockedTarget == player then State.lockedTarget = nil end
            renderPlayerList()
        end)

        pinBtn.MouseButton1Click:Connect(function()
            State.pinnedPlayers[player.Name] = not State.pinnedPlayers[player.Name] or nil
            renderPlayerList()
        end)
    end
end

-- ==================== ESP + AURA (HIGHLIGHT) ====================
local function updateESP()
    if not State.alive then return end

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character then
            local char = player.Character
            local head = char:FindFirstChild("Head")
            local hum = char:FindFirstChild("Humanoid")
            local isPinned = State.pinnedPlayers[player.Name]
            local isTeam = State.teamPlayers[player.Name]

            if hum and hum.Health > 0 and State.espEnabled then
                if head then
                    local bbg = head:FindFirstChild("BsEsp")
                    local lbl

                    if not bbg then
                        bbg = Instance.new("BillboardGui", head)
                        bbg.Name = "BsEsp"
                        bbg.Size = UDim2.new(0, 160, 0, 40)
                        bbg.StudsOffset = Vector3.new(0, 2.5, 0)
                        bbg.AlwaysOnTop = true

                        lbl = Instance.new("TextLabel", bbg)
                        lbl.Name = "EspLabel"
                        lbl.Size = UDim2.new(1, 0, 1, 0)
                        lbl.BackgroundTransparency = 1
                        lbl.Font = Enum.Font.GothamBold
                        lbl.TextStrokeTransparency = 0.2
                    else
                        lbl = bbg:FindFirstChild("EspLabel")
                    end

                    if lbl then
                        if isTeam then
                            lbl.TextColor3 = Config.Theme.EspTeam
                            lbl.TextSize = 13
                        elseif isPinned then
                            lbl.TextColor3 = Config.Theme.EspPinned
                            lbl.TextSize = 14
                        else
                            lbl.TextColor3 = Config.Theme.EspNormal
                            lbl.TextSize = 12
                        end

                        local root = char:FindFirstChild("HumanoidRootPart")
                        local myRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
                        local dist = (root and myRoot) and math.floor((root.Position - myRoot.Position).Magnitude) or 0

                        local tagPrefix = ""
                        if isTeam then
                            tagPrefix = "[ALIADO]\n"
                        elseif isPinned then
                            tagPrefix = "[OBJETIVO]\n"
                        end

                        lbl.Text = string.format(
                            "%s%s\n%d studs | %d HP",
                            tagPrefix,
                            player.DisplayName,
                            dist,
                            math.floor(hum.Health)
                        )
                    end
                end

                local hl = char:FindFirstChild("BsAura")
                if isTeam or isPinned then
                    if not hl then
                        hl = Instance.new("Highlight", char)
                        hl.Name = "BsAura"
                        hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                        hl.OutlineColor = Config.Theme.AuraOutline
                        hl.OutlineTransparency = 0
                    end
                    
                    if isTeam then
                        hl.FillColor = Config.Theme.AuraTeamFill
                    else
                        hl.FillColor = Config.Theme.AuraFill
                    end
                    
                    hl.FillTransparency = 0.5 + math.sin(tick() * 5) * 0.2
                else
                    if hl then hl:Destroy() end
                end
            else
                if head then
                    local esp = head:FindFirstChild("BsEsp")
                    if esp then esp:Destroy() end
                end
                local aura = char:FindFirstChild("BsAura")
                if aura then aura:Destroy() end
            end
        end
    end
end

-- ==================== AIMBOT LOCK-ON ====================
local function getClosestTarget()
    local locked = State.lockedTarget
    
    if locked and State.teamPlayers[locked.Name] then
        State.lockedTarget = nil
        locked = nil
    end

    if locked then
        local char = locked.Character
        if char then
            local hum = char:FindFirstChild("Humanoid")
            if hum and hum.Health > 0 then
                return locked
            end
        end
        State.lockedTarget = nil
    end

    local closest, minDist = nil, math.huge
    local center = Camera.ViewportSize / 2

    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer then
            if State.teamPlayers[plr.Name] then continue end

            local char = plr.Character
            if char then
                local hum = char:FindFirstChild("Humanoid")
                if hum and hum.Health > 0 then
                    local part = char:FindFirstChild(Config.AimTarget)
                    if part then
                        local pos, onScreen = Camera:WorldToViewportPoint(part.Position)
                        if onScreen then
                            local dist = (Vector2.new(pos.X, pos.Y) - center).Magnitude
                            if dist < Config.AimFOV and dist < minDist then
                                minDist = dist
                                closest = plr
                            end
                        end
                    end
                end
            end
        end
    end

    State.lockedTarget = closest
    return closest
end

-- ==================== CONEXIONES DE EVENTOS ====================
safeConnect(RunService.Heartbeat, updateESP)

safeConnect(RunService.RenderStepped, function()
    if not State.aimEnabled or State.vehicleMode then
        if not State.aimEnabled then State.lockedTarget = nil end
        return
    end

    local target = getClosestTarget()
    if target and target.Character then
        local part = target.Character:FindFirstChild(Config.AimTarget)
        if part then
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, part.Position)
        end
    end
end)

AimToggleBtn.MouseButton1Click:Connect(function() setAimEnabled(not State.aimEnabled) end)
EspToggleBtn.MouseButton1Click:Connect(function() setEspEnabled(not State.espEnabled) end)
VehicleBtn.MouseButton1Click:Connect(function() setVehicleMode(not State.vehicleMode) end)

safeConnect(UserInputService.InputBegan, function(input, gpe)
    if gpe then return end
    if input.KeyCode == Config.ToggleMenuKey then
        MainFrame.Visible = not MainFrame.Visible
    elseif input.KeyCode == Config.AimKey then
        setAimEnabled(not State.aimEnabled)
    elseif input.KeyCode == Config.VehicleKey then
        setVehicleMode(not State.vehicleMode)
    end
end)

-- ==================== DRAGGING ====================
local dragging, dragStart, startPos
header.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = i.Position
        startPos = MainFrame.Position
    end
end)

safeConnect(UserInputService.InputChanged, function(i)
    if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local delta = i.Position - dragStart
        MainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

safeConnect(UserInputService.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

-- ==================== LIMPIEZA GLOBAL ====================
local function cleanup()
    State.alive = false
    for _, conn in ipairs(State.connections) do pcall(function() conn:Disconnect() end) end
    for _, conn in ipairs(State.listConnections) do pcall(function() conn:Disconnect() end) end
    State.connections = {}
    State.listConnections = {}

    for _, p in ipairs(Players:GetPlayers()) do
        if p.Character then
            local head = p.Character:FindFirstChild("Head")
            if head then
                local esp = head:FindFirstChild("BsEsp")
                if esp then esp:Destroy() end
            end
            local aura = p.Character:FindFirstChild("BsAura")
            if aura then aura:Destroy() end
        end
    end
end

closeBtn.MouseButton1Click:Connect(function()
    cleanup()
    gui:Destroy()
end)

-- ==================== ARRANQUE ====================
safeConnect(Players.PlayerAdded, renderPlayerList)
safeConnect(Players.PlayerRemoving, function(player)
    invCache[player.Name] = nil
    State.teamPlayers[player.Name] = nil
    if State.lockedTarget == player then State.lockedTarget = nil end
    renderPlayerList()
end)

renderPlayerList()
print("[BlockSpin] Hub v2.3 cargado e inmune a bugs de renderizado.")
