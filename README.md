local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui", player.PlayerGui)
gui.Name = "BaianoHub"
gui.ResetOnSpawn = false

local main = Instance.new("Frame", gui)
main.Size = UDim2.fromScale(0.9, 0.8)
main.Position = UDim2.fromScale(0.05, 0.1)
main.BackgroundColor3 = Color3.fromRGB(25,25,25)
main.BorderSizePixel = 0
main.Active = true
main.Draggable = true

local title = Instance.new("TextLabel", main)
title.Size = UDim2.fromScale(1,0.08)
title.Text = "BAIANO HUB"
title.TextColor3 = Color3.new(1,1,1)
title.BackgroundTransparency = 1
title.TextScaled = true

local tabs = Instance.new("Frame", main)
tabs.Position = UDim2.fromScale(0,0.08)
tabs.Size = UDim2.fromScale(0.25,0.92)
tabs.BackgroundColor3 = Color3.fromRGB(30,30,30)

local pages = Instance.new("Frame", main)
pages.Position = UDim2.fromScale(0.25,0.08)
pages.Size = UDim2.fromScale(0.75,0.92)
pages.BackgroundTransparency = 1

local UIList = Instance.new("UIListLayout", tabs)
UIList.Padding = UDim.new(0,6)

local function newPage()
	local f = Instance.new("ScrollingFrame", pages)
	f.Size = UDim2.fromScale(1,1)
	f.CanvasSize = UDim2.fromScale(0,2)
	f.ScrollBarImageTransparency = 0.5
	f.Visible = false
	local l = Instance.new("UIListLayout", f)
	l.Padding = UDim.new(0,6)
	return f
end

local function newTab(text, page)
	local b = Instance.new("TextButton", tabs)
	b.Size = UDim2.fromScale(1,0.08)
	b.Text = text
	b.TextScaled = true
	b.BackgroundColor3 = Color3.fromRGB(40,40,40)
	b.TextColor3 = Color3.new(1,1,1)
	b.MouseButton1Click:Connect(function()
		for _,v in pairs(pages:GetChildren()) do
			if v:IsA("ScrollingFrame") then v.Visible = false end
		end
		page.Visible = true
	end)
end

local function button(parent, text, cb)
	local b = Instance.new("TextButton", parent)
	b.Size = UDim2.fromScale(1,0.08)
	b.Text = text
	b.TextScaled = true
	b.BackgroundColor3 = Color3.fromRGB(45,45,45)
	b.TextColor3 = Color3.new(1,1,1)
	b.MouseButton1Click:Connect(cb)
end

local playerPage = newPage()
local tpPage = newPage()
local farmPage = newPage()
local miscPage = newPage()

newTab("PLAYER", playerPage)
newTab("TELEPORT", tpPage)
newTab("FARM", farmPage)
newTab("MISC", miscPage)
playerPage.Visible = true

local humanoid
local function setupChar(char)
	humanoid = char:WaitForChild("Humanoid")
end
if player.Character then setupChar(player.Character) end
player.CharacterAdded:Connect(setupChar)

local speedOn, jumpOn = false, false
local SPEED = 80
local JUMP = 120

button(playerPage,"SPEED ON/OFF",function()
	speedOn = not speedOn
end)

button(playerPage,"JUMP ON/OFF",function()
	jumpOn = not jumpOn
end)

RunService.Heartbeat:Connect(function()
	if humanoid then
		if speedOn then humanoid.WalkSpeed = SPEED end
		if jumpOn then humanoid.JumpPower = JUMP end
	end
end)

local function tpTo(name)
	local island = workspace:FindFirstChild(name, true)
	if island and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
		player.Character.HumanoidRootPart.CFrame = island:GetPivot()
	end
end

button(tpPage,"CASTELO DO MAR",function() tpTo("Castle") end)
button(tpPage,"MANSÃO",function() tpTo("Mansion") end)
button(tpPage,"SEA 1",function() tpTo("First Sea") end)
button(tpPage,"SEA 2",function() tpTo("Second Sea") end)
button(tpPage,"SEA 3",function() tpTo("Third Sea") end)

local farmOn, raidOn = false, false

button(farmPage,"AUTO FARM ON/OFF",function()
	farmOn = not farmOn
end)

button(farmPage,"AUTO RAID ON/OFF",function()
	raidOn = not raidOn
end)

RunService.Heartbeat:Connect(function()
	if farmOn or raidOn then
		mouse1click()
	end
end)

local acOn = false

button(miscPage,"AUTO CLICK ON/OFF",function()
	acOn = not acOn
end)

RunService.Heartbeat:Connect(function()
	if acOn then
		mouse1click()
	end
end)
