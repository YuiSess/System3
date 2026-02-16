-- ===============================
-- SERVICES
-- ===============================
local HttpService = game:GetService("HttpService")
local TweenService = game:GetService("TweenService")

-- ===============================
-- CONFIG
-- ===============================
local USED_FILE = "abacaxi_keys_usadas.json"

local KEYS = {
    -- COLE AQUI AS 1000 KEYS DO ARQUIVO
    -- ["Key-ABACAXI-XXXX-YYYY"] = true,
}

-- ===============================
-- LOAD USED KEYS
-- ===============================
local usados = {}

if isfile(USED_FILE) then
    usados = HttpService:JSONDecode(readfile(USED_FILE))
end

local function salvar()
    writefile(USED_FILE, HttpService:JSONEncode(usados))
end

-- ===============================
-- GUI
-- ===============================
local gui = Instance.new("ScreenGui")
gui.Parent = game.CoreGui
gui.Name = "AbacaxiPremiumKey"

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.new(0, 380, 0, 220)
frame.Position = UDim2.new(0.5, -190, 0.5, -110)
frame.BackgroundColor3 = Color3.fromRGB(20,20,20)
frame.Active = true
frame.Draggable = true
Instance.new("UICorner", frame).CornerRadius = UDim.new(0,14)

local gradient = Instance.new("UIGradient", frame)
gradient.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0, Color3.fromRGB(40,40,40)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(15,15,15))
}

local title = Instance.new("TextLabel", frame)
title.Size = UDim2.new(1,0,0,45)
title.BackgroundTransparency = 1
title.Text = "🍍 ABACAXI HUB PREMIUM"
title.Font = Enum.Font.GothamBold
title.TextSize = 18
title.TextColor3 = Color3.new(1,1,1)

local box = Instance.new("TextBox", frame)
box.Size = UDim2.new(0.9,0,0,42)
box.Position = UDim2.new(0.05,0,0.45,0)
box.PlaceholderText = "Digite sua key..."
box.BackgroundColor3 = Color3.fromRGB(30,30,30)
box.TextColor3 = Color3.new(1,1,1)
box.Font = Enum.Font.Gotham
box.TextSize = 14
Instance.new("UICorner", box)

local btn = Instance.new("TextButton", frame)
btn.Size = UDim2.new(0.9,0,0,45)
btn.Position = UDim2.new(0.05,0,0.72,0)
btn.Text = "VERIFICAR KEY"
btn.BackgroundColor3 = Color3.fromRGB(0,170,120)
btn.TextColor3 = Color3.new(1,1,1)
btn.Font = Enum.Font.GothamBold
btn.TextSize = 15
Instance.new("UICorner", btn)

local function status(text, color)
    btn.Text = text
    TweenService:Create(btn, TweenInfo.new(0.25), {
        BackgroundColor3 = color
    }):Play()
end

-- ===============================
-- VALIDATION
-- ===============================
btn.MouseButton1Click:Connect(function()
    local key = box.Text

    if not KEYS[key] then
        status("KEY INVÁLIDA", Color3.fromRGB(170,0,0))
        task.wait(1.3)
        status("VERIFICAR KEY", Color3.fromRGB(0,170,120))
        return
    end

    if usados[key] then
        status("KEY JÁ USADA", Color3.fromRGB(170,0,0))
        return
    end

    usados[key] = true
    salvar()

    status("KEY ACEITA ✔", Color3.fromRGB(0,200,0))
    task.wait(0.6)
    gui:Destroy()

    -- ===============================
    -- SEU SCRIPT PRINCIPAL
    -- ===============================
    loadstring(game:HttpGet("https://raw.githubusercontent.com/YuiSess/AbacaxiHubpremium/refs/heads/main/README.md"))()
end)
