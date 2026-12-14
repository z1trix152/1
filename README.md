```lua
local l1I0l = require("lib.samp.events")
local ffi = require("ffi")
local I0l1I = false
local l0I1l = {I1l0I = 45.0, l10Il = 7.0, I01lI = -0.15, l01Il = 70.0, I10lI = 3, l1l0I = 200.0}
local l1I10 = ffi.cast("int (__thiscall*)(void*, float*, int, bool)", 0x5E4280)
function I01Il(l011I)
local I1110 = (l011I > math.pi) and (l011I - math.pi * 2) or ((l011I < -math.pi) and (l011I + math.pi * 2) or l011I)
return I1110
end
function l0001(I0001, l1110)
if doesCharExist(l1110) then
local I1001 = getCharPointer(l1110)
local l0110 = ffi.new("float[3]")
l1I10(ffi.cast("void*", I1001), l0110, I0001, true)
return l0110[0], l0110[1], l0110[2] + l0I1l.I01lI
end
return 0, 0, 0
end
function I0110()
local l1001, I1100, I101l = getCharCoordinates(PLAYER_PED)
local l0011, I1101 = -1, 9999.0
for l1011 = 0, sampGetMaxPlayerId(true) do
if sampIsPlayerConnected(l1011) then
local I0101, l0101 = sampGetCharHandleBySampPlayerId(l1011)
if I0101 and doesCharExist(l0101) and not isCharDead(l0101) and isCharOnScreen(l0101) then
local I1010, I1111, l0000 = getCharCoordinates(l0101)
local I0000 = getDistanceBetweenCoords3d(l1001, I1100, I101l, I1010, I1111, l0000)
if I0000 > 0.5 and I0000 < 120.0 and I0000 < I1101 then
I1101 = I0000
l0011 = l1011
end
end
end
end
if l0011 ~= -1 then
local _, l0010 = sampGetCharHandleBySampPlayerId(l0011)
return l0010
end
return -1
end
function main()
while not isSampAvailable() do wait(100) end
sampRegisterChatCommand("ihfist", function()
local l1I1l = doesFileExist(getWorkingDirectory() .. "\\Gangmaster.lua")
if not l1I1l then
sampAddChatMessage("гангмастер не найден, соррррчик)", -1)
I0l1I = false
sampfuncsLog(tostring(I0l1I))
return
end
I0l1I = not I0l1I
sampAddChatMessage("Gangmaster.lua: " .. tostring(I0l1I), -1)
sampfuncsLog(tostring(I0l1I))
end)
local I010l = os.clock()
while true do
wait(0)
local l010I = os.clock()
local l110I = l010I - I010l
I010l = l010I
if l110I > 0.1 then l110I = 0.1 end
local I1010 = l110I * l0I1l.l1l0I
if I0l1I and (isKeyDown(1) or isKeyDown(2)) then
local l0l1I = I0110()
if l0l1I ~= -1 then
local I1I0l, l10lI, I001l = getActiveCameraCoordinates()
local l001I, I110l, l101I = l0001(l0I1l.I10lI, l0l1I)
local I1111, l0000, I0000 = I1I0l - l001I, l10lI - I110l, I001l - l101I
local l0010 = l0I1l.l01Il / 70.0
local I0110 = isWidescreenOnInOptions() and (0.0778 * l0010) or (0.103 * l0010)
local l1001 = math.atan2(l0000, I1111) + 0.04253
local I1100 = math.atan2(math.sqrt(I1111 * I1111 + l0000 * l0000), I0000) - math.pi / 2 - I0110
local I101l = I01Il(representIntAsFloat(readMemory(0xB6F258, 4, false)))
local l0011 = I01Il(representIntAsFloat(readMemory(0xB6F248, 4, false)))
local I1101 = math.sqrt((l1001 - I101l) ^ 2 + (I1100 - l0011) ^ 2) * 57.2957795131
if I1101 <= l0I1l.I1l0I then
local l1011 = math.min(1.0, (1.0 / l0I1l.l10Il) * I1010)
local I0101 = (l1001 - I101l) * l1011
local l0101 = (I1100 - l0011) * l1011
setCameraPositionUnfixed(l0011 + l0101, I101l + I0101)
end
end
end
end
end

```
