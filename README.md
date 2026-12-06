-- lag-fix.lua | Roblox LocalScript | Place in StarterPlayerScripts
-- Kills idle animations, preloads image assets, prunes empty TextLabels

local Players = game:GetService("Players")
local ContentProvider = game:GetService("ContentProvider")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()

-- 1. Kill all idle/stopped AnimationTracks trên mọi Humanoid trong workspace
local function killIdleAnims(root)
    for _, obj in ipairs(root:GetDescendants()) do
        if obj:IsA("Humanoid") then
            local animator = obj:FindFirstChildOfClass("Animator")
            if animator then
                for _, track in ipairs(animator:GetPlayingAnimationTracks()) do
                    -- dừng track có weight thấp hoặc idle
                    if track.Name:lower():find("idle") or track.WeightCurrent < 0.1 then
                        track:Stop(0)
                    end
                end
            end
        end
    end
end

-- 2. Preload tất cả image assets trong game (ImageLabel, Decal, Texture)
local function preloadImages(root)
    local assets = {}
    for _, obj in ipairs(root:GetDescendants()) do
        if obj:IsA("ImageLabel") or obj:IsA("ImageButton") then
            if obj.Image ~= "" then
                table.insert(assets, obj)
            end
        elseif obj:IsA("Decal") or obj:IsA("Texture") then
            if obj.Texture ~= "" then
                table.insert(assets, obj)
            end
        end
    end
    if #assets > 0 then
        task.spawn(function()
            ContentProvider:PreloadAsync(assets)
            print(("[lag-fix] Preloaded %d image assets"):format(#assets))
        end)
    end
end

-- 3. Xóa TextLabel/TextButton rỗng (Text == "" và không có children quan trọng)
local function pruneEmptyText(root)
    local removed = 0
    for _, obj in ipairs(root:GetDescendants()) do
        if (obj:IsA("TextLabel") or obj:IsA("TextButton")) then
            if obj.Text == "" and #obj:GetChildren() == 0 then
                obj:Destroy()
                removed += 1
            end
        end
    end
    print(("[lag-fix] Removed %d empty text elements"):format(removed))
end

-- 4. Tắt shadow trên Part nhỏ (giảm render cost đáng kể)
local function disableSmallShadows(root, sizeThreshold)
    sizeThreshold = sizeThreshold or 2 -- studs
    local count = 0
    for _, obj in ipairs(root:GetDescendants()) do
        if obj:IsA("BasePart") and obj.CastShadow then
            local s = obj.Size
            if s.X < sizeThreshold and s.Y < sizeThreshold and s.Z < sizeThreshold then
                obj.CastShadow = false
                count += 1
            end
        end
    end
    print(("[lag-fix] Shadow disabled on %d small parts"):format(count))
end

-- 5. Throttle: chạy killIdleAnims mỗi 5 giây để catch NPC mới spawn
local ANIM_CHECK_INTERVAL = 5
local lastAnimCheck = 0
RunService.Heartbeat:Connect(function()
    local now = tick()
    if now - lastAnimCheck >= ANIM_CHECK_INTERVAL then
        lastAnimCheck = now
        task.spawn(killIdleAnims, workspace)
    end
end)

-- Run all on start
task.wait(2) -- đợi game load xong
killIdleAnims(workspace)
preloadImages(game)
pruneEmptyText(player.PlayerGui)
disableSmallShadows(workspace)

print("[lag-fix] active")
