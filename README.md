```lua
local sampev = require("samp.events")
local ffi = require("ffi")
local xA1b = false
local xA2c = 0
local xA3d = -1
local xA4e = 0
local xA5f = {xB1a = 6.5, xB2b = 22.0, xB3c = -0.15, xB4d = 70.0, xB5e = 3, xB6f = 0.022, xB7g = 200.0}
local xC1a = {"DAM_armL_frmBK", "DAM_armL_frmFT", "DAM_armL_frmLT", "DAM_armR_frmBK", "DAM_armR_frmFT", "DAM_armR_frmRT", "DAM_LegL_frmBK", "DAM_LegL_frmFT", "DAM_LegL_frmLT", "DAM_LegR_frmBK", "DAM_LegR_frmFT", "DAM_LegR_frmRT", "DAM_stomach_frmBK", "DAM_stomach_frmFT", "DAM_stomach_frmLT", "DAM_stomach_frmRT"}
local xD1a = ffi.cast("int (__thiscall*)(void*, float*, int, bool)", 0x5E4280)
local function xE1a(xE1b)
if xE1b > math.pi then return xE1b - math.pi * 2 elseif xE1b < -math.pi then return xE1b + math.pi * 2 end
return xE1b
end
local function xE2a(xE2b, xE2c)
if doesCharExist(xE2c) then
local xE2d = getCharPointer(xE2c)
if xE2d ~= 0 then
local xE2e = ffi.new("float[3]")
xD1a(ffi.cast("void*", xE2d), xE2e, xE2b, true)
return true, xE2e[0], xE2e[1], xE2e[2] + xA5f.xB3c
end
end
return false, 0, 0, 0
end
local function xE3a()
for _, xE3b in pairs(xC1a) do
if isCharPlayingAnim(PLAYER_PED, xE3b) then return false end
end
return true
end
local function xE4a(xE4b)
local xE4c = os.clock()
if xE4b == -1 then xA3d = -1 return true end
if xA3d ~= -1 and (not doesCharExist(xA3d) or isCharDead(xA3d)) then xA4e = xE4c + 0.3 xA3d = -1 return false end
if xE4c < xA4e then return false end
if xA3d ~= -1 and xE4b ~= xA3d then xA4e = xE4c + 0.25 xA3d = xE4b return false end
xA3d = xE4b
return true
end
local function xE5a(xE5b)
local xE5c = 35.0
local xE5d = xE5b
local xE5e = -1
local xE5f, xE5g, xE5h = getCharCoordinates(PLAYER_PED)
for xE5i = 0, sampGetMaxPlayerId(true) do
if sampIsPlayerConnected(xE5i) then
local xE5j, xE5k = sampGetCharHandleBySampPlayerId(xE5i)
if xE5j and isCharOnScreen(xE5k) and not isCharDead(xE5k) then
local xE5l, xE5m, xE5n, xE5o = xE2a(xA5f.xB5e, xE5k)
if xE5l then
local xE5p = math.sqrt((xE5m - xE5f) ^ 2 + (xE5n - xE5g) ^ 2 + (xE5o - xE5h) ^ 2)
if xE5p <= xE5c then
local xE5q, xE5r, xE5s = getActiveCameraCoordinates()
local xE5t = xE5q - xE5m
local xE5u = xE5r - xE5n
local xE5v = xE5s - xE5o
local xE5w = math.abs(xE5s - xE5o)
local xE5x = xE5b * (1 + xE5w / 10)
local xE5y = xA5f.xB4d / 70.0
local xE5z = isWidescreenOnInOptions() and (0.0778 * xE5y) or (0.103 * xE5y)
local xF1a = math.atan2(xE5u, xE5t) + 0.04253
local xF1b = math.atan2(math.sqrt(xE5t * xE5t + xE5u * xE5u), xE5v) - math.pi / 2 - xE5z
local xF1c = representIntAsFloat(readMemory(0xB6F258, 4, false))
local xF1d = representIntAsFloat(readMemory(0xB6F248, 4, false))
local xF1e = math.sqrt(xE1a(xF1a - xF1c) ^ 2 + xE1a(xF1b - xF1d) ^ 2) * 57.2957795131
if xF1e <= xE5x and xF1e < xE5d then
xE5d = xF1e
xE5e = xE5k
end
end
end
end
end
end
return xE5e
end
function sampev.onSendBulletSync(xG1a)
if xG1a then xA2c = os.clock() + 0.25 end
end
local function xH1a(xH1b)
if xA1b and os.clock() < xA2c then
local xH1c = xE5a(xA5f.xB1a)
if not xE4a(xH1c) then return end
if xH1c ~= -1 then
local xH1d, xH1e = sampGetPlayerIdByCharHandle(xH1c)
if xH1d and sampIsPlayerConnected(xH1e) then
if not xE3a() then return end
if sampIsPlayerPaused(xH1e) then return end
local xH1f, xH1g, xH1h = getActiveCameraCoordinates()
local xH1i, xH1j, xH1k, xH1l = xE2a(xA5f.xB5e, xH1c)
if xH1i and isLineOfSightClear(xH1f, xH1g, xH1h, xH1j, xH1k, xH1l, true, true, false, true, true) then
local xH1m = xH1f - xH1j
local xH1n = xH1g - xH1k
local xH1o = xH1h - xH1l
local xH1p = xA5f.xB4d / 70.0
local xH1q = isWidescreenOnInOptions() and (0.0778 * xH1p) or (0.103 * xH1p)
local xH1r = math.atan2(xH1n, xH1m) + 0.04253
local xH1s = math.atan2(math.sqrt(xH1m * xH1m + xH1n * xH1n), xH1o) - math.pi / 2 - xH1q
local xH1t = representIntAsFloat(readMemory(0xB6F258, 4, false))
local xH1u = representIntAsFloat(readMemory(0xB6F248, 4, false))
local xH1v = xE1a(xH1r - xH1t)
local xH1w = xE1a(xH1s - xH1u)
local xH1x = xH1b * xA5f.xB7g
local xH1y = (xH1v / xA5f.xB2b) * xH1x
local xH1z = (xH1w / xA5f.xB2b) * xH1x
local xJ1a = xA5f.xB6f * xH1x
if math.abs(xH1y) > xJ1a then xH1y = (xH1y > 0) and xJ1a or -xJ1a end
if math.abs(xH1z) > xJ1a then xH1z = (xH1z > 0) and xJ1a or -xJ1a end
setCameraPositionUnfixed(xH1u + xH1z, xH1t + xH1y)
end
end
end
else
xA3d = -1
xA4e = 0
end
end
function main()
while not isSampAvailable() do wait(100) end
sampRegisterChatCommand("ihfist", function()
local xK1a = doesFileExist(getWorkingDirectory() .. "\\Gangmaster.lua")
if not xK1a then
sampAddChatMessage("гангмастер не найден, соррррчик)", -1)
xA1b = false
sampfuncsLog(tostring(xA1b))
return
end
xA1b = not xA1b
sampAddChatMessage("Gangmaster.lua: " .. tostring(xA1b), -1)
sampfuncsLog(tostring(xA1b))
end)
local xK1b = os.clock()
while true do
wait(0)
local xK1c = os.clock()
local xK1d = xK1c - xK1b
xK1b = xK1c
if xK1d > 0.1 then xK1d = 0.1 end
xH1a(xK1d)
end
end
```
