This repository hosts the source code of the public NuGet packages and PowerShell modules of the Service Fabric SDK.

Today these packages and modules still reside in different places.
- [WindowsFabric](https://dev.azure.com/msazure/One/_git/WindowsFabric) is a private repository hosting most of the code
not already hosted here.
- [service-fabric-aspnetcore](/microsoft/service-fabric-aspnetcore) is a public repository hosting older versions of the
[Microsoft.ServiceFabric.AspNetCore](https://www.nuget.org/packages?q=Microsoft.ServiceFabric.AspNetCore) packages.
- [service-fabric-client-dotnet](/microsoft/service-fabric-client-dotnet) is a public repository hosting older versions of the
[Microsoft.ServiceFabric.Client.Http](https://www.nuget.org/packages/Microsoft.ServiceFabric.Client.Http) package and the
[Microsoft.ServiceFabric.Powershell.Http](https://www.powershellgallery.com/packages/Microsoft.ServiceFabric.Powershell.Http)
PowerShell module.

Once consolidation of the Service Fabric .NET code is completed, this repository will be renamed to `service-fabric-dotnet`.

## Internal vs Public packages

The [Microsoft.ServiceFabric.Diagnostics.Internal](https://www.nuget.org/packages/Microsoft.ServiceFabric.Diagnostics.Internal)
and [Microsoft.ServiceFabric.FabricTransport.Internal](https://www.nuget.org/packages/Microsoft.ServiceFabric.FabricTransport.Internal)
packages are a part of the Service Fabric .NET SDK because, even though they have only internal APIs, they are still referenced
by customer applications and therefore hosted here.

## SDK vs Runtime assemblies

The [Microsoft.ServiceFabric](https://www.nuget.org/packages/Microsoft.ServiceFabric) contains `System.Fabric` and other
assemblies that contain implementation details of other Service Fabric systems and services. Nevertheless, because this
package is directly referenced by the customer applications, it is a part of the Service Fabric .NET SDK. We are in the
process removing unnecessary implementation details out of this package and moving its source code here.

## .NET vs PowerShell

The [Microsoft.ServiceFabric.Powershell.Http](https://www.powershellgallery.com/packages/Microsoft.ServiceFabric.Powershell.Http)
module is already hosted in the same public repo with the `Microsoft.ServiceFabric.Client.Http` NuGet package used by its
implementation. The classic `Microsoft.ServiceFabric.PowerShell` module is also co-hosted in the same private repo with
the `Microsoft.ServiceFabric` NuGet package used by its implementation. Because the respective .NET client and PowerShell
code typically changes at the same time, it would make sense to co-host their source code in the same (this) repository.
