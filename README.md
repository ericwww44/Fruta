if identifyexecutor and identifyexecutor():lower() == "delta" then
    local TeleportService = game:GetService("TeleportService")
    local HttpService = game:GetService("HttpService")
    local Players = game:GetService("Players")
    local StarterGui = game:GetService("StarterGui")
    local ReplicatedStorage = game:GetService("ReplicatedStorage")
    local Workspace = game:GetService("Workspace")
    local LocalPlayer = Players.LocalPlayer

    -- CONFIGURAÇÕES
    local delayEntreChecagens = 3 -- segundos entre buscas
    local frutasIgnoradas = { "bomb", "spin", "kilo" } -- frutas ruins que serão ignoradas
    local autoFarmAtivado = true -- ativa ou desativa auto-farm de inimigos

    -- Notificação na tela
    local function Notificar(texto)
        pcall(function()
            StarterGui:SetCore("SendNotification", {
                Title = "Auto Script",
                Text = texto,
                Duration = 4
            })
        end)
    end

    -- Verifica se deve ignorar a fruta
    local function DeveIgnorar(nome)
        nome = nome:lower()
        for _, ignorada in ipairs(frutasIgnoradas) do
            if string.find(nome, ignorada) then
                return true
            end
        end
        return false
    end

    -- Armazena fruta
    local function StoreFruit()
        local tool = LocalPlayer.Character:FindFirstChildOfClass("Tool")
        if tool then
            local args = {
                [1] = "StoreFruit",
                [2] = tool.Name
            }
            ReplicatedStorage.Remotes.CommF_:InvokeServer(unpack(args))
            Notificar("Fruta armazenada: " .. tool.Name)
            print("[LOG] Fruta armazenada: " .. tool.Name)
        end
    end

    -- Troca de servidor
    local function HopToAnotherServer()
        local PlaceID = game.PlaceId
        local Servers = {}

        local function GetServers(cursor)
            local url = "https://games.roblox.com/v1/games/" .. PlaceID .. "/servers/Public?sortOrder=Asc&limit=100"
            if cursor then
                url = url .. "&cursor=" .. cursor
            end
            local response = game:HttpGet(url)
            return HttpService:JSONDecode(response)
        end

        local data = GetServers()
        for _, v in pairs(data.data) do
            if v.playing < v.maxPlayers and v.id ~= game.JobId then
                table.insert(Servers, v.id)
            end
        end

        if #Servers > 0 then
            local servidor = Servers[math.random(1, #Servers)]
            Notificar("Trocando de servidor...")
            TeleportService:TeleportToPlaceInstance(PlaceID, servidor, LocalPlayer)
        else
            Notificar("Nenhum servidor disponível.")
        end
    end

    -- Coleta fruta se existir
    local function FindAndCollectFruit()
        for _, fruit in pairs(Workspace:GetChildren()) do
            if fruit:IsA("Tool") and string.find(fruit.Name:lower(), "fruit") and not DeveIgnorar(fruit.Name) then
                Notificar("Fruta encontrada: " .. fruit.Name)
                print("[LOG] Fruta encontrada: " .. fruit.Name)

                repeat
                    LocalPlayer.Character.HumanoidRootPart.CFrame = fruit.Handle.CFrame + Vector3.new(0, 2, 0)
                    task.wait(0.5)
                until not fruit:IsDescendantOf(Workspace)

                task.wait(1)
                StoreFruit()
                task.wait(2)
                HopToAnotherServer()
                return true
            end
        end
        return false
    end

    -- Auto-Farm de inimigos
    local function AutoFarm()
        local nearestEnemy = nil
        local shortestDistance = math.huge

        for _, npc in pairs(Workspace.Enemies:GetChildren()) do
            if npc:FindFirstChild("HumanoidRootPart") and npc:FindFirstChild("Humanoid") and npc.Humanoid.Health > 0 then
                local distance = (npc.HumanoidRootPart.Position - LocalPlayer.Character.HumanoidRootPart.Position).magnitude
                if distance < shortestDistance then
                    shortestDistance = distance
                    nearestEnemy = npc
                end
            end
        end

        if nearestEnemy then
            -- Move e ataca
            LocalPlayer.Character.HumanoidRootPart.CFrame = nearestEnemy.HumanoidRootPart.CFrame + Vector3.new(0, 5, 0)
            if LocalPlayer.Character:FindFirstChildOfClass("Tool") then
                pcall(function()
                    ReplicatedStorage.Remotes.Combat:FireServer(nearestEnemy)
                end)
            end
        end
    end

    -- Loop principal
    while task.wait(delayEntreChecagens) do
        local frutaAchada = false
        pcall(function()
            frutaAchada = FindAndCollectFruit()
        end)
        if autoFarmAtivado and not frutaAchada then
            pcall(AutoFarm)
        end
    end
else
    warn("❌ Este script é exclusivo para o executor Delta.")
end# Fruta
Frita
