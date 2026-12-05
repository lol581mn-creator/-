local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local SoundService = game:GetService("SoundService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- قائمة السيارات النادرة المستخرجة من دليل السيارات
local RareCars = {
	"هيميرو إتش إتش 2 2009",
	"ليكسون LX IS2 2016",
	"كاديلو CT5 2020",
	"هيونداك إكسوسو 2004",
	"جينوس جي جي 8 2021",
	"جيبو شيرووكو تراكهاوك 2018",
	"مازيراتو إم سي إم سي 2 2021",
	"مسابقة بي ام وي إي إم 3 2021",
	"أودو RS4 أفانت 2023",
	"تويوتو مارك 1992 II",
	"التقاط 2006 AAN",
	"نطاسات - سفاري أزرق 2008",
	"شيفرون كورفيتو 2015",
	"دورية نيسسات المحلية 2003",
	"جيمز سيررو 2021",
	"دورية نيسات 2025 2025",
	"كلوزر شاس أأن 2009",
	"ليكسون LX LX6 سبورت 2022",
	"نطاسات - سفاري رمادي 2008",
	"تيسلو موديل 3 2018",
	"ميتسوبيشو باجيرو سبورت 2020"
}

local detectionEnabled = true
local uiVisible = true
local notifiedCars = {}
local highlightedCars = {}

-- إنشاء واجهة المستخدم الرئيسية
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "RareCarSystemGui"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

-- زر صغير لإعادة إظهار الواجهة إذا أخفيتها
local showUiButton = Instance.new("TextButton")
showUiButton.Name = "ShowUiButton"
showUiButton.Size = UDim2.new(0, 120, 0, 34)
showUiButton.Position = UDim2.new(0, 16, 0.5, -17)
showUiButton.BackgroundColor3 = Color3.fromRGB(22, 24, 29)
showUiButton.Text = "إظهار الواجهة"
showUiButton.TextColor3 = Color3.fromRGB(255, 215, 0)
showUiButton.TextSize = 14
showUiButton.Font = Enum.Font.GothamBold
showUiButton.Visible = false
showUiButton.Parent = screenGui

local showUiCorner = Instance.new("UICorner")
showUiCorner.CornerRadius = UDim.new(0, 8)
showUiCorner.Parent = showUiButton

local showUiStroke = Instance.new("UIStroke")
showUiStroke.Color = Color3.fromRGB(255, 200, 40)
showUiStroke.Thickness = 1.5
showUiStroke.Parent = showUiButton

-- لوحة التحكم الرئيسية
local controlFrame = Instance.new("Frame")
controlFrame.Name = "ControlPanel"
controlFrame.Size = UDim2.new(0, 230, 0, 132)
controlFrame.Position = UDim2.new(0, 16, 0.5, -66)
controlFrame.BackgroundColor3 = Color3.fromRGB(20, 22, 27)
controlFrame.BorderSizePixel = 0
controlFrame.Parent = screenGui

local panelCorner = Instance.new("UICorner")
panelCorner.CornerRadius = UDim.new(0, 12)
panelCorner.Parent = controlFrame

local panelStroke = Instance.new("UIStroke")
panelStroke.Color = Color3.fromRGB(255, 200, 40)
panelStroke.Thickness = 1.8
panelStroke.Parent = controlFrame

local panelTitle = Instance.new("TextLabel")
panelTitle.Size = UDim2.new(1, -16, 0, 28)
panelTitle.Position = UDim2.new(0, 8, 0, 6)
panelTitle.BackgroundTransparency = 1
panelTitle.Text = "رادار السيارات النادرة"
panelTitle.TextColor3 = Color3.fromRGB(255, 215, 0)
panelTitle.TextSize = 16
panelTitle.Font = Enum.Font.GothamBold
panelTitle.TextXAlignment = Enum.TextXAlignment.Right
panelTitle.Parent = controlFrame

local statusLabel = Instance.new("TextLabel")
statusLabel.Size = UDim2.new(1, -16, 0, 20)
statusLabel.Position = UDim2.new(0, 8, 0, 32)
statusLabel.BackgroundTransparency = 1
statusLabel.Text = "الحالة: مفعّل"
statusLabel.TextColor3 = Color3.fromRGB(90, 235, 130)
statusLabel.TextSize = 13
statusLabel.Font = Enum.Font.GothamMedium
statusLabel.TextXAlignment = Enum.TextXAlignment.Right
statusLabel.Parent = controlFrame

-- زر تشغيل / إيقاف الكشف
local toggleButton = Instance.new("TextButton")
toggleButton.Name = "ToggleDetectionButton"
toggleButton.Size = UDim2.new(1, -20, 0, 34)
toggleButton.Position = UDim2.new(0, 10, 0, 56)
toggleButton.BackgroundColor3 = Color3.fromRGB(35, 145, 75)
toggleButton.Text = "إيقاف الكشف"
toggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
toggleButton.TextSize = 14
toggleButton.Font = Enum.Font.GothamBold
toggleButton.Parent = controlFrame

local toggleCorner = Instance.new("UICorner")
toggleCorner.CornerRadius = UDim.new(0, 8)
toggleCorner.Parent = toggleButton

-- زر إخفاء الواجهة
local hideButton = Instance.new("TextButton")
hideButton.Name = "HideUiButton"
hideButton.Size = UDim2.new(1, -20, 0, 26)
hideButton.Position = UDim2.new(0, 10, 0, 96)
hideButton.BackgroundColor3 = Color3.fromRGB(45, 49, 58)
hideButton.Text = "إخفاء الواجهة"
hideButton.TextColor3 = Color3.fromRGB(225, 225, 225)
hideButton.TextSize = 13
hideButton.Font = Enum.Font.GothamMedium
hideButton.Parent = controlFrame

local hideCorner = Instance.new("UICorner")
hideCorner.CornerRadius = UDim.new(0, 8)
hideCorner.Parent = hideButton

-- بانر التنبيه العلوي
local alertFrame = Instance.new("Frame")
alertFrame.Name = "AlertFrame"
alertFrame.Size = UDim2.new(0, 380, 0, 75)
alertFrame.Position = UDim2.new(0.5, -190, 0, -90)
alertFrame.BackgroundColor3 = Color3.fromRGB(22, 24, 29)
alertFrame.BorderSizePixel = 0
alertFrame.Parent = screenGui

local alertCorner = Instance.new("UICorner")
alertCorner.CornerRadius = UDim.new(0, 12)
alertCorner.Parent = alertFrame

local alertStroke = Instance.new("UIStroke")
alertStroke.Color = Color3.fromRGB(255, 200, 40)
alertStroke.Thickness = 2
alertStroke.Parent = alertFrame

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -24, 0, 26)
titleLabel.Position = UDim2.new(0, 12, 0, 8)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "🚨 تم رصد سيارة نادرة!"
titleLabel.TextColor3 = Color3.fromRGB(255, 215, 0)
titleLabel.TextSize = 18
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextXAlignment = Enum.TextXAlignment.Right
titleLabel.Parent = alertFrame

local detailLabel = Instance.new("TextLabel")
detailLabel.Size = UDim2.new(1, -24, 0, 28)
detailLabel.Position = UDim2.new(0, 12, 0, 36)
detailLabel.BackgroundTransparency = 1
detailLabel.Text = ""
detailLabel.TextColor3 = Color3.fromRGB(240, 240, 240)
detailLabel.TextSize = 15
detailLabel.Font = Enum.Font.GothamMedium
detailLabel.TextXAlignment = Enum.TextXAlignment.Right
detailLabel.Parent = alertFrame

-- صوت تنبيه بسيط
local alertSound = Instance.new("Sound")
alertSound.SoundId = "rbxassetid://9118823107"
alertSound.Volume = 0.6
alertSound.Parent = SoundService

local activeAlertToken = 0

local function showAlert(carName)
	if not detectionEnabled or not uiVisible then return end

	activeAlertToken += 1
	local currentToken = activeAlertToken

	detailLabel.Text = "السيارة: " .. carName
	alertSound:Play()

	local showTween = TweenService:Create(
		alertFrame,
		TweenInfo.new(0.35, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
		{ Position = UDim2.new(0.5, -190, 0, 20) }
	)
	showTween:Play()

	task.delay(4, function()
		if activeAlertToken == currentToken then
			local hideTween = TweenService:Create(
				alertFrame,
				TweenInfo.new(0.35, Enum.EasingStyle.Quad, Enum.EasingDirection.In),
				{ Position = UDim2.new(0.5, -190, 0, -90) }
			)
			hideTween:Play()
		end
	end)
end

local function isRareCar(name)
	local lowerName = string.lower(name)
	for _, rareName in ipairs(RareCars) do
		if string.find(lowerName, string.lower(rareName), 1, true) then
			return true
		end
	end
	return false
end

local function highlightCar(obj)
	if not detectionEnabled then return end
	if obj:FindFirstChild("RareCarHighlight") then return end

	local hl = Instance.new("Highlight")
	hl.Name = "RareCarHighlight"
	hl.FillColor = Color3.fromRGB(255, 215, 0)
	hl.OutlineColor = Color3.fromRGB(255, 0, 0)
	hl.FillTransparency = 0.45
	hl.OutlineTransparency = 0
	hl.Adornee = obj
	hl.Parent = obj

	table.insert(highlightedCars, hl)
end

local function clearHighlights()
	for _, hl in ipairs(highlightedCars) do
		if hl and hl.Parent then
			hl:Destroy()
		end
	end
	table.clear(highlightedCars)
end

local function handleRareCar(obj, playAlert)
	if not detectionEnabled then return end
	highlightCar(obj)

	if playAlert and not notifiedCars[obj] then
		notifiedCars[obj] = true
		showAlert(obj.Name)
	end
end

local function scanWorkspace(playAlertForExisting)
	if not detectionEnabled then return end

	for _, item in ipairs(workspace:GetDescendants()) do
		if (item:IsA("Model") or item:IsA("Folder")) and isRareCar(item.Name) then
			handleRareCar(item, playAlertForExisting)
		end
	end
end

local function setDetectionState(enabled)
	detectionEnabled = enabled

	if detectionEnabled then
		statusLabel.Text = "الحالة: مفعّل"
		statusLabel.TextColor3 = Color3.fromRGB(90, 235, 130)
		toggleButton.Text = "إيقاف الكشف"
		toggleButton.BackgroundColor3 = Color3.fromRGB(35, 145, 75)
		scanWorkspace(false)
	else
		statusLabel.Text = "الحالة: متوقف"
		statusLabel.TextColor3 = Color3.fromRGB(255, 105, 105)
		toggleButton.Text = "تشغيل الكشف"
		toggleButton.BackgroundColor3 = Color3.fromRGB(175, 45, 45)
		clearHighlights()
		alertFrame.Position = UDim2.new(0.5, -190, 0, -90)
	end
end

local function setUiVisible(visible)
	uiVisible = visible
	controlFrame.Visible = visible
	showUiButton.Visible = not visible

	if not visible then
		alertFrame.Position = UDim2.new(0.5, -190, 0, -90)
	end
end

toggleButton.MouseButton1Click:Connect(function()
	setDetectionState(not detectionEnabled)
end)

hideButton.MouseButton1Click:Connect(function()
	setUiVisible(false)
end)

showUiButton.MouseButton1Click:Connect(function()
	setUiVisible(true)
end)

-- فحص أولي عند الدخول
scanWorkspace(false)

-- متابعة أي سيارة نادرة ترسبن لاحقاً
workspace.DescendantAdded:Connect(function(descendant)
	if not detectionEnabled then return end

	if descendant:IsA("Model") or descendant:IsA("Folder") then
		if isRareCar(descendant.Name) then
			task.wait(0.25)
			if detectionEnabled and descendant.Parent then
				handleRareCar(descendant, true)
			end
		end
	end
end)
