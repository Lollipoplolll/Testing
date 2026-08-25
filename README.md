local cloneref = cloneref or function(object) return object end
local Players           = cloneref(game:GetService("Players"))
local ReplicatedStorage = cloneref(game:GetService("ReplicatedStorage"))
local RunService        = cloneref(game:GetService("RunService"))
local UserInputService  = cloneref(game:GetService("UserInputService"))
local HttpService       = cloneref(game:GetService("HttpService"))
local TweenService      = cloneref(game:GetService("TweenService"))
local player    = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

if getgenv and getgenv().VXStop then pcall(getgenv().VXStop) end

local CONFIG_FILE = "vx_code_sniper_config.json"
local savedConfig = {
    codeSniper    = true,
    autoSubmit    = true,
    submitAfter   = 3,
    retypeInvalid = false,
}
pcall(function()
    if type(isfile) == "function" and type(readfile) == "function" and isfile(CONFIG_FILE) then
        local decoded = HttpService:JSONDecode(readfile(CONFIG_FILE))
        if type(decoded) == "table" then
            if type(decoded.codeSniper)    == "boolean" then savedConfig.codeSniper    = decoded.codeSniper    end
            if type(decoded.autoSubmit)    == "boolean" then savedConfig.autoSubmit    = decoded.autoSubmit    end
            if type(decoded.submitAfter)   == "number"  then savedConfig.submitAfter   = math.max(1, math.floor(decoded.submitAfter)) end
            if type(decoded.retypeInvalid) == "boolean" then savedConfig.retypeInvalid = decoded.retypeInvalid end
        end
    end
end)

local function saveConfig()
    if type(writefile) ~= "function" then return end
    pcall(function()
        writefile(CONFIG_FILE, HttpService:JSONEncode({
            codeSniper    = savedConfig.codeSniper,
            autoSubmit    = savedConfig.autoSubmit,
            submitAfter   = savedConfig.submitAfter,
            retypeInvalid = savedConfig.retypeInvalid,
        }))
    end)
end

local _enabled              = savedConfig.codeSniper
local _seen                 = {}
local _focused              = nil
local _lastBox              = nil
local _autoAccept           = savedConfig.autoSubmit
local _submitAfter          = savedConfig.submitAfter
local _capturedParts        = {}
local _lastWatchedBox       = nil
local _boxTextConn          = nil
local _boxAncestryConn      = nil
local _boxVisibilityConns   = {}
local _retypeInvalid        = savedConfig.retypeInvalid
local _lastNonBlankBoxText  = ""
local _pendingRejectedText  = nil
local _pendingRejectedBox   = nil
local _pendingRejectedUntil = 0
local _pendingRejectedToken = 0
local ACE_CASE_MODE         = "EXACT"
local ACE_WORD_COUNT        = 1

local getupvalues = (debug and debug.getupvalues) or getupvalues
local getconns    = getconnections or (debug and debug.getconnections)
local setupv      = (debug and debug.setupvalue) or setupvalue

local VX = {
    bg          = Color3.fromRGB(8,   4,   4),
    surface     = Color3.fromRGB(18,  8,   8),
    card        = Color3.fromRGB(24,  10,  10),
    border      = Color3.fromRGB(180, 30,  30),
    borderDim   = Color3.fromRGB(80,  18,  18),
    accent      = Color3.fromRGB(220, 40,  40),
    accentBright= Color3.fromRGB(255, 100, 100),
    white       = Color3.fromRGB(240, 230, 230),
    whiteDim    = Color3.fromRGB(200, 170, 170),
    whiteMuted  = Color3.fromRGB(120, 80,  80),
    green       = Color3.fromRGB(50,  210, 130),
    yellow      = Color3.fromRGB(255, 200, 60),
    red         = Color3.fromRGB(220, 40,  40),
    waveB       = Color3.fromRGB(18,  4,   4),
    waveC       = Color3.fromRGB(80,  12,  12),
    refreshBtn  = Color3.fromRGB(30,  8,   8),
    refreshHov  = Color3.fromRGB(60,  14,  14),
}

local LOG_COLORS = {
    green  = "rgb(50,210,130)",
    red    = "rgb(220,40,40)",
    yellow = "rgb(255,200,60)",
    dim    = "rgb(120,80,80)",
    accent = "rgb(255,100,100)",
}

local function tw(obj, props, dur)
    TweenService:Create(obj, TweenInfo.new(dur or 0.18, Enum.EasingStyle.Quad), props):Play()
end
local function corner(r, p)
    local c = Instance.new("UICorner"); c.CornerRadius = UDim.new(0, r); c.Parent = p
end
local function stroke(col, thick, p)
    local s = Instance.new("UIStroke")
    s.Color = col; s.Thickness = thick
    s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    s.Parent = p; return s
end

pcall(function()
    for _, name in ipairs({"VXCodeSniperUI","ACECodeSniperUI","AutoTypeCodesUI"}) do
        local g = game.CoreGui:FindFirstChild(name)
        if g then g:Destroy() end
    end
end)
for _, name in ipairs({"VXCodeSniperUI","ACECodeSniperUI","AutoTypeCodesUI"}) do
    local g = playerGui:FindFirstChild(name)
    if g then g:Destroy() end
end

local GUI = Instance.new("ScreenGui")
GUI.Name             = "VXCodeSniperUI"
GUI.ResetOnSpawn     = false
GUI.IgnoreGuiInset   = true
GUI.DisplayOrder     = 999
if not pcall(function() GUI.Parent = game.CoreGui end) then GUI.Parent = playerGui end

local WIN_W, WIN_H = 310, 420

local Window = Instance.new("Frame")
Window.Name             = "Window"
Window.Size             = UDim2.fromOffset(WIN_W, WIN_H)
Window.AnchorPoint      = Vector2.new(1, 0)
Window.Position         = UDim2.new(1, -8, 0, 8)
Window.BackgroundColor3 = VX.bg
Window.BorderSizePixel  = 0
Window.ClipsDescendants = true
Window.Active           = true
Window.Parent           = GUI
corner(14, Window)
stroke(VX.border, 1, Window)

local waveBands = {}
local BAND_COUNT = 26
local bandH = math.ceil(WIN_H / BAND_COUNT)
for i = 1, BAND_COUNT do
    local band = Instance.new("Frame")
    band.Name  = "_wave" .. i
    band.Size  = UDim2.new(1, 0, 0, bandH + 1)
    band.Position = UDim2.new(0, 0, 0, (i - 1) * bandH)
    band.BackgroundColor3 = VX.waveB
    band.BackgroundTransparency = 0.6
    band.BorderSizePixel = 0
    band.ZIndex = 1
    band.Parent = Window
    waveBands[i] = band
end
for i = 0, 7 do
    local sh = Instance.new("Frame")
    sh.Size  = UDim2.new(0, 1, 1, 0)
    sh.Position = UDim2.new(0, i * 44 + 4, 0, 0)
    sh.BackgroundColor3 = VX.waveC
    sh.BackgroundTransparency = 0.88
    sh.BorderSizePixel = 0
    sh.ZIndex = 1
    sh.Parent = Window
end

local _waveTime = 0
local _waveConn = RunService.Heartbeat:Connect(function(dt)
    _waveTime = _waveTime + dt * 0.55
    for i = 1, BAND_COUNT do
        local t    = (i - 1) / (BAND_COUNT - 1)
        local wave = math.sin(t * math.pi * 3.2 + _waveTime) * 0.5 + 0.5
        local r    = VX.waveB.R + (VX.waveC.R - VX.waveB.R) * wave * 0.6
        local g2   = VX.waveB.G + (VX.waveC.G - VX.waveB.G) * wave * 0.6
        local b    = VX.waveB.B + (VX.waveC.B - VX.waveB.B) * wave * 0.55
        local trans = 0.52 + (1 - wave) * 0.32
        waveBands[i].BackgroundColor3 = Color3.new(r, g2, b)
        waveBands[i].BackgroundTransparency = trans
    end
end)

local TOGGLE_W, TOGGLE_H = 42, 22
local KNOB_SIZE  = 17
local KNOB_OFF_X = 3 + math.floor(KNOB_SIZE / 2)
local KNOB_ON_X  = TOGGLE_W - 3 - math.ceil(KNOB_SIZE / 2)

local function buildToggle(parent, enabled, zBase)
    local bg = Instance.new("TextButton")
    bg.Size = UDim2.fromOffset(TOGGLE_W, TOGGLE_H)
    bg.AnchorPoint = Vector2.new(1, 0.5)
    bg.Position = UDim2.new(1, -10, 0.5, 0)
    bg.BackgroundColor3 = enabled and VX.accent or VX.surface
    bg.Text = ""
    bg.BorderSizePixel = 0
    bg.ZIndex = zBase or 11
    corner(99, bg)
    bg.Parent = parent
    stroke(VX.accentBright, 0.8, bg)

    local knob = Instance.new("Frame")
    knob.Size = UDim2.fromOffset(KNOB_SIZE, KNOB_SIZE)
    knob.AnchorPoint = Vector2.new(0.5, 0.5)
    knob.Position = enabled
        and UDim2.new(0, KNOB_ON_X,  0.5, 0)
        or  UDim2.new(0, KNOB_OFF_X, 0.5, 0)
    knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    knob.BorderSizePixel = 0
    knob.ZIndex = (zBase or 11) + 1
    corner(99, knob)
    knob.Parent = bg
    return bg, knob
end

local function makePulse(parent, zBase)
    local ring = Instance.new("Frame")
    ring.Size = UDim2.fromOffset(8, 8)
    ring.AnchorPoint = Vector2.new(0, 0.5)
    ring.Position = UDim2.new(0, 14, 0.5, 0)
    ring.BackgroundColor3 = VX.green
    ring.BorderSizePixel = 0
    ring.ZIndex = zBase + 3
    corner(99, ring)
    ring.Parent = parent

    local halo = Instance.new("Frame")
    halo.Size = UDim2.fromOffset(8, 8)
    halo.AnchorPoint = Vector2.new(0.5, 0.5)
    halo.Position = UDim2.new(0, 18, 0.5, 0)
    halo.BackgroundColor3 = VX.green
    halo.BackgroundTransparency = 0.7
    halo.BorderSizePixel = 0
    halo.ZIndex = zBase + 2
    corner(99, halo)
    halo.Parent = parent

    task.spawn(function()
        while halo.Parent do
            TweenService:Create(halo, TweenInfo.new(0.85, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
                Size = UDim2.fromOffset(20, 20),
                BackgroundTransparency = 1,
            }):Play()
            task.wait(0.9)
            halo.Size = UDim2.fromOffset(8, 8)
            halo.BackgroundTransparency = 0.7
            task.wait(0.15)
        end
    end)
    return ring, halo
end

-- ── HEADER ───────────────────────────────────────────────────────────────────
local Header = Instance.new("Frame")
Header.Name             = "Header"
Header.Size             = UDim2.new(1, 0, 0, 54)
Header.Position         = UDim2.fromOffset(0, 0)
Header.BackgroundColor3 = VX.surface
Header.BorderSizePixel  = 0
Header.ZIndex           = 10
Header.Active           = true
Header.Parent           = Window
do
    local c = Instance.new("UICorner"); c.CornerRadius = UDim.new(0, 14); c.Parent = Header
end

local HeaderLine = Instance.new("Frame")
HeaderLine.Size = UDim2.new(1, 0, 0, 1)
HeaderLine.Position = UDim2.new(0, 0, 1, -1)
HeaderLine.BackgroundColor3 = VX.border
HeaderLine.BackgroundTransparency = 0.4
HeaderLine.BorderSizePixel = 0
HeaderLine.ZIndex = 11
HeaderLine.Parent = Header

local HeaderBottomCover = Instance.new("Frame")
HeaderBottomCover.Size = UDim2.new(1, 0, 0, 14)
HeaderBottomCover.Position = UDim2.new(0, 0, 1, -14)
HeaderBottomCover.BackgroundColor3 = VX.surface
HeaderBottomCover.BorderSizePixel = 0
HeaderBottomCover.ZIndex = 9
HeaderBottomCover.Parent = Header

local LivePip, LiveHalo = makePulse(Header, 10)

local TitleLbl = Instance.new("TextLabel")
TitleLbl.Size = UDim2.new(0, 170, 0, 24)
TitleLbl.Position = UDim2.fromOffset(32, 8)
TitleLbl.BackgroundTransparency = 1
TitleLbl.Text = "VX CODE SNIPER"
TitleLbl.Font = Enum.Font.GothamBold
TitleLbl.TextSize = 15
TitleLbl.TextColor3 = VX.white
TitleLbl.TextXAlignment = Enum.TextXAlignment.Left
TitleLbl.ZIndex = 12
TitleLbl.Parent = Header

local SubLbl = Instance.new("TextLabel")
SubLbl.Size = UDim2.new(0, 170, 0, 14)
SubLbl.Position = UDim2.fromOffset(32, 33)
SubLbl.BackgroundTransparency = 1
SubLbl.Text = "Ready For Codes..."
SubLbl.Font = Enum.Font.Gotham
SubLbl.TextSize = 10
SubLbl.TextColor3 = VX.accent
SubLbl.TextXAlignment = Enum.TextXAlignment.Left
SubLbl.ZIndex = 12
SubLbl.Parent = Header

local ConsoleOutput
local featureStates = {}

local function scrollLog()
    task.defer(function()
        task.wait()
        if not ConsoleOutput then return end
        local sf = ConsoleOutput.Parent
        if not sf then return end
        local bottom = math.max(0, sf.AbsoluteCanvasSize.Y - sf.AbsoluteWindowSize.Y)
        sf.CanvasPosition = Vector2.new(0, bottom)
    end)
end

local appendLog
appendLog = function(msg, colorKey)
    if not ConsoleOutput then return end
    local col = LOG_COLORS[colorKey] or LOG_COLORS.dim
    local line = '<font color="' .. col .. '">' .. tostring(msg) .. "</font>"
    if ConsoleOutput.Text == "" then ConsoleOutput.Text = line
    else ConsoleOutput.Text = ConsoleOutput.Text .. "\n\n" .. line end
    scrollLog()
end

local function appendSettingLog(name, activated)
    local stateCol = activated and LOG_COLORS.green or LOG_COLORS.red
    local line = '<font color="' .. LOG_COLORS.dim .. '">[setting]</font> '
        .. '<font color="' .. LOG_COLORS.accent .. '">' .. name .. '</font> '
        .. '<font color="' .. LOG_COLORS.dim .. '">→</font> '
        .. '<font color="' .. stateCol .. '">' .. (activated and "ON" or "OFF") .. '</font>'
    if ConsoleOutput.Text == "" then ConsoleOutput.Text = line
    else ConsoleOutput.Text = ConsoleOutput.Text .. "\n\n" .. line end
    scrollLog()
end

-- ── GEAR BUTTON ───────────────────────────────────────────────────────────────
local _optimizePanelOpen = false
local OptimizePanel

local GearBtn = Instance.new("TextButton")
GearBtn.Size = UDim2.fromOffset(26, 26)
GearBtn.AnchorPoint = Vector2.new(1, 0.5)
GearBtn.Position = UDim2.new(1, -62, 0.5, 0)
GearBtn.BackgroundColor3 = VX.surface
GearBtn.Text = "⚙"
GearBtn.Font = Enum.Font.GothamBold
GearBtn.TextSize = 14
GearBtn.TextColor3 = VX.whiteDim
GearBtn.BorderSizePixel = 0
GearBtn.ZIndex = 13
corner(7, GearBtn)
stroke(VX.borderDim, 0.8, GearBtn)
GearBtn.Parent = Header

GearBtn.MouseEnter:Connect(function() tw(GearBtn, {BackgroundColor3 = VX.card}) end)
GearBtn.MouseLeave:Connect(function() tw(GearBtn, {BackgroundColor3 = VX.surface}) end)

local clearAceCapture
local lastToggleTime = 0
local autoWriteEnabled = _enabled
local ToggleBg, Knob

local setStatus, flashCode

local function toggleAutoWrite()
    if tick() - lastToggleTime < 0.15 then return end
    lastToggleTime = tick()
    autoWriteEnabled = not autoWriteEnabled
    _enabled = autoWriteEnabled
    if not autoWriteEnabled and clearAceCapture then clearAceCapture() end
    savedConfig.codeSniper = autoWriteEnabled
    saveConfig()
    tw(ToggleBg, {BackgroundColor3 = autoWriteEnabled and VX.accent or VX.surface})
    tw(Knob, {Position = autoWriteEnabled
        and UDim2.new(0, KNOB_ON_X,  0.5, 0)
        or  UDim2.new(0, KNOB_OFF_X, 0.5, 0)})
    if ConsoleOutput then
        if autoWriteEnabled then
            ConsoleOutput.Text = '<font color="' .. LOG_COLORS.accent .. '">&gt;</font> <font color="' .. LOG_COLORS.dim .. '">scanning for codes...</font>'
            for name, state in pairs(featureStates) do
                if state then appendSettingLog(name, true) end
            end
        else
            ConsoleOutput.Text = '<font color="' .. LOG_COLORS.dim .. '">status: </font><font color="' .. LOG_COLORS.red .. '">OFF</font>'
        end
        scrollLog()
    end
end

ToggleBg, Knob = buildToggle(Header, autoWriteEnabled, 12)
ToggleBg.Activated:Connect(toggleAutoWrite)

-- ── SETTINGS PANEL ───────────────────────────────────────────────────────────
local Settings = Instance.new("Frame")
Settings.Name = "Settings"
Settings.Size = UDim2.new(1, -20, 0, 134)
Settings.Position = UDim2.fromOffset(10, 60)
Settings.BackgroundTransparency = 1
Settings.ZIndex = 8
Settings.Parent = Window

local SList = Instance.new("UIListLayout")
SList.SortOrder = Enum.SortOrder.LayoutOrder
SList.Padding = UDim.new(0, 6)
SList.Parent = Settings

local function makeCard(lo, h)
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1, 0, 0, h)
    f.BackgroundColor3 = VX.card
    f.BackgroundTransparency = 0.08
    f.BorderSizePixel = 0
    f.LayoutOrder = lo
    f.ZIndex = 9
    corner(10, f)
    stroke(VX.borderDim, 0.7, f)
    f.Parent = Settings
    local pad = Instance.new("UIPadding")
    pad.PaddingLeft   = UDim.new(0, 12)
    pad.PaddingRight  = UDim.new(0, 12)
    pad.PaddingTop    = UDim.new(0, 0)
    pad.PaddingBottom = UDim.new(0, 0)
    pad.Parent = f
    return f
end

local function cardLabel(parent, text)
    local l = Instance.new("TextLabel")
    l.Size = UDim2.new(0.6, 0, 1, 0)
    l.BackgroundTransparency = 1
    l.Text = text
    l.Font = Enum.Font.GothamMedium
    l.TextSize = 12
    l.TextColor3 = VX.white
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.ZIndex = 10
    l.Parent = parent
    return l
end

local function makeToggleBtn(parent, enabled, name, onToggle)
    featureStates[name] = enabled
    local btn, knob = buildToggle(parent, enabled, 11)
    local state = enabled
    local last = 0
    local function toggle()
        if tick() - last < 0.15 then return end
        last = tick()
        state = not state
        featureStates[name] = state
        tw(btn,  {BackgroundColor3 = state and VX.accent or VX.surface})
        tw(knob, {Position = state
            and UDim2.new(0, KNOB_ON_X,  0.5, 0)
            or  UDim2.new(0, KNOB_OFF_X, 0.5, 0)})
        if autoWriteEnabled then appendSettingLog(name, state) end
        if onToggle then onToggle(state) end
    end
    btn.Activated:Connect(toggle)
    return btn
end

local Row1 = Instance.new("Frame")
Row1.Size = UDim2.new(1, 0, 0, 44)
Row1.BackgroundTransparency = 1
Row1.BorderSizePixel = 0
Row1.LayoutOrder = 1
Row1.ZIndex = 8
Row1.Parent = Settings

local R1List = Instance.new("UIListLayout")
R1List.FillDirection = Enum.FillDirection.Horizontal
R1List.Padding = UDim.new(0, 6)
R1List.SortOrder = Enum.SortOrder.LayoutOrder
R1List.Parent = Row1

local AutoCard = Instance.new("Frame")
AutoCard.Size = UDim2.new(1, 0, 1, 0)
AutoCard.BackgroundColor3 = VX.card
AutoCard.BackgroundTransparency = 0.08
AutoCard.BorderSizePixel = 0
AutoCard.LayoutOrder = 1
AutoCard.ZIndex = 9
corner(10, AutoCard)
stroke(VX.borderDim, 0.7, AutoCard)
AutoCard.Parent = Row1
local _p1 = Instance.new("UIPadding")
_p1.PaddingLeft = UDim.new(0, 10)
_p1.PaddingRight = UDim.new(0, 4)
_p1.Parent = AutoCard
cardLabel(AutoCard, "Auto submit")
makeToggleBtn(AutoCard, _autoAccept, "Auto submit", function(state)
    _autoAccept = state; savedConfig.autoSubmit = state; saveConfig()
end)

local StepCard = makeCard(2, 44)
cardLabel(StepCard, "Submit after msgs")

local StepShell = Instance.new("Frame")
StepShell.Size = UDim2.fromOffset(96, 30)
StepShell.AnchorPoint = Vector2.new(1, 0.5)
StepShell.Position = UDim2.new(1, -10, 0.5, 0)
StepShell.BackgroundColor3 = Color3.fromRGB(30, 10, 10)
StepShell.BackgroundTransparency = 0
StepShell.BorderSizePixel = 0
StepShell.ZIndex = 11
StepShell.ClipsDescendants = false
corner(8, StepShell)
stroke(VX.border, 1, StepShell)
StepShell.Parent = StepCard

local Minus = Instance.new("TextButton")
Minus.Size = UDim2.fromOffset(26, 26)
Minus.AnchorPoint = Vector2.new(0, 0.5)
Minus.Position = UDim2.new(0, 2, 0.5, 0)
Minus.BackgroundColor3 = Color3.fromRGB(50, 14, 14)
Minus.Text = "-"
Minus.Font = Enum.Font.GothamBold
Minus.TextSize = 16
Minus.TextColor3 = VX.accentBright
Minus.TextXAlignment = Enum.TextXAlignment.Center
Minus.TextYAlignment = Enum.TextYAlignment.Center
Minus.BorderSizePixel = 0
Minus.ZIndex = 12
corner(6, Minus)
stroke(VX.borderDim, 0.8, Minus)
Minus.Parent = StepShell
Minus.MouseEnter:Connect(function() tw(Minus, {BackgroundColor3 = VX.card}) end)
Minus.MouseLeave:Connect(function() tw(Minus, {BackgroundColor3 = Color3.fromRGB(50,14,14)}) end)

local Plus = Instance.new("TextButton")
Plus.Size = UDim2.fromOffset(26, 26)
Plus.AnchorPoint = Vector2.new(1, 0.5)
Plus.Position = UDim2.new(1, -2, 0.5, 0)
Plus.BackgroundColor3 = Color3.fromRGB(50, 14, 14)
Plus.Text = "+"
Plus.Font = Enum.Font.GothamBold
Plus.TextSize = 16
Plus.TextColor3 = VX.accentBright
Plus.TextXAlignment = Enum.TextXAlignment.Center
Plus.TextYAlignment = Enum.TextYAlignment.Center
Plus.BorderSizePixel = 0
Plus.ZIndex = 12
corner(6, Plus)
stroke(VX.borderDim, 0.8, Plus)
Plus.Parent = StepShell
Plus.MouseEnter:Connect(function() tw(Plus, {BackgroundColor3 = VX.card}) end)
Plus.MouseLeave:Connect(function() tw(Plus, {BackgroundColor3 = Color3.fromRGB(50,14,14)}) end)

local CountLbl = Instance.new("TextLabel")
CountLbl.Size = UDim2.fromOffset(28, 28)
CountLbl.AnchorPoint = Vector2.new(0.5, 0.5)
CountLbl.Position = UDim2.new(0.5, 0, 0.5, 0)
CountLbl.BackgroundTransparency = 1
CountLbl.Text = tostring(_submitAfter)
CountLbl.Font = Enum.Font.GothamBold
CountLbl.TextSize = 16
CountLbl.TextColor3 = VX.accentBright
CountLbl.TextXAlignment = Enum.TextXAlignment.Center
CountLbl.TextYAlignment = Enum.TextYAlignment.Center
CountLbl.ZIndex = 12
CountLbl.Parent = StepShell

local _lastDecr, _lastIncr = 0, 0
Minus.Activated:Connect(function()
    if tick() - _lastDecr < 0.15 then return end
    _lastDecr = tick()
    _submitAfter = math.max(1, _submitAfter - 1)
    CountLbl.Text = tostring(_submitAfter)
    savedConfig.submitAfter = _submitAfter
    if clearAceCapture then clearAceCapture() end
    saveConfig()
end)
Plus.Activated:Connect(function()
    if tick() - _lastIncr < 0.15 then return end
    _lastIncr = tick()
    _submitAfter = _submitAfter + 1
    CountLbl.Text = tostring(_submitAfter)
    savedConfig.submitAfter = _submitAfter
    if clearAceCapture then clearAceCapture() end
    saveConfig()
end)

local RetypeCard = makeCard(3, 38)
cardLabel(RetypeCard, "Retype invalid")
makeToggleBtn(RetypeCard, _retypeInvalid, "Retype invalid", function(state)
    _retypeInvalid = state; savedConfig.retypeInvalid = state; saveConfig()
end)

-- ── OPTIMIZE PANEL ────────────────────────────────────────────────────────────
local _optApplied = {
    shadows    = false,
    textures   = false,
    particles  = false,
    sounds     = false,
    animations = false,
}

local OptBackdrop = Instance.new("TextButton")
OptBackdrop.Name = "OptBackdrop"
OptBackdrop.Size = UDim2.new(1, 0, 1, 0)
OptBackdrop.Position = UDim2.new(0, 0, 0, 0)
OptBackdrop.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
OptBackdrop.BackgroundTransparency = 0.45
OptBackdrop.BorderSizePixel = 0
OptBackdrop.Text = ""
OptBackdrop.ZIndex = 19
OptBackdrop.Visible = false
OptBackdrop.Parent = GUI

local OPW, OPH = 280, 240
OptimizePanel = Instance.new("Frame")
OptimizePanel.Name = "OptimizePanel"
OptimizePanel.Size = UDim2.fromOffset(OPW, OPH)
OptimizePanel.AnchorPoint = Vector2.new(0.5, 0.5)
OptimizePanel.Position = UDim2.new(0.5, 0, 0.5, 0)
OptimizePanel.BackgroundColor3 = Color3.fromRGB(14, 4, 4)
OptimizePanel.BackgroundTransparency = 0
OptimizePanel.BorderSizePixel = 0
OptimizePanel.ClipsDescendants = false
OptimizePanel.ZIndex = 20
OptimizePanel.Visible = false
OptimizePanel.Parent = GUI
corner(14, OptimizePanel)
stroke(VX.border, 1.5, OptimizePanel)

local OptScale = Instance.new("UIScale")
OptScale.Scale = 0.85
OptScale.Parent = OptimizePanel

local OPHeader = Instance.new("Frame")
OPHeader.Size = UDim2.new(1, 0, 0, 38)
OPHeader.Position = UDim2.fromOffset(0, 0)
OPHeader.BackgroundColor3 = Color3.fromRGB(20, 6, 6)
OPHeader.BorderSizePixel = 0
OPHeader.ZIndex = 21
OPHeader.ClipsDescendants = false
OPHeader.Parent = OptimizePanel
do
    local c = Instance.new("UICorner"); c.CornerRadius = UDim.new(0, 14); c.Parent = OPHeader
end
local OPHeaderCover = Instance.new("Frame")
OPHeaderCover.Size = UDim2.new(1, 0, 0, 14)
OPHeaderCover.Position = UDim2.new(0, 0, 1, -14)
OPHeaderCover.BackgroundColor3 = Color3.fromRGB(20, 6, 6)
OPHeaderCover.BorderSizePixel = 0
OPHeaderCover.ZIndex = 21
OPHeaderCover.Parent = OPHeader

local OHeader = Instance.new("TextLabel")
OHeader.Size = UDim2.new(1, -50, 1, 0)
OHeader.Position = UDim2.fromOffset(14, 0)
OHeader.BackgroundTransparency = 1
OHeader.Text = "⚙  GAME OPTIMIZATION"
OHeader.Font = Enum.Font.GothamBold
OHeader.TextSize = 13
OHeader.TextColor3 = VX.accentBright
OHeader.TextXAlignment = Enum.TextXAlignment.Left
OHeader.ZIndex = 22
OHeader.Parent = OPHeader

local OCloseBtn = Instance.new("TextButton")
OCloseBtn.Size = UDim2.fromOffset(26, 26)
OCloseBtn.AnchorPoint = Vector2.new(0.5, 0.5)
OCloseBtn.Position = UDim2.new(1, -2, 0, 2)
OCloseBtn.BackgroundColor3 = Color3.fromRGB(180, 20, 20)
OCloseBtn.Text = "X"
OCloseBtn.Font = Enum.Font.GothamBold
OCloseBtn.TextSize = 13
OCloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
OCloseBtn.BorderSizePixel = 0
OCloseBtn.ZIndex = 25
corner(99, OCloseBtn)
stroke(VX.border, 1, OCloseBtn)
OCloseBtn.Parent = OptimizePanel
OCloseBtn.MouseEnter:Connect(function() tw(OCloseBtn, {BackgroundColor3 = VX.accent}) end)
OCloseBtn.MouseLeave:Connect(function() tw(OCloseBtn, {BackgroundColor3 = Color3.fromRGB(180,20,20)}) end)

local ODivider = Instance.new("Frame")
ODivider.Size = UDim2.new(1, -24, 0, 1)
ODivider.Position = UDim2.new(0, 12, 0, 38)
ODivider.BackgroundColor3 = VX.borderDim
ODivider.BorderSizePixel = 0
ODivider.ZIndex = 21
ODivider.Parent = OptimizePanel

local function makeOptRow(yPos, label, onToggle)
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, -24, 0, 28)
    row.Position = UDim2.new(0, 12, 0, yPos)
    row.BackgroundColor3 = VX.card
    row.BackgroundTransparency = 0.1
    row.BorderSizePixel = 0
    row.ZIndex = 21
    corner(8, row)
    stroke(VX.borderDim, 0.6, row)
    row.Parent = OptimizePanel

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(0.65, 0, 1, 0)
    lbl.Position = UDim2.fromOffset(10, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = label
    lbl.Font = Enum.Font.GothamMedium
    lbl.TextSize = 11
    lbl.TextColor3 = VX.white
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.ZIndex = 22
    lbl.Parent = row

    local TW2, TH2 = 36, 18
    local K2 = 14
    local KOFF2 = 2 + math.floor(K2/2)
    local KON2  = TW2 - 2 - math.ceil(K2/2)

    local tbg = Instance.new("TextButton")
    tbg.Size = UDim2.fromOffset(TW2, TH2)
    tbg.AnchorPoint = Vector2.new(1, 0.5)
    tbg.Position = UDim2.new(1, -8, 0.5, 0)
    tbg.BackgroundColor3 = VX.surface
    tbg.Text = ""
    tbg.BorderSizePixel = 0
    tbg.ZIndex = 22
    corner(99, tbg)
    stroke(VX.accentBright, 0.7, tbg)
    tbg.Parent = row

    local tknob = Instance.new("Frame")
    tknob.Size = UDim2.fromOffset(K2, K2)
    tknob.AnchorPoint = Vector2.new(0.5, 0.5)
    tknob.Position = UDim2.new(0, KOFF2, 0.5, 0)
    tknob.BackgroundColor3 = Color3.fromRGB(255,255,255)
    tknob.BorderSizePixel = 0
    tknob.ZIndex = 23
    corner(99, tknob)
    tknob.Parent = tbg

    local state = false
    local lastT = 0
    tbg.Activated:Connect(function()
        if tick() - lastT < 0.15 then return end
        lastT = tick()
        state = not state
        tw(tbg,   {BackgroundColor3 = state and VX.accent or VX.surface})
        tw(tknob, {Position = state
            and UDim2.new(0, KON2,  0.5, 0)
            or  UDim2.new(0, KOFF2, 0.5, 0)})
        if onToggle then pcall(onToggle, state) end
        if ConsoleOutput then appendSettingLog(label, state) end
    end)
    return row
end

local _origShadows, _origShadowsSaved = nil, false
local _origTextures = {}
local _disabledParticles = {}
local _mutedSounds = {}
local _disabledAnimations = {}

local function applyDisableShadows(on)
    if on then
        _origShadows = game.Lighting.GlobalShadows
        _origShadowsSaved = true
        game.Lighting.GlobalShadows = false
        game.Lighting.FogEnd = 100000
        appendLog("[opt] shadows disabled", "yellow")
    else
        if _origShadowsSaved then game.Lighting.GlobalShadows = _origShadows end
        appendLog("[opt] shadows restored", "dim")
    end
end

local function applyLowTextures(on)
    if on then
        for _, v in ipairs(workspace:GetDescendants()) do
            if v:IsA("MeshPart") then
                _origTextures[v] = { mat = v.Material }
                pcall(function() v.Material = Enum.Material.SmoothPlastic end)
            end
            if v:IsA("Decal") or v:IsA("Texture") then
                _origTextures[v] = { trans = v.Transparency }
                v.Transparency = 1
            end
        end
        appendLog("[opt] textures reduced", "yellow")
    else
        for obj, saved in pairs(_origTextures) do
            pcall(function()
                if saved.mat   then obj.Material    = saved.mat   end
                if saved.trans then obj.Transparency = saved.trans end
            end)
        end
        _origTextures = {}
        appendLog("[opt] textures restored", "dim")
    end
end

local function applyDisableParticles(on)
    if on then
        for _, v in ipairs(workspace:GetDescendants()) do
            if v:IsA("ParticleEmitter") or v:IsA("Fire") or v:IsA("Smoke") or v:IsA("Sparkles") then
                if v.Enabled then
                    v.Enabled = false
                    _disabledParticles[#_disabledParticles+1] = v
                end
            end
        end
        appendLog("[opt] particles disabled (" .. #_disabledParticles .. ")", "yellow")
    else
        for _, v in ipairs(_disabledParticles) do pcall(function() v.Enabled = true end) end
        _disabledParticles = {}
        appendLog("[opt] particles restored", "dim")
    end
end

local function applyMuteSounds(on)
    if on then
        for _, v in ipairs(workspace:GetDescendants()) do
            if v:IsA("Sound") and v.Playing then
                v.Volume = 0
                _mutedSounds[#_mutedSounds+1] = v
            end
        end
        game:GetService("SoundService").AmbientReverb = Enum.ReverbType.NoReverb
        appendLog("[opt] sounds muted (" .. #_mutedSounds .. ")", "yellow")
    else
        for _, v in ipairs(_mutedSounds) do pcall(function() v.Volume = 0.5 end) end
        _mutedSounds = {}
        appendLog("[opt] sounds restored", "dim")
    end
end

local function applyDisableAnimations(on)
    if on then
        for _, v in ipairs(workspace:GetDescendants()) do
            if v:IsA("Animator") then
                pcall(function()
                    for _, track in ipairs(v:GetPlayingAnimationTracks()) do
                        track:Stop(0)
                        _disabledAnimations[#_disabledAnimations+1] = track
                    end
                end)
            end
        end
        appendLog("[opt] animations stopped (" .. #_disabledAnimations .. ")", "yellow")
    else
        _disabledAnimations = {}
        appendLog("[opt] animations re-enabled (takes effect on respawn)", "dim")
    end
end

local ROW_START = 46
local ROW_GAP   = 34
makeOptRow(ROW_START + ROW_GAP * 0, "Disable shadows",  applyDisableShadows)
makeOptRow(ROW_START + ROW_GAP * 1, "Low textures",     applyLowTextures)
makeOptRow(ROW_START + ROW_GAP * 2, "particles",        applyDisableParticles)
makeOptRow(ROW_START + ROW_GAP * 3, "Mute sounds",      applyMuteSounds)
makeOptRow(ROW_START + ROW_GAP * 4, "Stop animations",  applyDisableAnimations)

local function closeOptimizePanel()
    _optimizePanelOpen = false
    OptimizePanel.Visible = false
    OptBackdrop.Visible = false
    Settings.Visible = true
    tw(GearBtn, {TextColor3 = VX.whiteDim, BackgroundColor3 = VX.surface})
    tw(OptScale, {Scale = 0.85}, 0.12)
end

local function openOptimizePanel()
    _optimizePanelOpen = true
    OptimizePanel.Visible = true
    OptBackdrop.Visible = true
    Settings.Visible = false
    tw(GearBtn, {TextColor3 = VX.accentBright, BackgroundColor3 = VX.card})
    OptScale.Scale = 0.85
    tw(OptScale, {Scale = 1.0}, 0.18)
end

GearBtn.Activated:Connect(function()
    if _optimizePanelOpen then closeOptimizePanel() else openOptimizePanel() end
end)
OCloseBtn.Activated:Connect(closeOptimizePanel)
OptBackdrop.Activated:Connect(closeOptimizePanel)

-- ── REFRESH / QUEUE ROW ───────────────────────────────────────────────────────
local RefreshRow = Instance.new("Frame")
RefreshRow.Name = "RefreshRow"
RefreshRow.Size = UDim2.new(1, -20, 0, 38)
RefreshRow.Position = UDim2.fromOffset(10, 202)
RefreshRow.BackgroundColor3 = VX.card
RefreshRow.BackgroundTransparency = 0.08
RefreshRow.BorderSizePixel = 0
RefreshRow.ZIndex = 9
corner(10, RefreshRow)
stroke(VX.borderDim, 0.7, RefreshRow)
RefreshRow.Parent = Window

local RefreshPad = Instance.new("UIPadding")
RefreshPad.PaddingLeft   = UDim.new(0, 12)
RefreshPad.PaddingRight  = UDim.new(0, 10)
RefreshPad.PaddingTop    = UDim.new(0, 0)
RefreshPad.PaddingBottom = UDim.new(0, 0)
RefreshPad.Parent = RefreshRow

local QueueLbl = Instance.new("TextLabel")
QueueLbl.Size = UDim2.new(0.55, 0, 1, 0)
QueueLbl.BackgroundTransparency = 1
QueueLbl.Text = "Queue: 0 / " .. tostring(_submitAfter)
QueueLbl.Font = Enum.Font.GothamMedium
QueueLbl.TextSize = 12
QueueLbl.TextColor3 = VX.white
QueueLbl.TextXAlignment = Enum.TextXAlignment.Left
QueueLbl.ZIndex = 10
QueueLbl.Parent = RefreshRow

local RefreshBtn = Instance.new("TextButton")
RefreshBtn.Size = UDim2.fromOffset(94, 26)
RefreshBtn.AnchorPoint = Vector2.new(1, 0.5)
RefreshBtn.Position = UDim2.new(1, 0, 0.5, 0)
RefreshBtn.BackgroundColor3 = VX.refreshBtn
RefreshBtn.Text = "RESET QUEUE"
RefreshBtn.Font = Enum.Font.GothamBold
RefreshBtn.TextSize = 10
RefreshBtn.TextColor3 = VX.accentBright
RefreshBtn.BorderSizePixel = 0
RefreshBtn.ZIndex = 12
corner(7, RefreshBtn)
stroke(VX.accent, 0.8, RefreshBtn)
RefreshBtn.Parent = RefreshRow

RefreshBtn.MouseEnter:Connect(function() tw(RefreshBtn, {BackgroundColor3 = VX.refreshHov}) end)
RefreshBtn.MouseLeave:Connect(function() tw(RefreshBtn, {BackgroundColor3 = VX.refreshBtn}) end)

local function updateQueueLabel()
    QueueLbl.Text = "Queue: " .. tostring(#_capturedParts) .. " / " .. tostring(_submitAfter)
end

local _lastRefreshTime = 0
RefreshBtn.Activated:Connect(function()
    if tick() - _lastRefreshTime < 0.25 then return end
    _lastRefreshTime = tick()
    _capturedParts = {}
    updateQueueLabel()
    tw(RefreshBtn, {BackgroundColor3 = VX.accent})
    task.delay(0.22, function() tw(RefreshBtn, {BackgroundColor3 = VX.refreshBtn}) end)
    if ConsoleOutput then
        local line = '<font color="' .. LOG_COLORS.yellow .. '">[queue] reset — 0 / '
            .. tostring(_submitAfter) .. '</font>'
        if ConsoleOutput.Text == "" then ConsoleOutput.Text = line
        else ConsoleOutput.Text = ConsoleOutput.Text .. "\n\n" .. line end
        scrollLog()
    end
end)

-- ── TEST CODE BUTTON ──────────────────────────────────────────────────────────
local TestRow = Instance.new("Frame")
TestRow.Name = "TestRow"
TestRow.Size = UDim2.new(1, -20, 0, 38)
TestRow.Position = UDim2.fromOffset(10, 248)
TestRow.BackgroundColor3 = VX.card
TestRow.BackgroundTransparency = 0.08
TestRow.BorderSizePixel = 0
TestRow.ZIndex = 9
corner(10, TestRow)
stroke(VX.borderDim, 0.7, TestRow)
TestRow.Parent = Window

local TestPad = Instance.new("UIPadding")
TestPad.PaddingLeft   = UDim.new(0, 12)
TestPad.PaddingRight  = UDim.new(0, 10)
TestPad.PaddingTop    = UDim.new(0, 0)
TestPad.PaddingBottom = UDim.new(0, 0)
TestPad.Parent = TestRow

local TestLbl = Instance.new("TextLabel")
TestLbl.Size = UDim2.new(0.45, 0, 1, 0)
TestLbl.BackgroundTransparency = 1
TestLbl.Text = "Test Redeem"
TestLbl.Font = Enum.Font.GothamMedium
TestLbl.TextSize = 12
TestLbl.TextColor3 = VX.white
TestLbl.TextXAlignment = Enum.TextXAlignment.Left
TestLbl.ZIndex = 10
TestLbl.Parent = TestRow

local TestBtn = Instance.new("TextButton")
TestBtn.Size = UDim2.fromOffset(110, 26)
TestBtn.AnchorPoint = Vector2.new(1, 0.5)
TestBtn.Position = UDim2.new(1, 0, 0.5, 0)
TestBtn.BackgroundColor3 = Color3.fromRGB(20, 60, 20)
TestBtn.Text = "FIRE BestBrainrotEver"
TestBtn.Font = Enum.Font.GothamBold
TestBtn.TextSize = 10
TestBtn.TextColor3 = VX.green
TestBtn.BorderSizePixel = 0
TestBtn.ZIndex = 12
corner(7, TestBtn)
stroke(VX.green, 0.8, TestBtn)
TestBtn.Parent = TestRow

TestBtn.MouseEnter:Connect(function() tw(TestBtn, {BackgroundColor3 = Color3.fromRGB(30, 90, 30)}) end)
TestBtn.MouseLeave:Connect(function() tw(TestBtn, {BackgroundColor3 = Color3.fromRGB(20, 60, 20)}) end)

-- ── LOG PANEL ─────────────────────────────────────────────────────────────────
local LogOuter = Instance.new("Frame")
LogOuter.Size = UDim2.new(1, -20, 0, 110)
LogOuter.Position = UDim2.fromOffset(10, 298)
LogOuter.BackgroundColor3 = VX.card
LogOuter.BackgroundTransparency = 0.05
LogOuter.BorderSizePixel = 0
LogOuter.ClipsDescendants = true
LogOuter.ZIndex = 8
corner(10, LogOuter)
stroke(VX.borderDim, 0.7, LogOuter)
LogOuter.Parent = Window

local LogHdr = Instance.new("Frame")
LogHdr.Size = UDim2.new(1, 0, 0, 22)
LogHdr.BackgroundColor3 = VX.surface
LogHdr.BorderSizePixel = 0
LogHdr.ZIndex = 9
LogHdr.Parent = LogOuter
corner(10, LogHdr)

local LogHdrCover = Instance.new("Frame")
LogHdrCover.Size = UDim2.new(1, 0, 0, 10)
LogHdrCover.Position = UDim2.new(0, 0, 1, -10)
LogHdrCover.BackgroundColor3 = VX.surface
LogHdrCover.BorderSizePixel = 0
LogHdrCover.ZIndex = 9
LogHdrCover.Parent = LogHdr

local LogHdrLine = Instance.new("Frame")
LogHdrLine.Size = UDim2.new(1, 0, 0, 1)
LogHdrLine.Position = UDim2.new(0, 0, 1, -1)
LogHdrLine.BackgroundColor3 = VX.borderDim
LogHdrLine.BorderSizePixel = 0
LogHdrLine.ZIndex = 10
LogHdrLine.Parent = LogHdr

local LogTitleLbl = Instance.new("TextLabel")
LogTitleLbl.Size = UDim2.new(1, 0, 1, 0)
LogTitleLbl.BackgroundTransparency = 1
LogTitleLbl.Text = "  ACTIVITY LOG"
LogTitleLbl.Font = Enum.Font.GothamBold
LogTitleLbl.TextSize = 10
LogTitleLbl.TextColor3 = VX.whiteMuted
LogTitleLbl.TextXAlignment = Enum.TextXAlignment.Left
LogTitleLbl.ZIndex = 10
LogTitleLbl.Parent = LogHdr

local LogScroll = Instance.new("ScrollingFrame")
LogScroll.Size = UDim2.new(1, 0, 1, -22)
LogScroll.Position = UDim2.fromOffset(0, 22)
LogScroll.BackgroundTransparency = 1
LogScroll.BorderSizePixel = 0
LogScroll.ScrollBarThickness = 3
LogScroll.ScrollBarImageColor3 = VX.borderDim
LogScroll.ScrollingDirection = Enum.ScrollingDirection.Y
LogScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
LogScroll.AutomaticCanvasSize = Enum.AutomaticSize.None
LogScroll.ZIndex = 9
LogScroll.Parent = LogOuter

ConsoleOutput = Instance.new("TextLabel")
ConsoleOutput.Name = "ConsoleOutput"
ConsoleOutput.Size = UDim2.new(1, -12, 0, 60)
ConsoleOutput.AutomaticSize = Enum.AutomaticSize.Y
ConsoleOutput.Position = UDim2.fromOffset(6, 4)
ConsoleOutput.BackgroundTransparency = 1
ConsoleOutput.RichText = true
ConsoleOutput.Text = autoWriteEnabled
    and ('<font color="' .. LOG_COLORS.accent .. '">&gt;</font> <font color="' .. LOG_COLORS.dim .. '">scanning for codes...</font>')
    or  ('<font color="' .. LOG_COLORS.dim .. '">status: </font><font color="' .. LOG_COLORS.red .. '">OFF</font>')
ConsoleOutput.TextSize = 13
ConsoleOutput.Font = Enum.Font.Code
ConsoleOutput.TextColor3 = VX.whiteMuted
ConsoleOutput.TextXAlignment = Enum.TextXAlignment.Left
ConsoleOutput.TextYAlignment = Enum.TextYAlignment.Top
ConsoleOutput.TextWrapped = true
ConsoleOutput.ZIndex = 10
ConsoleOutput.Parent = LogScroll

local function updateCanvas()
    if not ConsoleOutput or not LogScroll then return end
    local h = ConsoleOutput.Position.Y.Offset + ConsoleOutput.AbsoluteSize.Y + 20
    LogScroll.CanvasSize = UDim2.new(0, 0, 0, h)
end
ConsoleOutput:GetPropertyChangedSignal("AbsoluteSize"):Connect(updateCanvas)
task.defer(updateCanvas)

local Footer = Instance.new("TextLabel")
Footer.Size = UDim2.new(1, 0, 0, 14)
Footer.Position = UDim2.new(0, 0, 1, -6)
Footer.BackgroundTransparency = 1
Footer.Text = ""
Footer.Font = Enum.Font.GothamBold
Footer.TextSize = 8
Footer.TextColor3 = VX.whiteMuted
Footer.TextXAlignment = Enum.TextXAlignment.Center
Footer.ZIndex = 8
Footer.Parent = Window

-- ── SCALE + DRAG ─────────────────────────────────────────────────────────────
local InterfaceScale = Instance.new("UIScale")
InterfaceScale.Scale = 0.92
InterfaceScale.Parent = Window

local viewportConnection
local function updateScale()
    local camera = workspace.CurrentCamera
    if not camera then InterfaceScale.Scale = 0.92; return end
    local vp = camera.ViewportSize
    local fit = math.min((vp.X - 16) / WIN_W, (vp.Y - 16) / WIN_H)
    InterfaceScale.Scale = UserInputService.TouchEnabled
        and math.max(0.45, math.min(0.72, fit))
        or  0.92
end
local function watchViewport()
    if viewportConnection then viewportConnection:Disconnect(); viewportConnection = nil end
    local camera = workspace.CurrentCamera
    if camera then
        viewportConnection = camera:GetPropertyChangedSignal("ViewportSize"):Connect(updateScale)
    end
    updateScale()
end
workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(watchViewport)
watchViewport()

do
    local dragging, activeDragInput, dragStart, startPos, dragMoved = false, nil, nil, nil, false
    local THRESHOLD = UserInputService.TouchEnabled and 10 or 3
    local function isOverToggle(pos)
        local bp = ToggleBg.AbsolutePosition
        local bs = ToggleBg.AbsoluteSize
        return pos.X >= bp.X - 8 and pos.X <= bp.X + bs.X + 8
           and pos.Y >= bp.Y - 8 and pos.Y <= bp.Y + bs.Y + 8
    end
    Header.InputBegan:Connect(function(input)
        if input.UserInputType ~= Enum.UserInputType.MouseButton1
        and input.UserInputType ~= Enum.UserInputType.Touch then return end
        if dragging or isOverToggle(input.Position) then return end
        dragging = true; activeDragInput = input
        dragStart = Vector2.new(input.Position.X, input.Position.Y)
        startPos = Window.Position; dragMoved = false
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End
            or input.UserInputState == Enum.UserInputState.Cancel then
                dragging = false; activeDragInput = nil
            end
        end)
    end)
    UserInputService.InputChanged:Connect(function(input)
        if not dragging or not activeDragInput then return end
        local isTouch = activeDragInput.UserInputType == Enum.UserInputType.Touch and input == activeDragInput
        local isMouse = activeDragInput.UserInputType == Enum.UserInputType.MouseButton1
            and input.UserInputType == Enum.UserInputType.MouseMovement
        if not isTouch and not isMouse then return end
        local cur = Vector2.new(input.Position.X, input.Position.Y)
        local delta = cur - dragStart
        if not dragMoved then
            if delta.Magnitude < THRESHOLD then return end
            dragMoved = true
        end
        Window.Position = UDim2.new(
            startPos.X.Scale, startPos.X.Offset + delta.X,
            startPos.Y.Scale, startPos.Y.Offset + delta.Y
        )
    end)
end

-- ── STATUS / FLASH ────────────────────────────────────────────────────────────
local _lastStatusMsg = nil

setStatus = function(msg, colorKey)
    if not ConsoleOutput or not _enabled then return end
    if msg == _lastStatusMsg then return end
    _lastStatusMsg = msg
    local col = LOG_COLORS[colorKey] or LOG_COLORS.dim
    local line = '<font color="' .. col .. '">' .. tostring(msg) .. "</font>"
    if ConsoleOutput.Text == "" then ConsoleOutput.Text = line
    else ConsoleOutput.Text = ConsoleOutput.Text .. "\n\n" .. line end
    scrollLog()
end

flashCode = function(code, colorKey)
    if not code or code == "" or code == "—" then return end
    setStatus("[code] → " .. tostring(code), colorKey or "accent")
end

-- ── UTILITY ───────────────────────────────────────────────────────────────────
local function isOurGui(instance)
    local p = instance
    for _ = 1, 10 do
        if not p then break end
        if p.Name == "VXCodeSniperUI" then return true end
        p = p.Parent
    end
    return false
end

local function isVisibleChain(inst)
    local current = inst
    while current do
        if current:IsA("GuiObject") and not current.Visible then return false end
        if current:IsA("ScreenGui") then return current.Enabled end
        current = current.Parent
    end
    return true
end

local function findAllTextBoxes(pg)
    local boxes = {}
    for _, gui in ipairs(pg:GetChildren()) do
        if gui:IsA("ScreenGui") and gui.Enabled and not isOurGui(gui) then
            for _, d in ipairs(gui:GetDescendants()) do
                if d:IsA("TextBox") and not isOurGui(d) then boxes[#boxes+1] = d end
            end
        end
    end
    return boxes
end

local function findCodeButtons(pg)
    local btns = {}
    for _, gui in ipairs(pg:GetChildren()) do
        if gui:IsA("ScreenGui") and gui.Enabled and not isOurGui(gui) then
            for _, d in ipairs(gui:GetDescendants()) do
                if (d:IsA("TextButton") or d:IsA("ImageButton")) and not isOurGui(d) then
                    local n  = d.Name:lower()
                    local pn = (d.Parent and d.Parent.Name or ""):lower()
                    if (n:find("code") or n:find("redeem") or pn:find("code") or pn:find("redeem")) and isVisibleChain(d) then
                        btns[#btns+1] = d
                    end
                end
            end
        end
    end
    return btns
end

local function clickButton(btn)
    if not btn then return false end
    local methods = {}
    methods[#methods+1] = function() btn.MouseButton1Click:Fire() end
    methods[#methods+1] = function() btn.Activated:Fire() end
    if typeof(firesignal) == "function" then
        methods[#methods+1] = function() firesignal(btn.MouseButton1Click) end
        methods[#methods+1] = function() firesignal(btn.Activated) end
    end
    if typeof(getconns) == "function" then
        methods[#methods+1] = function()
            local ok, cs = pcall(getconns, btn.MouseButton1Click)
            if ok and type(cs) == "table" then
                for _, c in ipairs(cs) do pcall(function() c:Fire() end) end
            end
            local ok2, cs2 = pcall(getconns, btn.Activated)
            if ok2 and type(cs2) == "table" then
                for _, c in ipairs(cs2) do pcall(function() c:Fire() end) end
            end
        end
    end
    if typeof(fireclick) == "function" then
        methods[#methods+1] = function() fireclick(btn) end
    end
    local anyOk = false
    for _, fn in ipairs(methods) do
        local ok = pcall(fn)
        anyOk = anyOk or ok
    end
    return anyOk
end

local function fireBoxFocusLost(box)
    if not box then return false end
    local anyFired = false
    if typeof(firesignal) == "function" then
        local ok = pcall(firesignal, box.FocusLost, true)
        anyFired = anyFired or ok
    end
    if typeof(getconns) == "function" then
        local ok, cs = pcall(getconns, box.FocusLost)
        if ok and type(cs) == "table" then
            for _, c in ipairs(cs) do
                local fn
                pcall(function() fn = c.Function end)
                if fn and typeof(getupvalues) == "function" and typeof(setupv) == "function" then
                    local uOk, ups = pcall(getupvalues, fn)
                    if uOk and type(ups) == "table" then
                        for i, v in pairs(ups) do
                            if type(v) == "boolean" and v == true then pcall(setupv, fn, i, false) end
                        end
                    end
                end
                local fOk = pcall(function()
                    if c.Enabled ~= false then c:Fire(true) end
                end)
                anyFired = anyFired or fOk
            end
        end
    end
    return anyFired
end

local function typeAndSubmitCode(code)
    local pg = playerGui or player:FindFirstChildOfClass("PlayerGui")
    if not pg then return false, "no PlayerGui" end
    local codesGui = pg:FindFirstChild("Codes")
    if codesGui then
        if codesGui:IsA("ScreenGui") then codesGui.Enabled = true end
        local codesFrame = codesGui:FindFirstChild("Codes") or codesGui
        if codesFrame then
            if codesFrame:IsA("GuiObject") then codesFrame.Visible = true end
            local cur = codesFrame
            while cur and cur ~= codesGui do
                if cur:IsA("GuiObject") then cur.Visible = true end
                cur = cur.Parent
            end
            local box = nil
            for _, d in ipairs(codesFrame:GetDescendants()) do
                if d:IsA("TextBox") and not isOurGui(d) then box = d; break end
            end
            local submitBtn = nil
            for _, d in ipairs(codesFrame:GetDescendants()) do
                if (d:IsA("TextButton") or d:IsA("ImageButton")) and not isOurGui(d) then
                    local n = d.Name:lower()
                    local txt = ""
                    pcall(function() txt = d.Text:lower() end)
                    if n:find("submit") or txt:find("submit") or n:find("redeem") or txt:find("redeem")
                        or n:find("claim") or txt:find("confirm") or n:find("enter") then
                        submitBtn = d; break
                    end
                end
            end
            if not submitBtn then
                for _, d in ipairs(codesFrame:GetDescendants()) do
                    if (d:IsA("TextButton") or d:IsA("ImageButton")) and not isOurGui(d) then
                        local n = d.Name:lower()
                        if not n:find("close") and not n:find("x") and not n:find("toggle") then
                            submitBtn = d; break
                        end
                    end
                end
            end
            if box then
                pcall(function() box.Text = code end)
                task.wait(0.05)
                if submitBtn then clickButton(submitBtn) end
                fireBoxFocusLost(box)
                return true, "submitted via PlayerGui.Codes"
            end
        end
    end
    local btns = findCodeButtons(pg)
    for _, btn in ipairs(btns) do clickButton(btn); task.wait(0.05) end
    task.wait(0.2)
    local box = nil
    local deadline = tick() + 2
    while tick() < deadline do
        local allBoxes = findAllTextBoxes(pg)
        for _, d in ipairs(allBoxes) do
            if isVisibleChain(d) then
                local n  = d.Name:lower()
                local pn = (d.Parent and d.Parent.Name or ""):lower()
                if n:find("code") or pn:find("code") or n:find("redeem") or pn:find("redeem")
                    or n:find("input") or pn:find("textbox") or n:find("enter") then
                    box = d; break
                end
            end
        end
        if not box then
            for _, d in ipairs(allBoxes) do
                if isVisibleChain(d) then box = d; break end
            end
        end
        if box then break end
        task.wait(0.1)
    end
    if not box then return false, "no codebox visible" end
    pcall(function() box.Text = code end)
    task.wait(0.05)
    local redeemBtn = nil
    local searchNames = {"submit","redeem","claim","confirm","enter","send","apply","ok","use","go","check"}
    local p = box.Parent
    for _ = 1, 8 do
        if not p then break end
        for _, d in ipairs(p:GetDescendants()) do
            if (d:IsA("TextButton") or d:IsA("ImageButton")) and not isOurGui(d) and d ~= box then
                local n = d.Name:lower()
                local txt = ""
                pcall(function() txt = d.Text:lower() end)
                for _, sn in ipairs(searchNames) do
                    if n:find(sn) or txt:find(sn) then
                        if isVisibleChain(d) then redeemBtn = d; break end
                    end
                end
                if redeemBtn then break end
            end
        end
        if redeemBtn then break end
        p = p.Parent
    end
    if redeemBtn then clickButton(redeemBtn) end
    fireBoxFocusLost(box)
    return true, "submitted via dynamic search"
end

local function aceCodeBox()
    local allBoxes = findAllTextBoxes(playerGui)
    for _, box in ipairs(allBoxes) do
        if isVisibleChain(box) then return box end
    end
    return nil
end

-- ── SNIPER PIPELINE ───────────────────────────────────────────────────────────
local function resetPasteCounter()
    _capturedParts = {}
    updateQueueLabel()
end
clearAceCapture = function()
    _capturedParts = {}
    updateQueueLabel()
end

local function clearBoxWatchers()
    if _boxTextConn     then pcall(function() _boxTextConn:Disconnect() end) end
    if _boxAncestryConn then pcall(function() _boxAncestryConn:Disconnect() end) end
    for _, c in ipairs(_boxVisibilityConns) do pcall(function() c:Disconnect() end) end
    _boxTextConn = nil; _boxAncestryConn = nil; _boxVisibilityConns = {}; _lastWatchedBox = nil
end

local function watchBoxForBlankReset(box)
    if not box or _lastWatchedBox == box then return end
    clearBoxWatchers()
    _lastWatchedBox = box
    if box.Text ~= "" then _lastNonBlankBoxText = box.Text end
    _boxTextConn = box:GetPropertyChangedSignal("Text"):Connect(function()
        if box.Text == "" then resetPasteCounter()
        else _lastNonBlankBoxText = box.Text end
    end)
    _boxAncestryConn = box.AncestryChanged:Connect(function(_, parent)
        if not parent then resetPasteCounter(); clearBoxWatchers() end
    end)
end

local rememberPendingSubmission, clearPendingSubmission, handleRedemptionFeedback

UserInputService.TextBoxFocused:Connect(function(box)
    if box:IsDescendantOf(GUI) then return end
    if box ~= aceCodeBox() then return end
    _focused = box; _lastBox = box
    watchBoxForBlankReset(box)
    if _enabled then setStatus("Ready", "green") end
end)

UserInputService.TextBoxFocusReleased:Connect(function(box)
    if box:IsDescendantOf(GUI) then return end
    local codeBox = aceCodeBox()
    if box ~= codeBox and box ~= _lastBox then return end
    if _retypeInvalid and rememberPendingSubmission and (box == codeBox or box == _lastBox) then
        local submittedText = box.Text ~= "" and box.Text or _lastNonBlankBoxText
        rememberPendingSubmission(box, submittedText, false)
    end
    if _focused == box then
        _focused = nil
        if _enabled then
            setStatus(
                (_lastBox and _lastBox.Parent) and "Ready" or "Click code box first",
                (_lastBox and _lastBox.Parent) and "green" or "dim"
            )
        end
    end
end)

clearPendingSubmission = function()
    _pendingRejectedToken += 1
    _pendingRejectedText = nil; _pendingRejectedBox = nil; _pendingRejectedUntil = 0
end

rememberPendingSubmission = function(box, text, replaceExisting)
    if not _retypeInvalid or not text or text == "" then return end
    if not replaceExisting and _pendingRejectedText and os.clock() <= _pendingRejectedUntil then return end
    _pendingRejectedToken += 1
    local token = _pendingRejectedToken
    _pendingRejectedText = text; _pendingRejectedBox = box; _pendingRejectedUntil = os.clock() + 8
    task.delay(8, function()
        if token == _pendingRejectedToken then clearPendingSubmission() end
    end)
end

local function restoreRejectedText(box, previousText)
    if not _retypeInvalid or not previousText or previousText == "" then return false end
    RunService.Heartbeat:Wait()
    local repasteBox = aceCodeBox() or box
    if not repasteBox or not isVisibleChain(repasteBox) then return false end
    local restored = pcall(function() repasteBox.Text = previousText end)
    if restored then _lastBox = repasteBox; watchBoxForBlankReset(repasteBox) end
    return restored
end

handleRedemptionFeedback = function(text, feedbackObject)
    if not _retypeInvalid or not _pendingRejectedText then return end
    if os.clock() > _pendingRejectedUntil then clearPendingSubmission(); return end
    if feedbackObject and feedbackObject:IsDescendantOf(GUI) then return end
    local lower = tostring(text or ""):lower()
    local rejected = lower:find("invalid code",1,true)
        or lower:find("code is invalid",1,true)
        or lower:find("expired",1,true)
        or lower:find("already redeemed",1,true)
        or lower:find("already used",1,true)
        or lower:find("doesn't exist",1,true)
        or lower:find("does not exist",1,true)
        or lower:find("not found",1,true)
        or lower:find("rejected",1,true)
    if not rejected then return end
    local previousText = _pendingRejectedText
    local previousBox  = _pendingRejectedBox
    local restored = restoreRejectedText(previousBox, previousText)
    clearPendingSubmission()
    if restored then
        setStatus("Invalid — repasted: " .. previousText, "yellow")
        flashCode(previousText, "red")
    end
end

local function appendToBox(text)
    if not text or text == "" then return end
    if _lastWatchedBox and not isVisibleChain(_lastWatchedBox) then
        resetPasteCounter(); clearBoxWatchers()
    end
    local box = aceCodeBox()
    _capturedParts[#_capturedParts + 1] = text
    updateQueueLabel()

    local combinedCode  = table.concat(_capturedParts)
    local capturedCount = #_capturedParts
    if box then
        _lastBox = box
        watchBoxForBlankReset(box)
        local boxWasFocused = UserInputService:GetFocusedTextBox() == box
        box.Text = combinedCode
        if boxWasFocused then
            pcall(function()
                local caretEnd = #combinedCode + 1
                box.CursorPosition = caretEnd
                box.SelectionStart  = caretEnd
            end)
        end
    else
        setStatus("Captured; searching UI...", "dim")
    end
    setStatus("Pasted " .. tostring(capturedCount) .. "/" .. tostring(_submitAfter), "green")
    flashCode(combinedCode, "green")

    if capturedCount >= _submitAfter then
        _capturedParts = {}
        updateQueueLabel()
        if _autoAccept then
            rememberPendingSubmission(box, combinedCode, true)
            local ok, statusMsg = typeAndSubmitCode(combinedCode)
            if ok then
                setStatus("Redeemed: " .. combinedCode, "green")
            else
                local restored = restoreRejectedText(box, combinedCode)
                clearPendingSubmission()
                if restored then
                    setStatus("Invalid — repasted: " .. combinedCode, "yellow")
                    flashCode(combinedCode, "red")
                else
                    setStatus("Failed: " .. tostring(statusMsg), "red")
                end
            end
        end
    end
end

-- ── TEST BUTTON ACTIVATION (wired after appendToBox + typeAndSubmitCode exist) ──
local _lastTestTime = 0
TestBtn.Activated:Connect(function()
    if tick() - _lastTestTime < 0.5 then return end
    _lastTestTime = tick()

    tw(TestBtn, {BackgroundColor3 = VX.accent})
    task.delay(0.22, function() tw(TestBtn, {BackgroundColor3 = Color3.fromRGB(20, 60, 20)}) end)

    local TEST_CODE = "BestBrainrotEver"
    local box = aceCodeBox()

    if box then
        _lastBox = box
        watchBoxForBlankReset(box)
        pcall(function()
            box.Text = TEST_CODE
            local caretEnd = #TEST_CODE + 1
            box.CursorPosition = caretEnd
            box.SelectionStart  = caretEnd
        end)
    end

    setStatus("Test fire: " .. TEST_CODE, "green")
    flashCode(TEST_CODE, "green")

    if _autoAccept then
        rememberPendingSubmission(box, TEST_CODE, true)
        local ok, statusMsg = typeAndSubmitCode(TEST_CODE)
        if ok then
            setStatus("Test redeemed: " .. TEST_CODE, "green")
        else
            local restored = restoreRejectedText(box, TEST_CODE)
            clearPendingSubmission()
            if restored then
                setStatus("Test invalid — repasted: " .. TEST_CODE, "yellow")
                flashCode(TEST_CODE, "red")
            else
                setStatus("Test failed: " .. tostring(statusMsg), "red")
            end
        end
    end
end)

local function watchRedemptionFeedbackObject(obj)
    if not (obj:IsA("TextLabel") or obj:IsA("TextButton")) then return end
    handleRedemptionFeedback(obj.Text or "", obj)
    obj:GetPropertyChangedSignal("Text"):Connect(function()
        handleRedemptionFeedback(obj.Text or "", obj)
    end)
end

for _, obj in ipairs(playerGui:GetDescendants()) do
    watchRedemptionFeedbackObject(obj)
end
playerGui.DescendantAdded:Connect(function(obj)
    task.wait(0.04)
    watchRedemptionFeedbackObject(obj)
end)

local function resolveNotifyRemote()
    if _G.VXNotifyRemote then return _G.VXNotifyRemote end
    local Net = ReplicatedStorage:WaitForChild("Packages"):WaitForChild("Net")
    local getinfo = debug and (debug.getinfo or debug.info)
    if getgc and getinfo and getconnections then
        for _, d in ipairs(Net:GetDescendants()) do
            if d:IsA("RemoteEvent") then
                local ok, cs = pcall(getconnections, d.OnClientEvent)
                if ok then
                    for _, c in ipairs(cs) do
                        local f, fn = pcall(function() return c.Function end)
                        if f and type(fn) == "function" then
                            local i, info = pcall(getinfo, fn)
                            if i and tostring(info.short_src or info.source or ""):find("NotificationController", 1, true) then
                                return d
                            end
                        end
                    end
                end
            end
        end
    end
    return nil
end

local function aceStripRich(text)
    if type(text) ~= "string" then return tostring(text) end
    return (text:gsub("<[^>]->", ""))
end

local function aceTokenize(text)
    local words = {}
    for word in text:gmatch("[%w_]+") do words[#words+1] = word end
    return words
end

local aceCollectBuffer = {}

local function onAceAnnouncement(...)
    local text = aceStripRich(tostring((...) or ""))
    text = text:match("^%s*(.-)%s*$") or ""
    if text == "" then return end
    if text:find("%s") then return end
    for _, word in ipairs(aceTokenize(text)) do
        aceCollectBuffer[#aceCollectBuffer + 1] = word
    end
    local parts = {}
    for index = 1, math.min(#aceCollectBuffer, ACE_WORD_COUNT) do
        parts[index] = aceCollectBuffer[index]
    end
    if #aceCollectBuffer < ACE_WORD_COUNT then return end
    aceCollectBuffer = {}
    local captured = table.concat(parts)
    if captured == "" or _seen[captured] then return end
    _seen[captured] = true
    task.delay(1.25, function() _seen[captured] = nil end)
    appendToBox(captured)
end

local vxNotifyRemote = resolveNotifyRemote()
local vxListenConnection
if vxNotifyRemote then
    if getgenv then
        local previous = getgenv().VXNotifyConnection
        if previous then pcall(function() previous:Disconnect() end) end
    end
    vxListenConnection = vxNotifyRemote.OnClientEvent:Connect(function(...)
        if not _enabled then return end
        pcall(onAceAnnouncement, ...)
    end)
    if getgenv then getgenv().VXNotifyConnection = vxListenConnection end
end

if getgenv then
    getgenv().VXStop = function()
        if _waveConn then pcall(function() _waveConn:Disconnect() end); _waveConn = nil end
        if vxListenConnection then
            pcall(function() vxListenConnection:Disconnect() end)
            vxListenConnection = nil
        end
        if getgenv().VXNotifyConnection then
            pcall(function() getgenv().VXNotifyConnection:Disconnect() end)
            getgenv().VXNotifyConnection = nil
        end
        if GUI then GUI:Destroy() end
    end
end
