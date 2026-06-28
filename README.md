-- leaked by x4l & aiko
local Players,RunService,UIS,TS,Lighting,HS = game:GetService"Players",game:GetService"RunService",game:GetService"UserInputService",game:GetService"TweenService",game:GetService"Lighting",game:GetService"HttpService"
local LP = Players.LocalPlayer
local T,S,G,K = {},{},{},{}

K.NS,K.CS,K.LS,K.LCS = 60,30,24,14
K.batSpeed,K.batLagSpeed,K.batVert,K.batDist = 58,65,52,-2.8
K.batHeight,K.batVOff,K.batTurn,K.batMaxTurn = 4.75,1,285,28
K.AP_L1 = Vector3.new(-476.47,-6.28,92.73); K.AP_L2 = Vector3.new(-483.12,-4.95,94.81)
K.AP_R1 = Vector3.new(-476.16,-6.52,25.62); K.AP_R2 = Vector3.new(-483.06,-5.03,25.48)
K.moveKeys = {[Enum.KeyCode.W]=1,[Enum.KeyCode.A]=1,[Enum.KeyCode.S]=1,[Enum.KeyCode.D]=1,[Enum.KeyCode.Up]=1,[Enum.KeyCode.Left]=1,[Enum.KeyCode.Down]=1,[Enum.KeyCode.Right]=1}
K.batList = {"Bat","Slap","Iron Slap","Gold Slap","Diamond Slap","Emerald Slap","Ruby Slap","Dark Matter Slap","Flame Slap","Nuclear Slap","Galaxy Slap","Glitched Slap"}
K.cat = {"Speed","Mechanics","Movement","Bat Aimbot","Performance","Settings"}
K.resetGuid = "f888ee6e-c86d-46e1-93d7-0639d6635d42"
K.medusaCD = 25

S.speedMode = false; S.antiRag = false; S.infJump = false; S.jumpHold = true
S.lagger = false; S.phase = 0
S.medusa = false; S.batCount = false; S.unwalk = false
S.medusaDeb = false; S.medusaLast = 0; S.dropActive = false
S.autoLeft = false; S.autoRight = false
S.autoBat = false; S.autoSwing = true; S.batEquipRun = false
S._batTgt = nil; S._batScan = 0
S.antiLag = false; S.stretch = false
S.autoTP = false; S.tpH = 20; S.tpConn = nil
S.lastDir = Vector3.new(0,0,0); S.alP = 1; S.arP = 1
S.autoSteal = false; S.stealRad = 60; S.stealDur = 1.4; S.stealData = {}; S.stealing = false; S.stealT = 0
S.batCountDeb = false
S._wf = {}
S.conns = {}
S.KB = {Drop={kb=Enum.KeyCode.X},Left={kb=Enum.KeyCode.Z},Right={kb=Enum.KeyCode.C},Bat={kb=Enum.KeyCode.E},TP={kb=Enum.KeyCode.F},Reset={kb=Enum.KeyCode.T},Hide={kb=Enum.KeyCode.LeftControl},Speed={kb=Enum.KeyCode.Q},Lagger={kb=Enum.KeyCode.R}}
S.listen = nil; S.listenBtn = nil; S.listenOld = ""
S.defBri = nil; S.defClk = nil; S.defAmb = nil

-- ===================== UTILS =====================
function T.ac(inst,r)
    local c = Instance.new("UICorner")
    c.CornerRadius = type(r)=="number" and UDim.new(0,r) or r
    c.Parent = inst; return c
end
function T.as(inst,col,th)
    local s = Instance.new("UIStroke")
    if col then s.Color = col end
    if th then s.Thickness = th end
    s.Parent = inst; return s
end
function T.lbl(p,txt,sz,fnt,col,pos,sz2,xa)
    local l = Instance.new("TextLabel")
    l.BackgroundTransparency = 1; l.Text = txt
    l.TextColor3 = col or Color3.fromRGB(255,255,255)
    l.TextSize = sz or 11; l.Font = fnt or Enum.Font.GothamBold
    if pos then l.Position = pos end
    l.Size = sz2 or UDim2.new(1,0,1,0)
    l.TextXAlignment = xa or Enum.TextXAlignment.Center
    l.Parent = p; return l
end
function T.btn(p,txt,pos,sz,bg,cb)
    local b = Instance.new("TextButton")
    b.BackgroundColor3 = bg or Color3.fromRGB(18,18,18)
    b.BorderSizePixel = 0; b.Text = txt
    b.TextColor3 = Color3.fromRGB(255,255,255); b.TextSize = 11
    b.Font = Enum.Font.GothamBold
    if pos then b.Position = pos end
    if sz then b.Size = sz else b.Size = UDim2.new(0,44,0,20) end
    T.ac(b,5); T.as(b,Color3.fromRGB(70,70,70)); b.Parent = p
    if cb then b.MouseButton1Click:Connect(cb) end
    return b
end
function T.box(p,ph,pos,cb)
    local b = Instance.new("TextBox")
    b.Size = UDim2.new(0,64,0,24); b.Position = pos
    b.BackgroundColor3 = Color3.fromRGB(10,10,10); b.BorderSizePixel = 0
    b.Text = ph; b.TextColor3 = Color3.fromRGB(255,255,255)
    b.TextSize = 11; b.Font = Enum.Font.GothamBold; b.ClearTextOnFocus = false
    T.ac(b,5); T.as(b,Color3.fromRGB(70,70,70)); b.Parent = p
    if cb then b.FocusLost:Connect(function(enter) if enter then cb(b.Text) end end) end
    return b
end

function T.scroll(p)
    local s = Instance.new("ScrollingFrame")
    s.Size = UDim2.new(1,0,1,0); s.BackgroundColor3 = Color3.fromRGB(0,0,0); s.BackgroundTransparency = 1
    s.BorderSizePixel = 0; s.ScrollBarThickness = 2; s.Parent = p
    local l = Instance.new("UIListLayout")
    l.Padding = UDim.new(0,4); l.SortOrder = Enum.SortOrder.LayoutOrder; l.Parent = s
    local pd = Instance.new("UIPadding")
    pd.PaddingTop = UDim.new(0,10); pd.PaddingBottom = UDim.new(0,10)
    pd.PaddingLeft = UDim.new(0,8); pd.PaddingRight = UDim.new(0,8); pd.Parent = s
    return s
end

function T.tog(p,txt,init,cb)
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1,0,0,38); f.BackgroundColor3 = Color3.fromRGB(14,14,14)
    f.BorderSizePixel = 0; T.ac(f,7); T.as(f,Color3.fromRGB(40,40,40)); f.Parent = p
    T.lbl(f,txt,11,Enum.Font.GothamBold,nil,UDim2.new(0,10,0,0),UDim2.new(0,160,1,0),Enum.TextXAlignment.Left)
    local tf = Instance.new("Frame")
    tf.Size = UDim2.new(0,36,0,19); tf.Position = UDim2.new(1,-46,0.5,-9.5)
    tf.BackgroundColor3 = init and Color3.fromRGB(255,255,255) or Color3.fromRGB(16,16,16)
    tf.BorderSizePixel = 0; T.ac(tf,10); T.as(tf,init and Color3.fromRGB(255,255,255) or Color3.fromRGB(70,70,70)); tf.Parent = f
    local kn = Instance.new("Frame")
    kn.Size = UDim2.new(0,13,0,13)
    kn.Position = init and UDim2.new(1,-15,0.5,-6.5) or UDim2.new(0,2,0.5,-6.5)
    kn.BackgroundColor3 = init and Color3.fromRGB(0,0,0) or Color3.fromRGB(45,45,45)
    kn.BorderSizePixel = 0; T.ac(kn,4); kn.Parent = tf
    local hb = Instance.new("TextButton")
    hb.Size = UDim2.new(0,36,0,19); hb.Position = UDim2.new(1,-46,0.5,-9.5)
    hb.BackgroundTransparency = 1; hb.Text = ""; hb.Parent = f; hb.ZIndex = 2
    local st = init
    hb.MouseButton1Click:Connect(function()
        st = not st
        tf.BackgroundColor3 = st and Color3.fromRGB(255,255,255) or Color3.fromRGB(16,16,16)
        T.as(tf,st and Color3.fromRGB(255,255,255) or Color3.fromRGB(70,70,70))
        kn.BackgroundColor3 = st and Color3.fromRGB(0,0,0) or Color3.fromRGB(45,45,45)
        kn.Position = st and UDim2.new(1,-15,0.5,-6.5) or UDim2.new(0,2,0.5,-6.5)
        if cb then cb(st) end
    end)
    local function sv(ns)
        st = ns
        tf.BackgroundColor3 = st and Color3.fromRGB(255,255,255) or Color3.fromRGB(16,16,16)
        T.as(tf,st and Color3.fromRGB(255,255,255) or Color3.fromRGB(70,70,70))
        kn.BackgroundColor3 = st and Color3.fromRGB(0,0,0) or Color3.fromRGB(45,45,45)
        kn.Position = st and UDim2.new(1,-15,0.5,-6.5) or UDim2.new(0,2,0.5,-6.5)
    end
    return f,function() return st end,sv
end

function T.rowBox(p,txt,def,cb)
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1,0,0,38); f.BackgroundColor3 = Color3.fromRGB(14,14,14)
    f.BorderSizePixel = 0; T.ac(f,7); T.as(f,Color3.fromRGB(40,40,40)); f.Parent = p
    T.lbl(f,txt,11,Enum.Font.GothamBold,nil,UDim2.new(0,10,0,0),UDim2.new(0,130,1,0),Enum.TextXAlignment.Left)
    return T.box(f,def,UDim2.new(1,-74,0.5,-12),cb)
end

function T.kbRow(p,txt,defKey,onToggle,kbName)
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1,0,0,38); f.BackgroundColor3 = Color3.fromRGB(14,14,14)
    f.BorderSizePixel = 0; T.ac(f,7); T.as(f,Color3.fromRGB(40,40,40)); f.Parent = p
    T.lbl(f,txt,11,Enum.Font.GothamBold,nil,UDim2.new(0,10,0,0),UDim2.new(0,120,1,0),Enum.TextXAlignment.Left)
    local kbBtn = T.btn(f,defKey,UDim2.new(1,-98,0.5,-10),UDim2.new(0,44,0,20),Color3.fromRGB(10,10,10))
    kbBtn.ZIndex = 2
    local tf = Instance.new("Frame")
    tf.Size = UDim2.new(0,36,0,19); tf.Position = UDim2.new(1,-46,0.5,-9.5)
    tf.BackgroundColor3 = Color3.fromRGB(16,16,16); tf.BorderSizePixel = 0
    T.ac(tf,10); T.as(tf,Color3.fromRGB(70,70,70)); tf.Parent = f
    local kn = Instance.new("Frame")
    kn.Size = UDim2.new(0,13,0,13); kn.Position = UDim2.new(0,2,0.5,-6.5)
    kn.BackgroundColor3 = Color3.fromRGB(45,45,45); kn.BorderSizePixel = 0
    T.ac(kn,4); kn.Parent = tf
    local hb = Instance.new("TextButton")
    hb.Size = UDim2.new(0,36,0,19); hb.Position = UDim2.new(1,-46,0.5,-9.5)
    hb.BackgroundTransparency = 1; hb.Text = ""; hb.Parent = f; hb.ZIndex = 2
    local en = false
    local function sv(s)
        en = s
        tf.BackgroundColor3 = s and Color3.fromRGB(255,255,255) or Color3.fromRGB(16,16,16)
        T.as(tf,s and Color3.fromRGB(255,255,255) or Color3.fromRGB(70,70,70))
        kn.BackgroundColor3 = s and Color3.fromRGB(0,0,0) or Color3.fromRGB(45,45,45)
        kn.Position = s and UDim2.new(1,-15,0.5,-6.5) or UDim2.new(0,2,0.5,-6.5)
    end
    hb.MouseButton1Click:Connect(function()
        en = not en; sv(en)
        if onToggle then onToggle(en) end
    end)
    if kbName then
        kbBtn.MouseButton1Click:Connect(function()
            S.listen = kbName; S.listenBtn = kbBtn; S.listenOld = kbBtn.Text; kbBtn.Text = "..."
        end)
    end
    return kbBtn,sv
end

-- ===================== CORE FUNCTIONS =====================
function T.getSpd() return S.lagger and (S.phase==2 and K.LCS or K.LS) or (S.speedMode and K.CS or K.NS) end
function T.getPathSpd() return S.lagger and K.LS or K.NS end
function T.isRagdoll(hum)
    if not hum then return true end
    local st = hum:GetState()
    return hum.PlatformStand or st==Enum.HumanoidStateType.Physics or st==Enum.HumanoidStateType.Ragdoll or st==Enum.HumanoidStateType.FallingDown
end
function T.myPlot(name)
    local plots = workspace:FindFirstChild("Plots")
    if not plots then return false end
    local plot = plots:FindFirstChild(name)
    if not plot then return false end
    local sign = plot:FindFirstChild("PlotSign")
    if sign then
        local yb = sign:FindFirstChild("YourBase")
        if yb and yb:IsA("BillboardGui") then return yb.Enabled==true end
    end
    return false
end
function T.kbMatch(entry,kc) return kc and kc==entry.kb end

-- Steal
function T.findPrompt()
    local char = LP.Character; if not char then return nil end
    local root = char:FindFirstChild("HumanoidRootPart"); if not root then return nil end
    local plots = workspace:FindFirstChild("Plots"); if not plots then return nil end
    local nearest,dist = nil,math.huge
    for _,plot in ipairs(plots:GetChildren()) do
        if T.myPlot(plot.Name) then continue end
        local pods = plot:FindFirstChild("AnimalPodiums"); if not pods then continue end
        for _,pod in ipairs(pods:GetChildren()) do
            local base = pod:FindFirstChild("Base")
            local sp = base and base:FindFirstChild("Spawn")
            if sp then
                local d = (sp.Position-root.Position).Magnitude
                if d<=S.stealRad and d<dist then
                    local att = sp:FindFirstChild("PromptAttachment")
                    if att then
                        for _,pr in ipairs(att:GetChildren()) do
                            if pr:IsA("ProximityPrompt") and pr.ActionText:find("Steal") then nearest,dist = pr,d end
                        end
                    end
                end
            end
        end
    end
    return nearest
end
function T.execSteal(prompt)
    if S.stealing then return end
    if not S.stealData[prompt] then
        S.stealData[prompt] = {hold={},trigger={},ready=true}
        if getconnections then
            for _,c in ipairs(getconnections(prompt.PromptButtonHoldBegan)) do if c.Function then table.insert(S.stealData[prompt].hold,c.Function) end end
            for _,c in ipairs(getconnections(prompt.Triggered)) do if c.Function then table.insert(S.stealData[prompt].trigger,c.Function) end end
        end
    end
    local data = S.stealData[prompt]; if not data.ready then return end
    data.ready = false; S.stealing = true; S.stealT = tick()
    task.spawn(function()
        for _,fn in ipairs(data.hold) do task.spawn(fn) end
        task.wait(S.stealDur)
        for _,fn in ipairs(data.trigger) do task.spawn(fn) end
        data.ready = true; S.stealing = false
    end)
end
function T.startSteal()
    if S.conns.steal then return end
    S.conns.steal = RunService.Heartbeat:Connect(function()
        if not S.autoSteal or S.stealing then return end
        local pr = T.findPrompt(); if pr then T.execSteal(pr) end
    end)
end
function T.stopSteal()
    if S.conns.steal then S.conns.steal:Disconnect(); S.conns.steal = nil end
    S.stealing = false
end

-- Auto Left
function T.stopLeft()
    if S.conns.al then S.conns.al:Disconnect(); S.conns.al = nil end
    S.alP = 1
    local char = LP.Character
    if char then local h = char:FindFirstChildOfClass("Humanoid") if h then h:Move(Vector3.zero,false) end end
    if G.svl then G.svl(false) end
end
function T.stopRight()
    if S.conns.ar then S.conns.ar:Disconnect(); S.conns.ar = nil end
    S.arP = 1
    local char = LP.Character
    if char then local h = char:FindFirstChildOfClass("Humanoid") if h then h:Move(Vector3.zero,false) end end
    if G.svr then G.svr(false) end
end
function T.startLeft()
    if S.conns.al then S.conns.al:Disconnect() end; S.alP = 1
    S.conns.al = RunService.Heartbeat:Connect(function()
        if not S.autoLeft then return end
        local char = LP.Character; if not char then return end
        local hrp = char:FindFirstChild("HumanoidRootPart")
        local hum = char:FindFirstChildOfClass("Humanoid")
        if not hrp or not hum then return end
        if T.isRagdoll(hum) then hum:Move(Vector3.zero,false); return end
        local spd = T.getPathSpd()
        if S.alP==1 then
            local tgt = Vector3.new(K.AP_L1.X,hrp.Position.Y,K.AP_L1.Z)
            if (tgt-hrp.Position).Magnitude<1 then
                S.alP = 2
                local d = K.AP_L2-hrp.Position; local mv = Vector3.new(d.X,0,d.Z).Unit
                hum:Move(mv,false); hrp.AssemblyLinearVelocity = Vector3.new(mv.X*spd,hrp.AssemblyLinearVelocity.Y,mv.Z*spd)
                return
            end
            local d = K.AP_L1-hrp.Position; local mv = Vector3.new(d.X,0,d.Z).Unit
            hum:Move(mv,false); hrp.AssemblyLinearVelocity = Vector3.new(mv.X*spd,hrp.AssemblyLinearVelocity.Y,mv.Z*spd)
        elseif S.alP==2 then
            local tgt = Vector3.new(K.AP_L2.X,hrp.Position.Y,K.AP_L2.Z)
            if (tgt-hrp.Position).Magnitude<1 then
                hum:Move(Vector3.zero,false); hrp.AssemblyLinearVelocity = Vector3.zero
                S.autoLeft = false; if S.conns.al then S.conns.al:Disconnect(); S.conns.al = nil end
                S.alP = 1; if G.svl then G.svl(false) end; return
            end
            local d = K.AP_L2-hrp.Position; local mv = Vector3.new(d.X,0,d.Z).Unit
            hum:Move(mv,false); hrp.AssemblyLinearVelocity = Vector3.new(mv.X*spd,hrp.AssemblyLinearVelocity.Y,mv.Z*spd)
        end
    end)
end
function T.startRight()
    if S.conns.ar then S.conns.ar:Disconnect() end; S.arP = 1
    S.conns.ar = RunService.Heartbeat:Connect(function()
        if not S.autoRight then return end
        local char = LP.Character; if not char then return end
        local hrp = char:FindFirstChild("HumanoidRootPart")
        local hum = char:FindFirstChildOfClass("Humanoid")
        if not hrp or not hum then return end
        if T.isRagdoll(hum) then hum:Move(Vector3.zero,false); return end
        local spd = T.getPathSpd()
        if S.arP==1 then
            local tgt = Vector3.new(K.AP_R1.X,hrp.Position.Y,K.AP_R1.Z)
            if (tgt-hrp.Position).Magnitude<1 then
                S.arP = 2
                local d = K.AP_R2-hrp.Position; local mv = Vector3.new(d.X,0,d.Z).Unit
                hum:Move(mv,false); hrp.AssemblyLinearVelocity = Vector3.new(mv.X*spd,hrp.AssemblyLinearVelocity.Y,mv.Z*spd)
                return
            end
            local d = K.AP_R1-hrp.Position; local mv = Vector3.new(d.X,0,d.Z).Unit
            hum:Move(mv,false); hrp.AssemblyLinearVelocity = Vector3.new(mv.X*spd,hrp.AssemblyLinearVelocity.Y,mv.Z*spd)
        elseif S.arP==2 then
            local tgt = Vector3.new(K.AP_R2.X,hrp.Position.Y,K.AP_R2.Z)
            if (tgt-hrp.Position).Magnitude<1 then
                hum:Move(Vector3.zero,false); hrp.AssemblyLinearVelocity = Vector3.zero
                S.autoRight = false; if S.conns.ar then S.conns.ar:Disconnect(); S.conns.ar = nil end
                S.arP = 1; if G.svr then G.svr(false) end; return
            end
            local d = K.AP_R2-hrp.Position; local mv = Vector3.new(d.X,0,d.Z).Unit
            hum:Move(mv,false); hrp.AssemblyLinearVelocity = Vector3.new(mv.X*spd,hrp.AssemblyLinearVelocity.Y,mv.Z*spd)
        end
    end)
end

-- Anti Ragdoll
function T.startAntiRag()
    if S.conns.antiRag then return end
    S.conns.antiRag = RunService.Heartbeat:Connect(function()
        local char = LP.Character; if not char then return end
        local hum = char:FindFirstChildOfClass("Humanoid")
        local root = char:FindFirstChild("HumanoidRootPart")
        if hum then
            local st = hum:GetState()
            if st==Enum.HumanoidStateType.Physics or st==Enum.HumanoidStateType.Ragdoll or st==Enum.HumanoidStateType.FallingDown then
                hum:ChangeState(Enum.HumanoidStateType.Running)
                workspace.CurrentCamera.CameraSubject = hum
                pcall(function() local pm = LP.PlayerScripts:FindFirstChild("PlayerModule") if pm then require(pm:FindFirstChild("ControlModule")):Enable() end end)
                if root then root.Velocity = Vector3.zero; root.RotVelocity = Vector3.zero end
            end
        end
        for _,obj in ipairs(char:GetDescendants()) do if obj:IsA("Motor6D") and not obj.Enabled then obj.Enabled = true end end
    end)
end
function T.stopAntiRag()
    if S.conns.antiRag then S.conns.antiRag:Disconnect(); S.conns.antiRag = nil end
end

-- Inf Jump
S.holdJump = false; S.holdJumpA = false
function T.infBoost(boost)
    if not S.infJump then return end
    local char = LP.Character; if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if root then root.Velocity = Vector3.new(root.Velocity.X,boost,root.Velocity.Z) end
end
UIS.JumpRequest:Connect(function() T.infBoost(50) end)
UIS.InputBegan:Connect(function(input)
    if input.UserInputType==Enum.UserInputType.Keyboard and input.KeyCode==Enum.KeyCode.Space and not UIS:GetFocusedTextBox() then
        S.holdJump = true
        task.delay(0.12,function() if S.holdJump then S.holdJumpA = true; T.infBoost(50) end end)
    end
end)
UIS.InputEnded:Connect(function(input)
    if input.UserInputType==Enum.UserInputType.Keyboard and input.KeyCode==Enum.KeyCode.Space then
        S.holdJump = false; S.holdJumpA = false
    end
end)
RunService.Heartbeat:Connect(function() if S.holdJumpA and S.jumpHold then T.infBoost(50) end end)

-- Unwalk
S.savedAnim = nil
function T.startUnwalk()
    local c = LP.Character; if not c then return end
    local hum = c:FindFirstChildOfClass("Humanoid")
    if hum then for _,t in ipairs(hum:GetPlayingAnimationTracks()) do t:Stop() end end
    local anim = c:FindFirstChild("Animate")
    if anim then S.savedAnim = anim:Clone(); anim:Destroy() end
end
function T.stopUnwalk()
    local c = LP.Character
    if c and S.savedAnim then S.savedAnim:Clone().Parent = c; S.savedAnim = nil end
end

-- Drop
function T.runDrop()
    if S.dropActive then return end
    if S.autoBat then S.autoBat = false; T.disableAutoBat() end
    S.dropActive = true
    local colConn = RunService.Stepped:Connect(function()
        if not S.dropActive then return end
        for _,plr in ipairs(Players:GetPlayers()) do
            if plr~=LP and plr.Character then
                for _,part in ipairs(plr.Character:GetChildren()) do if part:IsA("BasePart") then part.CanCollide = false end end
            end
        end
    end)
    table.insert(S._wf,colConn)
    local ft = coroutine.create(function()
        while S.dropActive do
            RunService.Heartbeat:Wait()
            local c = LP.Character
            local root = c and c:FindFirstChild("HumanoidRootPart")
            if not root then break end
            local vel = root.Velocity
            root.Velocity = vel*10000+Vector3.new(0,10000,0)
            RunService.RenderStepped:Wait()
            if root and root.Parent then root.Velocity = vel end
            RunService.Stepped:Wait()
            if root and root.Parent then root.Velocity = vel+Vector3.new(0,0.1,0) end
        end
    end)
    table.insert(S._wf,ft)
    coroutine.resume(ft)
    task.delay(0.1,function()
        S.dropActive = false
        for _,c in ipairs(S._wf) do
            if typeof(c)=="RBXScriptConnection" then c:Disconnect() elseif type(c)=="thread" then pcall(coroutine.close,c) end
        end
        S._wf = {}
    end)
end

-- TP
function T.doTP(force)
    local char = LP.Character; if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart"); if not hrp then return end
    local hum2 = char:FindFirstChildOfClass("Humanoid"); if not hum2 then return end
    if not force then if hum2.FloorMaterial~=Enum.Material.Air then return end; if hrp.Position.Y<S.tpH then return end end
    hrp.CFrame = CFrame.new(hrp.Position.X,-7,hrp.Position.Z)*CFrame.Angles(0,select(2,hrp.CFrame:ToEulerAnglesYXZ()),0)
    hrp.AssemblyLinearVelocity = Vector3.zero
end
function T.startAutoTP()
    if S.tpConn then task.cancel(S.tpConn); S.tpConn = nil end
    S.tpConn = task.spawn(function()
        while S.autoTP do task.wait(0.1) pcall(function() T.doTP(false) end) end
    end)
end
function T.stopAutoTP()
    S.autoTP = false
    if S.tpConn then task.cancel(S.tpConn); S.tpConn = nil end
end
function T.runTP() pcall(function() T.doTP(true) end) end

-- Anti Lag
function T.derender(obj)
    pcall(function()
        if obj:IsA("Accessory") or obj:IsA("Hat") then obj:Destroy()
        elseif obj:IsA("BasePart") then obj.Material = Enum.Material.Plastic; obj.Reflectance = 0; obj.CastShadow = false
        elseif obj:IsA("Decal") or obj:IsA("Texture") then obj.Transparency = 1
        elseif obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam") or obj:IsA("Fire") or obj:IsA("Smoke") or obj:IsA("Sparkles") then obj.Enabled = false
        elseif obj:IsA("AnimationController") or obj:IsA("Animator") then for _,t in ipairs(obj:GetPlayingAnimationTracks()) do pcall(function() t:Stop(0) end) end end
    end)
end
function T.enableAntiLag()
    S.antiLag = true
    S.defBri = S.defBri or Lighting.Brightness; S.defClk = S.defClk or Lighting.ClockTime; S.defAmb = S.defAmb or Lighting.OutdoorAmbient
    Lighting.GlobalShadows = false; Lighting.FogEnd = 1e10; Lighting.Brightness = 1
    Lighting.EnvironmentDiffuseScale = 0; Lighting.EnvironmentSpecularScale = 0
    for _,e in pairs(Lighting:GetChildren()) do pcall(function() if e:IsA("BlurEffect") or e:IsA("SunRaysEffect") or e:IsA("ColorCorrectionEffect") or e:IsA("BloomEffect") or e:IsA("DepthOfFieldEffect") then e.Enabled = false end end) end
    for _,obj in ipairs(workspace:GetDescendants()) do T.derender(obj) end
    if S.conns.lag then S.conns.lag:Disconnect() end
    S.conns.lag = workspace.DescendantAdded:Connect(function(obj) T.derender(obj) end)
end
function T.disableAntiLag()
    S.antiLag = false
    if S.conns.lag then S.conns.lag:Disconnect(); S.conns.lag = nil end
    pcall(function()
        if S.defBri then Lighting.Brightness = S.defBri end
        if S.defClk then Lighting.ClockTime = S.defClk end
        if S.defAmb then Lighting.OutdoorAmbient = S.defAmb end
        Lighting.ExposureCompensation = 0
    end)
end

-- Stretch
function T.enableStretch()
    S.stretch = true
    workspace.CurrentCamera.FieldOfView = 107
    if S.conns.rez then S.conns.rez:Disconnect() end
    S.conns.rez = RunService.RenderStepped:Connect(function()
        if not S.stretch then S.conns.rez:Disconnect(); S.conns.rez = nil; return end
        workspace.CurrentCamera.FieldOfView = 107
    end)
end
function T.disableStretch()
    S.stretch = false
    if S.conns.rez then S.conns.rez:Disconnect(); S.conns.rez = nil end
    workspace.CurrentCamera.FieldOfView = 70
end

-- Medusa
function T.findMedusa()
    local c = LP.Character; if not c then return nil end
    for _,t in ipairs(c:GetChildren()) do if t:IsA("Tool") then local n = t.Name:lower() if n:find("medusa") or n:find("head") or n:find("stone") then return t end end end
    local bp = LP:FindFirstChild("Backpack")
    if bp then for _,t in ipairs(bp:GetChildren()) do if t:IsA("Tool") then local n = t.Name:lower() if n:find("medusa") or n:find("head") or n:find("stone") then return t end end end end
    return nil
end
function T.useMedusa()
    if S.medusaDeb then return end
    if tick()-S.medusaLast<K.medusaCD then return end
    local c = LP.Character; if not c then return end
    S.medusaDeb = true
    local med = T.findMedusa(); if not med then S.medusaDeb = false; return end
    if med.Parent~=c then local hum2 = c:FindFirstChildOfClass("Humanoid") if hum2 then hum2:EquipTool(med) end end
    pcall(function() med:Activate() end)
    S.medusaLast = tick(); S.medusaDeb = false
end
function T.onAnchor(part)
    return part:GetPropertyChangedSignal("Anchored"):Connect(function() if part.Anchored and part.Transparency==1 then T.useMedusa() end end)
end
function T.setupMedusa(char)
    for _,c in pairs(S.conns.anchor) do pcall(function() c:Disconnect() end) end
    S.conns.anchor = {}
    if not char then return end
    for _,part in ipairs(char:GetDescendants()) do if part:IsA("BasePart") then table.insert(S.conns.anchor,T.onAnchor(part)) end end
    table.insert(S.conns.anchor,char.DescendantAdded:Connect(function(part) if part:IsA("BasePart") then table.insert(S.conns.anchor,T.onAnchor(part)) end end))
end
function T.stopMedusa()
    for _,c in pairs(S.conns.anchor) do pcall(function() c:Disconnect() end) end
    S.conns.anchor = {}
end

-- Bat Counter
function T.findBat()
    local c = LP.Character; if not c then return nil end
    local bp = LP:FindFirstChildOfClass("Backpack")
    for _,name in ipairs(K.batList) do
        local t = c:FindFirstChild(name) or (bp and bp:FindFirstChild(name))
        if t then return t end
    end
    for _,ch in ipairs(c:GetChildren()) do if ch:IsA("Tool") and ch.Name:lower():find("bat") then return ch end end
    if bp then for _,ch in ipairs(bp:GetChildren()) do if ch:IsA("Tool") and ch.Name:lower():find("bat") then return ch end end end
    return nil
end
function T.swingBat(bat,char)
    local hum2 = char:FindFirstChildOfClass("Humanoid")
    if bat.Parent~=char then if hum2 then pcall(function() hum2:EquipTool(bat) end) end; task.wait(0.05) end
    local remote = bat:FindFirstChildOfClass("RemoteEvent") or bat:FindFirstChildOfClass("RemoteFunction")
    if remote and remote:IsA("RemoteEvent") then
        pcall(function() remote:FireServer() end); task.wait(0.15); pcall(function() remote:FireServer() end)
    else pcall(function() bat:Activate() end); task.wait(0.15); pcall(function() bat:Activate() end) end
end
function T.startBatCount()
    if S.conns.batCount then return end
    S.conns.batCount = RunService.Heartbeat:Connect(function()
        if not S.batCount then return end
        if S.batCountDeb then return end
        local char = LP.Character; if not char then return end
        local hum2 = char:FindFirstChildOfClass("Humanoid"); if not hum2 then return end
        local st = hum2:GetState()
        if st==Enum.HumanoidStateType.Physics or st==Enum.HumanoidStateType.Ragdoll or st==Enum.HumanoidStateType.FallingDown then
            S.batCountDeb = true
            task.spawn(function()
                local bat = T.findBat()
                if bat then T.swingBat(bat,char) end
                task.wait(0.5); S.batCountDeb = false
            end)
        end
    end)
end
function T.stopBatCount()
    if S.conns.batCount then S.conns.batCount:Disconnect(); S.conns.batCount = nil end
    S.batCountDeb = false
end

-- Auto Bat Aimbot
function T.getBatTarget()
    local root = LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")
    if not root then return nil end
    local now = tick()
    if now-S._batScan<=0.1 and S._batTgt and S._batTgt.Parent then
        local hum = S._batTgt.Parent:FindFirstChildOfClass("Humanoid")
        if hum and hum.Health>0 then return S._batTgt end
    end
    S._batScan = now; S._batTgt = nil
    local closest,minDist = nil,math.huge
    for _,plr in ipairs(Players:GetPlayers()) do
        if plr~=LP and plr.Character then
            local tRoot = plr.Character:FindFirstChild("HumanoidRootPart")
            local hum = plr.Character:FindFirstChildOfClass("Humanoid")
            if tRoot and hum and hum.Health>0 then
                local dist = (tRoot.Position-root.Position).Magnitude
                if dist<minDist then minDist = dist; closest = tRoot end
            end
        end
    end
    S._batTgt = closest
    return closest
end
function T.resetBatMotion()
    local char = LP.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if hrp then hrp.AssemblyLinearVelocity = hrp.AssemblyLinearVelocity*0.3; hrp.AssemblyAngularVelocity = Vector3.zero end
    if hum then hum.AutoRotate = true end
end
function T.enableAutoBat()
    if S.autoLeft then S.autoLeft = false; T.stopLeft() end
    if S.autoRight then S.autoRight = false; T.stopRight() end
    if S.autoTP then S.autoTP = false; T.stopAutoTP() end
    S.batEquipRun = false; S.autoBat = true
end
function T.disableAutoBat()
    S.autoBat = false; S.batEquipRun = false
    local char = LP.Character
    if char then local hum2 = char:FindFirstChildOfClass("Humanoid") if hum2 then hum2.AutoRotate = true end end
    T.resetBatMotion()
end
RunService.Heartbeat:Connect(function()
    if not S.autoBat then return end
    local char = LP.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if not root or not hum then return end
    if not S.batEquipRun then
        S.batEquipRun = true
        if not char:FindFirstChildOfClass("Tool") then
            local bp = LP:FindFirstChildOfClass("Backpack") or LP:FindFirstChild("Backpack")
            local bb = bp and bp:FindFirstChild("Bat")
            if bb then pcall(function() hum:EquipTool(bb) end) end
        end
    end
    local target = T.getBatTarget()
    if target then
        local tVel = target.AssemblyLinearVelocity
        local aim = target.Position+(tVel*math.clamp(tVel.Magnitude/130,0.05,0.15))+Vector3.new(0,K.batVOff,0)
        hum.AutoRotate = false
        local look = aim-root.Position
        local flat = Vector3.new(look.X,0,look.Z)
        if look.Magnitude>0.01 and flat.Magnitude>0.01 then
            local tYaw = math.deg(math.atan2(-flat.X,-flat.Z))
            local yD = (tYaw-root.Orientation.Y+180)%360-180
            local tPit = math.deg(math.atan2(look.Y,flat.Magnitude))
            local pD = (tPit-root.Orientation.X+180)%360-180
            local yR = math.clamp(math.rad(yD)*K.batTurn,-K.batMaxTurn,K.batMaxTurn)
            local pR = math.clamp(math.rad(pD)*K.batTurn,-K.batMaxTurn,K.batMaxTurn)
            local yRad = math.rad(root.Orientation.Y)
            local rAx = Vector3.new(math.cos(yRad),0,-math.sin(yRad))
            root.AssemblyAngularVelocity = Vector3.new(0,yR,0)+(rAx*pR)
        else root.AssemblyAngularVelocity = Vector3.zero end
        local dir = look.Magnitude>0.01 and look.Unit or Vector3.zero
        local stand = aim-(dir*K.batDist)+Vector3.new(0,K.batHeight,0)
        local mDir = stand-root.Position
        local hD = Vector3.new(mDir.X,0,mDir.Z)
        local bSpd = S.lagger and K.batLagSpeed or K.batSpeed
        local hVel = hD.Magnitude>0.1 and hD.Unit*bSpd or Vector3.zero
        local vVel = math.abs(mDir.Y)>0.1 and Vector3.new(0,math.sign(mDir.Y)*K.batVert,0) or Vector3.new(0,-2,0)
        root.AssemblyLinearVelocity = hVel+vVel
        if hD.Magnitude>0.5 then hum:Move(hD.Unit,false) end
    else hum.AutoRotate = true; root.AssemblyAngularVelocity = Vector3.zero end
    if S.autoSwing then
        local bat = char:FindFirstChild("Bat")
        if bat and bat:IsA("Tool") then bat:Activate() end
    end
end)

-- Insta Reset
pcall(function()
    if hookfunction and newcclosure then
        local oldFire
        oldFire = hookfunction(Instance.new("RemoteEvent").FireServer,newcclosure(function(self,...)
            if not S.resetRemote and typeof(self)=="Instance" and self:IsA("RemoteEvent") and self.Name:sub(1,3)=="RE/" then S.resetRemote = self end
            return oldFire(self,...)
        end))
    end
end)
task.spawn(function()
    task.wait(2)
    if S.resetRemote then return end
    for _,desc in ipairs(game:GetDescendants()) do if desc:IsA("RemoteEvent") and desc.Name:sub(1,3)=="RE/" then S.resetRemote = desc; break end end
end)
function T.instaReset()
    if not S.resetRemote then
        for _,desc in ipairs(game:GetDescendants()) do if desc:IsA("RemoteEvent") and desc.Name:sub(1,3)=="RE/" then S.resetRemote = desc; break end end
    end
    if not S.resetRemote then return end
    local character = LP.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if humanoid and humanoid.Health<=0 then pcall(function() S.resetRemote:FireServer(K.resetGuid,LP,"balloon") end); return end
    local resetDetected = false
    local conns = {}
    if humanoid then
        table.insert(conns,humanoid.Died:Connect(function() resetDetected = true end))
        table.insert(conns,humanoid:GetPropertyChangedSignal("Health"):Connect(function() if humanoid.Health<=0 then resetDetected = true end end))
    end
    if character then table.insert(conns,character.AncestryChanged:Connect(function(_,parent) if not parent then resetDetected = true end end)) end
    task.spawn(function()
        for _=1,50 do
            if resetDetected then break end
            pcall(function() S.resetRemote:FireServer(K.resetGuid,LP,"balloon") end)
            task.wait()
        end
        for _,conn in ipairs(conns) do pcall(function() conn:Disconnect() end) end
    end)
end

-- No collide others
RunService.Stepped:Connect(function()
    for _,plr in ipairs(Players:GetPlayers()) do
        if plr~=LP and plr.Character then
            for _,part in ipairs(plr.Character:GetDescendants()) do if part:IsA("BasePart") then part.CanCollide = false end end
        end
    end
end)
-- Velocity
RunService.RenderStepped:Connect(function()
    local char = LP.Character; if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hum or not hrp then return end
    if T.isRagdoll(hum) then S.lastDir = Vector3.new(0,0,0); return end
    if not S.autoBat and not S.autoLeft and not S.autoRight then
        local md = hum.MoveDirection
        local spd = T.getSpd()
        if md.Magnitude>0 then
            S.lastDir = md
            hrp.Velocity = Vector3.new(md.X*spd,hrp.Velocity.Y,md.Z*spd)
        elseif S.antiRag and S.lastDir.Magnitude>0 then
            local any = false
            for k in pairs(K.moveKeys) do if UIS:IsKeyDown(k) then any = true; break end end
            if any then hrp.Velocity = Vector3.new(S.lastDir.X*spd,hrp.Velocity.Y,S.lastDir.Z*spd) end
        end
    end
    if G.sl then G.sl.Text = string.format("Speed: %.1f", Vector3.new(hrp.Velocity.X,0,hrp.Velocity.Z).Magnitude) end
end)

-- ===================== GUI BUILDERS =====================
function T.buildFrame()
    G.sg = Instance.new("ScreenGui")
    G.sg.Name = "T3HubGUI"; G.sg.IgnoreGuiInset = true; G.sg.ResetOnSpawn = false; G.sg.Parent = LP:WaitForChild("PlayerGui")
    G.mf = Instance.new("Frame")
    G.mf.Name = "Main"; G.mf.Active = true; G.mf.ClipsDescendants = true
    G.mf.Position = UDim2.new(0,50,0,50); G.mf.Size = UDim2.new(0,340,0,340)
    G.mf.BackgroundTransparency = 1; G.mf.BorderSizePixel = 0
    T.ac(G.mf,20); T.as(G.mf); G.mf.Parent = G.sg
    local bgImg = Instance.new("ImageLabel", G.mf)
    bgImg.Name = "BgImage"; bgImg.Size = UDim2.new(1,0,1,0); bgImg.Position = UDim2.new(0,0,0,0)
    bgImg.BackgroundTransparency = 1; bgImg.Image = "rbxassetid://100612167463273"
    bgImg.ScaleType = Enum.ScaleType.Crop; bgImg.ZIndex = 0
    T.ac(bgImg,20)

    G.us = Instance.new("UIScale")
    G.us.Name = "UIScale"; G.us.Scale = 0.95; G.us.Parent = G.mf
end
function T.buildTop()
    G.tb = Instance.new("Frame")
    G.tb.Name = "TopBar"; G.tb.Size = UDim2.new(1,0,0,44)
    G.tb.BackgroundColor3 = Color3.fromRGB(0,0,0); G.tb.BackgroundTransparency = 0; G.tb.BorderSizePixel = 0; G.tb.Parent = G.mf; T.ac(G.tb,20)
    local tbf = Instance.new("Frame")
    tbf.Size = UDim2.new(1,0,0,12); tbf.Position = UDim2.new(0,0,1,-12); tbf.BackgroundColor3 = Color3.fromRGB(0,0,0); tbf.BackgroundTransparency = 1; tbf.BorderSizePixel = 0; tbf.Parent = G.tb
    local tbl = Instance.new("Frame")
    tbl.Size = UDim2.new(1,0,0,1); tbl.Position = UDim2.new(0,0,1,-1); tbl.BackgroundColor3 = Color3.fromRGB(40,40,40); tbl.BorderSizePixel = 0; tbl.Parent = G.tb
    local titleIcon = Instance.new("ImageLabel", G.tb)
    titleIcon.Size = UDim2.new(0,26,0,26); titleIcon.Position = UDim2.new(0,10,0.5,-13)
    titleIcon.BackgroundTransparency = 1; titleIcon.Image = "rbxassetid://137382203700911"
    titleIcon.ScaleType = Enum.ScaleType.Fit; titleIcon.ZIndex = 2
    T.lbl(G.tb,"T3 HUB",13,Enum.Font.GothamBlack,nil,UDim2.new(0,42,0,0),UDim2.new(0,140,1,0),Enum.TextXAlignment.Left)
    local perfLbl = Instance.new("TextLabel")
    perfLbl.Size = UDim2.new(0,110,1,0)
    perfLbl.Position = UDim2.new(1,-174,0,0)
    perfLbl.BackgroundTransparency = 1
    perfLbl.Text = "FPS: -- | Ping: --"
    perfLbl.TextColor3 = Color3.fromRGB(255,255,255)
    perfLbl.Font = Enum.Font.GothamBold
    perfLbl.TextSize = 9
    perfLbl.TextXAlignment = Enum.TextXAlignment.Right
    perfLbl.Parent = G.tb
    local _lastPerfUpdate = 0
    local _fpsCount = 0
    local _fpsAccum = 0
    RunService.RenderStepped:Connect(function(dt)
        _fpsCount = _fpsCount + 1
        _fpsAccum = _fpsAccum + dt
        if _fpsAccum >= 0.5 then
            local fps = math.round(_fpsCount / _fpsAccum)
            local ping = math.round(game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue())
            perfLbl.Text = "FPS: "..fps.." | Ping: "..ping.."ms"
            _fpsCount = 0; _fpsAccum = 0
        end
    end)
    G.minBtn = Instance.new("TextButton")
    G.minBtn.Size = UDim2.new(0,26,0,26); G.minBtn.Position = UDim2.new(1,-36,0.5,-13)
    G.minBtn.BackgroundColor3 = Color3.fromRGB(18,18,18); G.minBtn.BorderSizePixel = 0
    G.minBtn.Text = "\u{2013}"; G.minBtn.TextColor3 = Color3.fromRGB(255,255,255); G.minBtn.TextSize = 16; G.minBtn.Font = Enum.Font.GothamBlack
    T.ac(G.minBtn,6); T.as(G.minBtn,Color3.fromRGB(40,40,40)); G.minBtn.Parent = G.tb
end
function T.buildContent()
    G.ca = Instance.new("Frame")
    G.ca.Name = "ContentArea"; G.ca.ClipsDescendants = true
    G.ca.Position = UDim2.new(0,0,0,44); G.ca.Size = UDim2.new(0,250,1,-56)
    G.ca.BackgroundColor3 = Color3.fromRGB(0,0,0); G.ca.BackgroundTransparency = 1; G.ca.BorderSizePixel = 0; G.ca.Parent = G.mf
end

function T.buildSidebar()
    local dv = Instance.new("Frame")
    dv.Size = UDim2.new(0,1,1,-44); dv.Position = UDim2.new(0,250,0,44)
    dv.BackgroundColor3 = Color3.fromRGB(40,40,40); dv.BorderSizePixel = 0; dv.Parent = G.mf
    local sb = Instance.new("Frame")
    sb.Size = UDim2.new(0,90,1,-44); sb.Position = UDim2.new(0,251,0,44)
    sb.BackgroundColor3 = Color3.fromRGB(0,0,0); sb.BackgroundTransparency = 0; sb.BorderSizePixel = 0; sb.Parent = G.mf
    local si = Instance.new("Frame")
    si.Size = UDim2.new(1,0,1,0); si.BackgroundTransparency = 1; si.Parent = sb
    local sl = Instance.new("UIListLayout")
    sl.Padding = UDim.new(0,2); sl.SortOrder = Enum.SortOrder.LayoutOrder; sl.Parent = si
    local spd = Instance.new("UIPadding")
    spd.PaddingTop = UDim.new(0,10); spd.PaddingLeft = UDim.new(0,6); spd.PaddingRight = UDim.new(0,6); spd.Parent = si
    G.cf = {}; G.sb = {}
    for i,cat in ipairs(K.cat) do
        local b = Instance.new("TextButton")
        b.Size = UDim2.new(1,0,0,34); b.BackgroundColor3 = Color3.fromRGB(16,16,16); b.BorderSizePixel = 0; b.Text = ""; T.ac(b,7); b.Parent = si
        local lb = T.lbl(b,cat,9,Enum.Font.GothamBold,nil,nil,UDim2.new(1,0,1,0),Enum.TextXAlignment.Center)
        lb.TextWrapped = true
        b.MouseButton1Click:Connect(function()
            if S.cp then S.cp.Visible = false end
            G.cf[cat].Visible = true; S.cp = G.cf[cat]
            for _,bb in ipairs(G.sb) do bb.BackgroundColor3 = Color3.fromRGB(16,16,16) end
            b.BackgroundColor3 = Color3.fromRGB(30,30,30)
        end)
        table.insert(G.sb,b)
    end
end


function T.pageSpeed_NS(s)
    G.nBox = T.rowBox(s,"Normal Speed","60",function(val) local n=tonumber(val) if n then K.NS=n end; T.saveCfg() end)
end
function T.pageSpeed_CS(s)
    G.cBox = T.rowBox(s,"Carry Speed","30",function(val) local n=tonumber(val) if n then K.CS=n end; T.saveCfg() end)
end
function T.pageSpeed_LS(s)
    G.lBox = T.rowBox(s,"Lagger Speed","24",function(val) local n=tonumber(val) if n then K.LS=n end; T.saveCfg() end)
end
function T.pageSpeed_LCS(s)
    G.lcBox = T.rowBox(s,"Lagger Carry Speed","14",function(val) local n=tonumber(val) if n then K.LCS=n end; T.saveCfg() end)
end
function T.pageSpeed_Mode(s)
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1,0,0,38); f.BackgroundColor3 = Color3.fromRGB(14,14,14); f.BorderSizePixel = 0; T.ac(f,7); T.as(f,Color3.fromRGB(40,40,40)); f.Parent = s
    T.lbl(f,"Mode",11,Enum.Font.GothamBold,nil,UDim2.new(0,10,0,0),UDim2.new(0,80,1,0),Enum.TextXAlignment.Left)
    G.ml = T.lbl(f,"Normal",10,Enum.Font.GothamBold,Color3.fromRGB(160,160,160),UDim2.new(0,88,0,0),UDim2.new(0,80,1,0),Enum.TextXAlignment.Right)
    local mb = T.btn(f,"Q",UDim2.new(1,-54,0.5,-10),UDim2.new(0,44,0,20),Color3.fromRGB(10,10,10))
    mb.ZIndex = 2
    local clk = Instance.new("TextButton")
    clk.Size = UDim2.new(1,0,1,0); clk.BackgroundTransparency = 1; clk.Text = ""; clk.Parent = f; clk.ZIndex = 1
    clk.MouseButton1Click:Connect(function()
        if S.listen then return end
        if S.lagger then S.lagger=false; S.phase=0; S.speedMode=true else S.speedMode=not S.speedMode end
        T.refreshMode(); T.saveCfg()
    end)
    mb.MouseButton1Click:Connect(function() S.listen="Speed"; S.listenBtn=mb; S.listenOld=mb.Text; mb.Text="..." end)
end
function T.pageSpeed_LagMode(s)
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1,0,0,38); f.BackgroundColor3 = Color3.fromRGB(14,14,14); f.BorderSizePixel = 0; T.ac(f,7); T.as(f,Color3.fromRGB(40,40,40)); f.Parent = s
    T.lbl(f,"Lagger Mode",11,Enum.Font.GothamBold,nil,UDim2.new(0,10,0,0),UDim2.new(0,120,1,0),Enum.TextXAlignment.Left)
    local mb = T.btn(f,"C",UDim2.new(1,-54,0.5,-10),UDim2.new(0,44,0,20),Color3.fromRGB(10,10,10))
    mb.ZIndex = 2
    local clk = Instance.new("TextButton")
    clk.Size = UDim2.new(1,0,1,0); clk.BackgroundTransparency = 1; clk.Text = ""; clk.Parent = f; clk.ZIndex = 1
    clk.MouseButton1Click:Connect(function()
        if S.listen then return end
        if not S.lagger then S.speedMode=false; S.lagger=true; S.phase=2 elseif S.phase==2 then S.phase=1 else S.phase=2 end
        T.refreshMode(); T.saveCfg()
    end)
    mb.MouseButton1Click:Connect(function() S.listen="Lagger"; S.listenBtn=mb; S.listenOld=mb.Text; mb.Text="..." end)
end
function T.pageSpeed()
    local s = T.scroll(G.ca)
    T.pageSpeed_NS(s); T.pageSpeed_CS(s); T.pageSpeed_LS(s); T.pageSpeed_LCS(s); T.pageSpeed_Mode(s); T.pageSpeed_LagMode(s)
    G.cf["Speed"] = s
end

-- Mechanics page (split)
function T.pageMech_InfJump(s)
    local _,_,sv = T.tog(s,"Infinite Jump",false,function(st) S.infJump=st; T.saveCfg() end)
    G.si = sv
end
function T.pageMech_AutoSteal(s)
    local _,_,sv = T.tog(s,"Auto Steal",false,function(st) S.autoSteal=st; if st then pcall(T.startSteal) else T.stopSteal() end; T.saveCfg() end)
    G.ss = sv

    -- Progress bar frame
    local barHolder = Instance.new("Frame")
    barHolder.Size = UDim2.new(1,0,0,12)
    barHolder.BackgroundColor3 = Color3.fromRGB(20,20,20)
    barHolder.BorderSizePixel = 0
    T.ac(barHolder,4); T.as(barHolder,Color3.fromRGB(40,40,40))
    barHolder.Parent = s

    local barFill = Instance.new("Frame")
    barFill.Size = UDim2.new(0,1,0)
    barFill.BackgroundColor3 = Color3.fromRGB(255,255,255)
    barFill.BorderSizePixel = 0
    T.ac(barFill,4)
    barFill.Parent = barHolder

    -- Drive fill from steal state every frame
    RunService.RenderStepped:Connect(function()
        if S.stealing and S.stealDur and S.stealDur > 0 then
            local progress = math.clamp((tick() - S.stealT) / S.stealDur, 0, 1)
            barFill.Size = UDim2.new(progress, 0, 1, 0)
            if G.pf then G.pf.Size = UDim2.new(progress, 0, 1, 0) end
            if G.pp then G.pp.Text = math.floor(progress * 100) .. "%" end
        else
            barFill.Size = UDim2.new(0, 0, 1, 0)
            if G.pf then G.pf.Size = UDim2.new(0, 0, 1, 0) end
            if G.pp then G.pp.Text = "0%" end
        end
    end)
end
function T.pageMech_Rad(s)
    G.rBox = T.rowBox(s,"Steal Radius","60",function(val)
        local n=tonumber(val) if n and n>=0.5 and n<=300 then S.stealRad=n end; T.saveCfg()
    end)
end
function T.pageMech_AntiRag(s)
    local _,_,sv = T.tog(s,"Anti Ragdoll",false,function(st) S.antiRag=st; if st then T.startAntiRag() else T.stopAntiRag() end; T.saveCfg() end)
    G.sa = sv
end
function T.pageMech_Unwalk(s)
    local _,_,sv = T.tog(s,"Unwalk",false,function(st) S.unwalk=st; if st then T.startUnwalk() else T.stopUnwalk() end; T.saveCfg() end)
    G.su = sv
end
function T.pageMech_Medusa(s)
    local _,_,sv = T.tog(s,"Medusa Counter",false,function(st) S.medusa=st; if st then T.setupMedusa(LP.Character) else T.stopMedusa() end; T.saveCfg() end)
    G.sm = sv
end
function T.pageMech_BatCount(s)
    local _,_,sv = T.tog(s,"Bat Counter",false,function(st) S.batCount=st; if st then T.startBatCount() else T.stopBatCount() end; T.saveCfg() end)
    G.sbc = sv
end
function T.pageMech()
    local s = T.scroll(G.ca); s.Visible = false
    T.pageMech_InfJump(s); T.pageMech_AutoSteal(s); T.pageMech_Rad(s)
    T.pageMech_AntiRag(s); T.pageMech_Unwalk(s); T.pageMech_Medusa(s); T.pageMech_BatCount(s)
    G.cf["Mechanics"] = s
end

-- Movement page (split)
function T.pageMove_AL(s)
    local _,sv = T.kbRow(s,"Auto Left","Backspace",function(st)
        S.autoLeft=st; if st then if S.autoRight then S.autoRight=false; T.stopRight() end; if S.autoBat then T.disableAutoBat() end; T.startLeft() else T.stopLeft() end
    end,"Left")
    G.svl = sv
end
function T.pageMove_AR(s)
    local _,sv = T.kbRow(s,"Auto Right","Backspace",function(st)
        S.autoRight=st; if st then if S.autoLeft then S.autoLeft=false; T.stopLeft() end; if S.autoBat then T.disableAutoBat() end; T.startRight() else T.stopRight() end
    end,"Right")
    G.svr = sv
end
function T.pageMove_Drop(s)
    T.kbRow(s,"Drop","G",nil,"Drop")
end
function T.pageMove_TP(s)
    T.kbRow(s,"TP Floor","F",nil,"TP")
end
function T.pageMove_AutoTP(s)
    local _,_,sv = T.tog(s,"Auto TP Down",false,function(st) S.autoTP=st; if st then T.startAutoTP() else T.stopAutoTP() end; T.saveCfg() end)
    G.stp = sv
end
function T.pageMove_TPH(s)
    G.tBox = T.rowBox(s,"TP Down Height","20",function(val) local n=tonumber(val) if n and n>=0 and n<=500 then S.tpH=n end; T.saveCfg() end)
end
function T.pageMove()
    local s = T.scroll(G.ca); s.Visible = false
    T.pageMove_AL(s); T.pageMove_AR(s); T.pageMove_Drop(s); T.pageMove_TP(s); T.pageMove_AutoTP(s); T.pageMove_TPH(s)
    G.cf["Movement"] = s
end

-- Bat Aimbot page (split)
function T.pageBat_Aim(s)
    local _,sv = T.kbRow(s,"Bat Aimbot","Backspace",function(st)
        if st then if S.autoLeft then S.autoLeft=false; T.stopLeft() end; if S.autoRight then S.autoRight=false; T.stopRight() end; T.enableAutoBat() else S.autoBat=false; T.disableAutoBat() end
    end,"Bat")
    G.sbaim = sv
end
function T.pageBat_Swing(s)
    local _,_,sv = T.tog(s,"Auto Swing",false,function(st) S.autoSwing=st; T.saveCfg() end)
    G.ssw = sv
end
function T.pageBat_Spd1(s)
    T.rowBox(s,"Bat Normal Speed","58",function(val) local n=tonumber(val) if n then K.batSpeed=n end; T.saveCfg() end)
end
function T.pageBat()
    local s = T.scroll(G.ca); s.Visible = false
    T.pageBat_Aim(s); T.pageBat_Swing(s); T.pageBat_Spd1(s)
    G.cf["Bat Aimbot"] = s
end

-- Performance page (split)
function T.pagePerf_AL(s)
    local _,_,sv = T.tog(s,"Anti Lag",false,function(st) if st then T.enableAntiLag() else T.disableAntiLag() end; T.saveCfg() end)
    G.sal = sv
end
function T.pagePerf_SR(s)
    local _,_,sv = T.tog(s,"Stretch Rez",false,function(st) if st then T.enableStretch() else T.disableStretch() end; T.saveCfg() end)
    G.ssr = sv
end
function T.pagePerf()
    local s = T.scroll(G.ca); s.Visible = false
    T.pagePerf_AL(s); T.pagePerf_SR(s)
    G.cf["Performance"] = s
end

-- Settings page (split)
function T.pageSet_Scale(s)
    T.rowBox(s,"UI Scale","100",function(val) local n=tonumber(val) or 100; n=math.clamp(n,50,200)/100; G.us.Scale=n end)
end
function T.pageSet_Hide(s)
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1,0,0,38); f.BackgroundColor3 = Color3.fromRGB(14,14,14); f.BorderSizePixel = 0
    T.ac(f,7); T.as(f,Color3.fromRGB(40,40,40)); f.Parent = s
    T.lbl(f,"Hide UI Key",11,Enum.Font.GothamBold,nil,UDim2.new(0,10,0,0),UDim2.new(0,130,1,0),Enum.TextXAlignment.Left)
    local hb = T.btn(f,"LeftControl",UDim2.new(1,-54,0.5,-10),UDim2.new(0,44,0,20),Color3.fromRGB(10,10,10))
    hb.ZIndex = 2; hb.MouseButton1Click:Connect(function() S.listen="Hide"; S.listenBtn=hb; S.listenOld=hb.Text; hb.Text="..." end)
end
function T.pageSet_Save(s)
    local sb = Instance.new("TextButton")
    sb.Size = UDim2.new(1,0,0,36); sb.BackgroundColor3 = Color3.fromRGB(255,255,255); sb.BorderSizePixel = 0
    sb.Text = "Save Config"; sb.TextColor3 = Color3.fromRGB(0,0,0); sb.TextSize = 11; sb.Font = Enum.Font.GothamBold
    T.ac(sb,7); sb.Parent = s
    sb.MouseButton1Click:Connect(function() T.saveCfg() end)
end
function T.pageSettings()
    local s = T.scroll(G.ca); s.Visible = false
    T.pageSet_Scale(s); T.pageSet_Hide(s); T.pageSet_Save(s)
    G.cf["Settings"] = s
end

-- ===================== MINIMIZE / BOTTOM / DRAG =====================
function T.buildMini()
    G.mini = Instance.new("TextButton")
    G.mini.Name = "T3Mini"; G.mini.Visible = false
    G.mini.Position = UDim2.new(0,50,0,50); G.mini.Size = UDim2.new(0,160,0,30)
    G.mini.BackgroundColor3 = Color3.fromRGB(8,8,8); G.mini.BorderSizePixel = 0
    G.mini.Text = "T3 HUB"; G.mini.TextColor3 = Color3.fromRGB(255,255,255); G.mini.TextSize = 11; G.mini.Font = Enum.Font.GothamBold
    T.ac(G.mini,6); T.as(G.mini); G.mini.Parent = G.sg
    S.mini = false
    G.minBtn.MouseButton1Click:Connect(function()
        S.mini = not S.mini; G.mf.Visible = not S.mini; G.mini.Visible = S.mini
        if S.mini then G.mini.Position = G.mf.Position else G.mf.Position = G.mini.Position end
    end)
    G.mini.MouseButton1Click:Connect(function()
        S.mini = false; G.mf.Visible = true; G.mini.Visible = false; G.mf.Position = G.mini.Position
    end)
end
function T.buildBottom()
    G.bb = Instance.new("Frame")
    G.bb.Active = true; G.bb.Position = UDim2.new(0.5,-120,1,-58); G.bb.Size = UDim2.new(0,240,0,38)
    G.bb.BackgroundColor3 = Color3.fromRGB(9,9,13); G.bb.BorderSizePixel = 0; T.ac(G.bb,10); T.as(G.bb); G.bb.Parent = G.sg
    G.pp = T.lbl(G.bb,"0%",13,Enum.Font.GothamBold,nil,UDim2.new(0,10,0,6),UDim2.new(0,44,0,16),Enum.TextXAlignment.Left)
    G.pr = T.lbl(G.bb,"Radius: 60",11,Enum.Font.GothamBold,nil,UDim2.new(1,-120,0,6),UDim2.new(0,110,0,16),Enum.TextXAlignment.Right)
    local pbg = Instance.new("Frame")
    pbg.Position = UDim2.new(0,10,0,22); pbg.Size = UDim2.new(1,-20,0,8)
    pbg.BackgroundColor3 = Color3.fromRGB(18,18,24); pbg.BorderSizePixel = 0; T.ac(pbg,5); pbg.Parent = G.bb
    G.pf = Instance.new("Frame")
    G.pf.Size = UDim2.new(0,0,1,0); G.pf.BackgroundColor3 = Color3.fromRGB(255,255,255); G.pf.BorderSizePixel = 0; T.ac(G.pf,5); G.pf.Parent = pbg
end
function T.setupDrag()
    -- Dragging disabled: the main frame stays fixed in place.
end

-- ===================== GLOBAL INPUT =====================
function T.setupInput()
    UIS.InputBegan:Connect(function(input,gpe)
        if S.listen then
            if input.KeyCode==Enum.KeyCode.Escape then
                if S.listenBtn then S.listenBtn.Text = S.listenOld end
                S.listen = nil; return
            end
            if input.UserInputType==Enum.UserInputType.Keyboard or (input.UserInputType.Name and input.UserInputType.Name:match("^Gamepad")) then
                if input.KeyCode~=Enum.KeyCode.Unknown then
                    S.KB[S.listen].kb = input.KeyCode
                    if S.listenBtn then S.listenBtn.Text = input.KeyCode.Name end
                    S.listen = nil; T.saveCfg()
                end
            end
            return
        end
        if input.UserInputType==Enum.UserInputType.Keyboard then
            if gpe or UIS:GetFocusedTextBox() then return end
        end
        local kc = input.KeyCode
        if T.kbMatch(S.KB.Hide,kc) then
            if G.mf.Visible then G.mf.Visible=false; G.mini.Visible=S.mini else G.mf.Visible=true; G.mini.Visible=false end
            return
        end
        if T.kbMatch(S.KB.Lagger,kc) then
            if not S.lagger then S.speedMode=false; S.lagger=true; S.phase=2 elseif S.phase==2 then S.phase=1 else S.phase=2 end
            T.refreshMode(); T.saveCfg()
        elseif T.kbMatch(S.KB.Speed,kc) then
            if S.lagger then S.lagger=false; S.phase=0; S.speedMode=true else S.speedMode=not S.speedMode end
            T.refreshMode(); T.saveCfg()
        elseif T.kbMatch(S.KB.Drop,kc) then T.runDrop()
        elseif T.kbMatch(S.KB.TP,kc) then T.runTP()
        elseif T.kbMatch(S.KB.Reset,kc) then T.instaReset()
        elseif T.kbMatch(S.KB.Left,kc) then
            S.autoLeft = not S.autoLeft
            if S.autoLeft then T.startLeft() else T.stopLeft() end
            if G.svl then G.svl(S.autoLeft) end
        elseif T.kbMatch(S.KB.Right,kc) then
            S.autoRight = not S.autoRight
            if S.autoRight then T.startRight() else T.stopRight() end
            if G.svr then G.svr(S.autoRight) end
        elseif T.kbMatch(S.KB.Bat,kc) then
            if not S.autoBat then
                if S.autoLeft then S.autoLeft=false; T.stopLeft(); if G.svl then G.svl(false) end end
                if S.autoRight then S.autoRight=false; T.stopRight(); if G.svr then G.svr(false) end end
                T.enableAutoBat(); if G.sbaim then G.sbaim(true) end
            else
                S.autoBat=false; T.disableAutoBat(); if G.sbaim then G.sbaim(false) end
            end
        end
    end)
end

-- ===================== SPEED LABEL / MODE =====================
function T.refreshMode()
    if not G.ml then return end
    G.ml.Text = S.lagger and (S.phase==2 and "Lagger Carry" or "Lagger Normal") or (S.speedMode and "Carry" or "Normal")
end
function T.setupSpeedLbl(char)
    local head = char:WaitForChild("Head",5); if not head then return end
    local bb = Instance.new("BillboardGui",head)
    bb.Size = UDim2.new(0,160,0,24); bb.StudsOffset = Vector3.new(0,3,0); bb.AlwaysOnTop = true
    G.sl = Instance.new("TextLabel",bb)
    G.sl.Size = UDim2.new(1,0,1,0); G.sl.BackgroundTransparency = 1; G.sl.Text = "Speed: 0"
    G.sl.TextColor3 = Color3.fromRGB(255,255,255); G.sl.Font = Enum.Font.GothamBold; G.sl.TextScaled = true
    G.sl.TextStrokeTransparency = 0; G.sl.TextStrokeColor3 = Color3.fromRGB(0,0,0)
end

-- ===================== CONFIG =====================
function T.saveCfg()
    local function ks(e) return {kb=e.kb and e.kb.Name or nil} end
    local cfg = {
        NS=K.NS,CS=K.CS,LS=K.LS,LCS=K.LCS,lagger=S.lagger,phase=S.phase,carry=S.speedMode,
        antiRag=S.antiRag,infJump=S.infJump,jumpHold=S.jumpHold,
        medusa=S.medusa,batCount=S.batCount,unwalk=S.unwalk,
        autoSteal=S.autoSteal,stealRad=S.stealRad,stealDur=S.stealDur,
        autoLeft=S.autoLeft,autoRight=S.autoRight,
        autoBat=S.autoBat,autoSwing=S.autoSwing,
        autoTP=S.autoTP,tpH=S.tpH,
        antiLag=S.antiLag,stretch=S.stretch,
        batSpeed=K.batSpeed,batLagSpeed=K.batLagSpeed,
        D=ks(S.KB.Drop),L=ks(S.KB.Left),R=ks(S.KB.Right),
        B=ks(S.KB.Bat),T=ks(S.KB.TP),Res=ks(S.KB.Reset),
        H=ks(S.KB.Hide),S=ks(S.KB.Speed),Lag=ks(S.KB.Lagger)
    }
    if writefile then pcall(function() writefile("T3 HUB.json",HS:JSONEncode(cfg)) end) end
end
task.spawn(function() while task.wait(5) do T.saveCfg() end end)

function T.loadCfg()
    if not (isfile and isfile("T3 HUB.json")) then return end
    local ok,cfg = pcall(function() return HS:JSONDecode(readfile("T3 HUB.json")) end)
    if not ok or not cfg then return end
    local function lk(e,d) if d and d.kb and Enum.KeyCode[d.kb] then e.kb = Enum.KeyCode[d.kb] end end
    lk(S.KB.Drop,cfg.D); lk(S.KB.Left,cfg.L); lk(S.KB.Right,cfg.R); lk(S.KB.Bat,cfg.B)
    lk(S.KB.TP,cfg.T); lk(S.KB.Reset,cfg.Res); lk(S.KB.Hide,cfg.H); lk(S.KB.Speed,cfg.S); lk(S.KB.Lagger,cfg.Lag)
    -- Restore numeric K values and sync text boxes
    if cfg.NS  then K.NS=cfg.NS;   if G.nBox  then G.nBox.Text  = tostring(cfg.NS)  end end
    if cfg.CS  then K.CS=cfg.CS;   if G.cBox  then G.cBox.Text  = tostring(cfg.CS)  end end
    if cfg.LS  then K.LS=cfg.LS;   if G.lBox  then G.lBox.Text  = tostring(cfg.LS)  end end
    if cfg.LCS then K.LCS=cfg.LCS; if G.lcBox then G.lcBox.Text = tostring(cfg.LCS) end end
    if cfg.stealRad then S.stealRad=cfg.stealRad end
    if cfg.stealDur then S.stealDur=cfg.stealDur end
    if cfg.tpH then S.tpH=cfg.tpH end
    if cfg.batSpeed then K.batSpeed=cfg.batSpeed end
    if cfg.batLagSpeed then K.batLagSpeed=cfg.batLagSpeed end
    if cfg.jumpHold~=nil then S.jumpHold=cfg.jumpHold end
    if cfg.autoSwing~=nil then S.autoSwing=cfg.autoSwing end
    task.spawn(function()
        task.wait(0.5)
        if cfg.antiRag   then S.antiRag=true;   T.startAntiRag();           if G.sa   then G.sa(true)   end end
        if cfg.autoSteal then S.autoSteal=true;  pcall(T.startSteal);        if G.ss   then G.ss(true)   end end
        if cfg.infJump   then S.infJump=true;                                if G.si   then G.si(true)   end end
        if cfg.medusa    then S.medusa=true;     T.setupMedusa(LP.Character); if G.sm   then G.sm(true)   end end
        if cfg.batCount  then S.batCount=true;   T.startBatCount();          if G.sbc  then G.sbc(true)  end end
        if cfg.unwalk    then S.unwalk=true;     T.startUnwalk();            if G.su   then G.su(true)   end end
        if cfg.autoTP    then S.autoTP=true;     T.startAutoTP();            if G.stp  then G.stp(true)  end end
        if cfg.autoBat   then S.autoBat=true;    T.enableAutoBat();          if G.sbaim then G.sbaim(true) end end
        if cfg.autoLeft  then S.autoLeft=true;   T.startLeft();              if G.svl  then G.svl(true)  end end
        if cfg.autoRight then S.autoRight=true;  T.startRight();             if G.svr  then G.svr(true)  end end
        if cfg.lagger then
            S.lagger=true; S.speedMode=false; S.phase=cfg.phase or 2; T.refreshMode()
        elseif cfg.carry then
            S.speedMode=true; T.refreshMode()
        end
        if G.ssw  then G.ssw(cfg.autoSwing)  end
        if cfg.antiLag  then T.enableAntiLag();  if G.sal then G.sal(true)  end end
        if cfg.stretch  then T.enableStretch();  if G.ssr then G.ssr(true)  end end
    end)
end

-- ===================== INIT =====================
function T.init()
    T.buildFrame(); T.buildTop(); T.buildContent(); T.buildSidebar()
    T.pageSpeed(); T.pageMech(); T.pageMove(); T.pageBat(); T.pagePerf(); T.pageSettings()
    T.buildMini(); T.buildBottom(); T.setupDrag(); T.setupInput()
    if G.sb[1] then G.sb[1].BackgroundColor3 = Color3.fromRGB(30,30,30) end
    if G.cf["Speed"] then G.cf["Speed"].Visible = true; S.cp = G.cf["Speed"] end
end

T.init()
LP.CharacterAdded:Connect(function(char)
    task.wait(0.5)
    T.setupSpeedLbl(char)
    if S.medusa then T.setupMedusa(char) end
    if S.batCount then T.startBatCount() end
    if S.unwalk then T.startUnwalk() end
end)
if LP.Character then T.setupSpeedLbl(LP.Character) end
T.loadCfg()

-- ============================================================
-- MOBILE BUTTONS (ported from Cursed Hub)
-- ============================================================
local MobileButtons = {
    Visible = true,
    Locked = true,
    Frame = nil,
    Containers = {},
    Buttons = {}
}

local function createMobilePanel()
    local panel = Instance.new("ScreenGui")
    panel.Name = "T3MobileButtons"
    panel.Parent = LP:WaitForChild("PlayerGui")
    panel.ResetOnSpawn = false
    panel.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

    local BTN_W  = 58
    local BTN_H  = 58
    local GAP    = 12
    local COL1_X = -(BTN_W + GAP + BTN_W + 10)
    local COL2_X = -(BTN_W + 10)
    local BASE_Y = 0.30
    local ROW_Y  = {
        -((BTN_H*4+GAP*3)/2),
        -((BTN_H*4+GAP*3)/2)+(BTN_H+GAP),
        -((BTN_H*4+GAP*3)/2)+(BTN_H+GAP)*2,
        -((BTN_H*4+GAP*3)/2)+(BTN_H+GAP)*3,
    }

    local function makeSeparateBtn(name, text, defaultPos, saveKey, callback, isToggle)
        -- === Color scheme: inactive = black bg / white text, active = white bg / black text ===
        local BTN_BG     = Color3.fromRGB(0, 0, 0)
        local BTN_HOV    = Color3.fromRGB(30, 30, 30)
        local BTN_ON     = Color3.fromRGB(255, 255, 255)
        local TEXT_OFF   = Color3.fromRGB(255, 255, 255)
        local TEXT_ON    = Color3.fromRGB(0, 0, 0)
        local STROKE_OFF = Color3.fromRGB(38, 38, 38)
        local STROKE_ON  = Color3.fromRGB(200, 200, 200)

        local container = Instance.new("Frame")
        container.Name = name
        container.Parent = panel
        container.BackgroundColor3 = BTN_BG
        container.BackgroundTransparency = 0
        container.BorderSizePixel = 0
        container.Size = UDim2.new(0, BTN_W, 0, BTN_H)
        container.Position = defaultPos
        Instance.new("UICorner", container).CornerRadius = UDim.new(0, 7)
        local btnStroke = Instance.new("UIStroke", container)
        btnStroke.Color = STROKE_OFF
        btnStroke.Thickness = 1

        local btn = Instance.new("TextButton", container)
        btn.Size = UDim2.new(1, 0, 1, 0)
        btn.BackgroundTransparency = 1
        btn.BorderSizePixel = 0
        btn.Font = Enum.Font.GothamBlack
        btn.Text = text
        btn.TextColor3 = TEXT_OFF
        btn.TextSize = 8
        btn.TextWrapped = true
        btn.AutoButtonColor = false

        local active = false
        local function setActive(state)
            active = state
            TS:Create(container, TweenInfo.new(0.15), {BackgroundColor3 = active and BTN_ON or BTN_BG}):Play()
            TS:Create(btn, TweenInfo.new(0.15), {TextColor3 = active and TEXT_ON or TEXT_OFF}):Play()
            btnStroke.Color = active and STROKE_ON or STROKE_OFF
        end

        btn.MouseButton1Down:Connect(function()
            if not isToggle then
                TS:Create(container, TweenInfo.new(0.08), {BackgroundColor3 = Color3.fromRGB(40, 40, 40)}):Play()
            end
        end)
        btn.MouseButton1Up:Connect(function()
            if not isToggle then
                TS:Create(container, TweenInfo.new(0.12), {BackgroundColor3 = BTN_BG}):Play()
            end
        end)
        btn.MouseEnter:Connect(function()
            if not active then TS:Create(container, TweenInfo.new(0.1), {BackgroundColor3 = BTN_HOV}):Play() end
        end)
        btn.MouseLeave:Connect(function()
            TS:Create(container, TweenInfo.new(0.1), {BackgroundColor3 = active and BTN_ON or BTN_BG}):Play()
        end)
        btn.MouseButton1Click:Connect(function()
            if isToggle then setActive(not active) end
            if callback then callback(setActive, active) end
        end)

        -- Draggable when unlocked
        local dragging, dragStart, startPos = false, nil, nil
        container.InputBegan:Connect(function(input)
            if MobileButtons.Locked then return end
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                dragging = true; dragStart = input.Position; startPos = container.Position
                input.Changed:Connect(function()
                    if input.UserInputState == Enum.UserInputState.End then dragging = false end
                end)
            end
        end)
        UIS.InputChanged:Connect(function(input)
            if not dragging then return end
            if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
                local delta = input.Position - dragStart
                container.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
            end
        end)

        -- Persist position
        local savedPos = nil
        pcall(function() savedPos = readfile(saveKey) end)
        if savedPos and savedPos ~= "" then
            local parts = {}
            for part in string.gmatch(savedPos, "[^,]+") do table.insert(parts, part) end
            if #parts >= 4 then
                container.Position = UDim2.new(tonumber(parts[1]), tonumber(parts[2]), tonumber(parts[3]), tonumber(parts[4]))
            end
        end
        local lastSave = 0
        container:GetPropertyChangedSignal("Position"):Connect(function()
            if tick() - lastSave > 0.5 then
                lastSave = tick()
                local pos = container.Position
                local str = string.format("%.3f,%.1f,%.3f,%.1f", pos.X.Scale, pos.X.Offset, pos.Y.Scale, pos.Y.Offset)
                pcall(function() writefile(saveKey, str) end)
            end
        end)

        container.Visible = MobileButtons.Visible
        table.insert(MobileButtons.Containers, container)
        return setActive
    end

    -- 芒鈥濃偓芒鈥濃偓 Row 1 芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓
    local dropBRSetActive = makeSeparateBtn("BtnDropBR", "DROP\nBR",
        UDim2.new(1, COL1_X, BASE_Y, ROW_Y[1]), "T3Btn_dropbr.txt",
        function(setActive)
            T.runDrop()
            task.delay(0.5, function() setActive(false) end)
        end, true)

    local autoLeftSetActive = makeSeparateBtn("BtnAutoLeft", "AUTO\nLEFT",
        UDim2.new(1, COL2_X, BASE_Y, ROW_Y[1]), "T3Btn_autoleft.txt",
        function(setActive)
            S.autoLeft = not S.autoLeft
            if S.autoLeft then
                if S.autoRight then S.autoRight = false; T.stopRight(); if G.svr then G.svr(false) end end
                if S.autoBat then S.autoBat = false; T.disableAutoBat(); if G.sbaim then G.sbaim(false) end end
                T.startLeft()
            else
                T.stopLeft()
            end
            setActive(S.autoLeft)
            if G.svl then G.svl(S.autoLeft) end
            T.saveCfg()
        end, true)

    -- 芒鈥濃偓芒鈥濃偓 Row 2 芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓
    local autoBatSetActive = makeSeparateBtn("BtnAutoBat", "BAT\nAIMBOT",
        UDim2.new(1, COL1_X, BASE_Y, ROW_Y[2]), "T3Btn_autobat.txt",
        function(setActive)
            if not S.autoBat then
                if S.autoLeft then S.autoLeft = false; T.stopLeft(); if G.svl then G.svl(false) end end
                if S.autoRight then S.autoRight = false; T.stopRight(); if G.svr then G.svr(false) end end
                T.enableAutoBat()
                setActive(true)
                if G.sbaim then G.sbaim(true) end
            else
                S.autoBat = false; T.disableAutoBat()
                setActive(false)
                if G.sbaim then G.sbaim(false) end
            end
            T.saveCfg()
        end, true)

    local autoRightSetActive = makeSeparateBtn("BtnAutoRight", "AUTO\nRIGHT",
        UDim2.new(1, COL2_X, BASE_Y, ROW_Y[2]), "T3Btn_autoright.txt",
        function(setActive)
            S.autoRight = not S.autoRight
            if S.autoRight then
                if S.autoLeft then S.autoLeft = false; T.stopLeft(); if G.svl then G.svl(false) end end
                if S.autoBat then S.autoBat = false; T.disableAutoBat(); if G.sbaim then G.sbaim(false) end end
                T.startRight()
            else
                T.stopRight()
            end
            setActive(S.autoRight)
            if G.svr then G.svr(S.autoRight) end
            T.saveCfg()
        end, true)

    -- 芒鈥濃偓芒鈥濃偓 Row 3 芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓
    local tpDownSetActive = makeSeparateBtn("BtnTpDown", "TP\nDOWN",
        UDim2.new(1, COL1_X, BASE_Y, ROW_Y[3]), "T3Btn_tpdown.txt",
        function(setActive)
            T.runTP()
            task.delay(0.5, function() setActive(false) end)
        end, true)

    local carrySpeedSetActive = makeSeparateBtn("BtnCarrySpd", "CARRY\nSPD",
        UDim2.new(1, COL2_X, BASE_Y, ROW_Y[3]), "T3Btn_carryspd.txt",
        function(setActive)
            if S.lagger then S.lagger = false; S.phase = 0; S.speedMode = true
            else S.speedMode = not S.speedMode end
            T.refreshMode()
            setActive(S.speedMode and not S.lagger)
            T.saveCfg()
        end, true)

    -- 芒鈥濃偓芒鈥濃偓 Row 4 芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓芒鈥濃偓
    local laggerCarrySetActive = makeSeparateBtn("BtnLaggerCarry", "LAGGER\nCARRY",
        UDim2.new(1, COL1_X, BASE_Y, ROW_Y[4]), "T3Btn_laggercarry.txt",
        function(setActive)
            if S.lagger and S.phase == 2 then
                S.lagger = false; S.phase = 0
                setActive(false)
            else
                S.speedMode = false; S.lagger = true; S.phase = 2
                setActive(true)
            end
            T.refreshMode()
            T.saveCfg()
        end, true)

    local laggerSetActive = makeSeparateBtn("BtnLaggerMode", "LAGGER\nMODE",
        UDim2.new(1, COL2_X, BASE_Y, ROW_Y[4]), "T3Btn_laggermode.txt",
        function(setActive)
            if S.lagger and S.phase == 1 then
                S.lagger = false; S.phase = 0
                setActive(false)
            else
                S.speedMode = false; S.lagger = true; S.phase = 1
                setActive(true)
            end
            T.refreshMode()
            T.saveCfg()
        end, true)

    MobileButtons.Buttons = {
        autoLeft    = autoLeftSetActive,
        autoRight   = autoRightSetActive,
        autoBat     = autoBatSetActive,
        carrySpeed  = carrySpeedSetActive,
        laggerMode  = laggerSetActive,
        laggerCarry = laggerCarrySetActive,
        dropBR      = dropBRSetActive,
        tpDown      = tpDownSetActive,
    }

    -- Keep mobile buttons in sync with GUI / keybind state changes
    task.spawn(function()
        local last = {}
        while true do
            local cur = {
                autoLeft    = S.autoLeft,
                autoRight   = S.autoRight,
                autoBat     = S.autoBat,
                carrySpeed  = S.speedMode and not S.lagger,
                laggerMode  = S.lagger and S.phase == 1,
                laggerCarry = S.lagger and S.phase == 2,
            }
            for key, val in pairs(cur) do
                if last[key] ~= val then
                    last[key] = val
                    if MobileButtons.Buttons[key] then MobileButtons.Buttons[key](val) end
                end
            end
            task.wait(0.2)
        end
    end)

    return panel
end

task.spawn(function()
    task.wait(0.5)
    createMobilePanel()
end)

print("T3 Hub Mobile Buttons Loaded")
