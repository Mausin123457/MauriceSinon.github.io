FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

COPY api/MauriceSinon.Api.csproj ./api/
RUN dotnet restore ./api/MauriceSinon.Api.csproj

COPY api/. ./api/
RUN dotnet publish ./api/MauriceSinon.Api.csproj \
    --configuration Release \
    --no-restore \
    --output /out

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
COPY --from=build /out ./

ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080

ENTRYPOINT ["dotnet", "MauriceSinon.Api.dll"]