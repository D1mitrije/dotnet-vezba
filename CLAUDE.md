# CLAUDE.md

This file guides Claude Code when working in this repository.

## About

`dotnet-vezba` ("vežba" = practice) is a small repo for learning C# and .NET.
It currently contains a single console app that prints a greeting.

## Project structure (in simple terms)

```
dotnet-vezba/
├── global.json          # Says which .NET SDK version to use (10.0.405), so builds are consistent
├── .gitignore           # Tells git which files NOT to track (e.g. build output)
├── .claude/             # Local Claude Code settings (output style, etc.)
└── Zdravo/              # The console app project ("Zdravo" = "Hello")
    ├── Zdravo.csproj    # The project "recipe": app type (Exe), .NET version (net10.0), compiler options
    ├── Program.cs       # The code that runs when you start the app
    ├── bin/             # Generated: the compiled app ends up here (ignored by git)
    └── obj/             # Generated: temporary build files (ignored by git)
```

- `Program.cs` uses **top-level statements**: there is no `class Program` or `static void Main`.
  The compiler generates them automatically, and the code is run from top to bottom.
- `ImplicitUsings` (in the `.csproj`) means common namespaces like `System` are imported automatically.
- `Nullable` means the compiler warns you when something might be `null`.

## Common commands

```bash
dotnet run --project Zdravo     # Build and run the app
dotnet build Zdravo             # Only build (check for errors)
```

## Working rules

1. **Explain every change before making it.** Before editing or creating any file, say which file
   will change, what will change, and why. Then make the change.
2. **Use the Learning style.** Explain the choices you make with short insights, and ask the user to write
   meaningful small pieces of code (marked with `TODO(human)`) instead of writing everything yourself.
3. **Never commit without approval.** Do not run `git commit`, `git push`, or merge anything unless the user
   explicitly approves. Show the diff and the proposed commit message first and wait for a "yes".
4. Follow the existing git habits: short commit messages in Serbian, and work on a separate branch
   that gets merged through a pull request.
