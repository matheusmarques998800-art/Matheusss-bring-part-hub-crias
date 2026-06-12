-- Gui to Lua
-- Version: 3.2


---

-- SERVICES

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")
local LocalPlayer = Players.LocalPlayer


---

-- GUI BASE

local Gui = Instance.new("ScreenGui")
Gui.Name = "Gui"
Gui.Parent = gethui()
Gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
Gui.ResetOnSpawn = false
Gui.Enabled = false -- liga depois do loading


---

-- LOADING SCREEN

local LoadingGui = Instance.new("ScreenGui", gethui())
LoadingGui.ResetOnSpawn = false

local BG = Instance.new("Frame", LoadingGui)
BG.Size = UDim2.new(1, 0, 1, 0)
BG.BackgroundColor3 = Color3.fromRGB(10, 10, 10)

local Text = Instance.new("TextLabel", BG)
Text.Size = UDim2.new(1, 0, 0.1, 0)
Text.Position = UDim2.new(0, 0, 0.4, 0)
Text.BackgroundTransparency = 1
Text.TextScaled = true
Text.Font = Enum.Font.GothamBold
Text.TextColor3 = Color3.new(1, 1, 1)
Text.Text = "Loading... 0%"

local BarBG = Instance.new("Frame", BG)
BarBG.Size = UDim2.new(0.5, 0, 0.05, 0)
BarBG.Position = UDim2.new(0.25, 0, 0.55, 0)
BarBG.BackgroundColor3 = Color3.fromRGB(35, 35, 35)

local Bar = Instance.new("Frame", BarBG)
Bar.Size = UDim2.new(0, 0, 1, 0)

-- animação loading RGB
for i = 1, 100 do
Bar.Size = UDim2.new(i / 100, 0, 1, 0)
Bar.BackgroundColor3 = Color3.fromHSV((tick() * 0.5) % 1, 1, 1)
Text.Text = "Loading... " .. i .. "%"
task.wait(0.02)
end

LoadingGui:Destroy()
Gui.Enabled = true


---

-- MAIN MENU

local Main = Instance.new("Frame")
Main.Parent = Gui
Main.Name = "Main"
Main.Size = UDim2.new(0.24, 0, 0.17, 0)
Main.Position = UDim2.new(0.336, 0, 0.542, 0)
Main.Active = true
Main.Draggable = true
Main.Visible = true
Main.ZIndex = 10
Main.BackgroundColor3 = Color3.fromRGB(0, 170, 200)

-- LABEL
local Label = Instance.new("TextLabel")
Label.Parent = Main
Label.Size = UDim2.new(1, 0, 0.16, 0)
Label.BackgroundColor3 = Color3.fromRGB(0, 140, 180)
Label.Text = "Matheuss HUB | 🕺⚽️🥶 "
Label.TextColor3 = Color3.new(1, 1, 1)
Label.TextScaled = true
Label.Font = Enum.Font.Nunito
Label.ZIndex = 11

-- TEXTBOX
local Box = Instance.new("TextBox")
Box.Parent = Main
Box.Position = UDim2.new(0.1, 0, 0.22, 0)
Box.Size = UDim2.new(0.8, 0, 0.36, 0)
Box.PlaceholderText = "Player here"
Box.Text = ""
Box.TextScaled = true
Box.TextColor3 = Color3.new(1, 1, 1)
Box.Font = Enum.Font.SourceSansBold
Box.BackgroundColor3 = Color3.fromRGB(0, 160, 210)
Box.ZIndex = 11

-- BUTTON
local Button = Instance.new("TextButton")
Button.Parent = Main
Button.Position = UDim2.new(0.18, 0, 0.66, 0)
Button.Size = UDim2.new(0.63, 0, 0.28, 0)
Button.Text = "Bring | Disabled"
Button.TextScaled = true
Button.TextColor3 = Color3.new(1, 1, 1)
Button.Font = Enum.Font.Nunito
Button.BackgroundColor3 = Color3.fromRGB(0, 180, 220)
Button.ZIndex = 11


---

-- FLOATING BUTTON

local FloatContainer = Instance.new("Frame")
FloatContainer.Parent = Gui
FloatContainer.Size = UDim2.new(0, 60, 0, 60)
FloatContainer.Position = UDim2.new(0, 20, 0.5, -30)
FloatContainer.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
FloatContainer.Active = true
FloatContainer.Draggable = true
FloatContainer.ZIndex = 20
Instance.new("UICorner", FloatContainer).CornerRadius = UDim.new(1, 0)

local Stroke = Instance.new("UIStroke", FloatContainer)
Stroke.Thickness = 3

local FloatButton = Instance.new("ImageButton", FloatContainer)
FloatButton.Size = UDim2.new(1, -6, 1, -6)
FloatButton.Position = UDim2.new(0, 3, 0, 3)
FloatButton.BackgroundTransparency = 1
FloatButton.Image = "rbxassetid://123901575376610"
FloatButton.ZIndex = 22
Instance.new("UICorner", FloatButton).CornerRadius = UDim.new(1, 0)

RunService.RenderStepped:Connect(function()
Stroke.Color = Color3.fromHSV((tick() * 0.35) % 1, 1, 1)
end)

FloatButton.MouseButton1Click:Connect(function()
Main.Visible = not Main.Visible
end)


---

-- TOGGLE MENU (RightCtrl)

local mainStatus = true
UserInputService.InputBegan:Connect(function(input, gp)
if input.KeyCode == Enum.KeyCode.RightControl and not gp then
mainStatus = not mainStatus
Main.Visible = mainStatus
end
end)


---

-- BRING PARTS FUNCIONALIDADE

local character, humanoidRootPart
local Folder = Instance.new("Folder", Workspace)
local Part = Instance.new("Part", Folder)
local Attachment1 = Instance.new("Attachment", Part)
Part.Anchored = true
Part.CanCollide = false
Part.Transparency = 1

if not getgenv().Network then
getgenv().Network = {
BaseParts = {},
Velocity = Vector3.new(14, 14, 14)
}

Network.RetainPart = function(p)    
    if p:IsA("BasePart") then    
        table.insert(Network.BaseParts, p)    
        p.CustomPhysicalProperties = PhysicalProperties.new(0, 0, 0)    
        p.CanCollide = false    
    end    
end    

RunService.Heartbeat:Connect(function()    
    sethiddenproperty(LocalPlayer, "SimulationRadius", math.huge)    
    for _, p in pairs(Network.BaseParts) do    
        if p:IsDescendantOf(Workspace) then    
            p.Velocity = Network.Velocity    
        end    
    end    
end)

end

-- FUNÇÃO CORRIGIDA: ignora seu próprio personagem
local function ForcePart(v)
if v:IsDescendantOf(LocalPlayer.Character) then
return
end

if v:IsA("BasePart") and not v.Anchored then    
    v.CanCollide = false    
    local ap = Instance.new("AlignPosition", v)    
    local at = Instance.new("Attachment", v)    
    ap.MaxForce = math.huge    
    ap.Responsiveness = 200    
    ap.Attachment0 = at    
    ap.Attachment1 = Attachment1    
end

end

local player = nil

-- SELEÇÃO DO PLAYER
Box.FocusLost:Connect(function(enterPressed)
if enterPressed then
local name = string.lower(Box.Text)
for _, p in pairs(Players:GetPlayers()) do
if string.find(string.lower(p.Name), name) or string.find(string.lower(p.DisplayName), name) then
player = p
Box.Text = p.Name
print("Player found:", p.Name)
break
end
end
if not player then
print("Player not found")
end
end
end)

local active = false
local stepConnection = nil

Button.MouseButton1Click:Connect(function()
if not player then
warn("Select a player first!")
return
end

character = player.Character or player.CharacterAdded:Wait()    
humanoidRootPart = character:WaitForChild("HumanoidRootPart")    

active = not active    
Button.Text = active and "Bring | Enabled" or "Bring | Disabled"    

if active then    
    for _, v in ipairs(Workspace:GetDescendants()) do    
        ForcePart(v)    
    end    
    stepConnection = RunService.RenderStepped:Connect(function()    
        if humanoidRootPart then    
            Attachment1.WorldCFrame = humanoidRootPart.CFrame    
        end    
    end)    
else    
    if stepConnection then    
        stepConnection:Disconnect()    
    end    
end

end)
