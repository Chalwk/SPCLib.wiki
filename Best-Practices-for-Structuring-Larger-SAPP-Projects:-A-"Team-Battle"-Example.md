# Best Practices for Structuring Larger SAPP Projects: A "Team Battle" Example

To maintain clean, readable, and modular code in (large) SAPP Lua script projects, I use the following organization and
structuring practices.

### Step 1: Project Configuration Table (Team-Battle.lua)

1. Create a file named after the project (e.g., `Team-Battle.lua`) to hold the main configuration. This is the file that will go into SAPP's `lua` folder.
2. Define a local table named `config` containing project settings and attributes.
3. Include a dependencies table within the `config` table to specify script files to be loaded by the main Lua script.

**Code Example**

```lua
-- Inside Team-Battle.lua

-- This 'config' table holds project-wide settings and configurations, including script dependencies.
-- It contains a 'dependencies' field which is a dictionary of paths to arrays of script file names that need to be loaded
-- and connected together using metatables for inheritance and code organization.
local config = {
    -- The 'dependencies' dictionary holds the project's script dependencies, organized by path and file names
    dependencies = {
        -- The './TeamBattle/' path contains a 'settings' script dependency
        ['./TeamBattle/'] = { 'settings' },
        -- The './TeamBattle/events/' path contains multiple event-related script dependencies
        ['./TeamBattle/events/'] = {
            'on_join',  -- A script dependency related to handling player join events
            'on_leave', -- A script dependency related to handling player leave events
            'on_tick',  -- A script dependency related to handling server tick events
        },
        -- The './TeamBattle/util/' path contains a 'file_io' script dependency
        ['./TeamBattle/util/'] = {
            'file_io',  -- A script dependency for handling file input/output operations
        }
    }
}

```

### Step 2: Separate Event-Specific Files (e.g., on_join.lua)

1. Create a subfolder called `events` within the `TeamBattle` directory to store event-specific files.
2. Use a local table, such as `event`, to contain event handler functions in each file.
3. Return the `event` table at the end of the file to allow the main Lua script to access and register event handlers.

**Code Example**

```lua
-- Inside on_join.lua

local event = {}

function event:OnPlayerJoin(playerId)
    -- Handle player join event
end

return event
```

### Step 3: Global Event Registration and Dependency Loading (Team-Battle.lua)

1. Define global event handler functions and register them with SAPP's event system using the `register_callback`
   function within the `OnScriptLoad` function.
2. Call the `loadDependencies` function within the `OnScriptLoad` function to load files and set up inheritance.
3. Implement the `loadDependencies` function to load the script files specified in the `dependencies` table and set up
   the necessary metatables for inheritance.

**Code Example**

```lua
-- Inside Team-Battle.lua

api_version = '1.12.0.0'

-- This function loads the script files specified in the 'dependencies' table and sets up the necessary metatables
-- for inheritance. It iterates through the 'dependencies' table, loads each file, and updates the 's' variable
-- using metatables to enable inheritance between the loaded scripts.
function config:loadDependencies()
    local s = self
    -- Store the 'config' table in a local variable 's'
    -- Iterate over the 'dependencies' table
    for path, t in pairs(self.dependencies) do
        -- For each path-table pair, iterate over the list of files
        for _, file in pairs(t) do
            -- Load and execute the script file
            local f = loadfile(path .. file .. '.lua')()

            -- Set the metatable for the 's' variable, with its '__index' field pointing to the loaded script 'f'
            setmetatable(s, { __index = f })

            -- Update the 's' variable to point to the loaded script 'f' for the next iteration
            s = f
        end
    end
end


-- This function serves as the entry point for the script when it's loaded by SAPP. 
-- It calls the 'loadDependencies' function from the 'config' table to load and link the required scripts
-- and registers a callback function 'OnPlayerJoin' that will be executed when a player joins the server.
function OnScriptLoad()
    -- Call the 'loadDependencies' function from the 'config' table to load and set up the script dependencies
    config:loadDependencies()

    -- Register the 'OnPlayerJoin' function as a callback for the 'EVENT_JOIN' event, which is triggered when a player joins the server
    register_callback(cb['EVENT_JOIN'], 'OnPlayerJoin')
end


-- This function is a callback triggered when a player joins the server, as registered in the 'OnScriptLoad' function.
-- It receives an 'args' table containing information about the joining player and passes it to the 'OnPlayerJoin' function
-- from the 'config' table, which handles the actual logic for processing player joins.
function OnPlayerJoin(args)
    -- Call the 'OnPlayerJoin' function from the 'config' table, passing the 'args' table with player join information
    config:OnPlayerJoin(args)
end

```

### Step 4: Create a Dedicated Settings File (settings.lua)

1. Create a separate file, `settings.lua`, in the root directory of the project folder (`TeamBattle`) for
   user-configurable parameters.
2. Return a table containing the settings.

**Code Example**

```lua
-- Inside settings.lua

return {
    teamSize = 4,
    gameDuration = 10, -- minutes
    -- ...
}
```

### Step 5: Organize Files Logically

Organize your project files into logical folders and subfolders for clarity. Use descriptive names for files and folders
to make navigation easier for developers. Ensure file `dependencies` are clearly indicated in the dependencies table
within the `config` table.

File Organization Example:

- TeamBattle/
    - settings.lua
    - events/
        - on_join.lua
        - on_leave.lua
        - on_tick.lua
    - util/
        - file_io.lua

## HELPFUL TIPS:

### 1. Adding Comments and Documentation

Documentation and commenting are crucial for making your code readable, understandable, and maintainable. Here are some
guidelines:

1. **Comments**: Use comments to explain the purpose of a function, variable, or section of code. Single-line comments
   can be created using `--`, and multi-line comments can be enclosed in `--[[` and `--]]`.
2. **Function Documentation**: Document your functions using `---` above the function declaration. Include a brief
   description of the function's purpose, its arguments, and return values.
3. **Project Overview**: Provide a high-level overview of the project and its components at the top of the main Lua
   script. This helps developers understand the project structure and functionality without having to dig through the
   code.

### Step 7: Version Control

Using version control systems like Git is essential for managing and tracking changes to your project. Here's how to get
started:

1. **Initialize Git**: Run `git init` in the project directory to initialize a new Git repository.
2. **Commit Changes**: After making changes to your project, use `git add` to stage the changes, and then `git commit`
   to record the changes.
3. **Manage Branches**: Use branches to isolate changes and work on multiple features simultaneously. Create branches
   with `git branch` and switch between them with `git checkout`.
4. **Merge Changes**: When you're ready to merge changes back into the main branch, use `git merge` or `git rebase`.
5. **Remote Repositories**: Set up a remote repository (e.g., on GitHub) to collaborate with others and keep your code
   safe.

### Step 8: Testing and Debugging

Effective testing and debugging are crucial for maintaining code quality and catching issues early in development.
Consider these strategies:

1. Print Statements: Use print statements to output the values of variables or function results, helping you understand
   the flow of your code.
2. Assertion Functions: Use assertion functions (e.g., `assert(condition, error_message)`) to check if a condition holds
   true, raising an error if it doesn't.
3. Test Suites: Create separate Lua scripts for testing individual components of your project, helping you isolate and
   fix issues.