# Etapa de compilacion
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
# Copiar csproj y primero restaurar dependencias
COPY *.csproj .
RUN dotnet restore

# Copiar el resto del proyecto y preparar release
COPY . .
RUN dotnet publish -c Release -o /app/publish --no-restore

# Etapa de ejecucion
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish .
# Ejecutando como usuario no root
USER $APP_UID

EXPOSE 8080
EXPOSE 8081
ENTRYPOINT ["dotnet","Appweb.dll"]