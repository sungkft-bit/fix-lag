-- lag-fix.lua | Roblox LocalScript | StarterPlayerScripts
-- v2: pcall wrap, Attachment fix, GUI bật/tắt từng tính năng, draggable

local Players        = game:GetService("Players")
local ContentProvider = game:GetService("ContentProvider")
local RunService     = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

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
                        if tr.Name:lower():find("idle") then
                            tr:Stop(0)
                        end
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
                if p and p:IsA("Attachment") then p = p.Parent end -- fix Attachment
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
            if obj:IsA("ParticleEmitter") or obj:IsA("Beam") then
                obj.Enabled = true
            end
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
    frame.Size            = UDim2.new(0, 185, 0, 235)
    frame.Position        = UDim2.new(0, 12, 0.5, -117)
    frame.BackgroundColor3 = Color3.fromRGB(14, 14, 20)
    frame.BorderSizePixel = 0
    frame.Parent          = sg
    Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 10)

    -- Title / drag handle
    local title = Instance.new("TextLabel")
    title.Size             = UDim2.new(1, 0, 0, 32)
    title.BackgroundColor3 = Color3.fromRGB(28, 28, 42)
    title.BorderSizePixel  = 0
    title.Text             = "⚡  LAG FIX"
    title.TextColor3       = Color3.fromRGB(160, 210, 255)
    title.TextSize         = 13
    title.Font             = Enum.Font.GothamBold
    title.Parent           = frame
    Instance.new("UICorner", title).CornerRadius = UDim.new(0, 10)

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

    local function clr(on) return on
        and Color3.fromRGB(35, 170, 90)
        or  Color3.fromRGB(160, 50, 50)
    end

    local function toggle(label, yOff, startOn, onFlip)
        local btn = Instance.new("TextButton")
        btn.Size             = UDim2.new(1, -16, 0, 34)
        btn.Position         = UDim2.new(0, 8, 0, yOff)
        btn.BackgroundColor3 = clr(startOn)
        btn.BorderSizePixel  = 0
        btn.Text             = (startOn and "✓ " or "✗ ") .. label
        btn.TextColor3       = Color3.fromRGB(235, 235, 235)
        btn.TextSize         = 12
        btn.Font             = Enum.Font.Gotham
        btn.Parent           = frame
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 7)

        local on = startOn
        btn.MouseButton1Click:Connect(function()
            on = not on
            btn.BackgroundColor3 = clr(on)
            btn.Text = (on and "✓ " or "✗ ") .. label
            onFlip(on)
        end)
    end

    local function action(label, yOff, fn)
        local btn = Instance.new("TextButton")
        btn.Size             = UDim2.new(1, -16, 0, 34)
        btn.Position         = UDim2.new(0, 8, 0, yOff)
        btn.BackgroundColor3 = Color3.fromRGB(45, 75, 155)
        btn.BorderSizePixel  = 0
        btn.Text             = "▶ " .. label
        btn.TextColor3       = Color3.fromRGB(235, 235, 235)
        btn.TextSize         = 12
        btn.Font             = Enum.Font.Gotham
        btn.Parent           = frame
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 7)

        btn.MouseButton1Click:Connect(function()
            btn.Text             = "⏳ " .. label
            btn.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
            task.spawn(function()
                fn()
                task.wait(0.4)
                btn.Text             = "✓ " .. label
                btn.BackgroundColor3 = Color3.fromRGB(35, 120, 55)
            end)
        end)
    end

    local Y, G = 36, 39
    toggle("Idle Anims",    Y, true,  function(on) state.anims     = on; if on then killIdleAnims(workspace) end end) Y += G
    toggle("Particles",     Y, true,  function(on) state.particles = on; if not on then reEnableParticles() end end) Y += G
    toggle("Small Shadows", Y, true,  function(on) state.shadows   = on; if on then applyShadows() end end)          Y += G
    action("Preload Images",Y, preloadImages)                                                                         Y += G
    action("Xóa Text Rỗng", Y, pruneEmptyText)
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
