```lua
wm = require('wm')
layout = require('wm.layout')
local utils = require('wm.utils')

local direction   = utils.direction
local orientation = utils.orientation

function l() return wm.controller.screenLayout:selectedWorkspace() end

hs.hotkey.bind({'alt'}, 'h', function() l():focus(direction.left) end)
hs.hotkey.bind({'alt'}, 'j', function() l():focus(direction.down) end)
hs.hotkey.bind({'alt'}, 'k', function() l():focus(direction.up) end)
hs.hotkey.bind({'alt'}, 'l', function() l():focus(direction.right) end)

hs.hotkey.bind({'alt'}, 'a', function() l():selectParent() end)
hs.hotkey.bind({'alt'}, 'd', function() l():selectChild() end)
hs.hotkey.bind({'alt', 'shift'}, 'f', function() l():showFocus() end)
hs.hotkey.bind({'alt', 'shift'}, 'q', function() l():closeSelected() end)

hs.hotkey.bind({'alt', 'shift'}, 'h', function() l():move(direction.left) end)
hs.hotkey.bind({'alt', 'shift'}, 'j', function() l():move(direction.down) end)
hs.hotkey.bind({'alt', 'shift'}, 'k', function() l():move(direction.up) end)
hs.hotkey.bind({'alt', 'shift'}, 'l', function() l():move(direction.right) end)

hs.hotkey.bind({'alt'}, 'u', function() l():resize(direction.left, 0.1) end)
hs.hotkey.bind({'alt'}, 'i', function() l():resize(direction.down, 0.1) end)
hs.hotkey.bind({'alt'}, 'o', function() l():resize(direction.up, 0.1) end)
hs.hotkey.bind({'alt'}, 'p', function() l():resize(direction.right, 0.1) end)
hs.hotkey.bind({'alt', 'shift'}, 'u', function() l():resize(direction.left, -0.1) end)
hs.hotkey.bind({'alt', 'shift'}, 'i', function() l():resize(direction.down, -0.1) end)
hs.hotkey.bind({'alt', 'shift'}, 'o', function() l():resize(direction.up, -0.1) end)
hs.hotkey.bind({'alt', 'shift'}, 'p', function() l():resize(direction.right, -0.1) end)

hs.hotkey.bind({'alt'}, 's', function() l():setMode(layout.mode.stacked) end)
hs.hotkey.bind({'alt'}, 't', function() l():setMode(layout.mode.tabbed) end)
hs.hotkey.bind({'alt'}, 'e', function() l():setMode(layout.mode.default) end)

hs.hotkey.bind({'alt'}, 'x', function() l():addWindow(hs.window.focusedWindow()) end)
hs.hotkey.bind({'alt', 'cmd'}, 'x', function() l():removeWindowById(hs.window.focusedWindow():id()) end)
hs.hotkey.bind({'alt', 'shift'}, 'space', function() l():toggleFloating() end)
hs.hotkey.bind({'alt'}, 'space', function() l():toggleFocusMode() end)

hs.hotkey.bind({'alt'}, 'f', function() l():toggleFullscreen() end)

hs.hotkey.bind({'alt'}, 'z', function() wm.tracker:stop() end)
hs.hotkey.bind({'alt', 'shift'}, 'z', function() wm.tracker:start() end)

hs.hotkey.bind({'alt'}, '-', function() l():splitCurrent(orientation.vertical) end)
hs.hotkey.bind({'alt'}, '\\', function() l():splitCurrent(orientation.horizontal) end)

hs.hotkey.bind({'shift', 'alt'}, 's', function() hs.spotify.displayCurrentTrack() end)
```