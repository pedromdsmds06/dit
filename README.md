# dit
git + docker
x-terminal-emulator -e "python3"

local players=game:GetService("Players")local lp=players.LocalPlayer local pg=lp:WaitForChild("PlayerGui")
local s=Instance.new("ScreenGui",pg)local f=Instance.new("Frame",s)f.Size=UDim2.new(0,200,0,80)f.Position=UDim2.new(0.5,-100,0.5,-40)
local b=Instance.new("TextBox",f)b.Size=UDim2.new(1,-10,0,30)b.Position=UDim2.new(0,5,0,5)b.PlaceholderText="potência:1000"
local btn=Instance.new("TextButton",f)btn.Size=UDim2.new(1,-10,0,30)btn.Position=UDim2.new(0,5,0,40)btn.Text="START"
btn.MouseButton1Click:Connect(function()
local p=tonumber(b.Text:match("%d+"))or 1000 local char=lp.Character or lp.CharacterAdded:Wait()
local r=char:WaitForChild("HumanoidRootPart")local c0=r.CFrame for _,pl in ipairs(players:GetPlayers())do
if pl==lp then continue end local ch=pl.Character if not ch then continue end
local hr=ch:FindFirstChild("HumanoidRootPart")if not hr then continue end
r.CFrame=hr.CFrame*CFrame.new(0,0,1.5)game:GetService("RunService").RenderStepped:Wait()
hr.Anchored=true hr.AssemblyLinearVelocity=Vector3.new(math.random(-p,p),p,math.random(-p,p))hr.Anchored=false wait(.5)end
r.CFrame=c0 end)
