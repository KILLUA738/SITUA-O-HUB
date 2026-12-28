local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local GuiService = game:GetService("GuiService")
local VIM = game:GetService("VirtualInputManager")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local env = getgenv and getgenv() or _G

if env.RyuzakiCleanup then pcall(env.RyuzakiCleanup) end

local enabled = false
local lead = 0 -- segundos de antecedencia para compensar o atraso do toque
local useTouch = UIS.TouchEnabled
local connections, labels, states = {}, {}, {}

local gui = Instance.new("ScreenGui")
gui.Name = "RyuzakiHub"
gui.ResetOnSpawn = false
gui.DisplayOrder = 999
gui.Parent = (gethui and gethui()) or playerGui

local frame = Instance.new("Frame")
frame.Size = UDim2.fromOffset(200, 196)
frame.Position = UDim2.new(0, 12, 0.3, 0)
frame.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
frame.Active = true
frame.Parent = gui
Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 10)

local function make(class: string, text: string, x: number, y: number, w: number)
	local o = Instance.new(class)
	o.Size = UDim2.fromOffset(w, 30)
	o.Position = UDim2.fromOffset(x, y)
	o.BackgroundColor3 = Color3.fromRGB(38, 38, 46)
	o.TextColor3 = Color3.new(1, 1, 1)
	o.Font = Enum.Font.GothamBold
	o.TextSize = 13
	o.Text = text
	o.Parent = frame
	Instance.new("UICorner", o).CornerRadius = UDim.new(0, 8)
	return o
end

local title = make("TextLabel", "Ryuzaki Hub", 8, 6, 112)
local mini = make("TextButton", "-", 126, 6, 30)
local close = make("TextButton", "X", 162, 6, 30)
local toggle = make("TextButton", "Auto Perfeito: OFF", 8, 42, 184)
local minus = make("TextButton", "tarde", 8, 78, 40)
local ratioText = make("TextLabel", "adiantar: 0ms", 52, 78, 96)
local plus = make("TextButton", "cedo", 152, 78, 40)
local modeBtn = make("TextButton", useTouch and "clique: toque" or "clique: mouse", 8, 114, 184)
local status = make("TextLabel", "parado", 8, 150, 184)

local function track(c)
	table.insert(connections, c)
	return c
end

local function cleanup()
	enabled = false
	for _, c in ipairs(connections) do c:Disconnect() end
	table.clear(connections)
	gui:Destroy()
end
env.RyuzakiCleanup = cleanup

local function watch(o)
	if o:IsA("TextLabel") or o:IsA("TextButton") then
		if not o:IsDescendantOf(gui) then labels[o] = true end
	end
end
for _, o in ipairs(playerGui:GetDescendants()) do watch(o) end
track(playerGui.DescendantAdded:Connect(watch))
track(playerGui.DescendantRemoving:Connect(function(o)
	labels[o] = nil
	states[o] = nil
end))

local function visible(o: Instance): boolean
	while o and o ~= playerGui do
		if o:IsA("GuiObject") and not o.Visible then return false end
		if o:IsA("ScreenGui") and not o.Enabled then return false end
		o = o.Parent
	end
	return true
end

local function center(o)
	return o.AbsolutePosition + o.AbsoluteSize / 2
end

local function click(o)
	local pos = center(o)
	local screen = o:FindFirstAncestorOfClass("ScreenGui")
	if screen and not screen.IgnoreGuiInset then
		pos += GuiService:GetGuiInset()
	end
	task.spawn(function()
		if useTouch then
			VIM:SendTouchEvent(7, 0, pos.X, pos.Y)
			task.wait()
			VIM:SendTouchEvent(7, 2, pos.X, pos.Y)
		else
			VIM:SendMouseButtonEvent(pos.X, pos.Y, 0, true, game, 0)
			task.wait()
			VIM:SendMouseButtonEvent(pos.X, pos.Y, 0, false, game, 0)
		end
	end)
end

-- o anel e o objeto concentrico que esta encolhendo; o resto e o botao
local function process(label)
	local parent = label.Parent
	if not parent then return end
	local root = parent.Parent and parent.Parent:IsA("GuiObject") and parent.Parent or parent

	local st = states[label]
	if not st then
		st = { sizes = {}, clicked = false }
		states[label] = st
	end

	local c = center(label)
	local objects = root:GetDescendants()
	table.insert(objects, root)

	local ring, ringSize, static = nil, math.huge, {}
	for _, o in ipairs(objects) do
		if o:IsA("GuiObject") and visible(o) then
			local s = o.AbsoluteSize
			if s.X > 10 and math.abs(s.X - s.Y) < 6 and (center(o) - c).Magnitude < 8 then
				local last = st.sizes[o]
				st.sizes[o] = s.X
				if last and s.X > last + 8 then
					st.clicked, st.core, st.ring = false, nil, nil
					st.hist = nil
				end
				if o ~= label and (o == st.ring or (last and s.X < last - 0.5)) then
					if s.X < ringSize then ring, ringSize = o, s.X end
				else
					table.insert(static, s.X)
				end
			end
		end
	end

	if not ring then return end
	st.ring = ring

	if not st.core then
		local core = label.AbsoluteSize.Y
		for _, size in ipairs(static) do
			if size > core and size < ringSize * 0.75 then core = size end
		end
		st.core = core
	end

	-- velocidade do anel nos ultimos ~120ms, para prever quando encosta no botao
	local now = os.clock()
	st.hist = st.hist or {}
	table.insert(st.hist, { t = now, s = ringSize })
	while #st.hist > 2 and now - st.hist[1].t > 0.12 do
		table.remove(st.hist, 1)
	end
	local first = st.hist[1]
	local speed = now > first.t and (first.s - ringSize) / (now - first.t) or 0
	if speed <= 0 then return end

	local remaining = (ringSize - st.core) / speed
	status.Text = string.format("falta %dms", math.max(0, math.floor(remaining * 1000)))

	-- trava: nunca toca com o anel ainda longe do botao
	if not st.clicked and remaining <= lead and ringSize <= st.core * 1.4 then
		st.clicked = true
		click(label)
		status.Text = "clicou " .. label.Text
	end
end

track(RunService.RenderStepped:Connect(function()
	if not enabled then return end
	for label in pairs(labels) do
		if string.match(label.Text, "^%s*%d+%s*$") and visible(label) then
			process(label)
		else
			states[label] = nil
		end
	end
end))

track(toggle.Activated:Connect(function()
	enabled = not enabled
	table.clear(states)
	toggle.Text = "Auto Perfeito: " .. (enabled and "ON" or "OFF")
	toggle.BackgroundColor3 = enabled and Color3.fromRGB(40, 130, 70) or Color3.fromRGB(38, 38, 46)
	status.Text = enabled and "esperando peixe" or "parado"
end))

local function setLead(v: number)
	lead = math.clamp(v, -0.15, 0.1)
	ratioText.Text = string.format("adiantar: %dms", math.floor(lead * 1000 + 0.5))
end
track(minus.Activated:Connect(function() setLead(lead - 0.01) end))
track(plus.Activated:Connect(function() setLead(lead + 0.01) end))

local minimized = false
track(mini.Activated:Connect(function()
	minimized = not minimized
	for _, o in ipairs({ toggle, minus, ratioText, plus, modeBtn, status }) do
		o.Visible = not minimized
	end
	mini.Text = minimized and "+" or "-"
	frame.Size = UDim2.fromOffset(200, minimized and 42 or 196)
end))
track(modeBtn.Activated:Connect(function()
	useTouch = not useTouch
	modeBtn.Text = useTouch and "clique: toque" or "clique: mouse"
end))
track(close.Activated:Connect(cleanup))

local dragStart, frameStart
title.Active = true
track(title.InputBegan:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then
		dragStart, frameStart = i.Position, frame.Position
	end
end))
track(UIS.InputChanged:Connect(function(i)
	if dragStart and (i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseMovement) then
		local d = i.Position - dragStart
		frame.Position = UDim2.new(frameStart.X.Scale, frameStart.X.Offset + d.X, frameStart.Y.Scale, frameStart.Y.Offset + d.Y)
	end
end))
track(UIS.InputEnded:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then
		dragStart = nil
	end
end))
