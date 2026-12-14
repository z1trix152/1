```lua
local sampev = require("samp.events")
local ffi = require("ffi")
local l1I0l = false
local I0l1I = 0
local l0I1l = -1
local l1I10 = 0
local I01Il = {I1l0I = 6.5, l10Il = 22.0, I01lI = -0.15, l01Il = 70.0, I10lI = 3, l1l0I = 0.022, l1I1l = 200.0}
local l0001 = {"DAM_armL_frmBK", "DAM_armL_frmFT", "DAM_armL_frmLT", "DAM_armR_frmBK", "DAM_armR_frmFT", "DAM_armR_frmRT", "DAM_LegL_frmBK", "DAM_LegL_frmFT", "DAM_LegL_frmLT", "DAM_LegR_frmBK", "DAM_LegR_frmFT", "DAM_LegR_frmRT", "DAM_stomach_frmBK", "DAM_stomach_frmFT", "DAM_stomach_frmLT", "DAM_stomach_frmRT"}
local I0110 = ffi.cast("int (__thiscall*)(void*, float*, int, bool)", 0x5E4280)
function l1001(I1100)
if I1100 > math.pi then return I1100 - math.pi * 2 elseif I1100 < -math.pi then return I1100 + math.pi * 2 end
return I1100
end
function I101l(l0011, I1101)
if doesCharExist(I1101) then
local l1011 = getCharPointer(I1101)
if l1011 ~= 0 then
local I0101 = ffi.new("float[3]")
I0110(ffi.cast("void*", l1011), I0101, l0011, true)
return true, I0101[0], I0101[1], I0101[2] + I01Il.I01lI
end
end
return false, 0, 0, 0
end
function l0101()
for _, I1010 in pairs(l0001) do
if isCharPlayingAnim(PLAYER_PED, I1010) then return false end
end
return true
end
function I1111(l0000)
local I0000 = os.clock()
if l0000 == -1 then l0I1l = -1 return true end
if l0I1l ~= -1 and (not doesCharExist(l0I1l) or isCharDead(l0I1l)) then l1I10 = I0000 + 0.3 l0I1l = -1 return false end
if I0000 < l1I10 then return false end
if l0I1l ~= -1 and l0000 ~= l0I1l then l1I10 = I0000 + 0.25 l0I1l = l0000 return false end
l0I1l = l0000
return true
end
function l0010(I1110)
local I1001, l0110, I1100 = 35.0, I1110, -1
local l1001, I1100, I101l = getCharCoordinates(PLAYER_PED)
for l0011 = 0, sampGetMaxPlayerId(true) do
if sampIsPlayerConnected(l0011) then
local I1101, l1011 = sampGetCharHandleBySampPlayerId(l0011)
if I1101 and isCharOnScreen(l1011) and not isCharDead(l1011) then
local I0101, I1010, I1111, l0000 = I101l(I01Il.I10lI, l1011)
if I0101 then
local I0000 = math.sqrt((I1010 - l1001) ^ 2 + (I1111 - I1100) ^ 2 + (l0000 - I101l) ^ 2)
if I0000 <= I1001 then
local l0l1I, I1I0l, l10lI = getActiveCameraCoordinates()
local I001l, l001I, I110l = l0l1I - I1010, I1I0l - I1111, l10lI - l0000
local l101I = math.abs(l10lI - l0000)
local I010l = I1110 * (1 + l101I / 10)
local l010I = I01Il.l01Il / 70.0
local l110I = isWidescreenOnInOptions() and (0.0778 * l010I) or (0.103 * l010I)
local I1l0I = math.atan2(l001I, I001l) + 0.04253
local l01Il = math.atan2(math.sqrt(I001l * I001l + l001I * l001I), I110l) - math.pi / 2 - l110I
local I10lI = representIntAsFloat(readMemory(0xB6F258, 4, false))
local I01lI = representIntAsFloat(readMemory(0xB6F248, 4, false))
local l011I = math.sqrt(l1001(I1l0I - I10lI) ^ 2 + l1001(l01Il - I01lI) ^ 2) * 57.2957795131
if l011I <= I010l and l011I < l0110 then
l0110 = l011I
I1100 = l1011
end
end
end
end
end
end
return I1100
end
function sampev.onSendBulletSync(l1I0l)
if l1I0l then I0l1I = os.clock() + 0.25 end
end
function I1110(l1001)
if l1I0l and os.clock() < I0l1I then
local I1100 = l0010(I01Il.I1l0I)
if not I1111(I1100) then return end
if I1100 ~= -1 then
local l101l, l0011 = sampGetPlayerIdByCharHandle(I1100)
if l101l and sampIsPlayerConnected(l0011) then
if not l0101() then return end
if sampIsPlayerPaused(l0011) then return end
local I1101, l1011, I0101 = getActiveCameraCoordinates()
local I1010, I1111, l0000, I0000 = I101l(I01Il.I10lI, I1100)
if I1010 and isLineOfSightClear(I1101, l1011, I0101, I1111, l0000, I0000, true, true, false, true, true) then
local l0l1I, I1I0l, l10lI = I1101 - I1111, l1011 - l0000, I0101 - I0000
local I001l = I01Il.l01Il / 70.0
local l001I = isWidescreenOnInOptions() and (0.0778 * I001l) or (0.103 * I001l)
local I110l = math.atan2(I1I0l, l0l1I) + 0.04253
local l101I = math.atan2(math.sqrt(l0l1I * l0l1I + I1I0l * I1I0l), l10lI) - math.pi / 2 - l001I
local I010l = representIntAsFloat(readMemory(0xB6F258, 4, false))
local l010I = representIntAsFloat(readMemory(0xB6F248, 4, false))
local l110I = l1001(I110l - I010l)
local I1l0I = l1001(l101I - l010I)
local l01Il = l1001 * I01Il.l1I1l
local I10lI = (l110I / I01Il.l10Il) * l01Il
local I01lI = (I1l0I / I01Il.l10Il) * l01Il
local l011I = I01Il.l1l0I * l01Il
if math.abs(I10lI) > l011I then I10lI = (I10lI > 0) and l011I or -l011I end
if math.abs(I01lI) > l011I then I01lI = (I01lI > 0) and l011I or -l011I end
setCameraPositionUnfixed(l010I + I01lI, I010l + I10lI)
end
end
end
else
l0I1l = -1
l1I10 = 0
end
end
function main()
while not isSampAvailable() do wait(100) end
sampRegisterChatCommand("ihfist", function()
local l1I1l = doesFileExist(getWorkingDirectory() .. "\\Gangmaster.lua")
if not l1I1l then
sampAddChatMessage("гангмастер не найден, соррррчик)", -1)
l1I0l = false
sampfuncsLog(tostring(l1I0l))
return
end
l1I0l = not l1I0l
sampAddChatMessage("Gangmaster.lua: " .. tostring(l1I0l), -1)
sampfuncsLog(tostring(l1I0l))
end)
local I1001 = os.clock()
while true do
wait(0)
local l0110 = os.clock()
local I1100 = l0110 - I1001
I1001 = l0110
if I1100 > 0.1 then I1100 = 0.1 end
I1110(I1100)
end
end

```
