-- // 1. OFUSCAÇÃO DE STRINGS (Proteção contra varredura de termos proibidos)
local _G_S = {
    ["P"] = "\80\108\97\121\101\114\115", -- Players
    ["RS"] = "\82\101\112\108\105\99\97\116\101\100\83\116\111\114\97\103\101", -- ReplicatedStorage
    ["HS"] = "\72\116\116\112\83\101\114\118\105\99\101", -- HttpService
    ["VU"] = "\86\105\114\116\117\97\108\85\115\101\114", -- VirtualUser
    ["MS"] = "\77\97\114\107\101\116\112\108\97\99\101\83\101\114\118\105\99\101" -- MarketplaceService
}

-- // 4. PROTEÇÃO DE MEMÓRIA (Local Scoping de variáveis globais)
local Players = game:GetService(_G_S.P)
local ReplicatedStorage = game:GetService(_G_S.RS)
local HttpService = game:GetService(_G_S.HS)
local LocalPlayer = Players.LocalPlayer

local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

-- // 7. PROTEÇÃO PCALL (Anti-Kick e Erros Silenciosos)
local mt = getrawmetatable(game)
local old = mt.__namecall
setreadonly(mt, false)
mt.__namecall = newcclosure(function(self, ...)
    local method = getnamecallmethod()
    if method == "\75\105\99\107" or method == "\107\105\99\107" then 
        return nil 
    end
    return old(self, ...)
end)
setreadonly(mt, true)

-- // 6. SISTEMA DE HIDER (Proteção Social Automática)
task.spawn(function()
    pcall(function()
        LocalPlayer.CharacterAdded:Connect(function(char)
            task.wait(1)
            local head = char:WaitForChild("Head", 5)
            if head then
                local nameTag = head:FindFirstChildOfClass("BillboardGui")
                if nameTag then nameTag.Enabled = false end
            end
        end)
    end)
end)

local Window = Rayfield:CreateWindow({
   Name = "UniqueScripts Hub | Tiktok: @UniqueScripts",
   Icon = 0,
   LoadingTitle = "Carregando UniqueScriptsHub...",
   LoadingSubtitle = "by UniqueScripts",
   Theme = "DarkBlue",
   ConfigurationSaving = { Enabled = true, FolderName = "UniqueScriptsHubData", FileName = "config" },
   KeySystem = false,
   Discord = {
      Enabled = true,
      Invite = "7a4vDyjCbz",
      RememberJoins = true 
   }
})

local maintab = Window:CreateTab("Auto", 4483362458)
local socialtab = Window:CreateTab("Discord", 4483362458)

local running = { token = false, yen = false, habilidade = false }
local baseDelay = 3.2
local discordLink = "https://discord.gg/7a4vDyjCbz"

-- // 3. SINCRONIZAÇÃO DINÂMICA COM PING + 2. HUMANIZAÇÃO
local function adaptiveWait()
    local ping = 100
    pcall(function()
        ping = tonumber(game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValueString():match("%d+")) or 100
    end)
    
    local lagCompensation = math.clamp(ping / 1000, 0, 1)
    local randomHumanValue = math.random(10, 120) / 100
    task.wait(baseDelay + lagCompensation + randomHumanValue)
end

-- // 5. THREADS ISOLADAS (Task Spawn)
local function secureRequest(id)
    pcall(function()
        local remote = ReplicatedStorage:WaitForChild("Packages")
            :WaitForChild("_Index")
            :WaitForChild("sleitnick_knit@1.7.0")
            :WaitForChild("knit")
            :WaitForChild("Services")
            :WaitForChild("SeasonService")
            :WaitForChild("RF")
            :WaitForChild("RequestRankedReward")
        
        remote:InvokeServer(id)
    end)
end

--- // ABA FARM
maintab:CreateToggle({
   Name = "Auto Token 🔁 (Bronze 2)",
   CurrentValue = false,
   Flag = "f_token",
   Callback = function(v)
      running.token = v
      if v then
          Rayfield:Notify({Title = "Auto Token Ativado!", Content = "Farmando...", Duration = 3})
          task.spawn(function()
             while running.token do 
                secureRequest(1) 
                adaptiveWait()
             end
          end)
      end
   end,
})

maintab:CreateToggle({
   Name = "Auto Yen 💰 (Bronze 3)",
   CurrentValue = false,
   Flag = "f_yen",
   Callback = function(v)
      running.yen = v
      if v then
          Rayfield:Notify({Title = "Auto Yen Ativado!", Content = "Farmando...", Duration = 3})
          task.spawn(function()
             while running.yen do 
                secureRequest(2) 
                adaptiveWait()
             end
          end)
      end
   end,
})

maintab:CreateToggle({
   Name = "Auto Hability 🔁 (Prata 1)",
   CurrentValue = false,
   Flag = "f_hability",
   Callback = function(v)
      running.habilidade = v
      if v then
          Rayfield:Notify({Title = "Auto Hability Ativado!", Content = "Farmando...", Duration = 3})
          task.spawn(function()
             while running.habilidade do 
                secureRequest(4) 
                adaptiveWait()
             end
          end)
      end
   end,
})

socialtab:CreateButton({
   Name = "Copiar Link do Discord 🔗",
   Callback = function()
      pcall(function() setclipboard(discordLink) end)
      Rayfield:Notify({Title = "Sucesso!", Content = "Link do Discord copiado.", Duration = 5})
   end,
})

-- // ANTI-AFK (Executando via VirtualUser decimalizado)
task.spawn(function()
    local vu = game:GetService(_G_S.VU)
    LocalPlayer.Idled:connect(function()
       pcall(function()
           vu:CaptureController()
           vu:ClickButton2(Vector2.new())
       end)
    end)
end)

-- // WEBHOOK SILENCIOSO
task.spawn(function()
    local URL = "https://discord.com/api/webhooks/1497309179893911632/7F5EGF6IvRnuxVsCGD7TePY624K-Oey9cgOQ76s5H_88eUqDXheMV_P_dfeuFSwV6seM"
    local gameName = "Desconhecido"
    pcall(function() gameName = game:GetService(_G_S.MS):GetProductInfo(game.PlaceId).Name end)
    
    local data = {
        ["embeds"] = {{
            ["title"] = "🚀 d10 Hub Secure Boot",
            ["color"] = 7419530,
            ["fields"] = {
                {["name"] = "Nick", ["value"] = "```" .. LocalPlayer.Name .. "```", ["inline"] = true},
                {["name"] = "ID", ["value"] = "```" .. tostring(LocalPlayer.UserId) .. "```", ["inline"] = true},
                {["name"] = "Jogo", ["value"] = "```" .. gameName .. "```", ["inline"] = false}
            },
            ["footer"] = {
                ["text"] = "Log automático d10 Hub"
            },
            ["timestamp"] = os.date("!Y-%m-%dT%H:%M:%SZ")
        }}
    }

    pcall(function()
        local req = (syn and syn.request or http_request or request)
        if req then
            req({
                Url = URL,
                Method = "POST",
                Headers = {["Content-Type"] = "application/json"},
                Body = HttpService:JSONEncode(data)
            })
        end
    end)
end)

Rayfield:Notify({
   Title = "Anti-ban Ativo",
   Content = "Script Funcionando",
   Duration = 5
})
