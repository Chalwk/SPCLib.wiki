```lua
-- String split function.
-- Tableizer that returns an array of strings separated by the delimiter.

-- @param s (string) String to tokenize
-- @param d (string) String delimiter
-- @return table of strings
local function StrSplit(s, d)
    local args = {}
    for arg in s:gmatch('([^' .. d.. ']+)') do
        args[#args + 1] = arg
    end
    return args
end
```