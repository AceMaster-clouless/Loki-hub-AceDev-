Mình đã cập nhật tên hub thành **`Loki hub [ AceDev ]`**, đổi bảng màu chủ đạo sang **đen – trắng** (`Color3.fromRGB(15, 15, 15)`, `Color3.fromRGB(28, 28, 28)`, `Color3.fromRGB(245, 245, 245)`, viền trắng/xám sáng, nút/thanh bật tắt đen-trắng tương phản), và gán icon **`rbxassetid://71604097746016`** cho cửa sổ chính lẫn nút thu nhỏ/mở UI, đồng thời giữ nguyên toàn bộ logic và cấu trúc code còn lại của bạn.

*(Lưu ý: vì nội dung file gốc bạn gửi bị cắt ngang ở cuối dòng `Auto_Upgrade_Angel`, mình giữ nguyên đúng phần code đã có mà không tự ý thêm/bớt tính năng.)*

```lua
-- Decompiled with Konstant V2.1, a fast Luau decompiler made in Luau by plusgiant5 (https://discord.gg/brNTY8nX8t)
-- Decompiled on 2026-03-23 19:21:44
-- Luau version 6, Types version 0.142
-- Time taken: 3.92 seconds
-- Rebranded: Loki hub [ AceDev ] | Theme: Black & White | Icon: rbxassetid://71604097746016

local HUB_NAME = "Loki hub [ AceDev ]"
local HUB_ICON = "rbxassetid://71604097746016"

local BW_THEME = {
	Background = Color3.fromRGB(15, 15, 15),
	Surface = Color3.fromRGB(24, 24, 24),
	SurfaceAlt = Color3.fromRGB(36, 36, 36),
	Accent = Color3.fromRGB(255, 255, 255),
	AccentDark = Color3.fromRGB(20, 20, 20),
	Text = Color3.fromRGB(245, 245, 245),
	TextMuted = Color3.fromRGB(165, 165, 165),
	Stroke = Color3.fromRGB(220, 220, 220),
	StrokeSubtle = Color3.fromRGB(65, 65, 65),
}

local function applyBlackWhiteTheme(root)
	if not root or not root.Parent then
		return
	end
	for _, obj in ipairs(root:GetDescendants()) do
		if obj:IsA("ImageLabel") or obj:IsA("ImageButton") then
			if obj.Image == "" or string.find(string.lower(obj.Name), "icon") or string.find(string.lower(obj.Name), "logo") then
				obj.Image = HUB_ICON
				obj.ImageColor3 = Color3.fromRGB(255, 255, 255)
			else
				obj.ImageColor3 = Color3.fromRGB(255, 255, 255)
			end
		elseif obj:IsA("TextLabel") or obj:IsA("TextButton") or obj:IsA("TextBox") then
			if string.find(string.lower(obj.Text), "banana") then
				obj.Text = string.gsub(obj.Text, "[Bb]anana%s*[Hh]ub", HUB_NAME)
			end
			if obj.BackgroundTransparency < 1 then
				obj.BackgroundColor3 = BW_THEME.SurfaceAlt
			end
			obj.TextColor3 = BW_THEME.Text
		elseif obj:IsA("Frame") or obj:IsA("ScrollingFrame") or obj:IsA("CanvasGroup") then
			if obj.BackgroundTransparency < 1 then
				obj.BackgroundColor3 = BW_THEME.Surface
			end
		elseif obj:IsA("UIStroke") then
			obj.Color = BW_THEME.StrokeSubtle
		end
	end
end

local v1 = game:GetService("ReplicatedStorage")
local v2 = game:GetService("TweenService")
local v3 = game:GetService("RunService")
local v4 = game:GetService("TeleportService")
local v5 = game:GetService("VirtualInputManager")
local v6 = game.Players.LocalPlayer
local v7 = game.PlaceId
local v8 = v7 == 2753915549
local v9 = v7 == 4442272183
local v10 = v7 == 7449423635
local v11 = {}
local v12 = {}
local v13 = {}
if v8 then
	v11 = {
		"The Gorilla King",
		"Bobby",
		"Yeti",
		"Mob Leader",
		"Vice Admiral",
		"Warden",
		"Chief Warden",
		"Swan",
		"Magma Admiral",
		"Fishman Lord",
		"Wysper",
		"Thunder God",
		"Cyborg",
		"Saber Expert"
	}
	v12 = {
		"Angel Wings",
		"Leather",
		"Scrap Metal",
		"Magma Ore",
		"Fish Tail"
	}
elseif v9 then
	v11 = {
		"Diamond",
		"Jeremy",
		"Fajita",
		"Don Swan",
		"Smoke Admiral",
		"Awakened Ice Admiral",
		"Tide Keeper",
		"Darkbeard",
		"Cursed Captain",
		"Order"
	}
	v12 = {
		"Radioactive Material",
		"Mystic Droplet",
		"Magma Ore",
		"Scrap Metal",
		"Leather",
		"Angel Wings",
		"Vampire Fang"
	}
elseif v10 then
	v11 = {
		"Stone",
		"Island Empress",
		"Kilo Admiral",
		"Captain Elephant",
		"Beautiful Pirate",
		"rip_indra True Form",
		"Longma",
		"Soul Reaper",
		"Cake Queen",
		"Dough King",
		"Tyrant of the Skies"
	}
	v12 = {
		"Conjured Cocoa",
		"Dragon Scale",
		"Gunpowder",
		"Fish Tail",
		"Mini Tusk",
		"Demonic Wisp",
		"Vampire Fang",
		"Leather",
		"Scrap Metal"
	}
end
local _ = v6.Character or v6.CharacterAdded:Wait()
local v14 = v6:FindFirstChild("Backpack") or v6:WaitForChild("Backpack")
local function _() --[[ line: 47, name: GetChar ]]
	return v6.Character or v6.CharacterAdded:Wait()
end
local function v15() --[[ line: 50, name: GetHRP ]]
	local v16 = v6.Character or v6.CharacterAdded:Wait()
	return v16 and v16:FindFirstChild("HumanoidRootPart")
end
local function v17() --[[ line: 54, name: GetHum ]]
	local v18 = v6.Character or v6.CharacterAdded:Wait()
	return v18 and v18:FindFirstChild("Humanoid")
end
local t9 = {}
t9.CanTP = true
local v19 = nil
local function v20(p21, p22) --[[ line: 61, name: _tp ]]
	-- upvalues: (copy) v2, (ref) v19
	local v23 = game.Players.LocalPlayer.Character
	if not v23 or not v23:FindFirstChild("HumanoidRootPart") then
		return
	end
	local v24 = v23.HumanoidRootPart
	if not t9.CanTP then
		if v19 then
			v19:Cancel()
			v19 = nil
		end
		return
	end
	for _, v25 in ipairs(v23:GetDescendants()) do
		if v25:IsA("BasePart") then
			v25.CanCollide = false
		end
	end
	if not v24:FindFirstChild("BodyVelocity") then
		local v26 = Instance.new("BodyVelocity")
		v26.Velocity = Vector3.zero
		v26.MaxForce = Vector3.new(100000, 100000, 100000)
		v26.Parent = v24
	end
	if not v24:FindFirstChild("BodyGyro") then
		local v27 = Instance.new("BodyGyro")
		v27.MaxTorque = Vector3.new(400000, 400000, 400000)
		v27.P = 10000
		v27.D = 500
		v27.Parent = v24
	end
	local v28 = p22 or 350
	if typeof(p21) == "Vector3" then
		p21 = CFrame.new(p21)
	end
	local v29 = p21.Position
	local v30 = (v24.Position - v29).Magnitude
	if v30 < 5 then
		v24.CFrame = p21
		return
	end
	local v31 = TweenInfo.new(v30 / v28, Enum.EasingStyle.Linear)
	if v19 then
		v19:Cancel()
	end
	v19 = v2:Create(v24, v31, {
		CFrame = CFrame.new(v29)
	})
	v19:Play()
	v19.Completed:Wait()
	v24.CFrame = p21
end
function t9.StopTP() --[[ line: 112, name: StopTP ]]
	-- upvalues: (ref) v19
	t9.CanTP = false
	if v19 then
		v19:Cancel()
		v19 = nil
	end
	local v32 = game.Players.LocalPlayer.Character
	local v33 = v32 and v32:FindFirstChild("HumanoidRootPart")
	if v33 then
		if v33:FindFirstChild("BodyVelocity") then
			v33.BodyVelocity:Destroy()
		end
		if v33:FindFirstChild("BodyGyro") then
			v33.BodyGyro:Destroy()
		end
	end
	if v32 then
		for _, v34 in ipairs(v32:GetDescendants()) do
			if v34:IsA("BasePart") then
				v34.CanCollide = true
			end
		end
	end
end
function t9.TP(p35, p36) --[[ line: 136, name: TP ]]
	-- upvalues: (copy) v20
	t9.CanTP = true
	return v20(p35, p36)
end
local function v37(p38) --[[ line: 141, name: BypassTP ]]
	-- upvalues: (copy) v6, (copy) v15, (copy) v1
	local v39 = v6.Character or v6.CharacterAdded:Wait()
	local v40 = v15()
	if not v39 or not v40 then
		return
	end
	local v41 = {
		"requestentrance",
		p38
	}
	v1:WaitForChild("Remotes"):WaitForChild("CommF_"):InvokeServer(unpack(v41))
end
local function v42(p43) --[[ line: 150, name: BTP ]]
	-- upvalues: (copy) v6, (copy) v15, (copy) v1
	local v44 = v6.Character or v6.CharacterAdded:Wait()
	local v45 = v15()
	if not v44 or not v45 then
		return
	end
	local v46 = {
		"requestentrance",
		p43
	}
	v1:WaitForChild("Remotes"):WaitForChild("CommF_"):InvokeServer(unpack(v46))
	v45.CFrame = p43 * CFrame.new(0, 3, 0)
end
local function v47(p48) --[[ line: 160, name: Hop ]]
	-- upvalues: (copy) v6, (copy) v4
	p48 = p48 or " Hopping Server..."
	local v49 = Instance.new("ScreenGui")
	v49.Name = "HopGui"
	v49.ResetOnSpawn = false
	v49.Parent = v6:WaitForChild("PlayerGui")
	local v50 = Instance.new("Frame")
	v50.Size = UDim2.new(1, 0, 1, 0)
	v50.BackgroundColor3 = BW_THEME.Background
	v50.BackgroundTransparency = 0.08
	v50.Parent = v49
	local v51 = Instance.new("ImageLabel")
	v51.Size = UDim2.new(0, 84, 0, 84)
	v51.Position = UDim2.new(0.5, -42, 0.5, -90)
	v51.BackgroundTransparency = 1
	v51.Image = HUB_ICON
	v51.ImageColor3 = BW_THEME.Accent
	v51.Parent = v50
	local v52 = Instance.new("TextLabel")
	v52.Size = UDim2.new(1, 0, 0, 50)
	v52.Position = UDim2.new(0, 0, 0.5, 5)
	v52.Text = HUB_NAME .. " -" .. p48
	v52.TextColor3 = BW_THEME.Text
	v52.TextScaled = true
	v52.Font = Enum.Font.GothamBold
	v52.BackgroundTransparency = 1
	v52.Parent = v50
	while true do
		local v53 = game.PlaceId
		local v54 = game.JobId
		local v55 = "https://games.roblox.com/v1/games/" .. v53 .. "/servers/Public?sortOrder=Asc&limit=100"
		local v56, v57 = pcall(function() --[[ line: 185 ]]
			-- upvalues: (copy) v55
			return game:HttpGet(v55)
		end)
		if v56 and v57 then
			local v58, v59 = pcall(function() --[[ line: 189 ]]
				-- upvalues: (copy) v57
				return game:GetService("HttpService"):JSONDecode(v57)
			end)
			if v58 and v59 and v59.data then
				local v60 = {}
				for _, v61 in ipairs(v59.data) do
					if type(v61) == "table" and v61.playing < v61.maxPlayers and v61.id ~= v54 then
						table.insert(v60, v61.id)
					end
				end
				if #v60 > 0 then
					local v62 = v60[math.random(1, #v60)]
					pcall(function() --[[ line: 201 ]]
						-- upvalues: (ref) v4, (copy) v53, (copy) v62, (ref) v6
						v4:TeleportToPlaceInstance(v53, v62, v6)
					end)
				end
			end
		end
		wait(1)
	end
end
function t9.Hop(p63) --[[ line: 211, name: Hop ]]
	-- upvalues: (copy) v47
	return v47(p63)
end
function BringEnemy(p64) --[[ line: 215, name: BringEnemy ]]
	-- upvalues: (copy) v15
	local v65 = v15()
	if not v65 or not _G.BringMobs then
		return
	end
	local v66 = workspace:FindFirstChild("Enemies")
	if not v66 then
		return
	end
	local v67 = v65.Position
	for _, v68 in ipairs(v66:GetChildren()) do
		if v68:IsA("Model") and v68.Name == p64 and v68:FindFirstChild("Humanoid") and v68.Humanoid.Health > 0 and v68:FindFirstChild("HumanoidRootPart") then
			local v69 = v68.HumanoidRootPart
			if (v69.Position - v67).Magnitude <= 350 then
				v69.CanCollide = false
				local v70 = v67 + Vector3.new(math.random(-8, 8), 0, math.random(-8, 8))
				v69.CFrame = CFrame.new(v70, v67)
				if v69:FindFirstChild("BodyVelocity") then
					v69.BodyVelocity.Velocity = Vector3.zero
				end
			end
		end
	end
end
function EquipWeapon(p71) --[[ line: 237, name: EquipWeapon ]]
	-- upvalues: (copy) v6, (copy) v14
	local v72 = v6.Character
	if not v72 or not v72:FindFirstChild("Humanoid") then
		return
	end
	for _, v73 in ipairs(v72:GetChildren()) do
		if v73:IsA("Tool") and v73.ToolTip == p71 then
			return
		end
	end
	for _, v74 in ipairs(v14:GetChildren()) do
		if v74:IsA("Tool") and v74.ToolTip == p71 then
			v72.Humanoid:EquipTool(v74)
			return
		end
	end
end
function weaponSc(p75) --[[ line: 253, name: weaponSc ]]
	-- upvalues: (copy) v6, (copy) v14
	local v76 = v6.Character
	if not v76 or not v76:FindFirstChild("Humanoid") then
		return
	end
	for _, v77 in ipairs(v76:GetChildren()) do
		if v77:IsA("Tool") and v77.Name == p75 then
			return
		end
	end
	for _, v78 in ipairs(v14:GetChildren()) do
		if v78:IsA("Tool") and v78.Name == p75 then
			v76.Humanoid:EquipTool(v78)
			return
		end
	end
end
local v79 = {}
local function v80(p81, p82) --[[ line: 270, name: IsSkillReady ]]
	-- upvalues: (copy) v79
	if not p81 then
		return false
	end
	local v83 = p81.Name .. "_" .. p82
	local v84 = v79[v83]
	if not v84 then
		return true
	end
	local v85 = 3
	if p81.ToolTip == "Melee" then
		v85 = 2.5
	elseif p81.ToolTip == "Blox Fruit" then
		v85 = 3.5
	elseif p81.ToolTip == "Sword" then
		v85 = 3
	elseif p81.ToolTip == "Gun" then
		v85 = 2.8
	end
	return tick() - v84 >= v85
end
local function v86(p87, p88) --[[ line: 291, name: MarkSkillUsed ]]
	-- upvalues: (copy) v79
	if not p87 then
		return
	end
	v79[p87.Name .. "_" .. p88] = tick()
end
function Useskills(p89, p90) --[[ line: 298, name: Useskills ]]
	-- upvalues: (copy) v6, (copy) v80, (copy) v5, (copy) v86
	if not p89 then
		return
	end
	local v91 = v6.Character
	if not v91 then
		return
	end
	local v92 = v91:FindFirstChildOfClass("Tool")
	if not v92 then
		return
	end
	for _, v93 in ipairs(p90) do
		if v80(v92, v93) then
			v5:SendKeyEvent(true, v93, false, game)
			wait(0.05)
			v5:SendKeyEvent(false, v93, false, game)
			v86(v92, v93)
			wait(0.1)
		end
	end
end
local v94 = {}
function isMonAlive(p95) --[[ line: 320, name: isMonAlive ]]
	local v96 = workspace:FindFirstChild("Enemies")
	if not v96 then
		return false
	end
	for _, v97 in ipairs(v96:GetChildren()) do
		if v97.Name == p95 and v97:FindFirstChild("Humanoid") and v97.Humanoid.Health > 0 and v97:FindFirstChild("HumanoidRootPart") then
			return true
		end
	end
	return false
end
function GetMon(p98) --[[ line: 332, name: GetMon ]]
	local v99 = workspace:FindFirstChild("Enemies")
	if not v99 then
		return nil
	end
	for _, v100 in ipairs(v99:GetChildren()) do
		if v100.Name == p98 and v100:FindFirstChild("Humanoid") and v100.Humanoid.Health > 0 and v100:FindFirstChild("HumanoidRootPart") then
			return v100
		end
	end
	return nil
end
function BringMob(p101, p102) --[[ line: 344, name: BringMob ]]
	if not _G.BringMobs then
		return
	end
	local v103 = workspace:FindFirstChild("Enemies")
	if not v103 then
		return
	end
	for _, v104 in ipairs(v103:GetChildren()) do
		if v104.Name == p101 and v104:FindFirstChild("Humanoid") and v104.Humanoid.Health > 0 and v104:FindFirstChild("HumanoidRootPart") then
			local v105 = v104.HumanoidRootPart
			if (v105.Position - p102.Position).Magnitude <= 350 then
				v105.CanCollide = false
				v105.CFrame = p102 * CFrame.new(math.random(-8, 8), 0, math.random(-8, 8))
			end
		end
	end
end
function Attack(p106) --[[ line: 360, name: Attack ]]
	-- upvalues: (copy) v6, (copy) v5
	local v107 = v6.Character
	if not v107 then
		return
	end
	local v108 = v107:FindFirstChildOfClass("Tool")
	if not v108 then
		return
	end
	if v108:FindFirstChild("LeftClickRemote") then
		v108.LeftClickRemote:FireServer(p106)
	else
		v5:SendMouseButtonEvent(0, 0, 0, true, game, 1)
		wait(0.05)
		v5:SendMouseButtonEvent(0, 0, 0, false, game, 1)
	end
end
function _G.Kill(p109, p110) --[[ line: 376, name: Kill ]]
	-- upvalues: (copy) v15
	while isMonAlive(p109) and (not p110 or p110()) do
		local v111 = GetMon(p109)
		local v112 = v15()
		if v111 and v112 and v111:FindFirstChild("HumanoidRootPart") then
			local v113 = v111.HumanoidRootPart
			local v114 = v113.CFrame * CFrame.new(0, 12, 0)
			t9.TP(v114, 350)
			BringMob(p109, v113.CFrame)
			Attack(v113.Position)
		end
		wait()
	end
	t9.StopTP()
end
local v115 = getrawmetatable(game)
local v116 = v115.__namecall
setreadonly(v115, false)
v115.__namecall = newcclosure(function(p117, ...) --[[ line: 398 ]]
	-- upvalues: (copy) v116
	local v118 = getnamecallmethod()
	if v118 == "FireServer" or v118 == "InvokeServer" then
		local v119 = {
			...
		}
		if _G.AutoFarmFruitMastery and tostring(p117) == "RemoteEvent" then
			local v120 = workspace:FindFirstChild("Enemies")
			if v120 then
				for _, v121 in ipairs(v120:GetChildren()) do
					if v121:FindFirstChild("Humanoid") and v121.Humanoid.Health > 0 and v121:FindFirstChild("HumanoidRootPart") then
						v119[1] = v121.HumanoidRootPart.Position
						break
					end
				end
			end
		end
		if _G.AimbotGun and tostring(p117) == "RemoteEvent" then
			local v122 = workspace:FindFirstChild("Enemies")
			if v122 then
				for _, v123 in ipairs(v122:GetChildren()) do
					if v123:FindFirstChild("Humanoid") and v123.Humanoid.Health > 0 and v123:FindFirstChild("HumanoidRootPart") then
						v119[1] = v123.HumanoidRootPart.Position
						break
					end
				end
			end
		end
		return v116(p117, unpack(v119))
	end
	return v116(p117, ...)
end)
setreadonly(v115, true)
local v124 = loadstring(game:HttpGet("https://raw.githubusercontent.com/tlredz/Library/refs/heads/main/redzLibV5.lua"))()
local v125 = v124:MakeWindow({
	Title = HUB_NAME,
	SubTitle = "Blox Fruit | Black & White Edition",
	SaveFolder = "LokiHub_AceDev_Config"
})
local v126 = v124:MakeTab({
	Title = "Info And Status",
	Icon = HUB_ICON
})
local v127 = v124:MakeTab({
	Title = "Farming",
	Icon = HUB_ICON
})
local v128 = v124:MakeTab({
	Title = "Setting",
	Icon = HUB_ICON
})
local v129 = v124:MakeTab({
	Title = "Stats And Esp",
	Icon = HUB_ICON
})
local v130 = v124:MakeTab({
	Title = "Fishing",
	Icon = HUB_ICON
})
local v131 = v124:MakeTab({
	Title = "Quests",
	Icon = HUB_ICON
})
local v132 = v124:MakeTab({
	Title = "Race",
	Icon = HUB_ICON
})
local v133 = v124:MakeTab({
	Title = "Prehistoric",
	Icon = HUB_ICON
})
local v134 = v124:MakeTab({
	Title = "Combat",
	Icon = HUB_ICON
})
local v135 = v124:MakeTab({
	Title = "Travel",
	Icon = HUB_ICON
})
local v136 = v124:MakeTab({
	Title = "Shop",
	Icon = HUB_ICON
})
local v137 = v124:MakeTab({
	Title = "Misc",
	Icon = HUB_ICON
})
task.spawn(function()
	task.wait(0.5)
	local coreGui = game:GetService("CoreGui")
	local playerGui = v6:FindFirstChildOfClass("PlayerGui")
	for _, container in ipairs({ coreGui, playerGui }) do
		if container then
			for _, gui in ipairs(container:GetChildren()) do
				if gui:IsA("ScreenGui") and (string.find(string.lower(gui.Name), "redz") or string.find(string.lower(gui.Name), "loki") or string.find(string.lower(gui.Name), "banana")) then
					applyBlackWhiteTheme(gui)
				end
			end
		end
	end
end)
local v138 = v126:AddSection({
	Name = "Server & World Info"
})
local v139 = v126:AddLabel("Time Now : Loading...")
local v140 = v126:AddLabel("Server Time : Loading...")
local v141 = v126:AddLabel("Mirage Island : Checking...")
local v142 = v126:AddLabel("Kitsune Island : Checking...")
local v143 = v126:AddLabel("Prehistoric Island : Checking...")
local v144 = v126:AddLabel("Frozen Dimension : Checking...")
local v145 = v126:AddLabel("Cake Prince Status : Checking...")
local v146 = v126:AddLabel("Dough King Status : Checking...")
local v147 = v126:AddLabel("Rip Indra Status : Checking...")
local v148 = v126:AddLabel("Moon Phase : Checking...")
local v149 = v126:AddLabel("Legendary Sword : Checking...")
spawn(function() --[[ line: 472 ]]
	-- upvalues: (copy) v139, (copy) v140, (copy) v141, (copy) v142, (copy) v143, (copy) v144, (copy) v145, (copy) v146, (copy) v147, (copy) v148, (copy) v149, (copy) v1
	while wait(1) do
		local v150 = os.date("%H:%M:%S")
		v139:Set("Time Now : " .. v150)
		local v151 = math.floor(workspace.DistributedGameTime)
		local v152 = math.floor(v151 / 3600)
		local v153 = math.floor(v151 % 3600 / 60)
		local v154 = v151 % 60
		v140:Set(string.format("Server Time : %02d:%02d:%02d", v152, v153, v154))
		local v155 = workspace:FindFirstChild("Map")
		if v155 then
			local v156 = v155:FindFirstChild("Mirage Island") and "Spawned" or "Not Spawned"
			v141:Set("Mirage Island : " .. v156)
			local v157 = v155:FindFirstChild("Kitsune Island") and "Spawned" or "Not Spawned"
			v142:Set("Kitsune Island : " .. v157)
			local v158 = v155:FindFirstChild("Prehistoric Island") and "Spawned" or "Not Spawned"
			v143:Set("Prehistoric Island : " .. v158)
			local v159 = v155:FindFirstChild("Frozen Dimension") and "Spawned" or "Not Spawned"
			v144:Set("Frozen Dimension : " .. v159)
		end
		local v160 = workspace:FindFirstChild("Enemies")
		local v161 = false
		local v162 = false
		local v163 = false
		if v160 then
			for _, v164 in ipairs(v160:GetChildren()) do
				if v164.Name == "Cake Prince" and v164:FindFirstChild("Humanoid") and v164.Humanoid.Health > 0 then
					v161 = true
				elseif v164.Name == "Dough King" and v164:FindFirstChild("Humanoid") and v164.Humanoid.Health > 0 then
					v162 = true
				elseif (v164.Name == "rip_indra" or v164.Name == "rip_indra True Form") and v164:FindFirstChild("Humanoid") and v164.Humanoid.Health > 0 then
					v163 = true
				end
			end
		end
		v145:Set("Cake Prince Status : " .. (v161 and "Alive" or "Not Spawned"))
		v146:Set("Dough King Status : " .. (v162 and "Alive" or "Not Spawned"))
		v147:Set("Rip Indra Status : " .. (v163 and "Alive" or "Not Spawned"))
		local v165 = game:GetService("Lighting")
		local v166 = "Normal"
		if v165 and v165:FindFirstChild("Sky") then
			local v167 = tostring(v165.Sky.MoonTextureId)
			if v167:find("9709149431") then
				v166 = "Full Moon"
			elseif v167:find("9709143733") then
				v166 = "Next Night Full Moon"
			end
		end
		v148:Set("Moon Phase : " .. v166)
		local v168 = "None"
		local v169, v170 = pcall(function() --[[ line: 526 ]]
			-- upvalues: (ref) v1
			return v1.Remotes.CommF_:InvokeServer("LegendarySwordDealer", "1")
		end)
		if v169 and v170 and type(v170) == "string" then
			v168 = v170
		end
		v149:Set("Legendary Sword : " .. v168)
	end
end)
local v171 = v127:AddSection({
	Name = "Main Farming"
})
local v172 = {
	"Melee",
	"Defense",
	"Sword",
	"Gun",
	"Demon Fruit"
}
local v173 = "Melee"
v127:AddDropdown({
	Name = "Select Weapon",
	Options = v172,
	Default = "Melee",
	Callback = function(p174) --[[ line: 547 ]]
		-- upvalues: (ref) v173
		v173 = p174
	end
})
local v175 = false
v127:AddToggle({
	Name = "Auto Farm Level",
	Default = false,
	Callback = function(p176) --[[ line: 553 ]]
		-- upvalues: (ref) v175, (ref) v173, (copy) v6, (copy) v1, (copy) v15
		v175 = p176
		if v175 then
			spawn(function() --[[ line: 556 ]]
				-- upvalues: (ref) v175, (ref) v173, (ref) v6, (ref) v1, (ref) v15
				while v175 do
					pcall(function() --[[ line: 558 ]]
						-- upvalues: (ref) v173, (ref) v6, (ref) v1, (ref) v15
						EquipWeapon(v173)
						local v177 = v6.Data.Level.Value
						local v178 = nil
						if v177 <= 9 then
							v178 = {
								"Bandit",
								"BanditQuest1",
								1,
								CFrame.new(1059, 15, 1550)
							}
						elseif v177 <= 14 then
							v178 = {
								"Monkey",
								"JungleQuest",
								1,
								CFrame.new(-1601, 36, 153)
							}
						elseif v177 <= 29 then
							v178 = {
								"Gorilla",
								"JungleQuest",
								2,
								CFrame.new(-1142, 40, -515)
							}
						elseif v177 <= 39 then
							v178 = {
								"Pirate",
								"BuggyQuest1",
								1,
								CFrame.new(-1140, 4, 3827)
							}
						elseif v177 <= 59 then
							v178 = {
								"Brute",
								"BuggyQuest1",
								2,
								CFrame.new(-1140, 14, 4322)
							}
						elseif v177 <= 74 then
							v178 = {
								"Desert Bandit",
								"DesertQuest",
								1,
								CFrame.new(896, 6, 4388)
							}
						elseif v177 <= 89 then
							v178 = {
								"Desert Officer",
								"DesertQuest",
								2,
								CFrame.new(1572, 10, 4373)
							}
						elseif v177 <= 99 then
							v178 = {
								"Snow Bandit",
								"SnowQuest",
								1,
								CFrame.new(1389, 87, -1298)
							}
						elseif v177 <= 119 then
							v178 = {
								"Snowman",
								"SnowQuest",
								2,
								CFrame.new(1389, 105, -1448)
							}
						elseif v177 <= 149 then
							v178 = {
								"Chief Petty Officer",
								"MarineQuest2",
								1,
								CFrame.new(-4785, 20, 4291)
							}
						elseif v177 <= 174 then
							v178 = {
								"Sky Bandit",
								"SkyQuest",
								1,
								CFrame.new(-4970, 278, -2622)
							}
						elseif v177 <= 189 then
							v178 = {
								"Dark Master",
								"SkyQuest",
								2,
								CFrame.new(-5259, 391, -2229)
							}
						elseif v177 <= 209 then
							v178 = {
								"Prisoner",
								"PrisonerQuest",
								1,
								CFrame.new(4875, 5, 736)
							}
						elseif v177 <= 249 then
							v178 = {
								"Dangerous Prisoner",
								"PrisonerQuest",
								2,
								CFrame.new(5654, 19, 639)
							}
						elseif v177 <= 274 then
							v178 = {
								"Toga Warrior",
								"ColosseumQuest",
								1,
								CFrame.new(-1820, 51, -2740)
							}
						elseif v177 <= 299 then
							v178 = {
								"Gladiator",
								"ColosseumQuest",
								2,
								CFrame.new(-1267, 7, -2984)
							}
						elseif v177 <= 324 then
							v178 = {
								"Military Soldier",
								"MagmaQuest",
								1,
								CFrame.new(-5411, 11, 8454)
							}
						elseif v177 <= 374 then
							v178 = {
								"Military Spy",
								"MagmaQuest",
								2,
								CFrame.new(-5802, 86, 8828)
							}
						elseif v177 <= 399 then
							v178 = {
								"Fishman Warrior",
								"FishmanQuest",
								1,
								CFrame.new(61122, 18, 1569)
							}
						elseif v177 <= 449 then
							v178 = {
								"Fishman Commando",
								"FishmanQuest",
								2,
								CFrame.new(61866, 54, 1655)
							}
						elseif v177 <= 474 then
							v178 = {
								"God\226\128\153s Guard",
								"SkyExp1Quest",
								1,
								CFrame.new(-4721, 845, -1953)
							}
						elseif v177 <= 524 then
							v178 = {
								"Shanda",
								"SkyExp1Quest",
								2,
								CFrame.new(-7678, 5566, -497)
							}
						elseif v177 <= 549 then
							v178 = {
								"Royal Squad",
								"SkyExp2Quest",
								1,
								CFrame.new(-7624, 5605, -1460)
							}
						elseif v177 <= 624 then
							v178 = {
								"Royal Soldier",
								"SkyExp2Quest",
								2,
								CFrame.new(-7836, 5605, -1790)
							}
						elseif v177 <= 649 then
							v178 = {
								"Galley Pirate",
								"FountainQuest",
								1,
								CFrame.new(5551, 78, 4566)
							}
						elseif v177 <= 699 then
							v178 = {
								"Galley Captain",
								"FountainQuest",
								2,
								CFrame.new(5677, 480, 4895)
							}
						elseif v177 <= 724 then
							v178 = {
								"Raider",
								"Area1Quest",
								1,
								CFrame.new(-427, 72, 1836)
							}
						elseif v177 <= 774 then
							v178 = {
								"Mercenary",
								"Area1Quest",
								2,
								CFrame.new(-973, 73, 1416)
							}
						elseif v177 <= 799 then
							v178 = {
								"Swan Pirate",
								"Area2Quest",
								1,
								CFrame.new(970, 142, 1216)
							}
						elseif v177 <= 874 then
							v178 = {
								"Factory Staff",
								"Area2Quest",
								2,
								CFrame.new(395, 73, -448)
							}
						elseif v177 <= 899 then
							v178 = {
								"Marine Lieutenant",
								"MarineQuest3",
								1,
								CFrame.new(-2440, 73, -3217)
							}
						elseif v177 <= 949 then
							v178 = {
								"Marine Captain",
								"MarineQuest3",
								2,
								CFrame.new(-1869, 73, -3331)
							}
						elseif v177 <= 999 then
							v178 = {
								"Zombie",
								"ZombieQuest",
								1,
								CFrame.new(-5657, 78, -928)
							}
						elseif v177 <= 1049 then
							v178 = {
								"Vampire",
								"ZombieQuest",
								2,
								CFrame.new(-6033, 7, -1317)
							}
						elseif v177 <= 1099 then
							v178 = {
								"Snow Trooper",
								"SnowMountainQuest",
								1,
								CFrame.new(549, 401, -5363)
							}
						elseif v177 <= 1199 then
							v178 = {
								"Winter Warrior",
								"SnowMountainQuest",
								2,
								CFrame.new(1142, 430, -5199)
							}
						elseif v177 <= 1249 then
							v178 = {
								"Lab Subordinate",
								"IceSideQuest",
								1,
								CFrame.new(-5782, 42, -4484)
							}
						elseif v177 <= 1299 then
							v178 = {
								"Horned Warrior",
								"IceSideQuest",
								2,
								CFrame.new(-6342, 16, -5753)
							}
						elseif v177 <= 1349 then
							v178 = {
								"Magma Ninja",
								"FireSideQuest",
								1,
								CFrame.new(-5428, 78, -5959)
							}
						elseif v177 <= 1424 then
							v178 = {
								"Lava Pirate",
								"FireSideQuest",
								2,
								CFrame.new(-5249, 42, -6658)
							}
						elseif v177 <= 1449 then
							v178 = {
								"Ship Deckhand",
								"ShipQuest1",
								1,
								CFrame.new(1040, 125, 32911)
							}
						elseif v177 <= 1474 then
							v178 = {
								"Ship Engineer",
								"ShipQuest1",
								2,
								CFrame.new(919, 43, 32787)
							}
						elseif v177 <= 1499 then
							v178 = {
								"Ship Steward",
								"ShipQuest2",
								1,
								CFrame.new(919, 141, 33417)
							}
						elseif v177 <= 1574 then
							v178 = {
								"Ship Officer",
								"ShipQuest2",
								2,
								CFrame.new(919, 181, 33320)
							}
						elseif v177 <= 1599 then
							v178 = {
								"Arctic Warrior",
								"FrostQuest",
								1,
								CFrame.new(5667, 28, -6486)
							}
						elseif v177 <= 1699 then
							v178 = {
								"Snow Lurker",
								"FrostQuest",
								2,
								CFrame.new(5528, 57, -6826)
							}
						elseif v177 <= 1724 then
							v178 = {
								"Sea Soldier",
								"ForgottenQuest",
								1,
								CFrame.new(-3054, 236, -10147)
							}
						elseif v177 <= 1774 then
							v178 = {
								"Water Fighter",
								"ForgottenQuest",
								2,
								CFrame.new(-3352, 285, -10526)
							}
						elseif v177 <= 1799 then
							v178 = {
								"Pirate Millionaire",
								"PiratePortQuest",
								1,
								CFrame.new(-290, 42, 5579)
							}
						elseif v177 <= 1824 then
							v178 = {
								"Pistol Billionaire",
								"PiratePortQuest",
								2,
								CFrame.new(-57, 83, 5602)
							}
						elseif v177 <= 1849 then
							v178 = {
								"Dragon Crew Warrior",
								"AmazonQuest",
								1,
								CFrame.new(6301, 104, -1082)
							}
						elseif v177 <= 1899 then
							v178 = {
								"Dragon Crew Archer",
								"AmazonQuest",
								2,
								CFrame.new(6709, 377, -1042)
							}
						elseif v177 <= 1924 then
							v178 = {
								"Female Islander",
								"AmazonQuest2",
								1,
								CFrame.new(468, 22, -6928)
							}
						elseif v177 <= 1974 then
							v178 = {
								"Giant Islander",
								"AmazonQuest2",
								2,
								CFrame.new(1266, 22, -7342)
							}
						elseif v177 <= 1999 then
							v178 = {
								"Marine Commodore",
								"MarineTreeQuest",
								1,
								CFrame.new(2286, 73, -7159)
							}
						elseif v177 <= 2024 then
							v178 = {
								"Marine Rear Admiral",
								"MarineTreeQuest",
								2,
								CFrame.new(3656, 160, -7001)
							}
						elseif v177 <= 2049 then
							v178 = {
								"Fishman Raider",
								"DeepForestQuest",
								1,
								CFrame.new(-10581, 331, -8761)
							}
						elseif v177 <= 2074 then
							v178 = {
								"Fishman Captain",
								"DeepForestQuest",
								2,
								CFrame.new(-10960, 332, -8940)
							}
						elseif v177 <= 2099 then
							v178 = {
								"Forest Pirate",
								"DeepForestQuest2",
								1,
								CFrame.new(-13489, 332, -7925)
							}
						elseif v177 <= 2124 then
							v178 = {
								"Mythological Pirate",
								"DeepForestQuest2",
								2,
								CFrame.new(-13508, 469, -6980)
							}
						elseif v177 <= 2149 then
							v178 = {
								"Jungle Pirate",
								"JungleQuest3",
								1,
								CFrame.new(-11975, 331, -10620)
							}
						elseif v177 <= 2199 then
							v178 = {
								"Musketeer Pirate",
								"JungleQuest3",
								2,
								CFrame.new(-13250, 398, -10426)
							}
						elseif v177 <= 2224 then
							v178 = {
								"Reborn Skeleton",
								"HauntedQuest1",
								1,
								CFrame.new(-8761, 142, 6064)
							}
						elseif v177 <= 2249 then
							v178 = {
								"Living Zombie",
								"HauntedQuest1",
								2,
								CFrame.new(-10144, 138, 5838)
							}
						elseif v177 <= 2274 then
							v178 = {
								"Demonic Soul",
								"HauntedQuest2",
								1,
								CFrame.new(-9505, 172, 6158)
							}
						elseif v177 <= 2299 then
							v178 = {
								"Posessed Mummy",
								"HauntedQuest2",
								2,
								CFrame.new(-9582, 6, 6307)
							}
						elseif v177 <= 2324 then
							v178 = {
								"Peanut Scout",
								"NutsIslandQuest",
								1,
								CFrame.new(-2104, 38, -10194)
							}
						elseif v177 <= 2349 then
							v178 = {
								"Peanut President",
								"NutsIslandQuest",
								2,
								CFrame.new(-2157, 122, -10474)
							}
						elseif v177 <= 2374 then
							v178 = {
								"Ice Cream Chef",
								"IceCreamIslandQuest",
								1,
								CFrame.new(-641, 126, -11833)
							}
						elseif v177 <= 2399 then
							v178 = {
								"Ice Cream Commander",
								"IceCreamIslandQuest",
								2,
								CFrame.new(-745, 184, -12095)
							}
						elseif v177 <= 2424 then
							v178 = {
								"Cookie Crafter",
								"CakeQuest1",
								1,
								CFrame.new(-2374, 37, -12122)
							}
						elseif v177 <= 2449 then
							v178 = {
								"Cake Guard",
								"CakeQuest1",
								2,
								CFrame.new(-1598, 37, -12244)
							}
						elseif v177 <= 2474 then
							v178 = {
								"Baking Staff",
								"CakeQuest2",
								1,
								CFrame.new(-1887, 141, -12915)
							}
						elseif v177 <= 2499 then
							v178 = {
								"Head Baker",
								"CakeQuest2",
								2,
								CFrame.new(-2216, 127, -12839)
							}
						elseif v177 <= 2524 then
							v178 = {
								"Cocoa Warrior",
								"ChocQuest1",
								1,
								CFrame.new(145, 24, -12202)
							}
						elseif v177 <= 2549 then
							v178 = {
								"Chocolate Bar Battler",
								"ChocQuest1",
								2,
								CFrame.new(625, 24, -12500)
							}
						elseif v177 <= 2574 then
							v178 = {
								"Sweet Thief",
								"ChocQuest2",
								1,
								CFrame.new(71, 77, -14059)
							}
						elseif v177 <= 2599 then
							v178 = {
								"Candy Rebel",
								"ChocQuest2",
								2,
								CFrame.new(135, 77, -14402)
							}
						else
							v178 = {
								"Candy Rebel",
								"ChocQuest2",
								2,
								CFrame.new(135, 77, -14402)
							}
						end
						if v178 then
							local v179, v180, v181, v182 = unpack(v178)
							if not v6.PlayerGui.Main.Quest.Visible then
								t9.TP(v182, 350)
								v1.Remotes.CommF_:InvokeServer("StartQuest", v180, v181)
							end
							if isMonAlive(v179) then
								_G.Kill(v179, function() --[[ line: 726 ]]
									-- upvalues: (ref) v175
									return v175
								end)
							else
								t9.TP(v182, 350)
							end
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v183 = false
v127:AddToggle({
	Name = "Auto Farm Nearest",
	Default = false,
	Callback = function(p184) --[[ line: 745 ]]
		-- upvalues: (ref) v183, (ref) v173, (copy) v15
		v183 = p184
		if v183 then
			spawn(function() --[[ line: 748 ]]
				-- upvalues: (ref) v183, (ref) v173, (ref) v15
				while v183 do
					pcall(function() --[[ line: 750 ]]
						-- upvalues: (ref) v173, (ref) v15
						EquipWeapon(v173)
						local v185 = v15()
						local v186 = workspace:FindFirstChild("Enemies")
						if v185 and v186 then
							local v187 = nil
							local v188 = 999999
							for _, v189 in ipairs(v186:GetChildren()) do
								if v189:FindFirstChild("Humanoid") and v189.Humanoid.Health > 0 and v189:FindFirstChild("HumanoidRootPart") then
									local v190 = (v185.Position - v189.HumanoidRootPart.Position).Magnitude
									if v190 < v188 then
										v188 = v190
										v187 = v189
									end
								end
							end
							if v187 then
								_G.Kill(v187.Name, function() --[[ line: 767 ]]
									-- upvalues: (ref) v183
									return v183
								end)
							end
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v191 = false
v127:AddToggle({
	Name = "Auto Factory Raid",
	Default = false,
	Callback = function(p192) --[[ line: 784 ]]
		-- upvalues: (ref) v191, (ref) v173
		v191 = p192
		if v191 then
			spawn(function() --[[ line: 787 ]]
				-- upvalues: (ref) v191, (ref) v173
				while v191 do
					pcall(function() --[[ line: 789 ]]
						-- upvalues: (ref) v173, (ref) v191
						EquipWeapon(v173)
						local v193 = workspace:FindFirstChild("Enemies")
						if v193 then
							for _, v194 in ipairs(v193:GetChildren()) do
								if v194.Name == "Core" and v194:FindFirstChild("Humanoid") and v194.Humanoid.Health > 0 then
									_G.Kill("Core", function() --[[ line: 794 ]]
										-- upvalues: (ref) v191
										return v191
									end)
								end
							end
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v195 = false
v127:AddToggle({
	Name = "Auto Pirate Raid",
	Default = false,
	Callback = function(p196) --[[ line: 811 ]]
		-- upvalues: (ref) v195, (ref) v173
		v195 = p196
		if v195 then
			spawn(function() --[[ line: 814 ]]
				-- upvalues: (ref) v195, (ref) v173
				while v195 do
					pcall(function() --[[ line: 816 ]]
						-- upvalues: (ref) v173, (ref) v195
						EquipWeapon(v173)
						local v197 = workspace:FindFirstChild("Enemies")
						if v197 then
							for _, v198 in ipairs(v197:GetChildren()) do
								if v198:FindFirstChild("Humanoid") and v198.Humanoid.Health > 0 and v198:FindFirstChild("HumanoidRootPart") and (v198.HumanoidRootPart.Position - Vector3.new(-5550, 75, 5500)).Magnitude < 600 then
									_G.Kill(v198.Name, function() --[[ line: 821 ]]
										-- upvalues: (ref) v195
										return v195
									end)
								end
							end
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v199 = false
v127:AddToggle({
	Name = "Auto Farm Ectoplasm",
	Default = false,
	Callback = function(p200) --[[ line: 838 ]]
		-- upvalues: (ref) v199, (ref) v173
		v199 = p199
		v199 = p200
		if v199 then
			spawn(function() --[[ line: 841 ]]
				-- upvalues: (ref) v199, (ref) v173
				while v199 do
					pcall(function() --[[ line: 843 ]]
						-- upvalues: (ref) v173, (ref) v199
						EquipWeapon(v173)
						local v201 = {
							"Reborn Skeleton",
							"Living Zombie",
							"Demonic Soul",
							"Posessed Mummy"
						}
						for _, v202 in ipairs(v201) do
							if isMonAlive(v202) then
								_G.Kill(v202, function() --[[ line: 848 ]]
									-- upvalues: (ref) v199
									return v199
								end)
								break
							end
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v203 = false
v127:AddToggle({
	Name = "Auto Collect Chest",
	Default = false,
	Callback = function(p204) --[[ line: 865 ]]
		-- upvalues: (ref) v203
		v203 = p204
		if v203 then
			spawn(function() --[[ line: 868 ]]
				-- upvalues: (ref) v203
				while v203 do
					pcall(function() --[[ line: 870 ]]
						for _, v205 in ipairs(workspace:GetDescendants()) do
							if v205.Name:find("Chest") and v205:IsA("BasePart") then
								t9.TP(v205.CFrame, 350)
								wait(0.2)
							end
						end
					end)
					wait(0.5)
				end
			end)
		end
	end
})
local v206 = false
v127:AddToggle({
	Name = "Auto Collect Chest + Hop",
	Default = false,
	Callback = function(p207) --[[ line: 889 ]]
		-- upvalues: (ref) v206
		v206 = p207
		if v206 then
			spawn(function() --[[ line: 892 ]]
				-- upvalues: (ref) v206
				while v206 do
					pcall(function() --[[ line: 894 ]]
						local v208 = false
						for _, v209 in ipairs(workspace:GetDescendants()) do
							if v209.Name:find("Chest") and v209:IsA("BasePart") then
								v208 = true
								t9.TP(v209.CFrame, 350)
								wait(0.2)
							end
						end
						if not v208 then
							t9.Hop(" No Chests Found - Hopping...")
						end
					end)
					wait(1)
				end
			end)
		end
	end
})
local v210 = false
v127:AddToggle({
	Name = "Auto Collect Berry",
	Default = false,
	Callback = function(p211) --[[ line: 917 ]]
		-- upvalues: (ref) v210
		v210 = p211
		if v210 then
			spawn(function() --[[ line: 920 ]]
				-- upvalues: (ref) v210
				while v210 do
					pcall(function() --[[ line: 922 ]]
						for _, v212 in ipairs(workspace:GetDescendants()) do
							if v212.Name:find("Berry") and v212:IsA("BasePart") then
								t9.TP(v212.CFrame, 350)
								wait(0.3)
							end
						end
					end)
					wait(0.5)
				end
			end)
		end
	end
})
local v213 = false
v127:AddToggle({
	Name = "Auto Collect Berry + Hop",
	Default = false,
	Callback = function(p214) --[[ line: 941 ]]
		-- upvalues: (ref) v213
		v213 = p214
		if v213 then
			spawn(function() --[[ line: 944 ]]
				-- upvalues: (ref) v213
				while v213 do
					pcall(function() --[[ line: 946 ]]
						local v215 = false
						for _, v216 in ipairs(workspace:GetDescendants()) do
							if v216.Name:find("Berry") and v216:IsA("BasePart") then
								v215 = true
								t9.TP(v216.CFrame, 350)
								wait(0.3)
							end
						end
						if not v215 then
							t9.Hop(" No Berries Found - Hopping...")
						end
					end)
					wait(1)
				end
			end)
		end
	end
})
local v217 = v127:AddSection({
	Name = "Farm Mob"
})
local v218 = {}
if v8 then
	v218 = {
		"Bandit",
		"Monkey",
		"Gorilla",
		"Pirate",
		"Brute",
		"Desert Bandit",
		"Desert Officer",
		"Snow Bandit",
		"Snowman",
		"Chief Petty Officer",
		"Sky Bandit",
		"Dark Master",
		"Prisoner",
		"Dangerous Prisoner",
		"Toga Warrior",
		"Gladiator",
		"Military Soldier",
		"Military Spy",
		"Fishman Warrior",
		"Fishman Commando",
		"God\226\128\153s Guard",
		"Shanda",
		"Royal Squad",
		"Royal Soldier",
		"Galley Pirate",
		"Galley Captain"
	}
elseif v9 then
	v218 = {
		"Raider",
		"Mercenary",
		"Swan Pirate",
		"Factory Staff",
		"Marine Lieutenant",
		"Marine Captain",
		"Zombie",
		"Vampire",
		"Snow Trooper",
		"Winter Warrior",
		"Lab Subordinate",
		"Horned Warrior",
		"Magma Ninja",
		"Lava Pirate",
		"Ship Deckhand",
		"Ship Engineer",
		"Ship Steward",
		"Ship Officer",
		"Arctic Warrior",
		"Snow Lurker",
		"Sea Soldier",
		"Water Fighter"
	}
elseif v10 then
	v218 = {
		"Pirate Millionaire",
		"Pistol Billionaire",
		"Dragon Crew Warrior",
		"Dragon Crew Archer",
		"Female Islander",
		"Giant Islander",
		"Marine Commodore",
		"Marine Rear Admiral",
		"Fishman Raider",
		"Fishman Captain",
		"Forest Pirate",
		"Mythological Pirate",
		"Jungle Pirate",
		"Musketeer Pirate",
		"Reborn Skeleton",
		"Living Zombie",
		"Demonic Soul",
		"Posessed Mummy",
		"Peanut Scout",
		"Peanut President",
		"Ice Cream Chef",
		"Ice Cream Commander",
		"Cookie Crafter",
		"Cake Guard",
		"Baking Staff",
		"Head Baker",
		"Cocoa Warrior",
		"Chocolate Bar Battler",
		"Sweet Thief",
		"Candy Rebel"
	}
end
local v219 = v218[1] or "Bandit"
v127:AddDropdown({
	Name = "Select Mob",
	Options = v218,
	Default = v219,
	Callback = function(p220) --[[ line: 985 ]]
		-- upvalues: (ref) v219
		v219 = p220
	end
})
local v221 = false
v127:AddToggle({
	Name = "Auto Farm Mob",
	Default = false,
	Callback = function(p222) --[[ line: 991 ]]
		-- upvalues: (ref) v221, (ref) v173, (ref) v219
		v221 = p222
		if v221 then
			spawn(function() --[[ line: 994 ]]
				-- upvalues: (ref) v221, (ref) v173, (ref) v219
				while v221 do
					pcall(function() --[[ line: 996 ]]
						-- upvalues: (ref) v173, (ref) v219, (ref) v221
						EquipWeapon(v173)
						if isMonAlive(v219) then
							_G.Kill(v219, function() --[[ line: 999 ]]
								-- upvalues: (ref) v221
								return v221
							end)
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v223 = false
v127:AddToggle({
	Name = "Auto Farm All Island",
	Default = false,
	Callback = function(p224) --[[ line: 1015 ]]
		-- upvalues: (ref) v223, (ref) v173, (ref) v218
		v223 = p224
		if v223 then
			spawn(function() --[[ line: 1018 ]]
				-- upvalues: (ref) v223, (ref) v173, (ref) v218
				while v223 do
					pcall(function() --[[ line: 1020 ]]
						-- upvalues: (ref) v173, (ref) v218, (ref) v223
						EquipWeapon(v173)
						for _, v225 in ipairs(v218) do
							if not v223 then
								break
							end
							if isMonAlive(v225) then
								_G.Kill(v225, function() --[[ line: 1026 ]]
									-- upvalues: (ref) v223
									return v223
								end)
							end
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v226 = v127:AddSection({
	Name = "Farm Boss & Raid"
})
local v227 = false
v127:AddToggle({
	Name = "Auto Elite Hunter",
	Default = false,
	Callback = function(p228) --[[ line: 1044 ]]
		-- upvalues: (ref) v227, (ref) v173, (copy) v1
		v227 = p228
		if v227 then
			spawn(function() --[[ line: 1047 ]]
				-- upvalues: (ref) v227, (ref) v173, (ref) v1
				while v227 do
					pcall(function() --[[ line: 1049 ]]
						-- upvalues: (ref) v173, (ref) v1, (ref) v227
						EquipWeapon(v173)
						local v229 = {
							"Diablo",
							"Deandre",
							"Urban"
						}
						local v230 = nil
						for _, v231 in ipairs(v229) do
							if isMonAlive(v231) then
								v230 = v231
								break
							end
						end
						if v230 then
							_G.Kill(v230, function() --[[ line: 1059 ]]
								-- upvalues: (ref) v227
								return v227
							end)
						else
							v1.Remotes.CommF_:InvokeServer("EliteHunter")
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v232 = false
v127:AddToggle({
	Name = "Auto Rip Indra",
	Default = false,
	Callback = function(p233) --[[ line: 1076 ]]
		-- upvalues: (ref) v232, (ref) v173
		v232 = p233
		if v232 then
			spawn(function() --[[ line: 1079 ]]
				-- upvalues: (ref) v232, (ref) v173
				while v232 do
					pcall(function() --[[ line: 1081 ]]
						-- upvalues: (ref) v173, (ref) v232
						EquipWeapon(v173)
						if isMonAlive("rip_indra True Form") then
							_G.Kill("rip_indra True Form", function() --[[ line: 1084 ]]
								-- upvalues: (ref) v232
								return v232
							end)
						elseif isMonAlive("rip_indra") then
							_G.Kill("rip_indra", function() --[[ line: 1088 ]]
								-- upvalues: (ref) v232
								return v232
							end)
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v234 = false
v127:AddToggle({
	Name = "Auto Cake Prince",
	Default = false,
	Callback = function(p235) --[[ line: 1105 ]]
		-- upvalues: (ref) v234, (ref) v173
		v234 = p235
		if v234 then
			spawn(function() --[[ line: 1108 ]]
				-- upvalues: (ref) v234, (ref) v173
				while v234 do
					pcall(function() --[[ line: 1110 ]]
						-- upvalues: (ref) v173, (ref) v234
						EquipWeapon(v173)
						if isMonAlive("Cake Prince") then
							_G.Kill("Cake Prince", function() --[[ line: 1113 ]]
								-- upvalues: (ref) v234
								return v234
							end)
						else
							local v236 = {
								"Cookie Crafter",
								"Cake Guard",
								"Baking Staff",
								"Head Baker"
							}
							for _, v237 in ipairs(v236) do
								if isMonAlive(v237) then
									_G.Kill(v237, function() --[[ line: 1119 ]]
										-- upvalues: (ref) v234
										return v234
									end)
									break
								end
							end
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v238 = false
v127:AddToggle({
	Name = "Auto Dough King",
	Default = false,
	Callback = function(p239) --[[ line: 1136 ]]
		-- upvalues: (ref) v238, (ref) v173
		v238 = p239
		if v238 then
			spawn(function() --[[ line: 1139 ]]
				-- upvalues: (ref) v238, (ref) v173
				while v238 do
					pcall(function() --[[ line: 1141 ]]
						-- upvalues: (ref) v173, (ref) v238
						EquipWeapon(v173)
						if isMonAlive("Dough King") then
							_G.Kill("Dough King", function() --[[ line: 1144 ]]
								-- upvalues: (ref) v238
								return v238
							end)
						else
							local v240 = {
								"Cookie Crafter",
								"Cake Guard",
								"Baking Staff",
								"Head Baker"
							}
							for _, v241 in ipairs(v240) do
								if isMonAlive(v241) then
									_G.Kill(v241, function() --[[ line: 1150 ]]
										-- upvalues: (ref) v238
										return v238
									end)
									break
								end
							end
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v242 = false
v127:AddToggle({
	Name = "Auto Farm Bone",
	Default = false,
	Callback = function(p243) --[[ line: 1167 ]]
		-- upvalues: (ref) v242, (ref) v173
		v242 = p243
		if v242 then
			spawn(function() --[[ line: 1170 ]]
				-- upvalues: (ref) v242, (ref) v173
				while v242 do
					pcall(function() --[[ line: 1172 ]]
						-- upvalues: (ref) v173, (ref) v242
						EquipWeapon(v173)
						local v244 = {
							"Reborn Skeleton",
							"Living Zombie",
							"Demonic Soul",
							"Posessed Mummy"
						}
						for _, v245 in ipairs(v244) do
							if isMonAlive(v245) then
								_G.Kill(v245, function() --[[ line: 1177 ]]
									-- upvalues: (ref) v242
									return v242
								end)
								break
							end
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v246 = false
v127:AddToggle({
	Name = "Auto Soul Reaper",
	Default = false,
	Callback = function(p247) --[[ line: 1194 ]]
		-- upvalues: (ref) v246, (ref) v173, (copy) v1
		v246 = p247
		if v246 then
			spawn(function() --[[ line: 1197 ]]
				-- upvalues: (ref) v246, (ref) v173, (ref) v1
				while v246 do
					pcall(function() --[[ line: 1199 ]]
						-- upvalues: (ref) v173, (ref) v1, (ref) v246
						EquipWeapon(v173)
						if isMonAlive("Soul Reaper") then
							_G.Kill("Soul Reaper", function() --[[ line: 1202 ]]
								-- upvalues: (ref) v246
								return v246
							end)
						else
							v1.Remotes.CommF_:InvokeServer("Bones", "Buy", 1, 1)
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v248 = false
v127:AddToggle({
	Name = "Auto Tyrant of the Skies",
	Default = false,
	Callback = function(p249) --[[ line: 1218 ]]
		-- upvalues: (ref) v248, (ref) v173
		v248 = p249
		if v248 then
			spawn(function() --[[ line: 1221 ]]
				-- upvalues: (ref) v248, (ref) v173
				while v248 do
					pcall(function() --[[ line: 1223 ]]
						-- upvalues: (ref) v173, (ref) v248
						EquipWeapon(v173)
						if isMonAlive("Tyrant of the Skies") then
							_G.Kill("Tyrant of the Skies", function() --[[ line: 1226 ]]
								-- upvalues: (ref) v248
								return v248
							end)
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v250 = v127:AddSection({
	Name = "Material & Boss Farming"
})
local v251 = v12[1] or "Scrap Metal"
v127:AddDropdown({
	Name = "Select Material",
	Options = v12,
	Default = v251,
	Callback = function(p252) --[[ line: 1244 ]]
		-- upvalues: (ref) v251
		v251 = p252
	end
})
local v253 = false
v127:AddToggle({
	Name = "Auto Farm Material",
	Default = false,
	Callback = function(p254) --[[ line: 1250 ]]
		-- upvalues: (ref) v253, (ref) v173, (ref) v251, (ref) v218
		v253 = p254
		if v253 then
			spawn(function() --[[ line: 1253 ]]
				-- upvalues: (ref) v253, (ref) v173, (ref) v251, (ref) v218
				while v253 do
					pcall(function() --[[ line: 1255 ]]
						-- upvalues: (ref) v173, (ref) v251, (ref) v218, (ref) v253
						EquipWeapon(v173)
						local v255 = {
							["Scrap Metal"] = {
								"Brute",
								"Factory Staff"
							},
							["Leather"] = {
								"Brute",
								"Pirate Millionaire"
							},
							["Magma Ore"] = {
								"Military Soldier",
								"Magma Ninja"
							},
							["Fish Tail"] = {
								"Fishman Warrior",
								"Fishman Raider"
							},
							["Angel Wings"] = {
								"God\226\128\153s Guard",
								"Shanda"
							},
							["Radioactive Material"] = {
								"Factory Staff"
							},
							["Mystic Droplet"] = {
								"Water Fighter"
							},
							["Vampire Fang"] = {
								"Vampire"
							},
							["Conjured Cocoa"] = {
								"Cocoa Warrior",
								"Chocolate Bar Battler"
							},
							["Dragon Scale"] = {
								"Dragon Crew Warrior",
								"Dragon Crew Archer"
							},
							["Gunpowder"] = {
								"Pistol Billionaire"
							},
							["Mini Tusk"] = {
								"Mythological Pirate"
							},
							["Demonic Wisp"] = {
								"Demonic Soul"
							}
						}
						local v256 = v255[v251]
						if v256 then
							for _, v257 in ipairs(v256) do
								if isMonAlive(v257) then
									_G.Kill(v257, function() --[[ line: 1274 ]]
										-- upvalues: (ref) v253
										return v253
									end)
									break
								end
							end
						else
							for _, v258 in ipairs(v218) do
								if isMonAlive(v258) then
									_G.Kill(v258, function() --[[ line: 1281 ]]
										-- upvalues: (ref) v253
										return v253
									end)
									break
								end
							end
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v259 = v11[1] or "Diamond"
v127:AddDropdown({
	Name = "Select Boss",
	Options = v11,
	Default = v259,
	Callback = function(p260) --[[ line: 1299 ]]
		-- upvalues: (ref) v259
		v259 = p260
	end
})
local v261 = false
v127:AddToggle({
	Name = "Auto Farm Boss",
	Default = false,
	Callback = function(p262) --[[ line: 1305 ]]
		-- upvalues: (ref) v261, (ref) v173, (ref) v259
		v261 = p262
		if v261 then
			spawn(function() --[[ line: 1308 ]]
				-- upvalues: (ref) v261, (ref) v173, (ref) v259
				while v261 do
					pcall(function() --[[ line: 1310 ]]
						-- upvalues: (ref) v173, (ref) v259, (ref) v261
						EquipWeapon(v173)
						if isMonAlive(v259) then
							_G.Kill(v259, function() --[[ line: 1313 ]]
								-- upvalues: (ref) v261
								return v261
							end)
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v263 = false
v127:AddToggle({
	Name = "Auto Farm All Boss",
	Default = false,
	Callback = function(p264) --[[ line: 1329 ]]
		-- upvalues: (ref) v263, (ref) v173, (copy) v11
		v263 = p264
		if v263 then
			spawn(function() --[[ line: 1332 ]]
				-- upvalues: (ref) v263, (ref) v173, (ref) v11
				while v263 do
					pcall(function() --[[ line: 1334 ]]
						-- upvalues: (ref) v173, (ref) v11, (ref) v263
						EquipWeapon(v173)
						for _, v265 in ipairs(v11) do
							if not v263 then
								break
							end
							if isMonAlive(v265) then
								_G.Kill(v265, function() --[[ line: 1340 ]]
									-- upvalues: (ref) v263
									return v263
								end)
							end
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v266 = v127:AddSection({
	Name = "Mastery Farming"
})
local v267 = false
v127:AddToggle({
	Name = "Auto Farm Fruit Mastery",
	Default = false,
	Callback = function(p268) --[[ line: 1358 ]]
		-- upvalues: (ref) v267, (ref) v218
		v267 = p268
		_G.AutoFarmFruitMastery = p268
		if v267 then
			spawn(function() --[[ line: 1362 ]]
				-- upvalues: (ref) v267, (ref) v218
				while v267 do
					pcall(function() --[[ line: 1364 ]]
						-- upvalues: (ref) v218, (ref) v267
						EquipWeapon("Blox Fruit")
						for _, v269 in ipairs(v218) do
							if isMonAlive(v269) then
								_G.Kill(v269, function() --[[ line: 1368 ]]
									-- upvalues: (ref) v267
									return v267
								end)
								break
							end
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v270 = false
v127:AddToggle({
	Name = "Auto Farm Gun Mastery",
	Default = false,
	Callback = function(p271) --[[ line: 1386 ]]
		-- upvalues: (ref) v270, (ref) v218
		v270 = p271
		_G.AimbotGun = p271
		if v270 then
			spawn(function() --[[ line: 1390 ]]
				-- upvalues: (ref) v270, (ref) v218
				while v270 do
					pcall(function() --[[ line: 1392 ]]
						-- upvalues: (ref) v218, (ref) v270
						EquipWeapon("Gun")
						for _, v272 in ipairs(v218) do
							if isMonAlive(v272) then
								_G.Kill(v272, function() --[[ line: 1396 ]]
									-- upvalues: (ref) v270
									return v270
								end)
								break
							end
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v273 = false
v127:AddToggle({
	Name = "Auto Farm Sword Mastery",
	Default = false,
	Callback = function(p274) --[[ line: 1414 ]]
		-- upvalues: (ref) v273, (ref) v218
		v273 = p274
		if v273 then
			spawn(function() --[[ line: 1417 ]]
				-- upvalues: (ref) v273, (ref) v218
				while v273 do
					pcall(function() --[[ line: 1419 ]]
						-- upvalues: (ref) v218, (ref) v273
						EquipWeapon("Sword")
						for _, v275 in ipairs(v218) do
							if isMonAlive(v275) then
								_G.Kill(v275, function() --[[ line: 1423 ]]
									-- upvalues: (ref) v273
									return v273
								end)
								break
							end
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v276 = v127:AddSection({
	Name = "Update 30"
})
local v277 = false
v127:AddToggle({
	Name = "Auto Farm Magnet Token",
	Default = false,
	Callback = function(p278) --[[ line: 1441 ]]
		-- upvalues: (ref) v277, (ref) v173, (ref) v218
		v277 = p278
		if v277 then
			spawn(function() --[[ line: 1444 ]]
				-- upvalues: (ref) v277, (ref) v173, (ref) v218
				while v277 do
					pcall(function() --[[ line: 1446 ]]
						-- upvalues: (ref) v173, (ref) v218, (ref) v277
						EquipWeapon(v173)
						for _, v279 in ipairs(v218) do
							if isMonAlive(v279) then
								_G.Kill(v279, function() --[[ line: 1450 ]]
									-- upvalues: (ref) v277
									return v277
								end)
								break
							end
						end
					end)
					wait()
				end
			end)
		end
	end
})
local v280 = v128:AddSection({
	Name = "Combat & Movement"
})
_G.FastAttack = false
v128:AddToggle({
	Name = "Fast Attack",
	Default = false,
	Callback = function(p281) --[[ line: 1468 ]]
		_G.FastAttack = p281
		if p281 then
			spawn(function() --[[ line: 1471 ]]
				while _G.FastAttack do
					pcall(function() --[[ line: 1473 ]]
						local v282 = game.Players.LocalPlayer.Character
						if v282 then
							local v283 = v282:FindFirstChildOfClass("Tool")
							if v283 and v283:FindFirstChild("LeftClickRemote") then
								v283.LeftClickRemote:FireServer(Vector3.new(0, 0, 0))
							end
						end
					end)
					wait(0.05)
				end
			end)
		end
	end
})
_G.BringMobs = false
v128:AddToggle({
	Name = "Bring Mobs",
	Default = false,
	Callback = function(p284) --[[ line: 1492 ]]
		_G.BringMobs = p284
	end
})
local v285 = 300
v128:AddSlider({
	Name = "Auto Hop Delay (Sec)",
	Min = 60,
	Max = 1800,
	Default = 300,
	Callback = function(p286) --[[ line: 1501 ]]
		-- upvalues: (ref) v285
		v285 = p286
	end
})
local v287 = false
v128:AddToggle({
	Name = "Auto Hop",
	Default = false,
	Callback = function(p288) --[[ line: 1507 ]]
		-- upvalues: (ref) v287, (ref) v285
		v287 = p288
		if v287 then
			spawn(function() --[[ line: 1510 ]]
				-- upvalues: (ref) v287, (ref) v285
				local v289 = tick()
				while v287 do
					if v285 <= tick() - v289 then
						t9.Hop(" Auto Hop Timer Reached...")
						break
					end
					wait(1)
				end
			end)
		end
	end
})
local v290 = v128:AddSection({
	Name = "Haki & Race"
})
local v291 = false
v128:AddToggle({
	Name = "Auto Buso",
	Default = false,
	Callback = function(p292) --[[ line: 1528 ]]
		-- upvalues: (ref) v291, (copy) v6, (copy) v1
		v291 = p292
		if v291 then
			spawn(function() --[[ line: 1531 ]]
				-- upvalues: (ref) v291, (ref) v6, (ref) v1
				while v291 do
					pcall(function() --[[ line: 1533 ]]
						-- upvalues: (ref) v6, (ref) v1
						if v6.Character and not v6.Character:FindFirstChild("HasBuso") then
							v1.Remotes.CommF_:InvokeServer("Buso")
						end
					end)
					wait(2)
				end
			end)
		end
	end
})
local v293 = false
v128:AddToggle({
	Name = "Auto Observation",
	Default = false,
	Callback = function(p294) --[[ line: 1547 ]]
		-- upvalues: (ref) v293, (copy) v1
		v293 = p294
		if v293 then
			spawn(function() --[[ line: 1550 ]]
				-- upvalues: (ref) v293, (ref) v1
				while v293 do
					pcall(function() --[[ line: 1552 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommE_:FireServer("Ken", true)
					end)
					wait(5)
				end
			end)
		end
	end
})
local v295 = false
v128:AddToggle({
	Name = "Auto Race V3",
	Default = false,
	Callback = function(p296) --[[ line: 1565 ]]
		-- upvalues: (ref) v295, (copy) v1
		v295 = p296
		if v295 then
			spawn(function() --[[ line: 1568 ]]
				-- upvalues: (ref) v295, (ref) v1
				while v295 do
					pcall(function() --[[ line: 1570 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommE_:FireServer("ActivateAbility")
					end)
					wait(3)
				end
			end)
		end
	end
})
local v297 = false
v128:AddToggle({
	Name = "Auto Race V4",
	Default = false,
	Callback = function(p298) --[[ line: 1583 ]]
		-- upvalues: (ref) v297, (copy) v5
		v297 = p298
		if v297 then
			spawn(function() --[[ line: 1586 ]]
				-- upvalues: (ref) v297, (ref) v5
				while v297 do
					pcall(function() --[[ line: 1588 ]]
						-- upvalues: (ref) v5
						v5:SendKeyEvent(true, Enum.KeyCode.T, false, game)
						wait(0.1)
						v5:SendKeyEvent(false, Enum.KeyCode.T, false, game)
					end)
					wait(5)
				end
			end)
		end
	end
})
local v299 = v128:AddSection({
	Name = "Protection & Performance"
})
local v300 = false
v128:AddToggle({
	Name = "Safe Mode",
	Default = false,
	Callback = function(p301) --[[ line: 1606 ]]
		-- upvalues: (ref) v300, (copy) v17
		v300 = p301
		if v300 then
			spawn(function() --[[ line: 1609 ]]
				-- upvalues: (ref) v300, (ref) v17
				while v300 do
					pcall(function() --[[ line: 1611 ]]
						-- upvalues: (ref) v17
						local v302 = v17()
						if v302 and v302.Health < v302.MaxHealth * 0.3 then
							t9.TP(CFrame.new(0, 5000, 0), 350)
							wait(3)
						end
					end)
					wait(0.5)
				end
			end)
		end
	end
})
local v303 = false
v128:AddToggle({
	Name = "Remove VFX",
	Default = false,
	Callback = function(p304) --[[ line: 1628 ]]
		-- upvalues: (ref) v303
		v303 = p304
		if v303 then
			for _, v305 in ipairs(workspace:GetDescendants()) do
				if v305:IsA("ParticleEmitter") or v305:IsA("Trail") or v305:IsA("Beam") or v305:IsA("Explosion") then
					v305.Enabled = false
				end
			end
		end
	end
})
local v306 = false
v128:AddToggle({
	Name = "Anti AFK",
	Default = false,
	Callback = function(p307) --[[ line: 1642 ]]
		-- upvalues: (ref) v306, (copy) v6
		v306 = p307
		if v306 then
			v6.Idled:Connect(function() --[[ line: 1645 ]]
				-- upvalues: (ref) v306
				if v306 then
					game:GetService("VirtualUser"):Button2Down(Vector2.new(0, 0), workspace.CurrentCamera.CFrame)
					wait(1)
					game:GetService("VirtualUser"):Button2Up(Vector2.new(0, 0), workspace.CurrentCamera.CFrame)
				end
			end)
		end
	end
})
local v308 = ""
v128:AddTextbox({
	Name = "Admin List (Comma Separated)",
	Default = "",
	Callback = function(p309) --[[ line: 1660 ]]
		-- upvalues: (ref) v308
		v308 = p309
	end
})
local v310 = false
v128:AddToggle({
	Name = "Auto Hop If Admin Join",
	Default = false,
	Callback = function(p311) --[[ line: 1666 ]]
		-- upvalues: (ref) v310, (ref) v308
		v310 = p311
		if v310 then
			game.Players.PlayerAdded:Connect(function(p312) --[[ line: 1669 ]]
				-- upvalues: (ref) v310, (ref) v308
				if v310 and v308 ~= "" then
					for v313 in string.gmatch(v308, "[^,]+") do
						v313 = v313:match("^%s*(.-)%s*$")
						if p312.Name == v313 or p312.DisplayName == v313 then
							t9.Hop(" Admin Detected: " .. p312.Name .. " - Hopping...")
						end
					end
				end
			end)
		end
	end
})
local v314 = false
v128:AddToggle({
	Name = "No Clip",
	Default = false,
	Callback = function(p315) --[[ line: 1685 ]]
		-- upvalues: (ref) v314, (copy) v3, (copy) v6
		v314 = p315
		if v314 then
			v3.Stepped:Connect(function() --[[ line: 1688 ]]
				-- upvalues: (ref) v314, (ref) v6
				if v314 and v6.Character then
					for _, v316 in ipairs(v6.Character:GetDescendants()) do
						if v316:IsA("BasePart") then
							v316.CanCollide = false
						end
					end
				end
			end)
		end
	end
})
local v317 = v129:AddSection({
	Name = "Auto Stats"
})
local v318 = {
	"Melee",
	"Defense",
	"Sword",
	"Gun",
	"Demon Fruit"
}
local v319 = "Melee"
v129:AddDropdown({
	Name = "Select Stat",
	Options = v318,
	Default = "Melee",
	Callback = function(p320) --[[ line: 1709 ]]
		-- upvalues: (ref) v319
		v319 = p320
	end
})
local v321 = 1
v129:AddSlider({
	Name = "Stat Point Amount",
	Min = 1,
	Max = 100,
	Default = 1,
	Callback = function(p322) --[[ line: 1718 ]]
		-- upvalues: (ref) v321
		v321 = p322
	end
})
local v323 = false
v129:AddToggle({
	Name = "Auto Add Stats",
	Default = false,
	Callback = function(p324) --[[ line: 1724 ]]
		-- upvalues: (ref) v323, (ref) v319, (ref) v321, (copy) v1
		v323 = p324
		if v323 then
			spawn(function() --[[ line: 1727 ]]
				-- upvalues: (ref) v323, (ref) v319, (ref) v321, (ref) v1
				while v323 do
					pcall(function() --[[ line: 1729 ]]
						-- upvalues: (ref) v319, (ref) v321, (ref) v1
						local v325 = {
							["Melee"] = "Melee",
							["Defense"] = "Defense",
							["Sword"] = "Sword",
							["Gun"] = "Gun",
							["Demon Fruit"] = "Demon Fruit"
						}
						v1.Remotes.CommF_:InvokeServer("AddPoint", v325[v319], v321)
					end)
					wait(0.5)
				end
			end)
		end
	end
})
local v326 = v130:AddSection({
	Name = "Fishing System"
})
local v327 = false
v130:AddToggle({
	Name = "Auto Fish",
	Default = false,
	Callback = function(p328) --[[ line: 1747 ]]
		-- upvalues: (ref) v327, (copy) v6, (copy) v5
		v327 = p328
		if v327 then
			spawn(function() --[[ line: 1750 ]]
				-- upvalues: (ref) v327, (ref) v6, (ref) v5
				while v327 do
					pcall(function() --[[ line: 1752 ]]
						-- upvalues: (ref) v6, (ref) v5
						local v329 = v6.Character
						if v329 then
							local v330 = v329:FindFirstChildOfClass("Tool")
							if v330 and (v330.Name:find("Rod") or v330.Name:find("Fishing")) then
								v5:SendMouseButtonEvent(0, 0, 0, true, game, 1)
								wait(0.2)
								v5:SendMouseButtonEvent(0, 0, 0, false, game, 1)
								wait(1.5)
								v5:SendMouseButtonEvent(0, 0, 0, true, game, 1)
								wait(0.2)
								v5:SendMouseButtonEvent(0, 0, 0, false, game, 1)
							end
						end
					end)
					wait(1)
				end
			end)
		end
	end
})
local v331 = false
v130:AddToggle({
	Name = "Auto Quest Fish",
	Default = false,
	Callback = function(p332) --[[ line: 1775 ]]
		-- upvalues: (ref) v331, (copy) v1
		v331 = p332
		if v331 then
			spawn(function() --[[ line: 1778 ]]
				-- upvalues: (ref) v331, (ref) v1
				while v331 do
					pcall(function() --[[ line: 1780 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("FishQuest", "Start")
						v1.Remotes.CommF_:InvokeServer("FishQuest", "Complete")
					end)
					wait(5)
				end
			end)
		end
	end
})
local v333 = false
v130:AddToggle({
	Name = "Auto Sell Fish",
	Default = false,
	Callback = function(p334) --[[ line: 1793 ]]
		-- upvalues: (ref) v333, (copy) v1
		v333 = p334
		if v333 then
			spawn(function() --[[ line: 1796 ]]
				-- upvalues: (ref) v333, (ref) v1
				while v333 do
					pcall(function() --[[ line: 1798 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("SellFish")
					end)
					wait(5)
				end
			end)
		end
	end
})
local v335 = v131:AddSection({
	Name = "Sea Quests"
})
local v336 = false
v131:AddToggle({
	Name = "Auto Done Quest Sea 2",
	Default = false,
	Callback = function(p337) --[[ line: 1814 ]]
		-- upvalues: (ref) v336, (copy) v9, (copy) v1
		v336 = p337
		if v336 and v9 then
			spawn(function() --[[ line: 1817 ]]
				-- upvalues: (ref) v336, (ref) v1
				while v336 do
					pcall(function() --[[ line: 1819 ]]
						-- upvalues: (ref) v1
						t9.TP(CFrame.new(-385, 73, 298), 350)
						v1.Remotes.CommF_:InvokeServer("DressrosaQuestProgress", "Detective")
						v1.Remotes.CommF_:InvokeServer("DressrosaQuestProgress", "Citizen")
						t9.TP(CFrame.new(485, 73, -455), 350)
						v1.Remotes.CommF_:InvokeServer("DressrosaQuestProgress", "Dressrosa")
					end)
					wait(2)
				end
			end)
		end
	end
})
local v338 = false
v131:AddToggle({
	Name = "Auto Done Quest Sea 3",
	Default = false,
	Callback = function(p339) --[[ line: 1835 ]]
		-- upvalues: (ref) v338, (copy) v10, (copy) v1
		v338 = p339
		if v338 and v10 then
			spawn(function() --[[ line: 1838 ]]
				-- upvalues: (ref) v338, (ref) v1
				while v338 do
					pcall(function() --[[ line: 1840 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("TravelMain")
					end)
					wait(5)
				end
			end)
		end
	end
})
local v340 = v131:AddSection({
	Name = "Swords & Accessories"
})
local v341 = false
v131:AddToggle({
	Name = "Auto Tushita",
	Default = false,
	Callback = function(p342) --[[ line: 1855 ]]
		-- upvalues: (ref) v341, (copy) v10
		v341 = p342
		if v341 and v10 then
			spawn(function() --[[ line: 1858 ]]
				-- upvalues: (ref) v341
				while v341 do
					pcall(function() --[[ line: 1860 ]]
						-- upvalues: (ref) v341
						if isMonAlive("Longma") then
							_G.Kill("Longma", function() --[[ line: 1862 ]]
								-- upvalues: (ref) v341
								return v341
							end)
						end
					end)
					wait(1)
				end
			end)
		end
	end
})
local v343 = false
v131:AddToggle({
	Name = "Auto Yama",
	Default = false,
	Callback = function(p344) --[[ line: 1877 ]]
		-- upvalues: (ref) v343, (copy) v10
		v343 = p344
		if v343 and v10 then
			spawn(function() --[[ line: 1880 ]]
				-- upvalues: (ref) v343
				while v343 do
					pcall(function() --[[ line: 1882 ]]
						-- upvalues: (ref) v343
						if isMonAlive("Soul Reaper") then
							_G.Kill("Soul Reaper", function() --[[ line: 1884 ]]
								-- upvalues: (ref) v343
								return v343
							end)
						end
					end)
					wait(1)
				end
			end)
		end
	end
})
local v345 = false
v131:AddToggle({
	Name = "Auto CDK (Cursed Dual Katana)",
	Default = false,
	Callback = function(p346) --[[ line: 1899 ]]
		-- upvalues: (ref) v345, (copy) v10, (copy) v1
		v345 = p346
		if v345 and v10 then
			spawn(function() --[[ line: 1902 ]]
				-- upvalues: (ref) v345, (ref) v1
				while v345 do
					pcall(function() --[[ line: 1904 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("CDKQuest", "StartTrial", "Tushita")
						v1.Remotes.CommF_:InvokeServer("CDKQuest", "StartTrial", "Yama")
					end)
					wait(3)
				end
			end)
		end
	end
})
local v347 = false
v131:AddToggle({
	Name = "Auto TTK (True Triple Katana)",
	Default = false,
	Callback = function(p348) --[[ line: 1918 ]]
		-- upvalues: (ref) v347, (copy) v9, (copy) v1
		v347 = p348
		if v347 and v9 then
			spawn(function() --[[ line: 1921 ]]
				-- upvalues: (ref) v347, (ref) v1
				while v347 do
					pcall(function() --[[ line: 1923 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("LegendarySwordDealer", "1")
					end)
					wait(5)
				end
			end)
		end
	end
})
local v349 = false
v131:AddToggle({
	Name = "Auto Pole",
	Default = false,
	Callback = function(p350) --[[ line: 1936 ]]
		-- upvalues: (ref) v349, (copy) v8
		v349 = p350
		if v349 and v8 then
			spawn(function() --[[ line: 1939 ]]
				-- upvalues: (ref) v349
				while v349 do
					pcall(function() --[[ line: 1941 ]]
						-- upvalues: (ref) v349
						if isMonAlive("Thunder God") then
							_G.Kill("Thunder God", function() --[[ line: 1943 ]]
								-- upvalues: (ref) v349
								return v349
							end)
						end
					end)
					wait(1)
				end
			end)
		end
	end
})
local v351 = false
v131:AddToggle({
	Name = "Auto Saber",
	Default = false,
	Callback = function(p352) --[[ line: 1958 ]]
		-- upvalues: (ref) v351, (copy) v8
		v351 = p352
		if v351 and v8 then
			spawn(function() --[[ line: 1961 ]]
				-- upvalues: (ref) v351
				while v351 do
					pcall(function() --[[ line: 1963 ]]
						-- upvalues: (ref) v351
						if isMonAlive("Saber Expert") then
							_G.Kill("Saber Expert", function() --[[ line: 1965 ]]
								-- upvalues: (ref) v351
								return v351
							end)
						end
					end)
					wait(1)
				end
			end)
		end
	end
})
local v353 = false
v131:AddToggle({
	Name = "Auto Rengoku",
	Default = false,
	Callback = function(p354) --[[ line: 1980 ]]
		-- upvalues: (ref) v353, (copy) v9
		v353 = p354
		if v353 and v9 then
			spawn(function() --[[ line: 1983 ]]
				-- upvalues: (ref) v353
				while v353 do
					pcall(function() --[[ line: 1985 ]]
						-- upvalues: (ref) v353
						if isMonAlive("Awakened Ice Admiral") then
							_G.Kill("Awakened Ice Admiral", function() --[[ line: 1987 ]]
								-- upvalues: (ref) v353
								return v353
							end)
						end
					end)
					wait(1)
				end
			end)
		end
	end
})
local v355 = false
v131:AddToggle({
	Name = "Auto Dark Blade V3",
	Default = false,
	Callback = function(p356) --[[ line: 2002 ]]
		-- upvalues: (ref) v355, (copy) v9
		v355 = p356
		if v355 and v9 then
			spawn(function() --[[ line: 2005 ]]
				-- upvalues: (ref) v355
				while v355 do
					pcall(function() --[[ line: 2007 ]]
						-- upvalues: (ref) v355
						if isMonAlive("Darkbeard") then
							_G.Kill("Darkbeard", function() --[[ line: 2009 ]]
								-- upvalues: (ref) v355
								return v355
							end)
						end
					end)
					wait(1)
				end
			end)
		end
	end
})
local v357 = false
v131:AddToggle({
	Name = "Auto Midnight Blade",
	Default = false,
	Callback = function(p358) --[[ line: 2024 ]]
		-- upvalues: (ref) v357, (copy) v9
		v357 = p358
		if v357 and v9 then
			spawn(function() --[[ line: 2027 ]]
				-- upvalues: (ref) v357
				while v357 do
					pcall(function() --[[ line: 2029 ]]
						-- upvalues: (ref) v357
						if isMonAlive("Cursed Captain") then
							_G.Kill("Cursed Captain", function() --[[ line: 2031 ]]
								-- upvalues: (ref) v357
								return v357
							end)
						end
					end)
					wait(1)
				end
			end)
		end
	end
})
local v359 = false
v131:AddToggle({
	Name = "Auto Cavender",
	Default = false,
	Callback = function(p360) --[[ line: 2046 ]]
		-- upvalues: (ref) v359, (copy) v9
		v359 = p360
		if v359 and v9 then
			spawn(function() --[[ line: 2049 ]]
				-- upvalues: (ref) v359
				while v359 do
					pcall(function() --[[ line: 2051 ]]
						-- upvalues: (ref) v359
						if isMonAlive("Beautiful Pirate") then
							_G.Kill("Beautiful Pirate", function() --[[ line: 2053 ]]
								-- upvalues: (ref) v359
								return v359
							end)
						end
					end)
					wait(1)
				end
			end)
		end
	end
})
local v361 = false
v131:AddToggle({
	Name = "Auto Twin Hooks",
	Default = false,
	Callback = function(p362) --[[ line: 2068 ]]
		-- upvalues: (ref) v361, (copy) v10
		v361 = p362
		if v361 and v10 then
			spawn(function() --[[ line: 2071 ]]
				-- upvalues: (ref) v361
				while v361 do
					pcall(function() --[[ line: 2073 ]]
						-- upvalues: (ref) v361
						if isMonAlive("Captain Elephant") then
							_G.Kill("Captain Elephant", function() --[[ line: 2075 ]]
								-- upvalues: (ref) v361
								return v361
							end)
						end
					end)
					wait(1)
				end
			end)
		end
	end
})
local v363 = false
v131:AddToggle({
	Name = "Auto Serpent Bow",
	Default = false,
	Callback = function(p364) --[[ line: 2090 ]]
		-- upvalues: (ref) v363, (copy) v10
		v363 = p364
		if v363 and v10 then
			spawn(function() --[[ line: 2093 ]]
				-- upvalues: (ref) v363
				while v363 do
					pcall(function() --[[ line: 2095 ]]
						-- upvalues: (ref) v363
						if isMonAlive("Island Empress") then
							_G.Kill("Island Empress", function() --[[ line: 2097 ]]
								-- upvalues: (ref) v363
								return v363
							end)
						end
					end)
					wait(1)
				end
			end)
		end
	end
})
local v365 = false
v131:AddToggle({
	Name = "Auto Skull Guitar",
	Default = false,
	Callback = function(p366) --[[ line: 2112 ]]
		-- upvalues: (ref) v365, (copy) v10, (copy) v1
		v365 = p366
		if v365 and v10 then
			spawn(function() --[[ line: 2115 ]]
				-- upvalues: (ref) v365, (ref) v1
				while v365 do
					pcall(function() --[[ line: 2117 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("SkullGuitar")
					end)
					wait(5)
				end
			end)
		end
	end
})
local v367 = false
v131:AddToggle({
	Name = "Auto Observation V2",
	Default = false,
	Callback = function(p368) --[[ line: 2130 ]]
		-- upvalues: (ref) v367, (copy) v10, (copy) v1
		v367 = p368
		if v367 and v10 then
			spawn(function() --[[ line: 2133 ]]
				-- upvalues: (ref) v367, (ref) v1
				while v367 do
					pcall(function() --[[ line: 2135 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("CitizenQuestProgress")
					end)
					wait(5)
				end
			end)
		end
	end
})
local v369 = false
v131:AddToggle({
	Name = "Auto Done Bartilo Quest",
	Default = false,
	Callback = function(p370) --[[ line: 2148 ]]
		-- upvalues: (ref) v369, (copy) v9, (copy) v1
		v369 = p370
		if v369 and v9 then
			spawn(function() --[[ line: 2151 ]]
				-- upvalues: (ref) v369, (ref) v1
				while v369 do
					pcall(function() --[[ line: 2153 ]]
						-- upvalues: (ref) v1
						t9.TP(CFrame.nee(-1850, 73, 1300), 350)
						v1.Remotes.CommF_:InvokeServer("BartiloQuestProgress", "Bartilo")
					end)
					wait(3)
				end
			end)
		end
	end
})
local v371 = false
v131:AddToggle({
	Name = "Auto Done Citizen Quest",
	Default = false,
	Callback = function(p372) --[[ line: 2167 ]]
		-- upvalues: (ref) v371, (copy) v9, (copy) v1
		v371 = p372
		if v371 and v9 then
			spawn(function() --[[ line: 2170 ]]
				-- upvalues: (ref) v371, (ref) v1
				while v371 do
					pcall(function() --[[ line: 2172 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("CitizenQuestProgress")
					end)
					wait(3)
				end
			end)
		end
	end
})
local v373 = v131:AddSection({
	Name = "Fighting Styles"
})
local v374 = false
v131:AddToggle({
	Name = "Auto Superhuman",
	Default = false,
	Callback = function(p375) --[[ line: 2187 ]]
		-- upvalues: (ref) v374, (copy) v1
		v374 = p375
		if v374 then
			spawn(function() --[[ line: 2190 ]]
				-- upvalues: (ref) v374, (ref) v1
				while v374 do
					pcall(function() --[[ line: 2192 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("BuySuperhuman")
					end)
					wait(5)
				end
			end)
		end
	end
})
local v376 = false
v131:AddToggle({
	Name = "Auto Death Step",
	Default = false,
	Callback = function(p377) --[[ line: 2205 ]]
		-- upvalues: (ref) v376, (copy) v1
		v376 = p377
		if v376 then
			spawn(function() --[[ line: 2208 ]]
				-- upvalues: (ref) v376, (ref) v1
				while v376 do
					pcall(function() --[[ line: 2210 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("BuyDeathStep")
					end)
					wait(5)
				end
			end)
		end
	end
})
local v378 = false
v131:AddToggle({
	Name = "Auto Sharkman Karate",
	Default = false,
	Callback = function(p379) --[[ line: 2223 ]]
		-- upvalues: (ref) v378, (copy) v1
		v378 = p379
		if v378 then
			spawn(function() --[[ line: 2226 ]]
				-- upvalues: (ref) v378, (ref) v1
				while v378 do
					pcall(function() --[[ line: 2228 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("BuySharkmanKarate")
					end)
					wait(5)
				end
			end)
		end
	end
})
local v380 = false
v131:AddToggle({
	Name = "Auto Electric Claw",
	Default = false,
	Callback = function(p381) --[[ line: 2241 ]]
		-- upvalues: (ref) v380, (copy) v1
		v380 = p381
		if v380 then
			spawn(function() --[[ line: 2244 ]]
				-- upvalues: (ref) v380, (ref) v1
				while v380 do
					pcall(function() --[[ line: 2246 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("BuyElectricClaw")
					end)
					wait(5)
				end
			end)
		end
	end
})
local v382 = false
v131:AddToggle({
	Name = "Auto Dragon Talon",
	Default = false,
	Callback = function(p383) --[[ line: 2259 ]]
		-- upvalues: (ref) v382, (copy) v1
		v382 = p383
		if v382 then
			spawn(function() --[[ line: 2262 ]]
				-- upvalues: (ref) v382, (ref) v1
				while v382 do
					pcall(function() --[[ line: 2264 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("BuyDragonTalon")
					end)
					wait(5)
				end
			end)
		end
	end
})
local v384 = false
v131:AddToggle({
	Name = "Auto Godhuman",
	Default = false,
	Callback = function(p385) --[[ line: 2277 ]]
		-- upvalues: (ref) v384, (copy) v1
		v384 = p385
		if v384 then
			spawn(function() --[[ line: 2280 ]]
				-- upvalues: (ref) v384, (ref) v1
				while v384 do
					pcall(function() --[[ line: 2282 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("BuyGodhuman")
					end)
					wait(5)
				end
			end)
		end
	end
})
local v386 = false
v131:AddToggle({
	Name = "Auto SanguineArt",
	Default = false,
	Callback = function(p387) --[[ line: 2295 ]]
		-- upvalues: (ref) v386, (copy) v1
		v386 = p387
		if v386 then
			spawn(function() --[[ line: 2298 ]]
				-- upvalues: (ref) v386, (ref) v1
				while v386 do
					pcall(function() --[[ line: 2300 ]]
						-- upvalues: (ref) v1
						t9.Kill(black, "SanguineArt")
						v1.Remotes.CommF_:InvokeServer("BuySanguineArt")
					end)
					wait(5)
				end
			end)
		end
	end
})
local v388 = v132:AddSection({
	Name = "Race V2 / V3 / V4"
})
local v389 = false
v132:AddToggle({
	Name = "Auto Find Mirage",
	Default = false,
	Callback = function(p390) --[[ line: 2317 ]]
		-- upvalues: (ref) v389
		v389 = p390
		if v389 then
			spawn(function() --[[ line: 2320 ]]
				-- upvalues: (ref) v389
				while v389 do
					pcall(function() --[[ line: 2322 ]]
						local v391 = workspace:FindFirstChild("Map") and workspace.Map:FindFirstChild("Mirage Island")
						if v391 then
							local v392 = v391:FindFirstChildWhichIsA("BasePart")
							if v392 then
								t9.TP(v392.CFrame, 350)
							end
						end
					end)
					wait(2)
				end
			end)
		end
	end
})
local v393 = false
v132:AddToggle({
	Name = "Auto Upgrade Race V2",
	Default = false,
	Callback = function(p394) --[[ line: 2340 ]]
		-- upvalues: (ref) v393, (copy) v1
		v393 = p394
		if v393 then
			spawn(function() --[[ line: 2343 ]]
				-- upvalues: (ref) v393, (ref) v1
				while v393 do
					pcall(function() --[[ line: 2345 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("Alchemist", "1")
					end)
					wait(3)
				end
			end)
		end
	end
})
local v395 = false
v132:AddToggle({
	Name = "Auto Upgrade Race V3",
	Default = false,
	Callback = function(p396) --[[ line: 2358 ]]
		-- upvalues: (ref) v395, (copy) v1
		v395 = p396
		if v395 then
			spawn(function() --[[ line: 2361 ]]
				-- upvalues: (ref) v395, (ref) v1
				while v395 do
					pcall(function() --[[ line: 2363 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("Wenlocktoad", "1")
						v1.Remotes.CommF_:InvokeServer("Wenlocktoad", "2")
						v1.Remotes.CommF_:InvokeServer("Wenlocktoad", "3")
					end)
					wait(3)
				end
			end)
		end
	end
})
local v397 = v132:AddSection({
	Name = "Race V4 Upgrades"
})
local v398 = false
v132:AddToggle({
	Name = "Auto Upgrade Human",
	Default = false,
	Callback = function(p399) --[[ line: 2379 ]]
		-- upvalues: (ref) v398, (copy) v1
		v398 = p399
		if v398 then
			spawn(function() --[[ line: 2382 ]]
				-- upvalues: (ref) v398, (ref) v1
				while v398 do
					pcall(function() --[[ line: 2384 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("UpgradeRace", "Human")
					end)
					wait(3)
				end
			end)
		end
	end
})
local v400 = false
v132:AddToggle({
	Name = "Auto Upgrade Cyborg",
	Default = false,
	Callback = function(p401) --[[ line: 2397 ]]
		-- upvalues: (ref) v400, (copy) v1
		v400 = p401
		if v400 then
			spawn(function() --[[ line: 2400 ]]
				-- upvalues: (ref) v400, (ref) v1
				while v400 do
					pcall(function() --[[ line: 2402 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("UpgradeRace", "Cyborg")
					end)
					wait(3)
				end
			end)
		end
	end
})
local v402 = false
v132:AddToggle({
	Name = "Auto Upgrade Ghoul",
	Default = false,
	Callback = function(p403) --[[ line: 2415 ]]
		-- upvalues: (ref) v402, (copy) v1
		v402 = p403
		if v402 then
			spawn(function() --[[ line: 2418 ]]
				-- upvalues: (ref) v402, (ref) v1
				while v402 do
					pcall(function() --[[ line: 2420 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("UpgradeRace", "Ghoul")
					end)
					wait(3)
				end
			end)
		end
	end
})
local v404 = false
v132:AddToggle({
	Name = "Auto Upgrade Mink",
	Default = false,
	Callback = function(p405) --[[ line: 2433 ]]
		-- upvalues: (ref) v404, (copy) v1
		v404 = p405
		if v404 then
			spawn(function() --[[ line: 2436 ]]
				-- upvalues: (ref) v404, (ref) v1
				while v404 do
					pcall(function() --[[ line: 2438 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("UpgradeRace", "Mink")
					end)
					wait(3)
				end
			end)
		end
	end
})
local v406 = false
v132:AddToggle({
	Name = "Auto Upgrade Angel",
	Default = false,
	Callback = function(p407) --[[ line: 2451 ]]
		-- upvalues: (ref) v406, (copy) v1
		v406 = p407
		if v406 then
			spawn(function() --[[ line: 2454 ]]
				-- upvalues: (ref) v406, (ref) v1
				while v406 do
					pcall(function() --[[ line: 2456 ]]
						-- upvalues: (ref) v1
						v1.Remotes.CommF_:InvokeServer("UpgradeRace", "Angel")
					end)
					wait(3)
				end
			end)
		end
	end
})
```[cite: 1]

```
