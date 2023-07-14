This is how you can deploy CleanGenerator to nuget. Only authorised users can do this.

## Build

1. Update the version number by modifying the `Version` property in the `CleanGenerator.csproj` file.
2. Run `dotnet pack` from the root of the repo. This will generate a `.nupkg` file in the `./CleanGenerator/nupkg` folder.

## Deploy

### Generating an API key

1. Login to [Nuget](https://nuget.org) and navigate to [API keys](https://www.nuget.org/account/apikeys).
2. Enter a key name.
3. Ensure the `Push` scope is selected.
4. Ensure `CleanGen` is ticked under Available Packages.

<img src="https://github.com/MJeorrett/CleanGenerator/assets/21023513/cd471b19-6a50-4641-af4e-0b6915903df6" height="500">

### Pushing the package to Nuget

Execute the following command. Replace `path/to/nupkg` with the path to package generated earlier and replace `{apiKey}` with your Nuget API key.

The package version may differ as well, so ensure that is correct in accordance to the package version you built.

```powershell
dotnet nuget push /path/to/nupkg --api-key {apiKey} --source https://api.nuget.org/v3/index.json
```