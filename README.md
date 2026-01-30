-- Serviços
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local p = Players.LocalPlayer

--------------------------------------------------
-- GUI
--------------------------------------------------
local gui = Instance.new("ScreenGui")
gui.Name = "RedPlayersMenu"
gui.ResetOnSpawn = false
gui.Parent = p:WaitForChild("PlayerGui")

--------------------------------------------------
-- BOLINHA
--------------------------------------------------
local ball = Instance.new("TextButton")
ball.Size = UDim2.new(0,50,0,50)
ball.Position = UDim2.new(0,15,0.5,0)
ball.Text = "👁️"
ball.BackgroundColor3 = Color3.fromRGB(180,0,0)
ball.TextColor3 = Color3.new(1,1,1)
ball.Font = Enum.Font.GothamBold
ball.TextSize = 20
ball.BorderSizePixel = 0
ball.ZIndex = 10
ball.Parent = gui

local bc = Instance.new("UICorner")
bc.CornerRadius = UDim.new(1,0)
bc.Parent = ball

--------------------------------------------------
-- MENU
--------------------------------------------------
local menu = Instance.new("Frame")
menu.Size = UDim2.new(0,260,0,160)
menu.Position = UDim2.new(0.5,-130,0.5,-80)
menu.BackgroundColor3 = Color3.fromRGB(20,20,20)
menu.BorderColor3 = Color3.fromRGB(200,0,0)
menu.BorderSizePixel = 2
menu.Visible = false
menu.Parent = gui

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1,0,0,35)
title.Text = "👁️ ANTI-INVISÍVEL"
title.BackgroundColor3 = Color3.fromRGB(30,30,30)
title.TextColor3 = Color3.fromRGB(255,0,0)
title.Font = Enum.Font.GothamBold
title.TextSize = 16
title.Parent = menu

--------------------------------------------------
-- BOTÃO
--------------------------------------------------
local toggle = Instance.new("TextButton")
toggle.Size = UDim2.new(0,220,0,45)
toggle.Position = UDim2.new(0,20,0,70)
toggle.Text = "VER JOGADORES: OFF"
toggle.BackgroundColor3 = Color3.fromRGB(70,0,0)
toggle.TextColor3 = Color3.new(1,1,1)
toggle.Font = Enum.Font.GothamBold
toggle.TextSize = 15
toggle.Parent = menu

--------------------------------------------------
-- ABRIR / FECHAR
--------------------------------------------------
ball.InputBegan:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.Touch
	or i.UserInputType == Enum.UserInputType.MouseButton1 then
		menu.Visible = not menu.Visible
	end
end)

--------------------------------------------------
-- FUNÇÃO ANTI-INVISÍVEL
--------------------------------------------------
local enabled = false
local loop
local saved = {}

local function applyRed(char)
	for _,v in pairs(char:GetDescendants()) do
		if v:IsA("BasePart") then
			if not saved[v] then
				saved[v] = {
					Color = v.Color,
					Transparency = v.Transparency,
					Material = v.Material
				}
			end
			v.Color = Color3.fromRGB(255,0,0)
			v.Transparency = 0
			v.Material = Enum.Material.Neon
		end
	end
end

local function restore()
	for part,data in pairs(saved) do
		if part and part.Parent then
			part.Color = data.Color
			part.Transparency = data.Transparency
			part.Material = data.Material
		end
	end
	saved = {}
end

toggle.MouseButton1Click:Connect(function()
	enabled = not enabled

	if enabled then
		toggle.Text = "VER JOGADORES: ON"
		toggle.BackgroundColor3 = Color3.fromRGB(180,0,0)

		loop = RunService.Heartbeat:Connect(function()
			for _,plr in pairs(Players:GetPlayers()) do
				if plr.Character then
					applyRed(plr.Character)
				end
			end
		end)
	else
		toggle.Text = "VER JOGADORES: OFF"
		toggle.BackgroundColor3 = Color3.fromRGB(70,0,0)

		if loop then loop:Disconnect() end
		restore()
	end
end)
