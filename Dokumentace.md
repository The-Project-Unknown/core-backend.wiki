## Api
Pro dokumentaci endpoitu jeb dobre pouzivat openApi definici. Jedna se o standart, jak popisovat API. Jenda se o json/qaml soubor.
Tento soubor pak lze importovat do posmana...
pro zobrazeni lze vyuzit swagger `docker run -p 80:8080 -v ./openApi.yaml:/app/swagger.json swaggerapi/swagger-ui` [doc](https://swagger.io/docs/open-source-tools/swagger-ui/usage/installation/)

Swagger lze exportovat z konzole [doc](https://github.com/domaindrivendev/Swashbuckle.AspNetCore#swashbuckleaspnetcorecli)
```
dotnet tool install --version 6.4.0 Swashbuckle.AspNetCore.Cli
swagger tofile --output ~/dev/openapi.yaml bin/Debug/net6.0/Unknown.Api.dll v1
```

---
## Xml
Generueje se xml dokumentace automaticky


pro hezky vystup lze pouzit tooly, jako Doxigen (fuj), nebo DocFX (mnam)

### docFX
#### [Instalace](https://dotnet.github.io/docfx/tutorial/docfx_getting_started.html)
```
sudo apt install gnupg ca-certificates
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
echo "deb https://download.mono-project.com/repo/ubuntu stable-focal main" | sudo tee /etc/apt/sources.list.d/mono-official-stable.list
sudo apt update
sudo apt-get install mono-runtime mono-devel msbuild
```