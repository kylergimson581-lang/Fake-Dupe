local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local MAX_STACK_DROPS = 9000
local FALL_DROP_HEIGHT = 3.5
local STACK_STEP = 0.25
local MAX_STACK_RISE = 6
local STACK_MODE_STEP = 1.15
local BASE_DUPE_VALUE = 5000

local currentDupeValue = BASE_DUPE_VALUE
local totalDropped = 0
local currentHeldId = "None"
local currentHeldTemplate = nil
local isDropping = false
local dupeActive = false
local dupeDebounce = false
local ownerTitleActive = false
local stackModeActive = false

local speedBoostActive = false
local currentWalkSpeed = 32
local flyActive = false
local currentFlySpeed = 60
local currentRankText = ""

local visualFolder = workspace:FindFirstChild("HeldVisualDrops")
if not visualFolder then
	visualFolder = Instance.new("Folder")
	visualFolder.Name = "HeldVisualDrops"
	visualFolder.Parent = workspace
end

local BODY_PART_NAMES = {
	head = true, torso = true, uppertorso = true, lowertorso = true, humanoidrootpart = true,
	leftarm = true, rightarm = true, leftleg = true, rightleg = true,
	leftupperarm = true, leftlowerarm = true, lefthand = true,
	rightupperarm = true, rightlowerarm = true, righthand = true,
	leftupperleg = true, leftlowerleg = true, leftfoot = true,
	rightupperleg = true, rightlowerleg = true, rightfoot = true,
}

local function isBodyPartOrAccessory(obj)
	if obj:IsA("Humanoid") or obj:IsA("BodyColors") or obj:IsA("Shirt") or obj:IsA("Pants") or obj:IsA("CharacterMesh") then
		return true
	end
	if obj:IsA("Accessory") then
		local n = obj.Name:lower()
		if not (n:find("jet") or n:find("40082") or n:find("30263") or n:find("item")) then
			return true
		end
	end
	return BODY_PART_NAMES[obj.Name:lower()] == true
end

local function isShopOrPedestal(obj)
	local curr = obj
	while curr and curr ~= game do
		local n = curr.Name:lower()
		if n:find("shop") or n:find("pedestal") or n:find("stand") or n:find("sale") or n:find("discount")
			or n:find("plate") or n:find("spin") or n:find("display") or n:find("booth") or n:find("store")
			or n:find("building") or n:find("city") or n:find("map") or n:find("pad") then
			return true
		end
		curr = curr.Parent
	end
	return false
end

local function isBlockedPart(part)
	if not part:IsA("BasePart") then return true end
	local n = part.Name:lower()
	if n:find("box") or n:find("crate") or n:find("block") or n:find("cube") or n:find("slab")
		or n:find("plate") or n:find("pad") or n:find("base") or n:find("stand") or n:find("pedestal")
		or n:find("floor") or n:find("wall") or n:find("ground") then
		return true
	end
	local sz = part.Size
	if math.max(sz.X, sz.Y, sz.Z) > 22 then
		return true
	end
	return false
end

local function extractItemId(obj)
	if not obj then return "None" end
	for _, attrName in ipairs({ "Id", "ID", "ItemId", "ItemID", "JetId", "AssetId" }) do
		local attr = obj:GetAttribute(attrName)
		if attr ~= nil and tostring(attr) ~= "" then
			return tostring(attr)
		end
	end
	for _, sub in ipairs(obj:GetDescendants()) do
		if sub:IsA("StringValue") or sub:IsA("IntValue") or sub:IsA("NumberValue") then
			local sn = sub.Name:lower()
			if sn == "id" or sn:find("id") or sn:find("item") then
				if tostring(sub.Value) ~= "" then
					return tostring(sub.Value)
				end
			end
		end
	end
	local digits = tostring(obj.Name):match("%d%d%d%d+")
	if digits then return digits end
	return obj.Name
end

local function getHeldItem()
	local char = player.Character
	if char then
		for _, child in ipairs(char:GetChildren()) do
			if not isBodyPartOrAccessory(child) and not isShopOrPedestal(child) and child ~= visualFolder then
				if child:IsA("Tool") or child:IsA("Model") or child:IsA("BasePart") or child:IsA("MeshPart") or child:IsA("Accessory") then
					return child, extractItemId(child)
				end
			end
		end
	end
	return nil, "None"
end

local function findFallbackItemTemplate(itemId)
	local idStr = tostring(itemId or "")
	local roots = { player.Character, player:FindFirstChild("Backpack"), ReplicatedStorage, workspace }
	for _, root in ipairs(roots) do
		if root then
			for _, obj in ipairs(root:GetDescendants()) do
				if obj ~= visualFolder and not obj:IsDescendantOf(visualFolder) and not isShopOrPedestal(obj) then
					if obj:IsA("Model") or obj:IsA("MeshPart") or obj:IsA("Tool") then
						local n = obj.Name:lower()
						if (idStr ~= "" and idStr ~= "None" and n:find(idStr, 1, true)) or n:find("jet") then
							local hasPart = false
							for _, d in ipairs(obj:GetDescendants()) do
								if d:IsA("BasePart") and not isBlockedPart(d) then
									hasPart = true
									break
								end
							end
							if obj:IsA("MeshPart") and not isBlockedPart(obj) then
								hasPart = true
							end
							if hasPart then return obj end
						end
					end
				end
			end
		end
	end
	return nil
end

local function cleanVisualContainer(root)
	for _, desc in ipairs(root:GetDescendants()) do
		if desc:IsA("BillboardGui") or desc:IsA("SurfaceGui") or desc:IsA("BodyAngularVelocity")
			or desc:IsA("AngularVelocity") or desc:IsA("HingeConstraint") or desc:IsA("Script")
			or desc:IsA("LocalScript") or desc:IsA("PointLight") or desc:IsA("SpotLight")
			or desc:IsA("SurfaceLight") or desc:IsA("ParticleEmitter") or desc:IsA("Weld")
			or desc:IsA("WeldConstraint") or desc:IsA("Motor6D") then
			desc:Destroy()
		elseif desc:IsA("BasePart") and isBlockedPart(desc) then
			desc:Destroy()
		elseif desc:IsA("BasePart") then
			desc.Transparency = 0
			desc.LocalTransparencyModifier = 0
			desc.Anchored = false
			desc.CanCollide = true
		end
	end
end

local function getFallSpawnCFrame(stackIndex)
	local char = player.Character
	local hrp = char and char:FindFirstChild("HumanoidRootPart")
	local basePos = hrp and hrp.Position or Vector3.new(0, 6, 0)
	local lookVec = hrp and hrp.CFrame.LookVector or Vector3.new(0, 0, -1)

	if stackModeActive then
		local stackPos = basePos + (lookVec * 5) + Vector3.new(0, -1.2 + ((stackIndex - 1) * STACK_MODE_STEP), 0)
		return CFrame.new(stackPos) * CFrame.Angles(0, math.rad(15 * (stackIndex - 1)), 0)
	end

	local microX = (((stackIndex - 1) % 3) - 1) * 0.15
	local microZ = ((math.floor((stackIndex - 1) / 3) % 3) - 1) * 0.15
	local stackRise = math.min((stackIndex - 1) * STACK_STEP, MAX_STACK_RISE)
	local dropPos = basePos + (lookVec * 5) + Vector3.new(microX, -1.5 + FALL_DROP_HEIGHT + stackRise, microZ)
	local yaw = math.rad((stackIndex * 22) % 360)
	return CFrame.new(dropPos) * CFrame.Angles(0, yaw, 0)
end

local function spawnHeldVisual(stackIndex, template, itemId)
	local source = template
	if not source or not source.Parent then
		source = findFallbackItemTemplate(itemId)
	end
	if not source or not source.Parent then return false end

	local ok, clone = pcall(function() return source:Clone() end)
	if not ok or not clone then return false end

	local targetCFrame = getFallSpawnCFrame(stackIndex)
	local name = "HeldVisual_" .. tostring(itemId) .. "_" .. tostring(stackIndex)
	local shouldAnchor = stackModeActive

	if clone:IsA("BasePart") then
		if isBlockedPart(clone) then
			clone:Destroy()
			local alt = findFallbackItemTemplate(itemId)
			if alt and alt ~= source then
				return spawnHeldVisual(stackIndex, alt, itemId)
			end
			return false
		end
		cleanVisualContainer(clone)
		clone.Name = name
		clone.Transparency = 0
		clone.LocalTransparencyModifier = 0
		clone.Anchored = shouldAnchor
		clone.CanCollide = not shouldAnchor
		clone.CFrame = targetCFrame
		clone.Parent = visualFolder
		return true
	end

	cleanVisualContainer(clone)
	local validParts = {}
	for _, desc in ipairs(clone:GetDescendants()) do
		if desc:IsA("BasePart") and not isBlockedPart(desc) then
			table.insert(validParts, desc)
		end
	end

	if #validParts == 0 then
		clone:Destroy()
		local alt = findFallbackItemTemplate(itemId)
		if alt and alt ~= source then
			return spawnHeldVisual(stackIndex, alt, itemId)
		end
		return false
	end

	local model = Instance.new("Model")
	model.Name = name
	model:SetAttribute("VisualOnly", true)
	model:SetAttribute("HeldID", tostring(itemId))

	local primary = nil
	for _, p in ipairs(validParts) do
		local copy = p:Clone()
		copy.Transparency = 0
		copy.LocalTransparencyModifier = 0
		copy.Anchored = shouldAnchor
		copy.CanCollide = not shouldAnchor
		copy.Parent = model
		if not primary then primary = copy end
	end

	clone:Destroy()
	model.PrimaryPart = primary
	model.Parent = visualFolder
	model:PivotTo(targetCFrame)
	return true
end

local function applyVisualDupe(targetId, valueToSet)
	local updatedCount = 0
	local targetStr = tostring(targetId or "")
	local ownGui = playerGui:FindFirstChild("ElmHubGui")
	local desired = "x" .. tostring(valueToSet)

	for _, gui in ipairs(playerGui:GetDescendants()) do
		if gui:IsA("TextLabel") and (not ownGui or not gui:IsDescendantOf(ownGui)) then
			local txt = gui.Text
			local trimmed = txt:match("^%s*(.-)%s*$") or ""
			local nameLower = gui.Name:lower()
			local isCountName = nameLower:find("count") or nameLower:find("amount") or nameLower:find("qty") or nameLower:find("stack") or nameLower:find("num")
			local isCountText = trimmed:match("^x%d+$") or trimmed:match("^%d+x$") or (trimmed:match("^%d+$") and not trimmed:find("^%$"))
			if isCountName or isCountText then
				if not trimmed:find("^%$") and not nameLower:find("price") and not nameLower:find("cost")
					and not nameLower:find("coin") and not nameLower:find("cash") and not nameLower:find("money") then
					local parentMatch = (targetStr == "" or targetStr == "None")
					if not parentMatch then
						local anc = gui.Parent
						while anc and anc ~= playerGui do
							if tostring(anc.Name):find(targetStr, 1, true) then
								parentMatch = true
								break
							end
							anc = anc.Parent
						end
					end
					if parentMatch then
						if gui.Text ~= desired then
							gui.Text = desired
						end
						gui.Visible = true
						updatedCount += 1
					end
				end
			end
		end
	end
	return updatedCount
end

-- Overhead Billboard Helper (Owner Title + Custom Visual Rank)
local function refreshOverheadTags()
	local char = player.Character
	local head = char and (char:FindFirstChild("Head") or char:FindFirstChild("HumanoidRootPart"))
	if not head then return end

	local existing = head:FindFirstChild("ElmOverheadTags")
	if existing then existing:Destroy() end

	local lines = {}
	if ownerTitleActive then
		table.insert(lines, "[OWNER]")
	end
	if currentRankText ~= "" then
		table.insert(lines, "[" .. currentRankText:upper() .. "]")
	end
	if #lines == 0 then return end

	local bb = Instance.new("BillboardGui")
	bb.Name = "ElmOverheadTags"
	bb.Adornee = head
	bb.Size = UDim2.fromOffset(220, 26 * #lines + 8)
	bb.StudsOffset = Vector3.new(0, 2.7 + (#lines - 1) * 0.6, 0)
	bb.AlwaysOnTop = true
	bb.Parent = head

	local tag = Instance.new("TextLabel")
	tag.Size = UDim2.fromScale(1, 1)
	tag.BackgroundTransparency = 1
	tag.Text = table.concat(lines, "\n")
	tag.TextColor3 = Color3.fromRGB(255, 200, 40)
	tag.TextStrokeTransparency = 0
	tag.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
	tag.Font = Enum.Font.GothamBlack
	tag.TextSize = 20
	tag.Parent = bb
end

local function parseRankInput(raw)
	local cleaned = tostring(raw or ""):match("^%s*(.-)%s*$") or ""
	cleaned = cleaned:gsub("^:rank%s+", "")
	cleaned = cleaned:gsub("^rank%s+", "")
	return cleaned
end

-- Client-side Speed & Flight
local function applyWalkSpeed()
	local char = player.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if hum then
		hum.WalkSpeed = speedBoostActive and currentWalkSpeed or 16
	end
end

local flyBodyVelocity
local flyBodyGyro

local function stopFly()
	flyActive = false
	if flyBodyVelocity then flyBodyVelocity:Destroy() flyBodyVelocity = nil end
	if flyBodyGyro then flyBodyGyro:Destroy() flyBodyGyro = nil end
end

local function startFly()
	local char = player.Character
	local hrp = char and char:FindFirstChild("HumanoidRootPart")
	if not hrp then return end

	stopFly()
	flyActive = true

	flyBodyVelocity = Instance.new("BodyVelocity")
	flyBodyVelocity.Name = "ElmFlyVelocity"
	flyBodyVelocity.MaxForce = Vector3.new(1e5, 1e5, 1e5)
	flyBodyVelocity.Velocity = Vector3.zero
	flyBodyVelocity.Parent = hrp

	flyBodyGyro = Instance.new("BodyGyro")
	flyBodyGyro.Name = "ElmFlyGyro"
	flyBodyGyro.MaxTorque = Vector3.new(1e5, 1e5, 1e5)
	flyBodyGyro.P = 1e4
	flyBodyGyro.CFrame = hrp.CFrame
	flyBodyGyro.Parent = hrp
end

-- ==========================================
-- Built-in Black "elm hub" UI (2 Menus + Draggable)
-- ==========================================
pcall(function()
	local old = playerGui:FindFirstChild("ElmHubGui")
	if old then old:Destroy() end
	local oldCore = CoreGui:FindFirstChild("ElmHubGui")
	if oldCore then oldCore:Destroy() end
end)

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "ElmHubGui"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.Parent = playerGui

local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.fromOffset(312, 360)
mainFrame.Position = UDim2.new(0.5, -156, 0.16, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Parent = screenGui
Instance.new("UICorner", mainFrame).CornerRadius = UDim.new(0, 10)

local stroke = Instance.new("UIStroke", mainFrame)
stroke.Color = Color3.fromRGB(45, 45, 45)
stroke.Thickness = 1

local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 34)
header.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
header.BorderSizePixel = 0
header.Active = true
header.Parent = mainFrame
Instance.new("UICorner", header).CornerRadius = UDim.new(0, 10)

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -16, 1, 0)
titleLabel.Position = UDim2.fromOffset(10, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "elm hub"
titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.TextSize = 16
titleLabel.Font = Enum.Font.GothamBold
titleLabel.Parent = header

-- Touch + Mouse Dragging on the header bar
local dragging = false
local dragStart
local startPos

header.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = input.Position
		startPos = mainFrame.Position
		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				dragging = false
			end
		end)
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
		local delta = input.Position - dragStart
		mainFrame.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	end
end)

-- Menu Switcher Tabs
local tab1Btn = Instance.new("TextButton")
tab1Btn.Size = UDim2.new(0.46, 0, 0, 30)
tab1Btn.Position = UDim2.new(0.03, 0, 0, 40)
tab1Btn.BackgroundColor3 = Color3.fromRGB(38, 38, 38)
tab1Btn.Text = "Menu 1: Main"
tab1Btn.TextColor3 = Color3.fromRGB(255, 255, 255)
tab1Btn.TextSize = 13
tab1Btn.Font = Enum.Font.GothamBold
tab1Btn.Parent = mainFrame
Instance.new("UICorner", tab1Btn).CornerRadius = UDim.new(0, 7)

local tab2Btn = Instance.new("TextButton")
tab2Btn.Size = UDim2.new(0.46, 0, 0, 30)
tab2Btn.Position = UDim2.new(0.51, 0, 0, 40)
tab2Btn.BackgroundColor3 = Color3.fromRGB(18, 18, 18)
tab2Btn.Text = "Menu 2: Extras"
tab2Btn.TextColor3 = Color3.fromRGB(180, 180, 180)
tab2Btn.TextSize = 13
tab2Btn.Font = Enum.Font.GothamBold
tab2Btn.Parent = mainFrame
Instance.new("UICorner", tab2Btn).CornerRadius = UDim.new(0, 7)

local idLabel = Instance.new("TextLabel")
idLabel.Size = UDim2.new(1, -16, 0, 20)
idLabel.Position = UDim2.fromOffset(8, 74)
idLabel.BackgroundTransparency = 1
idLabel.Text = "Held ID: None"
idLabel.TextColor3 = Color3.fromRGB(230, 230, 230)
idLabel.TextSize = 13
idLabel.Font = Enum.Font.GothamBold
idLabel.Parent = mainFrame

local statusLabel = Instance.new("TextLabel")
statusLabel.Size = UDim2.new(1, -16, 0, 20)
statusLabel.Position = UDim2.fromOffset(8, 94)
statusLabel.BackgroundTransparency = 1
statusLabel.Text = "Dropped: 0/" .. tostring(MAX_STACK_DROPS)
statusLabel.TextColor3 = Color3.fromRGB(160, 160, 160)
statusLabel.TextSize = 12
statusLabel.Font = Enum.Font.GothamMedium
statusLabel.Parent = mainFrame

-- ==========================================
-- MENU 1: MAIN
-- ==========================================
local menu1 = Instance.new("Frame")
menu1.Size = UDim2.new(1, 0, 1, -120)
menu1.Position = UDim2.fromOffset(0, 118)
menu1.BackgroundTransparency = 1
menu1.Visible = true
menu1.Parent = mainFrame

local amountBox = Instance.new("TextBox")
amountBox.Size = UDim2.new(0.32, 0, 0, 40)
amountBox.Position = UDim2.new(0.04, 0, 0, 4)
amountBox.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
amountBox.Text = "1"
amountBox.PlaceholderText = "Amt"
amountBox.TextColor3 = Color3.fromRGB(255, 255, 255)
amountBox.PlaceholderColor3 = Color3.fromRGB(120, 120, 120)
amountBox.TextSize = 14
amountBox.Font = Enum.Font.GothamBold
amountBox.ClearTextOnFocus = false
amountBox.Parent = menu1
Instance.new("UICorner", amountBox).CornerRadius = UDim.new(0, 8)

local dropBtn = Instance.new("TextButton")
dropBtn.Size = UDim2.new(0.58, 0, 0, 40)
dropBtn.Position = UDim2.new(0.38, 0, 0, 4)
dropBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
dropBtn.Text = "Drop Held"
dropBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
dropBtn.TextSize = 14
dropBtn.Font = Enum.Font.GothamBold
dropBtn.Parent = menu1
Instance.new("UICorner", dropBtn).CornerRadius = UDim.new(0, 8)

local dupeBtn = Instance.new("TextButton")
dupeBtn.Size = UDim2.new(0.45, 0, 0, 40)
dupeBtn.Position = UDim2.new(0.04, 0, 0, 52)
dupeBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
dupeBtn.Text = "Dupe (x" .. tostring(currentDupeValue) .. ")"
dupeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
dupeBtn.TextSize = 13
dupeBtn.Font = Enum.Font.GothamBold
dupeBtn.Parent = menu1
Instance.new("UICorner", dupeBtn).CornerRadius = UDim.new(0, 8)

local ownerBtn = Instance.new("TextButton")
ownerBtn.Size = UDim2.new(0.45, 0, 0, 40)
ownerBtn.Position = UDim2.new(0.51, 0, 0, 52)
ownerBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
ownerBtn.Text = "Role Owner"
ownerBtn.TextColor3 = Color3.fromRGB(255, 200, 40)
ownerBtn.TextSize = 13
ownerBtn.Font = Enum.Font.GothamBold
ownerBtn.Parent = menu1
Instance.new("UICorner", ownerBtn).CornerRadius = UDim.new(0, 8)

local stackBtn = Instance.new("TextButton")
stackBtn.Size = UDim2.new(0.92, 0, 0, 38)
stackBtn.Position = UDim2.new(0.04, 0, 0, 100)
stackBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
stackBtn.Text = "Stack Mode: OFF"
stackBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
stackBtn.TextSize = 13
stackBtn.Font = Enum.Font.GothamBold
stackBtn.Parent = menu1
Instance.new("UICorner", stackBtn).CornerRadius = UDim.new(0, 8)

local clearBtn = Instance.new("TextButton")
clearBtn.Size = UDim2.new(0.92, 0, 0, 38)
clearBtn.Position = UDim2.new(0.04, 0, 0, 146)
clearBtn.BackgroundColor3 = Color3.fromRGB(35, 18, 18)
clearBtn.Text = "Clear Visuals (X)"
clearBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
clearBtn.TextSize = 13
clearBtn.Font = Enum.Font.GothamBold
clearBtn.Parent = menu1
Instance.new("UICorner", clearBtn).CornerRadius = UDim.new(0, 8)

-- ==========================================
-- MENU 2: EXTRAS
-- ==========================================
local menu2 = Instance.new("Frame")
menu2.Size = UDim2.new(1, 0, 1, -120)
menu2.Position = UDim2.fromOffset(0, 118)
menu2.BackgroundTransparency = 1
menu2.Visible = false
menu2.Parent = mainFrame

-- 1. Scam Methods (Fake Jump + Reclaim Items)
local scamBtn = Instance.new("TextButton")
scamBtn.Size = UDim2.new(0.92, 0, 0, 38)
scamBtn.Position = UDim2.new(0.04, 0, 0, 4)
scamBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
scamBtn.Text = "Scam Methods (Fake Jump + Reclaim)"
scamBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
scamBtn.TextSize = 13
scamBtn.Font = Enum.Font.GothamBold
scamBtn.Parent = menu2
Instance.new("UICorner", scamBtn).CornerRadius = UDim.new(0, 8)

-- 2. Speed Boost + Amount
local speedBox = Instance.new("TextBox")
speedBox.Size = UDim2.new(0.28, 0, 0, 38)
speedBox.Position = UDim2.new(0.04, 0, 0, 50)
speedBox.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
speedBox.Text = tostring(currentWalkSpeed)
speedBox.PlaceholderText = "Spd"
speedBox.TextColor3 = Color3.fromRGB(255, 255, 255)
speedBox.TextSize = 13
speedBox.Font = Enum.Font.GothamBold
speedBox.ClearTextOnFocus = false
speedBox.Parent = menu2
Instance.new("UICorner", speedBox).CornerRadius = UDim.new(0, 8)

local speedBtn = Instance.new("TextButton")
speedBtn.Size = UDim2.new(0.62, 0, 0, 38)
speedBtn.Position = UDim2.new(0.34, 0, 0, 50)
speedBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
speedBtn.Text = "Speed Boost: OFF"
speedBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
speedBtn.TextSize = 13
speedBtn.Font = Enum.Font.GothamBold
speedBtn.Parent = menu2
Instance.new("UICorner", speedBtn).CornerRadius = UDim.new(0, 8)

-- 3. Fly + Fly Speed
local flySpeedBox = Instance.new("TextBox")
flySpeedBox.Size = UDim2.new(0.28, 0, 0, 38)
flySpeedBox.Position = UDim2.new(0.04, 0, 0, 96)
flySpeedBox.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
flySpeedBox.Text = tostring(currentFlySpeed)
flySpeedBox.PlaceholderText = "FlySpd"
flySpeedBox.TextColor3 = Color3.fromRGB(255, 255, 255)
flySpeedBox.TextSize = 13
flySpeedBox.Font = Enum.Font.GothamBold
flySpeedBox.ClearTextOnFocus = false
flySpeedBox.Parent = menu2
Instance.new("UICorner", flySpeedBox).CornerRadius = UDim.new(0, 8)

local flyBtn = Instance.new("TextButton")
flyBtn.Size = UDim2.new(0.62, 0, 0, 38)
flyBtn.Position = UDim2.new(0.34, 0, 0, 96)
flyBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
flyBtn.Text = "Fly: OFF"
flyBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
flyBtn.TextSize = 13
flyBtn.Font = Enum.Font.GothamBold
flyBtn.Parent = menu2
Instance.new("UICorner", flyBtn).CornerRadius = UDim.new(0, 8)

-- 4. Visual Rank (:rank admin)
local rankBox = Instance.new("TextBox")
rankBox.Size = UDim2.new(0.58, 0, 0, 38)
rankBox.Position = UDim2.new(0.04, 0, 0, 142)
rankBox.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
rankBox.Text = ""
rankBox.PlaceholderText = ":rank admin"
rankBox.TextColor3 = Color3.fromRGB(255, 255, 255)
rankBox.PlaceholderColor3 = Color3.fromRGB(120, 120, 120)
rankBox.TextSize = 13
rankBox.Font = Enum.Font.GothamBold
rankBox.ClearTextOnFocus = false
rankBox.Parent = menu2
Instance.new("UICorner", rankBox).CornerRadius = UDim.new(0, 8)

local rankBtn = Instance.new("TextButton")
rankBtn.Size = UDim2.new(0.32, 0, 0, 38)
rankBtn.Position = UDim2.new(0.64, 0, 0, 142)
rankBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
rankBtn.Text = "Set Rank"
rankBtn.TextColor3 = Color3.fromRGB(255, 200, 40)
rankBtn.TextSize = 13
rankBtn.Font = Enum.Font.GothamBold
rankBtn.Parent = menu2
Instance.new("UICorner", rankBtn).CornerRadius = UDim.new(0, 8)

-- Tab switching
tab1Btn.Activated:Connect(function()
	menu1.Visible = true
	menu2.Visible = false
	tab1Btn.BackgroundColor3 = Color3.fromRGB(38, 38, 38)
	tab1Btn.TextColor3 = Color3.fromRGB(255, 255, 255)
	tab2Btn.BackgroundColor3 = Color3.fromRGB(18, 18, 18)
	tab2Btn.TextColor3 = Color3.fromRGB(180, 180, 180)
end)

tab2Btn.Activated:Connect(function()
	menu1.Visible = false
	menu2.Visible = true
	tab2Btn.BackgroundColor3 = Color3.fromRGB(38, 38, 38)
	tab2Btn.TextColor3 = Color3.fromRGB(255, 255, 255)
	tab1Btn.BackgroundColor3 = Color3.fromRGB(18, 18, 18)
	tab1Btn.TextColor3 = Color3.fromRGB(180, 180, 180)
end)

local function refreshHeldItem()
	local item, itemId = getHeldItem()
	if item then
		currentHeldTemplate = item
		currentHeldId = itemId
		idLabel.Text = "Held ID: " .. tostring(currentHeldId)
	else
		currentHeldId = "None"
		idLabel.Text = "Held ID: None"
	end
end

local function clearVisualDrops()
	for _, obj in ipairs(visualFolder:GetChildren()) do
		obj:Destroy()
	end
	totalDropped = 0
	dupeActive = false
	currentDupeValue = BASE_DUPE_VALUE
	dupeBtn.Text = "Dupe (x" .. tostring(currentDupeValue) .. ")"
	statusLabel.Text = "Dropped: 0/" .. tostring(MAX_STACK_DROPS)
end

local function dropHeldBatch()
	if isDropping then return end
	isDropping = true
	refreshHeldItem()

	local amount = tonumber(amountBox.Text) or 1
	amount = math.floor(math.clamp(amount, 1, MAX_STACK_DROPS))
	amountBox.Text = tostring(amount)

	if currentHeldTemplate and currentHeldTemplate.Parent then
		local spawnedNow = 0
		for _ = 1, amount do
			if totalDropped >= MAX_STACK_DROPS then break end
			if spawnHeldVisual(totalDropped + 1, currentHeldTemplate, currentHeldId) then
				totalDropped += 1
				spawnedNow += 1
			end
		end
		if spawnedNow == 0 then
			statusLabel.Text = "No valid jet/item parts found"
			isDropping = false
			return
		end
	else
		statusLabel.Text = "Hold an item first to grab its ID"
		isDropping = false
		return
	end

	statusLabel.Text = "Dropped: " .. tostring(totalDropped) .. "/" .. tostring(MAX_STACK_DROPS)
	isDropping = false
end

dropBtn.Activated:Connect(dropHeldBatch)

dupeBtn.Activated:Connect(function()
	if dupeDebounce then return end
	dupeDebounce = true

	if dupeActive then
		currentDupeValue = currentDupeValue * 2
	else
		dupeActive = true
		currentDupeValue = BASE_DUPE_VALUE
	end

	dupeBtn.Text = "Dupe (x" .. tostring(currentDupeValue) .. ")"
	refreshHeldItem()
	local count = applyVisualDupe(currentHeldId, currentDupeValue)
	if count == 0 then
		count = applyVisualDupe("", currentDupeValue)
	end
	statusLabel.Text = "Duped to x" .. tostring(currentDupeValue) .. " (" .. tostring(count) .. " tags)"

	task.delay(0.2, function()
		dupeDebounce = false
	end)
end)

ownerBtn.Activated:Connect(function()
	ownerTitleActive = not ownerTitleActive
	refreshOverheadTags()
	if ownerTitleActive then
		ownerBtn.Text = "Role Owner: ON"
		statusLabel.Text = "Visual [OWNER] title enabled"
	else
		ownerBtn.Text = "Role Owner"
		statusLabel.Text = "Visual [OWNER] title removed"
	end
end)

stackBtn.Activated:Connect(function()
	stackModeActive = not stackModeActive
	if stackModeActive then
		stackBtn.Text = "Stack Mode: ON"
		stackBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
		statusLabel.Text = "Stack Mode ON (vertical tower)"
	else
		stackBtn.Text = "Stack Mode: OFF"
		stackBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
		statusLabel.Text = "Stack Mode OFF (normal drop)"
	end
end)

clearBtn.Activated:Connect(clearVisualDrops)

-- Extras handlers
scamBtn.Activated:Connect(function()
	local char = player.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if hum then
		hum:ChangeState(Enum.HumanoidStateType.Jumping)
	end
	refreshHeldItem()
	local reclaimed = #visualFolder:GetChildren()
	statusLabel.Text = "Fake jump + reclaimed " .. tostring(reclaimed) .. " visuals"
end)

speedBtn.Activated:Connect(function()
	local val = tonumber(speedBox.Text) or 32
	currentWalkSpeed = math.clamp(val, 1, 300)
	speedBox.Text = tostring(currentWalkSpeed)
	speedBoostActive = not speedBoostActive
	applyWalkSpeed()
	speedBtn.Text = speedBoostActive and ("Speed Boost: ON (" .. tostring(currentWalkSpeed) .. ")") or "Speed Boost: OFF"
	statusLabel.Text = speedBoostActive and ("WalkSpeed set to " .. tostring(currentWalkSpeed)) or "WalkSpeed reset to 16"
end)

flyBtn.Activated:Connect(function()
	local val = tonumber(flySpeedBox.Text) or 60
	currentFlySpeed = math.clamp(val, 5, 350)
	flySpeedBox.Text = tostring(currentFlySpeed)
	if flyActive then
		stopFly()
		flyBtn.Text = "Fly: OFF"
		statusLabel.Text = "Flight disabled"
	else
		startFly()
		flyBtn.Text = "Fly: ON (" .. tostring(currentFlySpeed) .. ")"
		statusLabel.Text = "Flight enabled"
	end
end)

rankBtn.Activated:Connect(function()
	local parsed = parseRankInput(rankBox.Text)
	currentRankText = parsed
	refreshOverheadTags()
	if currentRankText ~= "" then
		statusLabel.Text = "Visual rank set: [" .. currentRankText:upper() .. "]"
	else
		statusLabel.Text = "Visual rank cleared"
	end
end)

RunService.RenderStepped:Connect(function()
	if flyActive and flyBodyVelocity and flyBodyGyro then
		local char = player.Character
		local hum = char and char:FindFirstChildOfClass("Humanoid")
		local cam = workspace.CurrentCamera
		if hum and cam then
			local moveDir = hum.MoveDirection
			local vel = Vector3.zero
			if moveDir.Magnitude > 0.05 then
				vel = cam.CFrame.LookVector * (moveDir.Z * -1) * currentFlySpeed + cam.CFrame.RightVector * moveDir.X * currentFlySpeed
				if math.abs(cam.CFrame.LookVector.Y) < 0.25 then
					vel = Vector3.new(moveDir.X * currentFlySpeed, 0, moveDir.Z * currentFlySpeed)
					vel = cam.CFrame:VectorToWorldSpace(Vector3.new(moveDir.X, 0, moveDir.Z)).Unit * currentFlySpeed
				end
			end
			flyBodyVelocity.Velocity = vel
			flyBodyGyro.CFrame = CFrame.lookAt(flyBodyGyro.CFrame.Position, flyBodyGyro.CFrame.Position + cam.CFrame.LookVector)
		end
	end
end)

player.CharacterAdded:Connect(function(char)
	char:WaitForChild("Head", 5)
	stopFly()
	flyBtn.Text = "Fly: OFF"
	task.wait(0.2)
	applyWalkSpeed()
	refreshOverheadTags()
end)

UserInputService.InputBegan:Connect(function(input, processed)
	if not processed then
		if input.KeyCode == Enum.KeyCode.X then
			clearVisualDrops()
		elseif input.KeyCode == Enum.KeyCode.RightControl then
			screenGui.Enabled = not screenGui.Enabled
		end
	end
end)

refreshHeldItem()

task.spawn(function()
	while screenGui.Parent do
		task.wait(0.35)
		if screenGui.Parent then
			refreshHeldItem()
			if dupeActive then
				applyVisualDupe(currentHeldId, currentDupeValue)
			end
		end
	end
end)
