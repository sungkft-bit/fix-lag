-- lag-fix.lua | Roblox LocalScript | StarterPlayerScripts
-- v3: UI đẹp hơn — gradient, bo góc lớn, animation mượt, thu gọn được

local Players         = game:GetService("Players")
local ContentProvider = game:GetService("ContentProvider")
local RunService      = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService    = game:GetService("TweenService")

local player    = Players.LocalPlayer
local playerGui = player.PlayerGui
local camera    = workspace.CurrentCamera

local state = { anims = true, particles = true, shadows = true }

-- ===== CORE =====

local function killIdleAnims(root)
    for _, obj in ipairs(root:GetDescendants()) do
        pcall(function()
            if obj:IsA("Humanoid") then
                local anim = obj:FindFirstChildOfClass("Animator")
                if anim then
                    for _, tr in ipairs(anim:GetPlayingAnimationTracks()) do
                        if tr.Name:lower():find("idle") then tr:Stop(0) end
                    end
                end
            end
        end)
    end
end

local function preloadImages()
    local assets = {}
    for _, obj in ipairs(game:GetDescendants()) do
        pcall(function()
            if (obj:IsA("ImageLabel") or obj:IsA("ImageButton")) and obj.Image ~= "" then
                table.insert(assets, obj)
            elseif (obj:IsA("Decal") or obj:IsA("Texture")) and obj.Texture ~= "" then
                table.insert(assets, obj)
            end
        end)
    end
    task.spawn(function()
        pcall(ContentProvider.PreloadAsync, ContentProvider, assets)
        print(("[lag-fix] preloaded %d images"):format(#assets))
    end)
end

local function pruneEmptyText()
    local n = 0
    for _, obj in ipairs(playerGui:GetDescendants()) do
        pcall(function()
            if (obj:IsA("TextLabel") or obj:IsA("TextButton"))
                and obj.Text == "" and #obj:GetChildren() == 0
            then
                obj:Destroy(); n += 1
            end
        end)
    end
    print(("[lag-fix] xóa %d text rỗng"):format(n))
end

local function applyShadows()
    local n = 0
    for _, obj in ipairs(workspace:GetDescendants()) do
        pcall(function()
            if obj:IsA("BasePart") and obj.CastShadow then
                local s = obj.Size
                if s.X < 2 and s.Y < 2 and s.Z < 2 then
                    obj.CastShadow = false; n += 1
                end
            end
        end)
    end
    print(("[lag-fix] shadow off: %d parts"):format(n))
end

local DIST = 80
local function throttleParticles()
    local camPos = camera.CFrame.Position
    for _, obj in ipairs(workspace:GetDescendants()) do
        pcall(function()
            if obj:IsA("ParticleEmitter") or obj:IsA("Beam") then
                local p = obj.Parent
                if p and p:IsA("Attachment") then p = p.Parent end
                if p and p:IsA("BasePart") then
                    obj.Enabled = (p.Position - camPos).Magnitude <= DIST
                end
            end
        end)
    end
end

local function reEnableParticles()
    for _, obj in ipairs(workspace:GetDescendants()) do
        pcall(function()
            if obj:IsA("ParticleEmitter") or obj:IsA("Beam") then obj.Enabled = true end
        end)
    end
end

-- ===== GUI =====

local function buildGui()
    local old = playerGui:FindFirstChild("LagFixGui")
    if old then old:Destroy() end

    local sg = Instance.new("ScreenGui")
    sg.Name        = "LagFixGui"
    sg.ResetOnSpawn = false
    sg.Parent      = playerGui

    local frame = Instance.new("Frame")
    frame.Size             = UDim2.new(0, 200, 0, 270)
    frame.Position         = UDim2.new(0, 14, 0.5, -135)
    frame.BackgroundColor3 = Color3.fromRGB(18, 18, 26)
    frame.BorderSizePixel  = 0
    frame.ClipsDescendants = true
    frame.Parent           = sg
    Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 14)

    local stroke = Instance.new("UIStroke")
    stroke.Color      = Color3.fromRGB(90, 130, 220)
    stroke.Thickness  = 1
    stroke.Transparency = 0.5
    stroke.Parent     = frame

    -- Title bar với gradient
    local title = Instance.new("Frame")
    title.Size             = UDim2.new(1, 0, 0, 38)
    title.BackgroundColor3 = Color3.fromRGB(35, 35, 55)
    title.BorderSizePixel  = 0
    title.Parent           = frame
    Instance.new("UICorner", title).CornerRadius = UDim.new(0, 14)

    local gradient = Instance.new("UIGradient")
    gradient.Color = ColorSequence.new{
        ColorSequenceKeypoint.new(0, Color3.fromRGB(70, 90, 190)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(130, 70, 200)),
    }
    gradient.Rotation = 20
    gradient.Parent   = title

    local titleText = Instance.new("TextLabel")
    titleText.Size             = UDim2.new(1, -40, 1, 0)
    titleText.Position         = UDim2.new(0, 12, 0, 0)
    titleText.BackgroundTransparency = 1
    titleText.Text             = "⚡ LAG FIX"
    titleText.TextColor3       = Color3.new(1, 1, 1)
    titleText.TextSize         = 14
    titleText.Font             = Enum.Font.GothamBold
    titleText.TextXAlignment   = Enum.TextXAlignment.Left
    titleText.Parent           = title

    -- Nút thu gọn
    local collapseBtn = Instance.new("TextButton")
    collapseBtn.Size             = UDim2.new(0, 26, 0, 26)
    collapseBtn.Position         = UDim2.new(1, -32, 0, 6)
    collapseBtn.BackgroundTransparency = 1
    collapseBtn.Text             = "–"
    collapseBtn.TextColor3       = Color3.new(1, 1, 1)
    collapseBtn.TextSize         = 20
    collapseBtn.Font             = Enum.Font.GothamBold
    collapseBtn.Parent           = title

    -- Body chứa các nút
    local body = Instance.new("Frame")
    body.Size             = UDim2.new(1, 0, 1, -38)
    body.Position         = UDim2.new(0, 0, 0, 38)
    body.BackgroundTransparency = 1
    body.Parent           = frame

    -- Drag
    local dragging, ds, sp
    title.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1
            or i.UserInputType == Enum.UserInputType.Touch then
            dragging = true; ds = i.Position; sp = frame.Position
        end
    end)
    title.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1
            or i.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
    UserInputService.InputChanged:Connect(function(i)
        if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement
            or i.UserInputType == Enum.UserInputType.Touch) then
            local d = i.Position - ds
            frame.Position = UDim2.new(sp.X.Scale, sp.X.Offset + d.X,
                                       sp.Y.Scale, sp.Y.Offset + d.Y)
        end
    end)

    -- Collapse toggle (animate chiều cao)
    local collapsed = false
    local fullH, smallH = 270, 38
    collapseBtn.MouseButton1Click:Connect(function()
        collapsed = not collapsed
        collapseBtn.Text = collapsed and "+" or "–"
        TweenService:Create(frame, TweenInfo.new(0.25, Enum.EasingStyle.Quad),
            { Size = UDim2.new(0, 200, 0, collapsed and smallH or fullH) }
        ):Play()
    end)

    local function clr(on) return on
        and Color3.fromRGB(40, 175, 100)
        or  Color3.fromRGB(175, 60, 60)
    end

    local function hoverFx(btn, baseColor)
        btn.MouseEnter:Connect(function()
            TweenService:Create(btn, TweenInfo.new(0.12), {
                BackgroundColor3 = baseColor():Lerp(Color3.new(1,1,1), 0.15)
            }):Play()
        end)
        btn.MouseLeave:Connect(function()
            TweenService:Create(btn, TweenInfo.new(0.12), {
                BackgroundColor3 = baseColor()
            }):Play()
        end)
    end

    local function toggle(icon, label, yOff, startOn, onFlip)
        local btn = Instance.new("TextButton")
        btn.Size             = UDim2.new(1, -20, 0, 36)
        btn.Position         = UDim2.new(0, 10, 0, yOff)
        btn.BackgroundColor3 = clr(startOn)
        btn.BorderSizePixel  = 0
        btn.Text             = icon .. "  " .. label
        btn.TextColor3       = Color3.new(1, 1, 1)
        btn.TextSize         = 13
        btn.Font             = Enum.Font.GothamMedium
        btn.TextXAlignment   = Enum.TextXAlignment.Left
        btn.AutoButtonColor  = false
        btn.Parent           = body
        local pad = Instance.new("UIPadding", btn)
        pad.PaddingLeft = UDim.new(0, 12)
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 9)

        local on = startOn
        local function base() return clr(on) end
        hoverFx(btn, base)

        btn.MouseButton1Click:Connect(function()
            on = not on
            local target = clr(on)
            TweenService:Create(btn, TweenInfo.new(0.15), { BackgroundColor3 = target }):Play()
            btn.Text = icon .. "  " .. label
            onFlip(on)
        end)
        return btn
    end

    local function action(icon, label, yOff, fn)
        local btn = Instance.new("TextButton")
        btn.Size             = UDim2.new(1, -20, 0, 36)
        btn.Position         = UDim2.new(0, 10, 0, yOff)
        btn.BackgroundColor3 = Color3.fromRGB(55, 90, 180)
        btn.BorderSizePixel  = 0
        btn.Text             = icon .. "  " .. label
        btn.TextColor3       = Color3.new(1, 1, 1)
        btn.TextSize         = 13
        btn.Font             = Enum.Font.GothamMedium
        btn.TextXAlignment   = Enum.TextXAlignment.Left
        btn.AutoButtonColor  = false
        btn.Parent           = body
        local pad = Instance.new("UIPadding", btn)
        pad.PaddingLeft = UDim.new(0, 12)
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 9)

        hoverFx(btn, function() return Color3.fromRGB(55, 90, 180) end)

        btn.MouseButton1Click:Connect(function()
            btn.Text             = "⏳  " .. label
            TweenService:Create(btn, TweenInfo.new(0.15), { BackgroundColor3 = Color3.fromRGB(70, 70, 80) }):Play()
            task.spawn(function()
                fn()
                task.wait(0.35)
                btn.Text = "✓  " .. label
                TweenService:Create(btn, TweenInfo.new(0.2), { BackgroundColor3 = Color3.fromRGB(40, 140, 70) }):Play()
            end)
        end)
    end

    local Y, G = 14, 42
    toggle("🏃", "Idle Anims",    Y, true, function(on) state.anims     = on; if on then killIdleAnims(workspace) end end) Y += G
    toggle("✨", "Particles",     Y, true, function(on) state.particles = on; if not on then reEnableParticles() end end) Y += G
    toggle("🌑", "Small Shadows", Y, true, function(on) state.shadows   = on; if on then applyShadows() end end)          Y += G
    action("🖼️", "Preload Images", Y, preloadImages)                                                                      Y += G
    action("🗑️", "Xóa Text Rỗng",  Y, pruneEmptyText)
end

-- ===== HEARTBEAT =====
local lastA, lastP = 0, 0
RunService.Heartbeat:Connect(function()
    local t = tick()
    if state.anims     and t - lastA >= 5 then lastA = t; task.spawn(killIdleAnims, workspace) end
    if state.particles and t - lastP >= 2 then lastP = t; task.spawn(throttleParticles) end
end)

-- ===== INIT =====
task.wait(2)
buildGui()
applyShadows()
preloadImages()
killIdleAnims(workspace)
print("[lag-fix] ready")
