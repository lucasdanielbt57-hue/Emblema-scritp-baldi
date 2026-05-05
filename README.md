-- Script: Get Badge - Coleta Emblem
-- Movimento suave velocidade 60

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoidRootPart = character:WaitForChild("HumanoidRootPart")

-- Coordenadas principais dos Emblems (TPs normais - todos os caminhos)
local coordenadas = {
    {X = -168, Y = 11, Z = -60},
    {X = -95, Y = 7, Z = -36},
    {X = 126, Y = 9, Z = -89},
    {X = 33, Y = 8, Z = -250},
    {X = 509, Y = 20, Z = -451},  -- toca no Telephone aqui
    {X = 271, Y = -15, Z = -175},
    {X = 31, Y = 7, Z = -229},
    {X = 452, Y = 6, Z = -298},
    {X = 374, Y = 9, Z = -306},
    {X = 329, Y = 9, Z = -473},  -- equipa itens aqui
    {X = 52, Y = 8, Z = -182},
    {X = 469, Y = 15, Z = -142},
    {X = -8358, Y = -229, Z = -10},
    {X = -7882, Y = -229, Z = -75},
    {X = -8109, Y = -218, Z = -22}
}

-- Coordenada extra do SIM (Chave99) - equipa itens
local coordExtraSim = {X = -58, Y = 24, Z = -281}

-- Coordenada do PORÃO (apenas uma no final)
local coordPorao = {X = -79, Y = 28, Z = -216}

-- TP final (sempre por último)
local tpFinal = {X = 275, Y = -13, Z = -193}

-- Coordenada Sub Mundo
local coordSubMundo = {X = 318, Y = -4, Z = -549}

-- Loadstring Chave99
local loadstringChave99 = 'loadstring(game:HttpGet("https://raw.githubusercontent.com/lucasdanielbt57-hue/Babp0/refs/heads/main/README.md"))()'

-- Loadstring Porão
local loadstringPorao = 'loadstring(game:HttpGet("https://raw.githubusercontent.com/lucasdanielbt57-hue/Bab09202/refs/heads/main/README.md"))()'

-- Loadstring Sub Mundo (ATUALIZADO)
local loadstringSubMundo = 'loadstring(game:HttpGet("https://raw.githubusercontent.com/lucasdanielbt57-hue/Mini-game.bab-/refs/heads/main/README.md"))()'

-- Variável para controlar o clique
local clicando = false

-- GUI 1: Pergunta inicial (Sim/Não)
local screenGui1 = Instance.new("ScreenGui")
screenGui1.Name = "GetBadgeGUI1"
screenGui1.ResetOnSpawn = false
screenGui1.Parent = player:WaitForChild("PlayerGui")

local frame1 = Instance.new("Frame")
frame1.Size = UDim2.new(0, 320, 0, 150)
frame1.Position = UDim2.new(0.5, -160, 0.4, 0)
frame1.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
frame1.BorderSizePixel = 0
frame1.Parent = screenGui1

local corner1 = Instance.new("UICorner")
corner1.CornerRadius = UDim.new(0, 12)
corner1.Parent = frame1

local texto1 = Instance.new("TextLabel")
texto1.Size = UDim2.new(0.9, 0, 0.4, 0)
texto1.Position = UDim2.new(0.05, 0, 0.1, 0)
texto1.BackgroundTransparency = 1
texto1.Text = "Quer que você seja teleportado\npra pegar emblema?"
texto1.TextColor3 = Color3.new(1, 1, 1)
texto1.TextSize = 16
texto1.Font = Enum.Font.GothamBold
texto1.TextWrapped = true
texto1.Parent = frame1

local botaoSim = Instance.new("TextButton")
botaoSim.Size = UDim2.new(0.4, 0, 0.3, 0)
botaoSim.Position = UDim2.new(0.08, 0, 0.55, 0)
botaoSim.BackgroundColor3 = Color3.fromRGB(0, 200, 100)
botaoSim.Text = "Sim"
botaoSim.TextColor3 = Color3.new(1, 1, 1)
botaoSim.TextSize = 18
botaoSim.Font = Enum.Font.GothamBold
botaoSim.Parent = frame1

local simCorner = Instance.new("UICorner")
simCorner.CornerRadius = UDim.new(0, 8)
simCorner.Parent = botaoSim

local botaoNao = Instance.new("TextButton")
botaoNao.Size = UDim2.new(0.4, 0, 0.3, 0)
botaoNao.Position = UDim2.new(0.52, 0, 0.55, 0)
botaoNao.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
botaoNao.Text = "Não"
botaoNao.TextColor3 = Color3.new(1, 1, 1)
botaoNao.TextSize = 18
botaoNao.Font = Enum.Font.GothamBold
botaoNao.Parent = frame1

local naoCorner = Instance.new("UICorner")
naoCorner.CornerRadius = UDim.new(0, 8)
naoCorner.Parent = botaoNao

-- GUI 2: Escolha Chave99, Porão ou Sub Mundo
local screenGui2 = Instance.new("ScreenGui")
screenGui2.Name = "GetBadgeGUI2"
screenGui2.ResetOnSpawn = false
screenGui2.Enabled = false
screenGui2.Parent = player:WaitForChild("PlayerGui")

local frame2 = Instance.new("Frame")
frame2.Size = UDim2.new(0, 340, 0, 150)
frame2.Position = UDim2.new(0.5, -170, 0.4, 0)
frame2.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
frame2.BorderSizePixel = 0
frame2.Parent = screenGui2

local corner2 = Instance.new("UICorner")
corner2.CornerRadius = UDim.new(0, 12)
corner2.Parent = frame2

local texto2 = Instance.new("TextLabel")
texto2.Size = UDim2.new(0.9, 0, 0.35, 0)
texto2.Position = UDim2.new(0.05, 0, 0.08, 0)
texto2.BackgroundTransparency = 1
texto2.Text = "Escolha o modo:"
texto2.TextColor3 = Color3.new(1, 1, 1)
texto2.TextSize = 18
texto2.Font = Enum.Font.GothamBold
texto2.TextWrapped = true
texto2.Parent = frame2

-- Botão Chave99
local botaoChave99 = Instance.new("TextButton")
botaoChave99.Size = UDim2.new(0.27, 0, 0.28, 0)
botaoChave99.Position = UDim2.new(0.04, 0, 0.5, 0)
botaoChave99.BackgroundColor3 = Color3.fromRGB(255, 170, 0)
botaoChave99.Text = "Chave99"
botaoChave99.TextColor3 = Color3.new(1, 1, 1)
botaoChave99.TextSize = 14
botaoChave99.Font = Enum.Font.GothamBold
botaoChave99.Parent = frame2

local chaveCorner = Instance.new("UICorner")
chaveCorner.CornerRadius = UDim.new(0, 6)
chaveCorner.Parent = botaoChave99

-- Botão Porão
local botaoPorao = Instance.new("TextButton")
botaoPorao.Size = UDim2.new(0.27, 0, 0.28, 0)
botaoPorao.Position = UDim2.new(0.365, 0, 0.5, 0)
botaoPorao.BackgroundColor3 = Color3.fromRGB(100, 50, 200)
botaoPorao.Text = "Porão"
botaoPorao.TextColor3 = Color3.new(1, 1, 1)
botaoPorao.TextSize = 14
botaoPorao.Font = Enum.Font.GothamBold
botaoPorao.Parent = frame2

local poraoCorner = Instance.new("UICorner")
poraoCorner.CornerRadius = UDim.new(0, 6)
poraoCorner.Parent = botaoPorao

-- Botão Sub Mundo
local botaoSubMundo = Instance.new("TextButton")
botaoSubMundo.Size = UDim2.new(0.27, 0, 0.28, 0)
botaoSubMundo.Position = UDim2.new(0.69, 0, 0.5, 0)
botaoSubMundo.BackgroundColor3 = Color3.fromRGB(200, 0, 100)
botaoSubMundo.Text = "Sub Mundo"
botaoSubMundo.TextColor3 = Color3.new(1, 1, 1)
botaoSubMundo.TextSize = 14
botaoSubMundo.Font = Enum.Font.GothamBold
botaoSubMundo.Parent = frame2

local subCorner = Instance.new("UICorner")
subCorner.CornerRadius = UDim.new(0, 6)
subCorner.Parent = botaoSubMundo

-- Função de movimento suave
local function moverPara(destino)
    local distancia = (humanoidRootPart.Position - destino).Magnitude
    local tempo = distancia / 60
    
    local tweenInfo = TweenInfo.new(tempo, Enum.EasingStyle.Linear, Enum.EasingDirection.Out)
    local tween = TweenService:Create(humanoidRootPart, tweenInfo, {CFrame = CFrame.new(destino)})
    tween:Play()
    tween.Completed:Wait()
end

-- Função para equipar TODOS os itens do inventário
local function equiparTodosItens()
    local char = player.Character
    local backpack = player:WaitForChild("Backpack")
    
    local itensParaEquipar = {}
    for _, item in pairs(backpack:GetChildren()) do
        if item:IsA("Tool") then
            table.insert(itensParaEquipar, item)
        end
    end
    
    for _, item in pairs(itensParaEquipar) do
        item.Parent = char
    end
    
    wait(0.1)
    for _, item in pairs(backpack:GetChildren()) do
        if item:IsA("Tool") then
            pcall(function()
                item.Parent = char
            end)
        end
    end
end

-- Função para copiar para área de transferência
local function copiarParaClipboard(texto)
    if setclipboard then
        setclipboard(texto)
        return true
    else
        local success = pcall(function()
            local textBox = Instance.new("TextBox")
            textBox.Text = texto
            textBox.ClearTextOnFocus = false
            textBox.Parent = player:WaitForChild("PlayerGui")
            textBox:CaptureFocus()
            textBox:SelectAll()
            game:GetService("VirtualInputManager"):SendKeyEvent(true, Enum.KeyCode.LeftControl, false, game)
            game:GetService("VirtualInputManager"):SendKeyEvent(true, Enum.KeyCode.C, false, game)
            game:GetService("VirtualInputManager"):SendKeyEvent(false, Enum.KeyCode.C, false, game)
            game:GetService("VirtualInputManager"):SendKeyEvent(false, Enum.KeyCode.LeftControl, false, game)
            textBox:Destroy()
        end)
        return success
    end
end

-- Função para clicar na frente do player (Sub Mundo)
local function clicarNaFrente()
    local vim = game:GetService("VirtualInputManager")
    
    while true do
        vim:SendMouseButtonEvent(0, 0, 0, true, game, 0)
        wait(0.05)
        vim:SendMouseButtonEvent(0, 0, 0, false, game, 0)
        wait(0.2)
    end
end

-- Função para clicar continuamente
local function clicarContinuo()
    local vim = game:GetService("VirtualInputManager")
    clicando = true
    
    while clicando do
        vim:SendMouseButtonEvent(0, 0, 0, true, game, 0)
        wait(0.05)
        vim:SendMouseButtonEvent(0, 0, 0, false, game, 0)
        wait(0.2)
    end
end

-- Função para tocar no MODELO Telephone
local function tocarTelephone()
    local telephoneModel = nil
    
    for _, obj in pairs(workspace:GetDescendants()) do
        if obj.Name == "Telephone" or obj.Name == "telephone" then
            if obj:IsA("Model") then
                telephoneModel = obj
                break
            end
        end
    end
    
    if not telephoneModel then
        for _, obj in pairs(workspace:GetDescendants()) do
            if obj.Name == "Telephone" or obj.Name == "telephone" then
                if obj:IsA("BasePart") or obj:IsA("MeshPart") or obj:IsA("Part") then
                    local clickDetector = obj:FindFirstChildOfClass("ClickDetector")
                    if clickDetector and fireclickdetector then
                        fireclickdetector(clickDetector)
                        return
                    end
                end
            end
        end
        return
    end
    
    local clickDetector = telephoneModel:FindFirstChildOfClass("ClickDetector", true)
    if clickDetector and fireclickdetector then
        fireclickdetector(clickDetector)
        wait(0.3)
        fireclickdetector(clickDetector)
        return
    end
    
    local prompt = telephoneModel:FindFirstChildOfClass("ProximityPrompt", true)
    if prompt and fireproximityprompt then
        fireproximityprompt(prompt)
        wait(0.3)
        fireproximityprompt(prompt)
        return
    end
    
    local telephonePart = nil
    if telephoneModel.PrimaryPart then
        telephonePart = telephoneModel.PrimaryPart
    else
        for _, child in pairs(telephoneModel:GetDescendants()) do
            if child:IsA("BasePart") or child:IsA("MeshPart") or child:IsA("Part") then
                telephonePart = child
                break
            end
        end
    end
    
    if telephonePart then
        local vim = game:GetService("VirtualInputManager")
        local camera = workspace.CurrentCamera
        local posicaoTela, naTela = camera:WorldToViewportPoint(telephonePart.Position)
        
        if naTela then
            vim:SendMouseMoveEvent(posicaoTela.X, posicaoTela.Y, game)
            wait(0.2)
            vim:SendMouseButtonEvent(posicaoTela.X, posicaoTela.Y, 0, true, game, 0)
            wait(0.1)
            vim:SendMouseButtonEvent(posicaoTela.X, posicaoTela.Y, 0, false, game, 0)
        end
    end
end

-- Função principal de coleta
local function iniciarColeta(modo)
    screenGui1:Destroy()
    screenGui2:Destroy()
    
    -- SUB MUNDO: Executa o NOVO loadstring
    if modo == "SubMundo" then
        local success, err = pcall(function()
            loadstring(game:HttpGet("https://raw.githubusercontent.com/lucasdanielbt57-hue/Mini-game.bab-/refs/heads/main/README.md"))()
        end)
        
        if success then
            game:GetService("StarterGui"):SetCore("SendNotification", {
                Title = "Sub Mundo",
                Text = "Script executado com sucesso!",
                Duration = 3
            })
        else
            game:GetService("StarterGui"):SetCore("SendNotification", {
                Title = "Erro",
                Text = "Falha ao executar Sub Mundo.",
                Duration = 3
            })
        end
        return
    end
    
    -- TPs normais (Chave99, Porão, Não)
    for i, coord in ipairs(coordenadas) do
        local posicao = Vector3.new(coord.X, coord.Y, coord.Z)
        
        if i > 1 then
            local coordAnterior = coordenadas[i - 1]
            if coordAnterior.X == 509 and coordAnterior.Y == 20 and coordAnterior.Z == -451 then
                humanoidRootPart.Anchored = false
            end
        end
        
        moverPara(posicao)
        
        if coord.X == 329 and coord.Y == 9 and coord.Z == -473 then
            wait(0.3)
            equiparTodosItens()
            wait(0.3)
        end
        
        if coord.X == 509 and coord.Y == 20 and coord.Z == -451 then
            humanoidRootPart.Anchored = true
            wait(3)
            tocarTelephone()
            
            local threadClique = coroutine.create(clicarContinuo)
            coroutine.resume(threadClique)
            
            wait(0.5)
        else
            wait(0.5)
        end
    end
    
    clicando = false
    
    if modo == "Chave99" then
        local posExtra = Vector3.new(coordExtraSim.X, coordExtraSim.Y, coordExtraSim.Z)
        moverPara(posExtra)
        wait(0.3)
        equiparTodosItens()
        wait(0.5)
        
        local posFinal = Vector3.new(tpFinal.X, tpFinal.Y, tpFinal.Z)
        moverPara(posFinal)
        
        wait(0.5)
        local copiado = copiarParaClipboard(loadstringChave99)
        if copiado then
            game:GetService("StarterGui"):SetCore("SendNotification", {
                Title = "Copiado!",
                Text = "Loadstring Chave99 copiado.",
                Duration = 3
            })
        end
        
    elseif modo == "Porão" then
        local posPorao = Vector3.new(coordPorao.X, coordPorao.Y, coordPorao.Z)
        moverPara(posPorao)
        wait(0.5)
        
        local copiado = copiarParaClipboard(loadstringPorao)
        if copiado then
            game:GetService("StarterGui"):SetCore("SendNotification", {
                Title = "Copiado!",
                Text = "Loadstring Porão copiado.",
                Duration = 3
            })
        end
        
        local posFinal = Vector3.new(tpFinal.X, tpFinal.Y, tpFinal.Z)
        moverPara(posFinal)
        
    elseif modo == "Nao" then
        local posFinal = Vector3.new(tpFinal.X, tpFinal.Y, tpFinal.Z)
        moverPara(posFinal)
    end
end

-- Conectar botões
botaoSim.MouseButton1Click:Connect(function()
    screenGui1.Enabled = false
    screenGui2.Enabled = true
end)

botaoNao.MouseButton1Click:Connect(function()
    iniciarColeta("Nao")
end)

botaoChave99.MouseButton1Click:Connect(function()
    iniciarColeta("Chave99")
end)

botaoPorao.MouseButton1Click:Connect(function()
    iniciarColeta("Porão")
end)

botaoSubMundo.MouseButton1Click:Connect(function()
    iniciarColeta("SubMundo")
end)

-- Atualizar character quando respawnar
player.CharacterAdded:Connect(function(char)
    character = char
    humanoidRootPart = char:WaitForChild("HumanoidRootPart")
end)
