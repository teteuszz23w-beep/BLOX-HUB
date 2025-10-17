# BLOX-HUB
Um script lua para roblox
--// BLOX HUB GUI COMPLETA COM CÍRCULO, KEY, LOADING E PAINEL
-- Criado por IA — Tudo junto num único script local

--// Serviços
local player = game.Players.LocalPlayer
local TweenService = game:GetService("TweenService")

--// GUI Principal
local gui = Instance.new("ScreenGui")
gui.Name = "BloxHubGui"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

--// Função para cantos arredondados
local function addCorner(obj, radius)
	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(0, radius or 8)
	c.Parent = obj
end

--// Função para arrastar
local function makeDraggable(frame)
	local dragging, dragInput, dragStart, startPos

	local function update(input)
		local delta = input.Position - dragStart
		frame.Position = UDim2.new(
			startPos.X.Scale, startPos.X.Offset + delta.X,
			startPos.Y.Scale, startPos.Y.Offset + delta.Y
		)
	end

	frame.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			dragging = true
			dragStart = input.Position
			startPos = frame.Position

			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
				end
			end)
		end
	end)

	frame.InputChanged:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseMovement then
			dragInput = input
		end
	end)

	game:GetService("UserInputService").InputChanged:Connect(function(input)
		if input == dragInput and dragging then
			update(input)
		end
	end)
end

--// CÍRCULO INICIAL
local circleButton = Instance.new("ImageButton")
circleButton.Size = UDim2.new(0, 80, 0, 80)
circleButton.Position = UDim2.new(0.05, 0, 0.8, 0)
circleButton.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
circleButton.BorderColor3 = Color3.fromRGB(90, 90, 90)
circleButton.Image = ""
circleButton.Parent = gui
addCorner(circleButton, 80)
makeDraggable(circleButton)

local circleLabel = Instance.new("TextLabel")
circleLabel.Size = UDim2.new(1, 0, 1, 0)
circleLabel.BackgroundTransparency = 1
circleLabel.Text = "⚙️"
circleLabel.TextScaled = true
circleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
circleLabel.Font = Enum.Font.GothamBold
circleLabel.Parent = circleButton

--// FRAME DE KEY
local keyFrame = Instance.new("Frame")
keyFrame.Size = UDim2.new(0, 300, 0, 150)
keyFrame.Position = UDim2.new(0.5, -150, 0.45, -75)
keyFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
keyFrame.BorderColor3 = Color3.fromRGB(80, 80, 80)
keyFrame.Visible = false
keyFrame.Parent = gui
addCorner(keyFrame, 10)
makeDraggable(keyFrame)

local titleKey = Instance.new("TextLabel")
titleKey.Text = "DIGITE SUA KEY"
titleKey.Size = UDim2.new(1, 0, 0, 30)
titleKey.BackgroundTransparency = 1
titleKey.TextColor3 = Color3.fromRGB(200, 200, 200)
titleKey.Font = Enum.Font.GothamBold
titleKey.TextSize = 16
titleKey.Parent = keyFrame

local textBox = Instance.new("TextBox")
textBox.PlaceholderText = "Digite sua key..."
textBox.Size = UDim2.new(0.9, 0, 0, 35)
textBox.Position = UDim2.new(0.05, 0, 0.35, 0)
textBox.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
textBox.TextColor3 = Color3.fromRGB(255, 255, 255)
textBox.BorderColor3 = Color3.fromRGB(70, 70, 70)
textBox.Font = Enum.Font.Gotham
textBox.TextSize = 14
textBox.Parent = keyFrame
addCorner(textBox, 6)

local confirmButton = Instance.new("TextButton")
confirmButton.Text = "Confirmar"
confirmButton.Size = UDim2.new(0.9, 0, 0, 35)
confirmButton.Position = UDim2.new(0.05, 0, 0.7, 0)
confirmButton.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
confirmButton.TextColor3 = Color3.fromRGB(255, 255, 255)
confirmButton.Font = Enum.Font.GothamBold
confirmButton.TextSize = 14
confirmButton.BorderColor3 = Color3.fromRGB(80, 80, 80)
confirmButton.Parent = keyFrame
addCorner(confirmButton, 6)

--// FRAME DE LOADING
local loadingFrame = Instance.new("Frame")
loadingFrame.Size = UDim2.new(0, 250, 0, 100)
loadingFrame.Position = UDim2.new(0.5, -125, 0.5, -50)
loadingFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
loadingFrame.BorderColor3 = Color3.fromRGB(70, 70, 70)
loadingFrame.Visible = false
loadingFrame.Parent = gui
addCorner(loadingFrame, 10)

local loadingText = Instance.new("TextLabel")
loadingText.Size = UDim2.new(1, 0, 1, 0)
loadingText.BackgroundTransparency = 1
loadingText.Text = "Carregando..."
loadingText.Font = Enum.Font.GothamBold
loadingText.TextSize = 18
loadingText.TextColor3 = Color3.fromRGB(255, 255, 255)
loadingText.Parent = loadingFrame

--// FRAME PRINCIPAL BLOX HUB
local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 500, 0, 300)
mainFrame.Position = UDim2.new(0.5, -250, 0.4, -150)
mainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
mainFrame.BorderColor3 = Color3.fromRGB(90, 90, 90)
mainFrame.Visible = false
mainFrame.Parent = gui
addCorner(mainFrame, 12)
makeDraggable(mainFrame)

local title = Instance.new("TextLabel")
title.Text = "BLOX HUB"
title.Size = UDim2.new(1, 0, 0, 25)
title.BackgroundTransparency = 1
title.TextColor3 = Color3.fromRGB(200, 200, 200)
title.Font = Enum.Font.GothamBold
title.TextSize = 16
title.Parent = mainFrame

--// Menu lateral
local leftMenu = Instance.new("ScrollingFrame")
leftMenu.Size = UDim2.new(0, 120, 1, -25)
leftMenu.Position = UDim2.new(0, 0, 0, 25)
leftMenu.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
leftMenu.BorderColor3 = Color3.fromRGB(80, 80, 80)
leftMenu.CanvasSize = UDim2.new(0, 0, 0, 300)
leftMenu.ScrollBarThickness = 5
leftMenu.Parent = mainFrame
addCorner(leftMenu, 8)

--// Área da direita
local rightArea = Instance.new("ScrollingFrame")
rightArea.Size = UDim2.new(1, -130, 1, -25)
rightArea.Position = UDim2.new(0, 130, 0, 25)
rightArea.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
rightArea.BorderColor3 = Color3.fromRGB(90, 90, 90)
rightArea.CanvasSize = UDim2.new(0, 0, 0, 400)
rightArea.ScrollBarThickness = 6
rightArea.Parent = mainFrame
addCorner(rightArea, 8)

--// Categorias e ações
local categorias = {"Player", "Visual", "Menu"}
for i, nome in ipairs(categorias) do
	local botao = Instance.new("TextButton")
	botao.Text = nome
	botao.Size = UDim2.new(0.9, 0, 0, 35)
	botao.Position = UDim2.new(0.05, 0, 0, (i - 1) * 40)
	botao.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
	botao.TextColor3 = Color3.fromRGB(255, 255, 255)
	botao.Font = Enum.Font.GothamBold
	botao.TextSize = 14
	botao.BorderColor3 = Color3.fromRGB(70, 70, 70)
	botao.Parent = leftMenu
	addCorner(botao, 6)

	botao.MouseButton1Click:Connect(function()
		print("Categoria selecionada:", nome)
	end)
end

local acoes = {"Ativar", "Desativar", "Resetar"}
for i, nome in ipairs(acoes) do
	local botao = Instance.new("TextButton")
	botao.Text = nome
	botao.Size = UDim2.new(0.9, 0, 0, 35)
	botao.Position = UDim2.new(0.05, 0, 0, (i - 1) * 45)
	botao.BackgroundColor3 = Color3.fromRGB(70, 70, 70)
	botao.TextColor3 = Color3.fromRGB(255, 255, 255)
	botao.Font = Enum.Font.GothamBold
	botao.TextSize = 14
	botao.BorderColor3 = Color3.fromRGB(100, 100, 100)
	botao.Parent = rightArea
	addCorner(botao, 6)

	botao.MouseButton1Click:Connect(function()
		print("Ação executada:", nome)
	end)
end

--// Animação suave (Tween)
local function fadeIn(obj, dur)
	obj.Visible = true
	obj.BackgroundTransparency = 1
	TweenService:Create(obj, TweenInfo.new(dur, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {
		BackgroundTransparency = 0
	}):Play()
end

--// Clique do círculo
circleButton.MouseButton1Click:Connect(function()
	fadeIn(keyFrame, 0.5)
	circleButton.Visible = false
end)

--// Verificação da key + loading
confirmButton.MouseButton1Click:Connect(function()
	if textBox.Text == "test1" then
		keyFrame.Visible = false
		fadeIn(loadingFrame, 0.5)
		loadingText.Text = "Carregando..."
		task.wait(2)
		loadingText.Text = "Inicializando..."
		task.wait(1.5)
		loadingFrame.Visible = false
		fadeIn(mainFrame, 0.6)
	else
		loadingText.Text = "Key incorreta!"
		print("Key errada!")
	end
end)
