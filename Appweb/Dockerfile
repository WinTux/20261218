# Etapa de compilacion
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
# Copiar csproj y primero restaurar dependencias
COPY *.csproj .
RUN dotnet restore

# Copiar el resto del proyecto y preparar release
COPY . .
RUN dotnet publish -c Release -o /app/publish --no-restore