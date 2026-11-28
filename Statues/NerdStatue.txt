-- Common, Nerd Statue, $5/s

local MATERIAL = Enum.Material.SmoothPlastic
local DARK = Color3.fromRGB(28, 25, 29)
local YELLOW = Color3.fromRGB(255, 190, 37)
local LIGHT_YELLOW = Color3.fromRGB(255, 218, 91)
local WHITE = Color3.fromRGB(255, 250, 230)
local SCALE = 0.35

local function part(model, name, shape, size, cf, color, reflectance)
	local p = Instance.new("Part")
	p.Name = name
	p.Shape = shape
	p.Size = size
	p.CFrame = cf
	p.Color = color
	p.Material = MATERIAL
	p.Reflectance = reflectance or 0.08
	p.Anchored = false
	p.CanCollide = false
	p.TopSurface = Enum.SurfaceType.Smooth
	p.BottomSurface = Enum.SurfaceType.Smooth
	p.Parent = model
	return p
end

local function buildNerdStatue(baseCFrame)
	baseCFrame = baseCFrame or CFrame.new()
	local model = Instance.new("Model")
	model.Name = "NerdEmojiStatue"

	local BLOCK, BALL = Enum.PartType.Block, Enum.PartType.Ball
	local base = part(model, "PedestalBase", BLOCK, Vector3.new(10, 2, 10), baseCFrame * CFrame.new(0, 1, 0), Color3.fromRGB(220, 157, 26), 0.28)
	part(model, "PedestalColumn", BLOCK, Vector3.new(5, 3, 5), baseCFrame * CFrame.new(0, 3.5, 0), YELLOW, 0.28)
	model.PrimaryPart = base

	-- The plaque is attached to the visible front of the pedestal column.
	local plate = part(model, "Nameplate", BLOCK, Vector3.new(4.2, 0.8, 0.18), baseCFrame * CFrame.new(0, 3.5, -2.6), DARK, 0.15)
	local gui = Instance.new("SurfaceGui")
	gui.Face = Enum.NormalId.Front
	gui.SizingMode = Enum.SurfaceGuiSizingMode.PixelsPerStud
	gui.PixelsPerStud = 50
	gui.Parent = plate
	local label = Instance.new("TextLabel")
	label.Size = UDim2.fromScale(1, 1)
	label.BackgroundTransparency = 1
	label.Text = "NERD MODE"
	label.TextScaled = true
	label.Font = Enum.Font.GothamBold
	label.TextColor3 = Color3.fromRGB(255, 255, 255)
	label.Parent = gui

	local origin = baseCFrame * CFrame.new(0, 9.4, 0)
	local function H(x, y, z)
		return origin * CFrame.new(x, y, z)
	end
	local function ball(name, size, x, y, z, color, reflectance)
		return part(model, name, BALL, size, H(x, y, z), color, reflectance)
	end

	-- Yellow round with shine
	ball("EmojiFace", Vector3.new(8.4, 8.4, 4.6), 0, 0, 0, YELLOW, 0.28)
	

	-- Wide nerd glasses, eyes, and eyebrows
	for _, side in ipairs({-1, 1}) do
		local x = side * 1.8
		ball("EyeWhite", Vector3.new(1.25, 1.35, 0.35), x, 0.75, -2.14, WHITE)
		ball("Pupil", Vector3.new(0.48, 0.65, 0.22), x, 0.72, -2.37, DARK)
		ball("EyeGlint", Vector3.new(0.16, 0.18, 0.1), x - 0.1, 0.9, -2.5, WHITE, 0)

		local frameZ = -2.34
		part(model, "GlassesTop", BLOCK, Vector3.new(2.45, 0.22, 0.22), H(x, 1.65, frameZ), DARK)
		part(model, "GlassesBottom", BLOCK, Vector3.new(2.45, 0.22, 0.22), H(x, -0.02, frameZ), DARK)
		part(model, "GlassesSide", BLOCK, Vector3.new(0.22, 1.85, 0.22), H(x - side * 1.12, 0.82, frameZ), DARK)
		part(model, "GlassesSide", BLOCK, Vector3.new(0.22, 1.85, 0.22), H(x + side * 1.12, 0.82, frameZ), DARK)
		part(model, "Eyebrow", BLOCK, Vector3.new(1.45, 0.2, 0.18), H(x, 2.0, -2.2) * CFrame.Angles(0, 0, math.rad(side * -7)), DARK)
	end
		part(model, "GlassesBridge", BLOCK, Vector3.new(1.25, 0.22, 0.22), H(0, 0.95, -2.36), DARK)

	-- Big goofy grin with two prominent front teeth.

	part(model, "Smile", BLOCK, Vector3.new(2.45, 1.15, 0.22), H(0, -1.45, -2.13), DARK)
	part(model, "LeftBuckTooth", BLOCK, Vector3.new(0.72, 0.62, 0.14), H(-0.38, -1.13, -2.29), WHITE)
	part(model, "RightBuckTooth", BLOCK, Vector3.new(0.72, 0.62, 0.14), H(0.38, -1.13, -2.29), WHITE)

	model:SetAttribute("StatueId", "nerd_emoji")
	model:SetAttribute("DisplayName", "Nerd Emoji")
	model:SetAttribute("Rarity", "Common")
	model:ScaleTo(SCALE)
	model:PivotTo(baseCFrame * CFrame.new(0, SCALE, 0))

	-- Anchor the pedestal and weld every detail into the same rigid assembly.
	base.Anchored = true
	for _, item in ipairs(model:GetDescendants()) do
		if item:IsA("BasePart") and item ~= base then
			local weld = Instance.new("WeldConstraint")
			weld.Part0 = base
			weld.Part1 = item
			weld.Parent = base
		end
	end

	model.Parent = workspace
	return model
end

-- Secret shoutout to Mace & Logan
buildNerdStatue(CFrame.new(0, 0, 0))