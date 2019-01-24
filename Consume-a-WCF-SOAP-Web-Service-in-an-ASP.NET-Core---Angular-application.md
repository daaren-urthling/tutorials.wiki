Add to the project the references to the following `nuget` packages:
```
dotnet add package System.ServiceModel.Duplex --version 4.5.*
dotnet add package System.ServiceModel.Http --version 4.5.*
dotnet add package System.ServiceModel.NetTcp --version 4.5.*
dotnet add package System.ServiceModel.Security --version 4.5.*
```
and then run `dotnet restore` to install them.

Add the `dotnet-svcutil` as a developemnt tool for the project; edit the `.csproj` file adding the following block:
```
  <ItemGroup>
    <DotNetCliToolReference Include="dotnet-svcutil" Version="1.0.*" />
  </ItemGroup>
```
and then run `dotnet restore` to install it.