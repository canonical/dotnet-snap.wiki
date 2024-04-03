# Known Issues and Limitations

These are the known issues and limitations currently present in the .NET snap and the .NET installer tool.

## Revisions

### Always update revisions of all components in a given version
**Revisions** can only be shipped when all components of a single .NET version that depend on each other have the same revision. E.g. if a runtime component ships a `<version>+2` revision, both the aspnetcore-runtime and the sdk components must also ship a `<version>+2` revision, even if there are no changes.

This happens because of the following example scenario:

1. User installs `dotnet-sdk 8.0.103+1`, which then installs `aspnetcore-runtime 8.0.3+1` and `dotnet-runtime 8.0.3+1`.
2. We ship a `dotnet-runtime 8.0.3+2` revision.
   - We update `dotnet-runtime` to `8.0.3+2`
   - We update the reverse-dependencies to look for `dotnet-runtime-8.0.3+2`
3. The user runs `dotnet installer update` and the component gets updated.
4. Since the reverse-dependencies weren't actually updated (they remained on `8.0.3+1`), the user's local manifest will still take dependencies on `dotnet-runtime 8.0.3+1`, which was there on the time of the installation.
5. The tool then loses track of dependencies.