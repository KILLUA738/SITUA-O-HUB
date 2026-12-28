local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local lp = Players.LocalPlayer
local env = getgenv and getgenv() or _G
if env.SinucaStop then pcall(env.SinucaStop) end

local margem, inverter, ligado = 0, false, true
local bolas, branca, raio, mesa = {}, nil, 0.3, nil
local tacos = {}
local ultimoTaco, anteriores, parado = nil, {}, 0
local buracos = {}
local tempoMexendo = 0
local alvoMira = nil

local pasta = Instance.new("Folder")
pasta.Name = "SinucaESP"
pasta.Parent = workspace.CurrentCamera

local gui = Instance.new("ScreenGui")
gui.ResetOnSpawn = false
gui.Parent = lp:WaitForChild("PlayerGui")

local UIS = game:GetService("UserInputService")

local function criar(classe, pai, props)
	local o = Instance.new(classe)
	for k, v in props do o[k] = v end
	o.Parent = pai
	return o
end

local function canto(o)
	criar("UICorner", o, { CornerRadius = UDim.new(0, 8) })
	return o
end

local painel = canto(criar("Frame", gui, {
	Size = UDim2.fromOffset(190, 184),
	Position = UDim2.new(0, 12, 0.35, 0),
	BackgroundColor3 = Color3.fromRGB(22, 22, 26),
	BorderSizePixel = 0,
}))

local titulo = criar("TextLabel", painel, {
	Size = UDim2.new(1, -36, 0, 32),
	Position = UDim2.fromOffset(10, 0),
	BackgroundTransparency = 1,
	Text = "Ryuzaki Hub",
	TextColor3 = Color3.new(1, 1, 1),
	TextSize = 14,
	Font = Enum.Font.GothamBold,
	TextXAlignment = Enum.TextXAlignment.Left,
	Active = true,
})

local corpo = criar("Frame", painel, {
	Size = UDim2.new(1, -16, 1, -36),
	Position = UDim2.fromOffset(8, 32),
	BackgroundTransparency = 1,
})

local function botao(pai, texto, pos, tam, acao)
	local b = canto(criar("TextButton", pai, {
		Position = pos,
		Size = tam,
		BackgroundColor3 = Color3.fromRGB(42, 42, 50),
		BorderSizePixel = 0,
		Text = texto,
		TextColor3 = Color3.new(1, 1, 1),
		TextSize = 13,
		Font = Enum.Font.GothamBold,
	}))
	b.Activated:Connect(function() acao(b) end)
	return b
end

local verde = Color3.fromRGB(35, 130, 75)

local liga = botao(corpo, "ESP: ON", UDim2.fromOffset(0, 0), UDim2.new(1, 0, 0, 32), function(b)
	ligado = not ligado
	b.Text = ligado and "ESP: ON" or "ESP: OFF"
	b.BackgroundColor3 = ligado and verde or Color3.fromRGB(42, 42, 50)
end)
liga.BackgroundColor3 = verde

botao(corpo, "Limpar mira", UDim2.fromOffset(0, 38), UDim2.new(1, 0, 0, 32), function()
	alvoMira = nil
end)
botao(corpo, "Mesa -", UDim2.fromOffset(0, 76), UDim2.new(0.5, -3, 0, 32), function()
	margem += 0.1
end)
botao(corpo, "Mesa +", UDim2.new(0.5, 3, 0, 76), UDim2.new(0.5, -3, 0, 32), function()
	margem -= 0.1
end)

local status = criar("TextLabel", corpo, {
	Position = UDim2.fromOffset(0, 114),
	Size = UDim2.new(1, 0, 0, 28),
	BackgroundTransparency = 1,
	TextColor3 = Color3.fromRGB(170, 170, 180),
	TextSize = 11,
	TextWrapped = true,
	Font = Enum.Font.Gotham,
	Text = "procurando...",
})

botao(painel, "-", UDim2.new(1, -30, 0, 4), UDim2.fromOffset(24, 24), function(b)
	corpo.Visible = not corpo.Visible
	b.Text = corpo.Visible and "-" or "+"
	painel.Size = UDim2.fromOffset(190, corpo.Visible and 184 or 32)
end)

local toque, inicio, origem
titulo.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
		toque, inicio, origem = input, input.Position, painel.Position
	end
end)

local arrastar = UIS.InputChanged:Connect(function(input)
	if toque and (input == toque or input.UserInputType == Enum.UserInputType.MouseMovement) then
		local d = input.Position - inicio
		painel.Position = origem + UDim2.fromOffset(d.X, d.Y)
	end
end)

local soltar = UIS.InputEnded:Connect(function(input)
	if toque and (input == toque or input.UserInputType == Enum.UserInputType.MouseButton1) then
		toque = nil
	end
end)

local function procurarBolas()
	local grupos = {}
	tacos = {}
	buracos = {}
	local char = lp.Character
	local root = char and char:FindFirstChild("HumanoidRootPart")
	for _, p in workspace:GetDescendants() do
		if p:IsA("BasePart") and not p:IsDescendantOf(pasta)
			and (not root or (p.Position - root.Position).Magnitude < 45) then
			local d = p.Size
			local maior = math.max(d.X, d.Y, d.Z)
			local meio = d.X + d.Y + d.Z - maior - math.min(d.X, d.Y, d.Z)
			if maior > 3 and meio < 0.6 then table.insert(tacos, p) end
			local n = p.Name:lower()
			if maior < 2 and (n:find("pocket") or n:find("cacapa") or n:find("buraco") or n:find("hole")) then
				table.insert(buracos, p)
			end
			local s = p.Size
			local nome = p.Name:lower()
			local redonda = (p:IsA("Part") and p.Shape == Enum.PartType.Ball)
				or nome:find("ball") or nome:find("bola")
				or (p:IsA("MeshPart") and s.X < 1.5)
			if redonda and p.Transparency < 0.9 and s.X < 3 and math.abs(s.X - s.Y) < 0.05 and math.abs(s.X - s.Z) < 0.05 then
				local k = math.floor(s.X * 20 + 0.5)
				grupos[k] = grupos[k] or {}
				table.insert(grupos[k], p)
			end
		end
	end
	local melhor = {}
	for _, g in grupos do
		if #g > #melhor then melhor = g end
	end
	local anterior = branca
	bolas, branca = melhor, nil
	if anterior and table.find(bolas, anterior) then branca = anterior end
	for _, b in bolas do
		if branca then break end
		local n = b.Name:lower()
		if n:find("cue") or n:find("branca") or n:find("white") or n == "0" then branca = b break end
	end
	if not branca then
		for _, b in bolas do
			local c = b.Color
			if c.R > 0.75 and c.G > 0.75 and c.B > 0.7 then branca = b break end
		end
	end
	if not branca then mesa = nil return end
	raio = branca.Size.X / 2
	if mesa and (branca.Position - mesa.c).Magnitude < math.max(mesa.hx, mesa.hz) * 1.3 then return end

	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	local ignorar = table.clone(bolas)
	table.insert(ignorar, pasta)
	params.FilterDescendantsInstances = ignorar
	local hit = workspace:Raycast(branca.Position, Vector3.new(0, -raio * 6, 0), params)
	if not hit then return end

	local felt = hit.Instance
	local cf, s = felt.CFrame, felt.Size
	local eixos = {
		{ v = cf.RightVector, t = s.X },
		{ v = cf.UpVector, t = s.Y },
		{ v = cf.LookVector, t = s.Z },
	}
	table.sort(eixos, function(a, b) return math.abs(a.v.Y) < math.abs(b.v.Y) end)
	local a, b = eixos[1], eixos[2]
	if b.t > a.t then a, b = b, a end
	mesa = { c = felt.Position, x = a.v, z = b.v, hx = a.t / 2, hz = b.t / 2 }
end

local function para2D(p)
	local d = p - mesa.c
	return Vector2.new(d:Dot(mesa.x), d:Dot(mesa.z))
end

local function para3D(v)
	local p = mesa.c + mesa.x * v.X + mesa.z * v.Y
	return Vector3.new(p.X, branca.Position.Y, p.Z)
end

local function direcao()
	if not alvoMira then
		local v = workspace.CurrentCamera.CFrame.LookVector
		local c = Vector2.new(v:Dot(mesa.x), v:Dot(mesa.z))
		if c.Magnitude < 0.01 then return nil, "gire a camera" end
		return c.Unit, "camera"
	end
	local d = alvoMira - para2D(branca.Position)
	if d.Magnitude < raio then return nil, "toque mais longe" end
	return d.Unit, "travada"
end

local toques = {}
local tocar = UIS.InputBegan:Connect(function(input, usado)
	if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
		toques[input] = Vector2.new(input.Position.X, input.Position.Y)
	end
end)

local largar = UIS.InputEnded:Connect(function(input)
	local comeco = toques[input]
	toques[input] = nil
	if not comeco or not mesa or not branca then return end
	local fim = Vector2.new(input.Position.X, input.Position.Y)
	if (fim - comeco).Magnitude > 15 then return end
	local ray = workspace.CurrentCamera:ScreenPointToRay(fim.X, fim.Y)
	if math.abs(ray.Direction.Y) < 0.01 then return end
	local t = (branca.Position.Y - ray.Origin.Y) / ray.Direction.Y
	if t <= 0 then return end
	local v = para2D(ray.Origin + ray.Direction * t)
	if math.abs(v.X) <= mesa.hx and math.abs(v.Y) <= mesa.hz then
		alvoMira = v
	end
end)

local usados = 0
local pool = {}

local function peca(forma, tamanho, cf, cor)
	usados += 1
	local p = pool[usados]
	if not p then
		p = Instance.new("Part")
		p.Anchored = true
		p.CanCollide, p.CanQuery, p.CanTouch, p.CastShadow = false, false, false, false
		p.Material = Enum.Material.Neon
		p.Parent = pasta
		pool[usados] = p
	end
	p.Shape, p.Size, p.CFrame, p.Color = forma, tamanho, cf, cor
	p.Transparency = 0.25
end

local function linha(a, b, cor)
	local A, B = para3D(a), para3D(b)
	local len = (B - A).Magnitude
	if len < 0.01 then return end
	peca(Enum.PartType.Block, Vector3.new(0.07, 0.07, len), CFrame.lookAt((A + B) / 2, B), cor)
end

local function esfera(v, d, cor)
	peca(Enum.PartType.Ball, Vector3.one * d, CFrame.new(para3D(v)), cor)
end

local function cacapas()
	local x, z = mesa.hx - margem, mesa.hz - margem
	local reais = {}
	for _, p in buracos do
		local v = para2D(p.Position)
		if math.abs(v.X) < mesa.hx + 1 and math.abs(v.Y) < mesa.hz + 1 then
			table.insert(reais, v)
		end
	end
	if #reais == 6 then return reais end
	return {
		Vector2.new(-x, -z), Vector2.new(0, -z), Vector2.new(x, -z),
		Vector2.new(-x, z), Vector2.new(0, z), Vector2.new(x, z),
	}
end

local function rolar(pos, dir, ignorar, cor, resto)
	local hx, hz = mesa.hx - margem - raio, mesa.hz - margem - raio
	for _ = 1, 5 do
		local t, tipo, alvo = resto, "fim", nil
		local tx = dir.X > 0 and (hx - pos.X) / dir.X or dir.X < 0 and (-hx - pos.X) / dir.X or math.huge
		local tz = dir.Y > 0 and (hz - pos.Y) / dir.Y or dir.Y < 0 and (-hz - pos.Y) / dir.Y or math.huge
		if tx >= 0 and tx < t then t, tipo = tx, "x" end
		if tz >= 0 and tz < t then t, tipo = tz, "z" end

		for _, b in bolas do
			if b.Parent and not ignorar[b] and math.abs(b.Position.Y - branca.Position.Y) < raio then
				local m = para2D(b.Position) - pos
				local proj = m:Dot(dir)
				local q = (raio * 2) ^ 2 - (m:Dot(m) - proj * proj)
				if proj > 0 and q > 0 then
					local th = math.max(proj - math.sqrt(q), 0)
					if th < t then t, tipo, alvo = th, "bola", b end
				end
			end
		end

		for _, c in cacapas() do
			local m = c - pos
			local proj = m:Dot(dir)
			if proj > 0 and proj <= t + raio * 2 and (m - dir * proj).Magnitude < raio * 1.1 then
				linha(pos, c, cor)
				esfera(c, raio * 4, Color3.fromRGB(0, 255, 90))
				return
			end
		end

		local fim = pos + dir * t
		linha(pos, fim, cor)
		resto -= t
		if tipo == "bola" then
			return fim, dir, alvo
		elseif tipo == "x" then
			dir = Vector2.new(-dir.X, dir.Y)
		elseif tipo == "z" then
			dir = Vector2.new(dir.X, -dir.Y)
		else
			esfera(fim, raio * 2, cor)
			return
		end
		pos = fim
	end
end

local function desenhar()
	usados = 0
	if ligado and branca and branca.Parent and mesa then
		local dir, fonte = direcao()
		status.Text = `bolas: {#bolas} | mira: {fonte}`
		if dir then
			local ig = { [branca] = true }
			local branco = Color3.new(1, 1, 1)
			local amarelo = Color3.fromRGB(255, 220, 0)
			local fantasma, d, alvo = rolar(para2D(branca.Position), dir, ig, branco, 60)
			if alvo then
				esfera(fantasma, raio * 2, branco)
				local centro = para2D(alvo.Position)
				local n = (centro - fantasma).Unit
				ig[alvo] = true
				rolar(centro, n, ig, amarelo, 30)
				local tang = d - n * d:Dot(n)
				if tang.Magnitude > 0.05 then
					rolar(fantasma, tang.Unit, ig, Color3.fromRGB(0, 200, 255), 8)
				end
			end
		end
		for _, c in cacapas() do
			esfera(c, raio, Color3.fromRGB(255, 60, 60))
		end
		for _, b in bolas do
			if b.Parent and math.abs(b.Position.Y - branca.Position.Y) < raio then
				peca(Enum.PartType.Ball, Vector3.one * raio * 2.5, CFrame.new(b.Position), Color3.fromRGB(0, 220, 255))
				pool[usados].Transparency = 0.6
			end
		end
	else
		status.Text = ligado and `sem mesa | bolas: {#bolas}` or "desligado"
	end
	for i = usados + 1, #pool do
		pool[i].Transparency = 1
	end
end

local scan, quadro = 0, 0
local conn = RunService.Heartbeat:Connect(function(dt)
	scan -= dt
	quadro -= dt
	if scan <= 0 then
		scan = 3
		local ok, erro = pcall(procurarBolas)
		if not ok then status.Text = "erro: " .. tostring(erro) end
	end
	if quadro <= 0 then
		quadro = 0.1
		local ok, erro = pcall(desenhar)
		if not ok then status.Text = "erro: " .. tostring(erro) end
	end
end)

env.SinucaStop = function()
	conn:Disconnect()
	arrastar:Disconnect()
	soltar:Disconnect()
	tocar:Disconnect()
	largar:Disconnect()
	pasta:Destroy()
	gui:Destroy()
end
