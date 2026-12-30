# Recall

![recall's terminal output](assets/freeze.png)

**recall** is a minimal to-do list/reminders tool for the CLI!

## Installation

### with Nix

Add `recall` to your flake inputs

```nix
# flake.nix
{
  inputs = {
    # ...
    recall = {
      url = "github:indium114/recall";
      inputs.nixpkgs.follows = "nixpkgs";
    };
  };
}
```

And add the package to `environment.systemPackages`

```nix
{
  pkgs,
  inputs, # make sure to take in `inputs` if you don't have it in specialArgs
  ...
}:

{
  # ...
  environment.systemPackages = [
    inputs.recall.${pkgs.stdenv.hostPlatform.system}.recall
  ];
}
```

### from the Binary

Go to the *Releases* section on the right, click the latest release, and click the binary for your architecture to download it.

> [!note]
> On macOS, you will have to compile `recall` from source.

### with [wares](https://github.com/indium114/wares)

Simply add the following to your `config.yaml`:

```yaml
wares:
  recall:
    name: recall
    repo: indium114/recall
    asset: "recall_Linux_x86_64"
```
> replace `x86_64` with `arm64` if you're on an ARM processor.

### with cargo

Run the following to install *recall*. Ensure that `~/.cargo/bin` is in your `$PATH`

```shell
cargo install --git https://github.com/indium114/recall
```

## [spyglass](https://tangled.org/did:plc:bwl4vocrduxkgia7ytjuy2cx) lens

If you use spyglass, you can drop this into `~/.config/spyglass/lenses/recall.lua` to work with recall through spyglass.

Syntax: `example task text prio=1 project=example-project`

```lua
local parse = function(input)
  local result = {}

  for token in (input or ""):gmatch("%S+") do
    local key, val = token:match("^([^=]+)=(.*)$")
    if key then
      result[key] = val
    elseif not result.name then
      result.name = token
    end
  end

  return result
end

return {
  name = "recall",
  shortName = "rc",
  explicitCall = false,
  caseSensitive = false,
  search = function(query)
    local path = os.getenv("HOME") .. "/.recall"
    local f = io.open(path, "r")
    local contents = f:read("*a")
    f:close()

    local tasks = spyglass.json(contents)

    local results = {}

    for _, task in ipairs(tasks) do
      local icon = "?"
      if task.state == 0 then
        icon = ""
      elseif task.state == 1 then
        icon = "󰥔"
      elseif task.state == 2 then
        icon = "󰄲"
      elseif task.state == 3 then
        icon = "󰀼"
      end

      table.insert(results, {
        id = tostring(task.id),
        title = "[" .. (task.project or "*")
          .. "] "
          .. (task.name or "unknown")
          .. " ("
          .. (task.prio or "?")
          .. ")",
        description = tostring(task.id),
        icon = icon,
        meta = "",
        enter = "recall done " .. task.id,
        alternate = "recall busy " .. task.id,
        image = nil,
      })
    end

    local finalResults = {}

    for _, result in ipairs(results) do
      local name = result.title
      if name and name:lower():find(query:lower(), 1, true) then
        table.insert(finalResults, result)
      end
    end

    local name = parse(query).name or ""
    local prio = parse(query).prio or "1"
    local project = parse(query).proj or ""
    table.insert(finalResults, {
      id = "add",
      title = "Add: " .. name,
      description = "Prio: " .. prio .. ", Project: " .. project,
      icon = "",
      meta = "",
      enter = "recall add -p \"" .. project .. "\" \"" .. name .. "\" " .. tonumber(prio),
      alternate = nil,
      image = nil,
    })
    table.insert(finalResults, {
      id = "clean",
      title = "Clear completed tasks",
      description = "",
      icon = "",
      meta = "",
      enter = "recall clean",
      alternate = nil,
      image = nil,
    })

    return finalResults
  end
}
```
