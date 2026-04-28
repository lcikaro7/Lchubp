local OrionLib = loadstring(game:HttpGet(('https://raw.githubusercontent.com/shlexware/Orion/main/source')))()
local Window = OrionLib:MakeWindow({Name = "LC HUB | Black & Blue Edition", HidePremium = false, SaveConfig = true, ConfigFolder = "LCHubConfig", IntroText = "Carregando LC HUB..."})

-- [[ ABA 1: FARM PRINCIPAL ]]
local FarmTab = Window:MakeTab({Name = "Farm Principal", Icon = "rbxassetid://4483345998", PremiumOnly = false})

FarmTab:AddToggle({
	Name = "Auto Farm Level (1 - 2800)",
	Default = false,
	Callback = function(Value)
		_G.AutoFarm = Value
		-- Aqui entraria a lógica de verificação de level e ataque aos NPCs
		print("Auto Farm: ", Value)
	end
})

FarmTab:AddDropdown({
	Name = "Selecionar Boss",
	Default = "Nenhum",
	Options = {"Saber Expert", "Tide Keeper", "Rip_Indra", "Cake Prince"},
	Callback = function(Value)
		_G.SelectedBoss = Value
	end
})

FarmTab:AddToggle({
	Name = "Auto Farm Baú (Para ao dropar item)",
	Default = false,
	Callback = function(Value)
		_G.ChestFarm = Value
	end
})

-- [[ ABA 2: QUEST ITENS ]]
local QuestTab = Window:MakeTab({Name = "Quest Itens", Icon = "rbxassetid://4483345998", PremiumOnly = false})

QuestTab:AddToggle({
	Name = "Pegar Acessórios (Todos)",
	Default = false,
	Callback = function(Value)
		_G.AutoGetAccessories = Value
	end
})

-- [[ ABA 3: MIRAGEM ]]
local MirageTab = Window:MakeTab({Name = "Miragem", Icon = "rbxassetid://4483345998", PremiumOnly = false})

MirageTab:AddButton({
	Name = "Teleport Mirage & Olhar Lua",
	Callback = function()
        -- Lógica de TP e Câmera para a Lua
	end
})

-- [[ ABA 4: RAÇA V4 ]]
local RaceTab = Window:MakeTab({Name = "Raça V4", Icon = "rbxassetid://4483345998", PremiumOnly = false})

RaceTab:AddButton({
	Name = "Teleport Great Tree (Árvore Grande)",
	Callback = function()
		-- TP CFrame Great Tree
	end
})

-- [[ ABA 5: ILHA DO VULCÃO ]]
local VolcanoTab = Window:MakeTab({Name = "Ilha do Vulcão", Icon = "rbxassetid://4483345998", PremiumOnly = false})

VolcanoTab:AddToggle({
	Name = "Kill Aura (Golems)",
	Default = false,
	Callback = function(Value)
		_G.KillAuraGolems = Value
	end
})

-- [[ ABA 6: RAID E FRUTAS ]]
local RaidTab = Window:MakeTab({Name = "Raid & Frutas", Icon = "rbxassetid://4483345998", PremiumOnly = false})

RaidTab:AddToggle({
	Name = "Auto Raid (Comprar Chip e Iniciar)",
	Default = false,
	Callback = function(Value)
		_G.AutoRaid = Value
	end
})

-- [[ ABA 7: TELEPORTES ]]
local TPTab = Window:MakeTab({Name = "Teleportes", Icon = "rbxassetid://4483345998", PremiumOnly = false})

TPTab:AddButton({Name = "Sea 1", Callback = function() print("Indo para Sea 1") end})
TPTab:AddButton({Name = "Sea 2", Callback = function() print("Indo para Sea 2") end})
TPTab:AddButton({Name = "Sea 3", Callback = function() print("Indo para Sea 3") end})

-- [[ ABA 8: CONFIGURAÇÃO ]]
local ConfigTab = Window:MakeTab({Name = "Configuração", Icon = "rbxassetid://4483345998", PremiumOnly = false})

ConfigTab:AddSlider({
	Name = "Velocidade (WalkSpeed)",
	Min = 1, Max = 350, Default = 16, Color = Color3.fromRGB(0,0,255),
	Increment = 1, ValueName = "Speed",
	Callback = function(Value)
		game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = Value
	end
})

ConfigTab:AddSlider({
	Name = "Velocidade de Ataque (Delay)",
	Min = 0.1, Max = 3, Default = 0.5, Color = Color3.fromRGB(0,0,255),
	Increment = 0.1, ValueName = "Delay",
	Callback = function(Value)
		_G.AttackDelay = Value
	end
})

OrionLib:Init()
