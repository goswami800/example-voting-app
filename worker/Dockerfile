FROM mcr.microsoft.com/dotnet/sdk:8.0

WORKDIR /code

ADD src/Worker /code/src/Worker

# Restore once and disable vulnerability audit
RUN dotnet restore src/Worker \
    /p:NuGetAudit=false \
    /p:TreatWarningsAsErrors=false

# Publish without restoring again
RUN dotnet publish src/Worker \
    --no-restore \
    -c Release \
    -o /app \
    /p:NuGetAudit=false \
    /p:TreatWarningsAsErrors=false

WORKDIR /app

CMD ["dotnet", "Worker.dll"]
