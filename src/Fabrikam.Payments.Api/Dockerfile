# Build context is the repo root. CI runs this build; workstations do not have the SDK.
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /repo
COPY nuget.config Directory.Packages.props ./
COPY packages/ packages/
COPY src/Fabrikam.Payments.Api/ src/Fabrikam.Payments.Api/
RUN dotnet publish src/Fabrikam.Payments.Api -c Release -o /out

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /out .
EXPOSE 8080
ENTRYPOINT ["dotnet", "Fabrikam.Payments.Api.dll"]
